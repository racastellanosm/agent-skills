# Bootstrapping & Explicit Dependency Injection (`stdlib`)

PHP relies on runtime IoC containers (`PHP-DI`, Laravel `ServiceProvider`, Symfony `services.yaml`). In Go, replace runtime reflection with an **Explicit Composition Root** under `internal/bootstrap/`—compile-time checked, zero DI libraries (`uber/fx`, `dig`, `wire` banned).

---

## 1. Modular Providers Pattern (Mimic `app/dependencies.php`)

Split `internal/bootstrap/` by responsibility, mirroring PHP's modular providers (`LoggerProvider`, `DatabaseProvider`, `CommandBusProvider`, `ControllersProvider`):

```text
internal/bootstrap/
├── config.go           # os.Getenv() -> typed Config struct (replaces settings.php / .env)
├── container.go        # Container struct + NewContainer(ctx, cfg) + Close()
├── providers_infra.go  # log/slog (replaces Monolog) + database/sql pool (replaces PDO/DBAL)
├── providers_bus.go    # CommandBus / QueryBus / EventBus wiring
├── providers_cli.go    # CLI Command registry wiring (internal/infrastructure/cli/)
├── providers_http.go   # UseCases + HTTP Handlers wiring
└── routes.go           # net/http.ServeMux + Middleware chain (replaces app/routes.php)
```

### Standard Library Replacements
* **`Monolog` (`LoggerInterface`) ➔ `log/slog`:**
  ```go
  logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))
  ```
  Pass dynamic values as structured attributes (`slog.String`, `slog.Time`), never `fmt.Sprintf(...)` inside the log message.
* **`PDO` / `Doctrine DBAL` ➔ `database/sql`:**
  Configure `db.SetMaxOpenConns(25)`, `db.SetMaxIdleConns(25)`, `db.SetConnMaxLifetime(5 * time.Minute)`, and close in `Container.Close()`. Always execute queries with `db.QueryContext(ctx, ...)` / `db.ExecContext(ctx, ...)` (never `db.Query` without `ctx`).
  * **Native Go Env/DSN Rule:** Migrate `MYSQL_DSN` / env vars directly to native Go driver formats (`user:pass@tcp(host:3306)/db?parseTime=true` or `mysql.NewConfig().FormatDSN()`), replace leftover PHP defaults/vhosts (`slim.*`), and parameterize `docker-compose.yml` credentials via `.env`. Do NOT write runtime parsers for `pdo-mysql://` strings unless sharing an immutable live secret during a Strangler Fig cutover.
* **`Guzzle` / Symfony `HttpClient` ➔ `&http.Client{Timeout: 10 * time.Second}`:**
  Never use `http.DefaultClient` or `http.Get()` (infinite timeout). Wire a configured `&http.Client{Timeout: ...}` in `providers_infra.go` and always build requests with `http.NewRequestWithContext(ctx, ...)`.

---

## 2. Dual Entrypoints (`cmd/api` + `cmd/console`)

Both `public/index.php` and `bin/console` share the exact same `bootstrap.NewContainer(ctx, cfg)`:

* **`cmd/api/main.go`:**
  1. Load `Config` and build `Container` (`defer c.Close()`).
  2. Configure `&http.Server{}` with explicit security timeouts:
     * `ReadHeaderTimeout: 5 * time.Second`
     * `ReadTimeout: 10 * time.Second`
     * `WriteTimeout: 15 * time.Second`
     * `IdleTimeout: 60 * time.Second`
  3. Listen for `os.Interrupt` / `syscall.SIGTERM` via `signal.NotifyContext` and call `srv.Shutdown(shutdownCtx)` for graceful shutdown.
* **`cmd/console/main.go`:**
  * Uses `flag` / `os.Args` subcommands (`consume`, `failed:show`, `failed:retry`) reusing `Container` dependencies.

### Canonical `cmd/api/main.go` Blueprint (`stdlib`)
```go
package main

import (
	"context"
	"errors"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"your-module/internal/bootstrap"
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	if err := run(ctx); err != nil {
		slog.Error("application stopped with error", slog.String("error", err.Error()))
		os.Exit(1)
	}
}

func run(ctx context.Context) error {
	cfg := bootstrap.LoadConfig()
	c, err := bootstrap.NewContainer(ctx, cfg)
	if err != nil {
		return err
	}
	defer c.Close()

	srv := &http.Server{
		Addr:              ":" + cfg.ServerPort,
		Handler:           bootstrap.NewRouter(c), // ServeMux + Middlewares
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       10 * time.Second,
		WriteTimeout:      15 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	errCh := make(chan error, 1)
	go func() { errCh <- srv.ListenAndServe() }()

	select {
	case err := <-errCh:
		if !errors.Is(err, http.ErrServerClosed) {
			return err
		}
	case <-ctx.Done():
		shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		return srv.Shutdown(shutdownCtx)
	}
	return nil
}
```

### Canonical `cmd/console/main.go` Blueprint (`stdlib`)
```go
package main

import (
	"context"
	"log/slog"
	"os"
	"os/signal"
	"syscall"

	"your-module/internal/bootstrap"
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	if err := run(ctx, os.Args[1:]); err != nil {
		slog.Error("console command failed", slog.String("error", err.Error()))
		os.Exit(1)
	}
}

func run(ctx context.Context, args []string) error {
	cfg := bootstrap.LoadConfig()
	c, err := bootstrap.NewContainer(ctx, cfg)
	if err != nil {
		return err
	}
	defer c.Close()

	return c.CLI.Run(ctx, args)
}
```

### Modular CLI Commands (`internal/infrastructure/cli/`)
Keep `cmd/console/main.go` thin by placing each subcommand in its own file (`consume_command.go`, `failed_show_command.go`, etc.) with its own `flag.NewFlagSet` and isolated unit tests:
```go
package cli

type Command interface {
	Name() string
	Description() string
	Run(ctx context.Context, args []string) error
}
```
Wire all commands into a `Registry` inside `internal/bootstrap/providers_cli.go`.

---

## 3. Multi-Stage Production `Dockerfile` (Google Distroless)

Use a pinned `golang:<latest-stable>-alpine` builder and **`gcr.io/distroless/static-debian12:nonroot`** in production for minimal attack surface (zero shell, built-in `ca-certificates`, `tzdata`, and `nonroot` user `65532:65532`):

```dockerfile
FROM golang:<latest-stable>-alpine AS builder
WORKDIR /app
COPY go.mod go.sum* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /bin/api ./cmd/api && \
    CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /bin/console ./cmd/console

FROM gcr.io/distroless/static-debian12:nonroot AS production
COPY --from=builder /bin/api /bin/api
COPY --from=builder /bin/console /bin/console
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/bin/api"]
```

* **Distroless Compose Healthcheck:** In `docker-compose.yml`, always prefix exec-form probes with `"CMD"` (`test: ["CMD", "/bin/console", "healthcheck"]`), and override in `docker-compose.dev.yml` (`test: ["CMD", "go", "run", "./cmd/console", "healthcheck"]`). Validate with `docker compose config -q`.
* **Fast Probe Tip:** Optionally short-circuit `healthcheck` in `cmd/console/main.go` before `bootstrap.NewContainer` so probes avoid initializing DB/broker pools.

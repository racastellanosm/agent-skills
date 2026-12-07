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
├── providers_http.go   # UseCases + HTTP Handlers wiring
└── routes.go           # net/http.ServeMux + Middleware chain (replaces app/routes.php)
```

### Standard Library Replacements
* **`Monolog` (`LoggerInterface`) ➔ `log/slog`:**
  ```go
  logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))
  ```
* **`PDO` / `Doctrine DBAL` ➔ `database/sql`:**
  Configure `db.SetMaxOpenConns(25)`, `db.SetMaxIdleConns(25)`, `db.SetConnMaxLifetime(5 * time.Minute)`, and close in `Container.Close()`. Always execute queries with `db.QueryContext(ctx, ...)` / `db.ExecContext(ctx, ...)` (never `db.Query` without `ctx`).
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
	"fmt"
	"log/slog"
	"os"
	"os/signal"
	"syscall"

	"your-module/internal/bootstrap"
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	if len(os.Args) < 2 {
		slog.Error("missing subcommand", slog.String("usage", "console <consume|failed:show|failed:retry>"))
		os.Exit(1)
	}

	cfg := bootstrap.LoadConfig()
	c, err := bootstrap.NewContainer(ctx, cfg)
	if err != nil {
		slog.Error("failed to initialize container", slog.String("error", err.Error()))
		os.Exit(1)
	}
	defer c.Close()

	switch os.Args[1] {
	case "consume":
		err = c.Worker.Consume(ctx)
	default:
		err = fmt.Errorf("unknown subcommand: %s", os.Args[1])
	}
	if err != nil {
		slog.Error("command failed", slog.String("error", err.Error()))
		os.Exit(1)
	}
}
```

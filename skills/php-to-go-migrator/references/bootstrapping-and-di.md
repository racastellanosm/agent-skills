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
├── providers_bus.go    # CommandBus / QueryBus / EventBus / AsyncPublisher wiring
├── providers_http.go   # UseCases + HTTP Handlers wiring
└── routes.go           # net/http.ServeMux + Middleware chain (replaces app/routes.php)
```

### Standard Library Replacements
* **`Monolog` (`LoggerInterface`) ➔ `log/slog`:**
  ```go
  logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{Level: slog.LevelInfo}))
  ```
* **`PDO` / `Doctrine DBAL` ➔ `database/sql`:**
  Configure `db.SetMaxOpenConns(25)`, `db.SetMaxIdleConns(25)`, `db.SetConnMaxLifetime(5 * time.Minute)`, and close in `Container.Close()`.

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

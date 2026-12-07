# Testing Parity & Declarative Verification Checklist

## 1. PHPUnit / Prophecy / Pest ➔ Go `testing` + `net/http/httptest`

| PHP Testing Pattern | Go `stdlib` Target | Notes |
| :--- | :--- | :--- |
| `WebTestCase` / `$this->getJson()` | `httptest.NewRequest` + `httptest.NewRecorder` | Mount the real `bootstrap` router for 1:1 endpoint parity |
| `@dataProvider` / Pest datasets | Table-Driven Tests + `t.Run(tc.name, ...)` | Add `t.Parallel()` when tests are isolated |
| `Prophecy` / `Mockery` / `createMock` | Typed Fake/Stub structs implementing Go interfaces | Use `t.Helper()` in test assertion helpers |
| Optional allowed test helpers | `stretchr/testify`, `go-sqlmock`, `testcontainers-go` | Permitted in `go.mod` when needed |

---

## 2. Declarative `go.mod` Compliance Audit

Before signing off on any migrated Go service, inspect `go.mod` directly:
- [ ] **Go Version:** Latest stable Go release declared in `go.mod` (verified via `go version`; never default to outdated `1.22` when a newer stable release is available).
- [ ] **Zero Banned Frameworks:** Confirm NONE of `gin-gonic/gin`, `labstack/echo`, `gofiber/fiber`, `go-chi/chi`, `gorilla/mux`, `julienschmidt/httprouter`, `go.uber.org/fx`, `go.uber.org/dig`, `google/wire`, `gorm.io/gorm`, `spf13/cobra` (use `os.Args` + `flag.NewFlagSet`), `sirupsen/logrus`, `go.uber.org/zap`, or `rs/zerolog` (use `log/slog`) appear in `go.mod`.
- [ ] **Only Approved External Dependencies:** Only protocol drivers required by the PHP app (`pgx`, `go-sql-driver/mysql`, `amqp091-go`, `go-redis`, `google/uuid`) and approved test utilities (`testify`, `go-sqlmock`, `testcontainers-go`).

---

## 3. Semantic Hexagonal & Concurrency Audit

- [ ] **Acyclic Layers:** `domain` imports nothing from `application` or `infrastructure`; `application` defines its own Ports and never imports `infrastructure`.
- [ ] **Stateless Handlers:** Zero request-scoped mutable fields on HTTP handler or use-case structs; all request state flows through `r.Context()`.
- [ ] **JSON Parity:** Empty slices initialized with `make([]T, 0)` (serialize as `[]`, not `null`), nullable fields use `*T`.
- [ ] **Server Timeouts & Shutdown:** `&http.Server{}` defines `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, `IdleTimeout`, and graceful `Shutdown()`.
- [ ] **Context, Client Timeouts & Error Handling:** `db.QueryContext`/`ExecContext` used everywhere, no `http.DefaultClient` / `http.Get()`, and `errors.Is`/`errors.As` used instead of string comparison.

---

## 4. Standard Local Verification Commands

Run these project-local Go toolchain commands after every vertical slice:

```bash
go build ./...
go vet ./...
go test -race ./...
```

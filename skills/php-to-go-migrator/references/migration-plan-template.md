# Migration Plan Template (`PHP-TO-GO-MIGRATION-PLAN.md`)

Always generate `PHP-TO-GO-MIGRATION-PLAN.md` at the target project root after **Stage 1 (PHP Audit)** and pause for developer approval before writing any Go code.

---

```markdown
# PHP to Go (`stdlib`) Migration Plan — <Project Name>

**Date:** YYYY-MM-DD  
**Go Target Version:** `Latest stable Go release (detected via go version; never pin outdated 1.22)`  
**Detected PHP Framework:** `<Laravel | Symfony | Slim 4 | Vanilla PSR-4>`  
**Detected Architecture:** `<Single-BC Hexagonal/CQS | Multi-BC DDD Monorepo | Classic MVC>`  

---

## 1. PHP Source Inventory & Entrypoints
* **HTTP Entrypoint:** `public/index.php` ➔ `cmd/api/main.go`
* **CLI / Worker Entrypoint:** `<bin/console | artisan | none>` ➔ `cmd/console/main.go` *(if applicable)*
* **Bounded Contexts Detected:** `<e.g. Single BC | Shopping, Billing, Shared>`
* **Key `composer.json` Dependencies:** `<e.g. php-di/php-di, symfony/messenger, doctrine/dbal, monolog/monolog>`

### Import-Cycle Risk Audit
| PHP Layer / Namespace | Cross-Layer Import Detected | Go Resolution (Port Relocation) |
| :--- | :--- | :--- |
| `App\Application\...` | Imports `App\Infrastructure\Provider\Bus\CommandBusInterface` | Move `CommandBus` & `QueryBus` interfaces to `internal/application/bus` (or `internal/shared/bus`) |

---

## 2. `go.mod` Dependency Policy
* **Standard Library (`0` external deps):** `net/http` (`ServeMux`), `encoding/json`, `log/slog`, `database/sql`, `context`, `os/signal`, `testing`, `net/http/httptest`.
* **Approved Protocol Drivers & Test Utilities:**
  * `<e.g. github.com/go-sql-driver/mysql>` *(replaces `ext-pdo` / `doctrine/dbal`)*
  * `<e.g. github.com/rabbitmq/amqp091-go>` *(replaces `symfony/amqp-messenger`)*
  * `<e.g. github.com/stretchr/testify>` *(optional test assertions)*
* **Strictly Rejected:** `gin`, `echo`, `fiber`, `chi`, `gorilla/mux`, `uber/fx`, `uber/dig`, `google/wire`, `gorm`.

---

## 3. Target Go Package Tree (Acyclic)
```text
.
├── cmd/
│   ├── api/main.go
│   └── console/main.go
├── internal/
│   ├── bootstrap/
│   ├── domain/
│   ├── application/
│   └── infrastructure/
└── go.mod
```

---

## 4. Endpoint, Middleware & CQS Parity Matrix

| Method & Path | PHP Handler / Controller | Go `ServeMux` Pattern | Request / Response JSON Contract | Status |
| :--- | :--- | :--- | :--- | :---: |
| `GET /cqrs` | `CommandQueryController::__invoke` | `GET /cqrs` | `200 OK` (`text/plain` or `application/json`) | `PENDING` |

---

## 5. Incremental Vertical Migration Phases
1. **Phase 1 — Bootstrap & Harness:** `go.mod`, `internal/bootstrap/`, `log/slog`, `HttpErrorHandler`, `Middleware` chain, healthcheck + `httptest` harness.
2. **Phase 2 — Domain & Application Ports:** Entities, Value Objects, Repository/Bus interfaces (acyclic).
3. **Phase 3 — Vertical Endpoint Slices:** Port 1 endpoint/use-case at a time with unit + `httptest` parity tests.
4. **Phase 4 — Async Workers & Cutover:** Port `bin/console` consumers, run `go vet ./...` & `go test -race ./...`.

---

## 6. Developer Sign-Off Gate
> 🛑 **PAUSE:** Review the package tree, dependency allowlist, and parity matrix above. Reply **Approved** to begin Stage 3 (Go Bootstrap).
```

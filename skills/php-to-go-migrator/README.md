# PHP to Go (`stdlib`) API Migrator Agent Skill

[![agentskills.io](https://img.shields.io/badge/spec-agentskills.io-blue.svg)](https://agentskills.io)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](../../LICENSE)

An open-standard Agent Skill for AI coding assistants (Antigravity, Claude Code, Gemini CLI, Cursor, OpenAI Codex, OpenCode) that guides step-by-step migration of PHP backend APIs—**Laravel, Symfony, Slim/PSR, Hexagonal Architecture, CQS/CQRS, DDD, and Multi-BC Monorepos**—to the **latest stable Go release** using only the **Go Standard Library** for routing, HTTP, DI, and logging.

---

## 🎯 Core Philosophy: Mimic Contracts, Respect Go Idioms

Copying PHP PSR-4 folder structures 1:1 into Go causes `import cycle not allowed` errors and shared-state race conditions. This skill preserves **1:1 HTTP/JSON behavior and clean architectural boundaries** while translating PHP patterns into idiomatic, zero-framework Go:

* **Zero Web/Routing/DI/ORM Frameworks:** Uses modern Go `stdlib` (`net/http.ServeMux`, `encoding/json`, `log/slog`, `database/sql`, `context`, `testing`, and `net/http/httptest`) on the latest stable Go release.
* **Pragmatic `go.mod` Allowlist:** Permits unavoidable protocol drivers (`pgx`, `go-sql-driver/mysql`, `amqp091-go`, `go-redis`, `google/uuid`) and test utilities (`testify`, `go-sqlmock`, `testcontainers-go`).
* **100% Pure Declarative Markdown:** Ships **0 shell scripts** to guarantee clean security scores across `skills.sh` supply-chain scanners.

---

## 📦 Universal Installation

```bash
# Add to current workspace / project
npx skills add racastellanosm/agent-skills --skill php-to-go-migrator

# Or install globally for all projects on your machine
npx skills add racastellanosm/agent-skills --skill php-to-go-migrator -g
```

---

## 🔄 PHP to Go (`stdlib`) Equivalence Matrix

| Concern | PHP Ecosystem (Laravel / Symfony / Slim) | Latest Stable Go `stdlib` Target |
| :--- | :--- | :--- |
| **Entrypoints** | `public/index.php` + `bin/console` | `cmd/api/main.go` + `cmd/console/main.go` |
| **Routing & Params** | Slim `$app->get()`, Laravel `Route::`, Symfony `#[Route]` | `net/http.ServeMux` (`"GET /api/v1/items/{id}"`, `r.PathValue("id")`) |
| **Middlewares** | PSR-15 / Laravel Middleware / `HttpErrorHandler` | `type Middleware func(http.Handler) http.Handler` + `Recoverer` |
| **Bootstrapping & DI** | `PHP-DI`, `ServiceProvider`, `services.yaml` | Explicit Composition Root (`internal/bootstrap/container.go`) |
| **CQS & Messaging** | Symfony Messenger (`CommandBus`, `QueryBus`, AMQP) | Centralized `CommandBus` / `QueryBus` / `EventBus` (`Handle`/`Ask`/`Dispatch` sync & async) + `cmd/worker` |
| **Namespaces & DDD** | PSR-4 `App\...` or `src/Shopping/...` | Acyclic Go packages `internal/...` or `internal/shopping/...` |
| **Logging** | `Monolog` (`Psr\Log\LoggerInterface`) | `log/slog` (structured JSON handler) |
| **Testing** | `PHPUnit`, `Prophecy`, `Mockery`, `Pest` | `testing` + `net/http/httptest` + Table-Driven Tests (+ allowed helpers) |

---

## 📂 Skill Architecture & Reference Guides

```text
skills/php-to-go-migrator/
├── SKILL.md                                    # Open specification skill definition & 5-stage pipeline
├── README.md                                   # Public documentation and equivalence matrix
└── references/
    ├── migration-plan-template.md              # Canonical PHP-TO-GO-MIGRATION-PLAN.md template
    ├── folders-hexagonal-ddd-monorepo.md       # PSR-4, Hexagonal, DDD & Multi-BC monorepo mapping
    ├── cqs-and-messaging-stdlib.md             # Generic CQS buses, middlewares & async AMQP/workers
    ├── routing-and-http-stdlib.md              # Modern stdlib ServeMux, JSON parity & HttpErrorHandler
    ├── bootstrapping-and-di.md                 # Modular Composition Root, slog & dual cmd/ entrypoints
    └── testing-and-verification-checklist.md   # Testing parity, go.mod allowlist & Hexagonal audit
```

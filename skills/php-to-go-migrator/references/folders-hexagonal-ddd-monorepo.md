# Folders, Namespaces, Hexagonal, DDD & Monorepo Mapping

PHP uses **PSR-4** (`1 file = 1 class`, autoloaded by namespace at runtime). Go uses **packages** (`1 directory = 1 package`, compiled statically) and **forbids circular imports (`import cycle not allowed`)**. Never mirror PHP folders blindly; translate them into an acyclic Go package graph.

---

## 1. Mental Model Translation

| PHP Concept | Go Equivalent | Key Rule |
| :--- | :--- | :--- |
| `App\Domain\Reservation` (class) | `package domain` (`reservation.go`) | Group cohesive types in the same directory/package |
| `public` / `private` / `protected` | `Exported` (Capitalized) / `unexported` (lowercase) | No `protected` or class inheritance; use composition |
| `public/index.php` | `cmd/api/main.go` | Thin entrypoint calling `internal/bootstrap` |
| `bin/console` / `artisan` | `cmd/console/main.go` or `cmd/worker/main.go` | Shares `internal/bootstrap` with `cmd/api` |
| `app/` (`dependencies.php`, `routes.php`) | `internal/bootstrap/` | Explicit Composition Root |
| `src/Infrastructure/Controller/` | `internal/infrastructure/http/` | Go `net/http` calls HTTP controllers *handlers* (`http.Handler`); CQRS `Command`/`Query` handlers stay co-located with their messages in `internal/application/{command,query}/` just like in PHP |

**Go Idiomatic Naming Rules (Zero PHP-isms):**
* Drop the `Interface` suffix (`UserRepositoryInterface` ➔ `UserRepository`; concrete adapter `MySQLUserRepository`).
* Avoid package-name stutter (`user.UserService` ➔ `user.Service`, `command.CreatePendingReservationCommand` ➔ `command.CreatePendingReservation`, `query.GetReservationByIdQuery` ➔ `query.GetReservationByID`).
* Use Go acronym casing (`ID`, `HTTP`, `URL` ➔ `GetReservationByID`, never `GetReservationById`).
* Enforce single-responsibility use cases: do not blindly port PHP God-UseCases or technical orchestrators (e.g., `QueryCommandUseCase`) that mix unrelated queries and sync/async commands; split by domain responsibility or invoke buses directly.
* Avoid catch-all packages (`utils`, `helpers`, `common`).

---

## 2. Three Supported PHP Topologies

### Topology A: Single-BC Hexagonal / CQS (e.g., Slim + Messenger)
```text
PHP Source                                  Go Target
├── public/index.php                    ➔   ├── cmd/api/main.go
├── bin/console                         ➔   ├── cmd/console/main.go
├── app/{settings,dependencies,routes}  ➔   ├── internal/bootstrap/{config,container,routes}.go
├── src/Domain/                         ➔   ├── internal/domain/
├── src/Application/{Command,Query,Event}/    ➔   ├── internal/application/{command,query,event}/
└── src/Infrastructure/                 ➔   └── internal/infrastructure/{http,cli,persistence,bus}/
```

### Topology B: Multi-BC DDD Monorepo (`src/<BC>/...`)
```text
PHP Source                                  Go Target
├── src/Shared/Domain/                  ➔   ├── internal/shared/domain/
├── src/Shared/Infrastructure/          ➔   ├── internal/shared/{bus,http,persistence}/
├── src/Shopping/{Domain,Application,   ➔   ├── internal/shopping/{domain,application,
│   Infrastructure}/                    ➔   │   infrastructure}/
└── src/Billing/{Domain,Application,    ➔   └── internal/billing/{domain,application,
    Infrastructure}/                        │   infrastructure}/
```
* **Cross-BC Isolation Rule:** `internal/shopping/*` MUST NEVER import `internal/billing/infrastructure`. Communicate across Bounded Contexts via `internal/shared/bus` (domain events) or explicit public contracts.

### Topology C: Classic MVC (Laravel / Symfony Standard)
```text
PHP Source                                  Go Target
├── app/Http/Controllers/               ➔   ├── internal/http/handlers/
├── app/Http/Middleware/                ➔   ├── internal/http/middleware/
├── app/Services/                       ➔   ├── internal/service/
├── app/Models/ (or Entity/)            ➔   ├── internal/domain/
└── app/Repositories/                   ➔   └── internal/repository/
```

---

## 3. Golden Rule: Preventing Import Cycles

In PHP, `App\Application\UseCase` often imports `App\Infrastructure\Bus\CommandBusInterface`, while `App\Infrastructure\Bus\CommandBus` imports `App\Application\Command\CommandInterface`. **In Go, this fails to compile.**

**Mandatory Fix (Dependency Inversion):**
1. **Interfaces (Ports) belong to the consumer**, not the provider:
   * `Repository` interfaces live in `internal/domain/` (or `internal/<bc>/domain/`).
   * `CommandBus`, `QueryBus`, and `EventBus` interfaces live in `internal/application/bus/` (or `internal/shared/bus/`), never in `infrastructure`.
2. **Strict Dependency Direction:**
   * `domain` ➔ imports **nothing** from `application` or `infrastructure`.
   * `application` ➔ imports `domain` only.
   * `infrastructure` ➔ imports `application` and `domain` to implement their interfaces.
   * `bootstrap` ➔ imports all layers to wire them together.

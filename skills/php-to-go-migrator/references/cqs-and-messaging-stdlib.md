# CQS, CQRS & Messaging in Go `stdlib`

PHP applications using **Symfony Messenger**, **League Tactician**, or **Laravel Bus** dispatch commands and queries through a central bus with middlewares (logging, transactions, async AMQP). In Go, avoid reflection-heavy buses and choose between **direct typed handlers** or a **generic `stdlib` bus**.

---

## 1. When to Use a Bus vs. Direct Handler Injection

* **Direct Handler Injection (Simpler):** If a use-case only calls 1–2 local synchronous handlers and has no cross-cutting bus middlewares, inject the handler struct/interface directly into the HTTP handler.
* **Generic `stdlib` Bus (Mimic CQS):** Use when the PHP app relies on `CommandBus::handle()`, `QueryBus::ask()`, bus middlewares, or `handleAsync()`.

---

## 2. Type-Safe Generic Sync Bus (`Go 1.22+ stdlib`)

Define ports in `internal/application/` (or `internal/shared/bus/`) to prevent import cycles:

```go
package bus

import "context"

type CommandHandler[C any] interface {
	Handle(ctx context.Context, cmd C) error
}

type QueryHandler[Q any, R any] interface {
	Handle(ctx context.Context, query Q) (R, error)
}

type Middleware[T any] func(next func(context.Context, T) error) func(context.Context, T) error

func Dispatch[C any](ctx context.Context, h CommandHandler[C], cmd C, mws ...Middleware[C]) error {
	fn := h.Handle
	for i := len(mws) - 1; i >= 0; i-- {
		fn = mws[i](fn)
	}
	return fn(ctx, cmd)
}

func Ask[Q any, R any](ctx context.Context, h QueryHandler[Q, R], query Q) (R, error) {
	return h.Handle(ctx, query)
}
```

* Replaces PHP's untyped `mixed` return from `QueryBus::ask()` with compile-time type safety.
* Bus middlewares (`Logging`, `Retry`, `Tx`) wrap `fn` cleanly without reflection.

---

## 3. Async Commands (`handleAsync`) & Workers (`bin/console`)

Replicate Symfony Messenger `TransportNamesStamp` + `BusNameStamp` + `messenger:consume`:

1. **JSON Envelope (Mimic Symfony `Stamps`):**
   ```go
   type Envelope struct {
       MessageType   string          `json:"message_type"`
       CorrelationID string          `json:"correlation_id"`
       Attempt       int             `json:"attempt"`
       Payload       json.RawMessage `json:"payload"`
   }
   ```
2. **Async Publisher Port (`internal/application/`):**
   ```go
   type AsyncPublisher interface {
       Publish(ctx context.Context, msgType string, payload any) error
   }
   ```
   Implemented in `internal/infrastructure/bus/amqp_publisher.go` (using `github.com/rabbitmq/amqp091-go` or a `database/sql` outbox table).
3. **Worker Entrypoint (`cmd/worker/main.go` or `cmd/console/main.go`):**
   * Shares `internal/bootstrap.NewContainer(ctx, cfg)` with `cmd/api/main.go`.
   * Uses `signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)` for graceful shutdown.
   * Routes `Envelope.MessageType` via a `map[string]func(context.Context, json.RawMessage) error` registry, with explicit retry/DLQ handling.

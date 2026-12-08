# CQS, CQRS & Messaging in Go `stdlib`

PHP applications using **Symfony Messenger**, **League Tactician**, or **Laravel Bus** dispatch commands, queries, and domain events through central buses with middlewares (logging, transactions, async AMQP). In Go, avoid reflection-heavy buses and choose between **direct typed handlers** or **centralized `stdlib` buses** with explicit sync/async call signatures.

---

## 1. When to Use a Bus vs. Direct Handler Injection

* **Direct Handler Injection (Simpler):** If a use-case only calls 1–2 local synchronous handlers and has no cross-cutting bus middlewares, inject the handler struct/interface directly into the HTTP handler.
* **Centralized `stdlib` Buses (Mimic CQRS):** Use when the PHP app relies on `CommandBus` (`Handle` / `HandleAsync`), `QueryBus` (`Ask` / `AskAsync`), `EventBus` (`Dispatch` / `DispatchAsync`), or bus middlewares.

---

## 2. CQRS Message & Execution Semantics Matrix

| Message Type | Cardinality | Sync Method | Async Method | Go `stdlib` Semantics |
| :--- | :---: | :--- | :--- | :--- |
| **Command** | `1 ➔ 1` | `Handle(ctx, cmd) error` | `HandleAsync(ctx, cmd) error` | Sync runs in-memory; Async publishes the pure JSON payload + broker headers (or outbox row). |
| **Event** | `1 ➔ 0..N` | `Dispatch(ctx, evt) error` | `DispatchAsync(ctx, evt) error` | Fan-out to multiple in-memory listeners (sync) or broker/topic (async). |
| **Query** | `1 ➔ 1` | `Ask(ctx, q) (R, error)` | `AskAsync(ctx, q) <-chan Result[R]` | Sync returns `R`; Async runs in a goroutine returning a typed `<-chan Result[R]` future for parallel queries. |

---

## 3. Centralized Buses + Type-Safe Generic Queries (`Go stdlib`)

Define ports in `internal/application/bus/` (or `internal/shared/bus/`) to prevent import cycles. Because Go does not allow type parameters on interface methods, expose centralized `CommandBus`, `EventBus`, and `QueryBus` interfaces paired with generic package helpers (`bus.Ask`, `bus.AskAsync`) for compile-time type safety:

```go
package bus

import "context"

type Command any
type Query any
type Event any

type Result[R any] struct {
	Value R
	Err   error
}

type CommandBus interface {
	Handle(ctx context.Context, cmd Command) error
	HandleAsync(ctx context.Context, cmd Command) error
}

type EventBus interface {
	Dispatch(ctx context.Context, evt Event) error
	DispatchAsync(ctx context.Context, evt Event) error
}

type QueryBus interface {
	Ask(ctx context.Context, q Query) (any, error)
}

func Ask[Q Query, R any](ctx context.Context, qb QueryBus, q Q) (R, error) {
	raw, err := qb.Ask(ctx, q)
	if err != nil {
		var zero R
		return zero, err
	}
	res, ok := raw.(R)
	if !ok {
		var zero R
		return zero, ErrUnexpectedQueryResult
	}
	return res, nil
}

func AskAsync[Q Query, R any](ctx context.Context, qb QueryBus, q Q) <-chan Result[R] {
	ch := make(chan Result[R], 1)
	go func() {
		defer close(ch)
		val, err := Ask[Q, R](ctx, qb, q)
		ch <- Result[R]{Value: val, Err: err}
	}()
	return ch
}
```

* Replaces PHP's untyped `mixed` return from `QueryBus::ask()` with compile-time type safety at call sites.
* Wrap bus execution with `type Middleware func(next func(context.Context, any) error) func(context.Context, any) error` for `Logging`, `Retry`, or `Tx` without reflection.

---

## 4. Async Transport (`HandleAsync` / `DispatchAsync`) & Workers (`bin/console`)

**Do NOT replicate Symfony's `Envelope` + `Stamps[]` in memory.** In Go, `context.Context` already carries execution metadata (`correlation_id`, trace IDs, deadlines) while commands and events remain pure domain/application structs.

1. **Pure JSON Payload + Native Broker Headers (Default for AMQP / Kafka / NATS):**
   * `CommandBus.HandleAsync` and `EventBus.DispatchAsync` serialize only the Command/Event struct as the JSON body (`encoding/json`).
   * Delivery metadata (`Type`, `MessageId`, `CorrelationId`, `x-attempt`) travels in native broker headers (CloudEvents binary mode).
2. **Broker-Agnostic Wrapper / SQL Outbox (Optional):**
   * Only inside `internal/infrastructure/bus/`, use dedicated SQL outbox columns or a minimal CloudEvents-style JSON wrapper (`id`, `type`, `occurred_at`, `data`) when the transport lacks native headers.
   * *Strangler Fig Coexistence:* If Go and Symfony Messenger temporarily share the same AMQP queue, map `type` and `X-Message-Stamp-*` headers strictly inside the AMQP infrastructure adapter.
3. **Worker Entrypoint (`cmd/worker/main.go` or `cmd/console/main.go`):**
   * Shares `internal/bootstrap.NewContainer(ctx, cfg)` with `cmd/api/main.go`.
   * Uses `signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)` for graceful shutdown.
   * Routes incoming messages by the broker `Type` header via a single shared handler registry between `CommandBus` and `Worker` (e.g., `HandleRaw(ctx, msgType, body)`), avoiding duplicate handler registration and enforcing explicit retry/DLQ handling.

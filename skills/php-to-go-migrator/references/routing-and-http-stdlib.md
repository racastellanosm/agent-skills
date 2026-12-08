# Routing, Middlewares & HTTP Parity (`Go stdlib`)

Modern Go `net/http.ServeMux` (1.22+ baseline, targeting the latest stable Go release) supports HTTP methods and path parameters natively, eliminating `chi`, `gorilla/mux`, `gin`, and `echo`.

---

## 1. Routing & Prefix Grouping

| PHP Framework | PHP Route | Go `net/http.ServeMux` |
| :--- | :--- | :--- |
| **Slim 4** | `$app->get('/reservations/{id}', ...)` | `mux.Handle("GET /reservations/{id}", h)` |
| **Laravel** | `Route::post('/orders', ...)` | `mux.Handle("POST /orders", h)` |
| **Symfony** | `#[Route('/users/{id}', methods: ['DELETE'])]` | `mux.Handle("DELETE /users/{id}", h)` |

* **Read Path Params:** `id := r.PathValue("id")`.
* **Distroless-Friendly Healthcheck (`GET /healthz`):** Expose `GET /healthz` returning `200 OK` (and optionally a `console healthcheck` subcommand) since Distroless production containers omit `curl` and `wget`.
* **Route Groups (`/api/v1`):**
  ```go
  rootMux := http.NewServeMux()
  v1Mux := http.NewServeMux()
  v1Mux.Handle("GET /cqrs", cqrsHandler)
  rootMux.Handle("/api/v1/", http.StripPrefix("/api/v1", v1Mux))
  ```

---

## 2. PSR-15 / Framework Middleware Chaining

```go
type Middleware func(http.Handler) http.Handler

func Chain(h http.Handler, mws ...Middleware) http.Handler {
	for i := len(mws) - 1; i >= 0; i-- {
		h = mws[i](h)
	}
	return h
}
```
* Apply in `internal/bootstrap/routes.go`: `Chain(rootMux, Recoverer(logger), RequestLogger(logger), CORS())`.

---

## 3. Invokable Controllers & Centralized `HttpErrorHandler`

Mimic Slim's `HttpErrorHandler` + `ShutdownHandler` (or Laravel/Symfony exception renderers) using an error-returning handler adapter:

```go
type AppHandler func(w http.ResponseWriter, r *http.Request) error

func Handle(logger *slog.Logger, fn AppHandler) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		if err := fn(w, r); err != nil {
			switch {
			case errors.Is(err, domain.ErrNotFound):
				WriteJSON(w, http.StatusNotFound, map[string]string{"message": err.Error()})
			default:
				logger.ErrorContext(r.Context(), "request failed", slog.String("error", err.Error()))
				WriteJSON(w, http.StatusInternalServerError, map[string]string{
					"message": "An error while processing your request. Please try again later.",
				})
			}
		}
	}
}
```
* **Idiomatic Error Wrapping:** Define sentinel/domain errors (`var ErrNotFound = errors.New("not found")`), wrap lower-level errors with `fmt.Errorf("...: %w", err)`, and match in `HttpErrorHandler` using `errors.Is` / `errors.As` (never compare `err.Error()` strings).

---

## 4. JSON & Concurrency Parity Rules

1. **Safe JSON Decoding:** Wrap `r.Body` with `http.MaxBytesReader(w, r.Body, 1<<20)` and set `dec.DisallowUnknownFields()` when strict validation is required.
2. **Empty Slice `[]` vs `null`:** PHP `json_encode([])` produces `[]`; a `nil` Go slice produces `null`. Always initialize response slices: `items := make([]ItemDTO, 0)`.
3. **Nullable Fields & Dates:** Use pointers (`*string`, `*time.Time`) for nullable PHP properties and `time.RFC3339` for timestamps.
4. **Shared-Nothing ➔ Concurrent Go:** PHP creates a fresh process/request state per call; Go reuses handler structs across goroutines. **Never store request-scoped data on handler/service struct fields**—always pass it via `r.Context()`.

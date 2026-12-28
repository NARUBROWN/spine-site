# Execution contexts

HTTP provides a `spinectx.Ctx` per request. WebSocket supplies a `spinectx.WebSocketCtx` per frame and consumers receive a `spinectx.EventCtx` per delivery. Both message contexts implement `context.Context` and can be passed directly to services.

```mermaid
flowchart LR
    HTTP --> C[spinectx.Ctx] --> E["ExecutionContext().Context()"]
    WS[WebSocket] --> W[spinectx.WebSocketCtx]
    Event --> D[spinectx.EventCtx]
    E --> S[context.Context]
    W --> S
    D --> S
```

## HTTP {#public-context}

When an HTTP handler needs the request context, declare a `spine.Ctx` parameter at any position. Interceptors receive `github.com/NARUBROWN/spine/pkg/spine.Ctx`. Use the `spinectx` alias alongside the root application package. Pass the standard Go context from `ctx.ExecutionContext().Context()` to services and repositories. Direct context.Context injection remains compatible.

```go
import spinectx "github.com/NARUBROWN/spine/pkg/spine"

func readRequest(ctx spinectx.Ctx) {
	execution := ctx.ExecutionContext()
	execution.Set("userID", "alice")
	value, exists := execution.Get("userID")
	goContext := execution.Context()
	request, supported := ctx.HTTPRequestContext()
	if supported {
		_ = request.Header("Authorization")
	}
	_, _, _ = value, exists, goContext
}
```

## spinectx.Ctx {#contract}

```go
type Ctx interface {
	ExecutionContext() ExecutionContextView
	HTTPRequestContext() (HTTPRequestView, bool)
	HTTPResponseContext() (HTTPResponseView, bool)
	Get(key string) (any, bool) // Deprecated
}
type ExecutionContextView interface {
	Context() context.Context
	Get(key string) (any, bool)
	Set(key string, value any)
}
```

## HTTP API {#views}

| Getter | Available operations |
| --- | --- |
| `ExecutionContext()` | Go context and per-execution Get/Set |
| `HTTPRequestContext()` | Method, Path, Param, Query, Header, MultipartForm |
| `HTTPResponseContext()` | SetHeader, AddHeader, IsCommitted, WriteStatus/JSON/String/Bytes |

## Execution contexts {#lifetime}

Call `Get` and `Set` on `ExecutionContext()` for HTTP and directly on message contexts. Values last for one execution. Finishing a frame cancels its context while leaving the connection open. After clearing a delivery context, the runtime sends ACK on success or NACK on error or panic. Give background work its own context.

## WebSocket {#websocket-request-context}

Register connection checks with `api.WebSocketUpgradeInterceptors(auth)`. Use `api.WebSocketInterceptors(limit)` for per-frame checks.

```go
r.WS("/chat", func(ctx spinectx.WebSocketCtx, msg input.Message[ChatMessage]) error {
	return c.service.Handle(ctx, msg.Value)
}, api.WebSocketUpgradeInterceptors(auth), api.WebSocketInterceptors(limit))
```

## publish.Publisher {#event-publishing}

The injected `publish.Publisher` sends immediately. Its `Event` method waits for the selected publishers. Handle the returned error. A later response failure cannot undo a confirmed send.

[Kafka](/en/reference/examples/msa) / [WebSocket](/en/reference/examples/websocket) / [BeforeUpgrade](/en/reference/security-configuration) / [DI](/en/learn/tutorial/5-database) / [Migrate to 0.8.0](/en/learn/migration/v0.8.0)

# Execution pipeline

::: info 0.8.0
This documentation targets the 0.8.0 API. Check [available versions](/en/community/versions) for published tags and compatible platforms.
:::

## Execution order {#order}

```mermaid
flowchart TD
    Request["HTTP request"]
    Context["Create execution context"]
    GlobalPre["Global PreHandle"]
    Router["Select route"]
    RoutePre["Route PreHandle"]
    Binding["Input binding and validation"]
    Handler["Invoke handler"]
    Prepare["Prepare success response and run success hooks"]
    Post["PostHandle<br/>Reverse route order, then reverse global order"]
    Before["BeforeResponse<br/>Reverse order for successful PreHandle calls only"]
    Flush["Render errors and flush response"]
    After["AfterCompletion<br/>Reverse route order, then reverse global order"]
    Cleanup["Clean up execution store and multipart resources"]
    Request --> Context --> GlobalPre --> Router --> RoutePre --> Binding --> Handler --> Prepare --> Post --> Before --> Flush --> After --> Cleanup
```

Both global and route PreHandle run before body binding, allowing authentication to fail before parsing. PostHandle handles successful execution. BeforeResponse runs in reverse only for interceptors whose PreHandle succeeded, including serialization, cookie, and status validation failures. Commit or roll back there and return failures. AfterCompletion can also run for an interceptor whose PreHandle was never reached, so check whether its resources exist.

## Contract {#contract}

```go
import (
	"github.com/NARUBROWN/spine/core"
	spinectx "github.com/NARUBROWN/spine/pkg/spine"
)

type Interceptor interface {
	PreHandle(ctx spinectx.Ctx, meta core.HandlerMeta) error
	PostHandle(ctx spinectx.Ctx, meta core.HandlerMeta)
	BeforeResponse(ctx spinectx.Ctx, meta core.HandlerMeta, executionErr error) error
	AfterCompletion(ctx spinectx.Ctx, meta core.HandlerMeta, err error)
}
```

## Scope {#scope}

`v0.8.0` requires registration through `app.Constructor` for every global and route interceptor, including HTTP, WebSocket frames and upgrades. At the point of use, both `&Auth{}` and `(*Auth)(nil)` identify a type. The container supplies the registered instance and ignores marker fields. Pass configuration through the constructor.

```go
app.Constructor(constructor.Interceptor(&AuthInterceptor{}))
app.InterceptorFor(boot.InterceptorHTTP, (*AuthInterceptor)(nil))
```

```go
app.Constructor(
	constructor.Interceptor(&AuthInterceptor{}),
	constructor.Interceptor(&AuditInterceptor{}),
)
```

```go
func (*UserController) RegisterRoutes(r *api.Registry) {
	auth := (*AuthInterceptor)(nil)
	audit := (*AuditInterceptor)(nil)
	users := r.Group("/users", api.Interceptors(auth))
	users.GET("/", func() httpx.Response[[]int64] {
		return httpx.Response[[]int64]{Body: []int64{1}}
	})
	users.DELETE("/:id", func() httpx.Response[struct{}] {
		return httpx.Response[struct{}]{Options: httpx.ResponseOptions{Status: 204}}
	}, api.Interceptors(audit))
	r.GET("/profile", func() httpx.Response[string] {
		return httpx.Response[string]{Body: "profile"}
	}, api.Interceptors(auth))
}
```

Register Auth and Audit in DI. Routes inherit group policies, so Auth runs before Audit. In a mixed app, scope global HTTP hooks with `app.InterceptorFor(boot.InterceptorHTTP, ...)`.

<span id="error-responses"></span>

## Errors and transactions {#errors}

When both handler and interceptor fail, the interceptor error takes priority for the HTTP response. The last failing BeforeResponse determines the response, while earlier errors remain available to completion hooks. HTTPError accepts only 400–599; ordinary errors and invalid statuses produce a sanitized 500. DB commit, event publication, and socket transmission are not one atomic transaction.

[Complete example](/en/learn/tutorial/4-interceptor) | [Transactions](/en/learn/tutorial/6-transaction)

## WebSocket

Register connection checks with `api.WebSocketUpgradeInterceptors(auth)`. Use `api.WebSocketInterceptors(limit)` for per-frame checks.

`PreMessage` → `PostMessage` → `BeforeMessageCompletion` → `AfterMessageCompletion`

[Kafka](/en/reference/examples/msa) / [WebSocket](/en/reference/examples/websocket) / [BeforeUpgrade](/en/reference/security-configuration) / [DI](/en/learn/tutorial/5-database)

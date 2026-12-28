# Interceptors

Global and route PreHandle hooks both run before input binding. Authentication failure returns 401 before body parsing.

## Runnable example

[Controller dependencies](/en/learn/tutorial/2-controller)

Replace main.go. The fixed token is for learning. constructor.Interceptor registers DI; api.Interceptors chooses scope. (*Auth)(nil) marks a registered type to resolve from DI.

`v0.8.0` requires registration through `app.Constructor` for every global and route interceptor, including HTTP, WebSocket frames and upgrades. At the point of use, both `&Auth{}` and `(*Auth)(nil)` identify a type. The container supplies the registered instance and ignores marker fields. Pass configuration through the constructor.

```go
package main

import (
	"github.com/NARUBROWN/spine"
	echoplatform "github.com/NARUBROWN/spine-echo-platform"
	"github.com/NARUBROWN/spine/core"
	"github.com/NARUBROWN/spine/pkg/api"
	"github.com/NARUBROWN/spine/pkg/boot"
	"github.com/NARUBROWN/spine/pkg/constructor"
	"github.com/NARUBROWN/spine/pkg/httperr"
	"github.com/NARUBROWN/spine/pkg/httpx"
	"github.com/NARUBROWN/spine/pkg/input"
	spinectx "github.com/NARUBROWN/spine/pkg/spine"
	"log"
)

type Auth struct{}

func (*Auth) Constructor() *Auth { return &Auth{} }
func (*Auth) PreHandle(ctx spinectx.Ctx, meta core.HandlerMeta) error {
	request, ok := ctx.HTTPRequestContext()
	if !ok {
		return httperr.InternalServerError("HTTP request context unavailable")
	}
	if request.Header("Authorization") != "Bearer demo-token" {
		return httperr.Unauthorized("unauthorized")
	}
	ctx.ExecutionContext().Set("userID", "demo-user")
	return nil
}
func (*Auth) PostHandle(spinectx.Ctx, core.HandlerMeta)                  {}
func (*Auth) BeforeResponse(spinectx.Ctx, core.HandlerMeta, error) error { return nil }
func (*Auth) AfterCompletion(spinectx.Ctx, core.HandlerMeta, error)      {}

type Controller struct{}
type CreateUser struct {
	Name string `json:"name"`
}

func (*Controller) Constructor() *Controller { return &Controller{} }
func (*Controller) RegisterRoutes(r *api.Registry) {
	users := r.Group("/users", api.Interceptors((*Auth)(nil)))
	users.GET("/:id", func(id input.Path[int64]) httpx.Response[map[string]int64] {
		return httpx.Response[map[string]int64]{Body: map[string]int64{"id": *id}}
	})
	users.POST("/", func(body input.Body[CreateUser]) httpx.Response[string] {
		return httpx.Response[string]{Body: body.Name}
	})
	r.GET("/profile", func() httpx.Response[string] {
		return httpx.Response[string]{Body: "profile"}
	}, api.Interceptors((*Auth)(nil)))
}
func BuildApplication() (spine.App, boot.Options, error) {

	app := spine.New(echoplatform.Option())
	app.Constructor(constructor.Controller(&Controller{}), constructor.Interceptor(&Auth{}))
	return app, boot.Options{Address: ":8080", HTTP: &boot.HTTPOptions{}, EnableGracefulShutdown: true}, nil
}
func main() {
	app, options, err := BuildApplication()
	if err != nil {
		log.Fatal(err)
	}
	if err := app.Validate(options); err != nil {
		log.Fatal(err)
	}
	if err := app.Run(options); err != nil {
		log.Fatal(err)
	}
}
```

## Groups and routes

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

## Try the requests

```sh
go run .
#
curl -i http://localhost:8080/users/1
curl -i -H 'Authorization: Bearer demo-token' http://localhost:8080/users/1
curl -i -H 'Authorization: Bearer demo-token' http://localhost:8080/profile
curl -i -H 'Content-Type: application/json' -d '{' http://localhost:8080/users
curl -i -H 'Authorization: Bearer demo-token' -H 'Content-Type: application/json' -d '{' http://localhost:8080/users
```

Expect 401, 200, 200, 401 and 400. Even a malformed body returns 401 when authentication fails.

## Lifecycle

```mermaid
flowchart TD
    Request["HTTP request"]
    GlobalPre["Global PreHandle"]
    Router["Select route"]
    RoutePre["Route PreHandle"]
    Binding["Input binding and validation"]
    Handler["Invoke handler"]
    Prepare["Prepare success response and run success hooks"]
    Post["PostHandle<br/>Reverse route order, then reverse global order"]
    Before["BeforeResponse<br/>Successful participants in reverse order, commit or rollback"]
    Flush["Render errors and flush response"]
    After["AfterCompletion<br/>Reverse route order, then reverse global order"]
    Request --> GlobalPre --> Router --> RoutePre --> Binding --> Handler
    Handler -->|"Success"| Prepare
    Prepare --> Post --> Before --> Flush --> After
    GlobalPre -->|"Error"| Before
    Router -->|"Error"| Before
    RoutePre -->|"Error"| Before
    Binding -->|"Error"| Before
    Handler -->|"Error"| Before
    Prepare -->|"Error"| Before
```

PreHandle follows registration order; successful PostHandle, pre-write BeforeResponse and post-write-attempt AfterCompletion run in reverse. BeforeResponse runs only after successful PreHandle and receives binding, handler, serialization and response-validation errors. AfterCompletion may run even when PreHandle was never reached, so check resources exist.

A BeforeResponse error takes response priority over a handler error. If multiple hooks fail, the last failing hook wins; completion hooks also receive previous errors.

## Public context

All four hooks receive spine.Ctx. Use ExecutionContext().Set/Get for values, ExecutionContext().Context() for standard context, and check the HTTPRequestContext() boolean before HTTP access. Direct context.Context injection into handlers remains compatible.

## Next steps

[Transactions](/en/learn/tutorial/6-transaction) / [Errors](/en/learn/tutorial/7-error-handling)

## WebSocket

Register connection checks with `api.WebSocketUpgradeInterceptors(auth)`. Use `api.WebSocketInterceptors(limit)` for per-frame checks.

`PreMessage` → `PostMessage` → `BeforeMessageCompletion` → `AfterMessageCompletion`

[Kafka](/en/reference/examples/msa) / [WebSocket](/en/reference/examples/websocket) / [BeforeUpgrade](/en/reference/security-configuration) / [DI](/en/learn/tutorial/5-database)

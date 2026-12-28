# spine.App API

::: info 0.8.0
This documentation targets the 0.8.0 API. Check [available versions](/en/community/versions) for published tags and compatible platforms.
:::

Application composition, execution, and ownership of prepared resources. The fragments below assume the required application types and imports.

## v0.8.0

`v0.8.0` requires registration through `app.Constructor` for every global and route interceptor, including HTTP, WebSocket frames and upgrades. At the point of use, both `&Auth{}` and `(*Auth)(nil)` identify a type. The container supplies the registered instance and ignores marker fields. Pass configuration through the constructor.

Use `spine.WithEventPublishDestinations` to map destinations to an adapter or `publish.WithAdapters` to select adapters for one call. An unmatched destination returns `publish.ErrDestinationUnrouted`. An unknown adapter name returns `publish.ErrUnknownAdapter`.

Pass a `*slog.Logger` to `spine.WithLogger`. HTTP panics and unhandled 5xx errors produce `ERROR` records. Shutdown now divides the deadline across phases. Test shutdown with requests and messages in flight.

[Migrate from Spine v0.7.6 to v0.8.0](/en/learn/migration/v0.8.0)

<span id="platform-options"></span>

## Composition {#composition}

```go
func BuildApplication() (spine.App, boot.Options, error) {
	engine, err := playground.New()
	if err != nil {
		return nil, boot.Options{}, err
	}
	app := spine.New(echoplatform.Option(), spine.WithValidator(engine))
	app.Constructor(
		constructor.Custom(database.NewDB),
		constructor.Repository(&UserRepository{}),
		constructor.Service(&UserService{}),
		constructor.Controller(&UserController{}),
		constructor.Interceptor(&TxInterceptor{}),
	)
	app.InterceptorFor(boot.InterceptorHTTP, (*TxInterceptor)(nil))
	return app, boot.Options{
		Address: ":8080",
		HTTP: &boot.HTTPOptions{
			OpenAPI: boot.OpenAPIOptions{Enabled: true},
		},
		EnableGracefulShutdown: true,
	}, nil
}
```

## Constructor contract {#constructors}

Constructor methods and factories passed to `constructor.Custom` can return `T` or `(T, error)`. An error stops preparation. Variadic parameters are unsupported. Interface resolution prefers an exact match, then a single assignable provider.

Register cleanup through `spine.WithShutdownHook`. The app runs hooks in registration order before closing the publisher. It does not call arbitrary `Close` methods automatically.

```go
spine.WithShutdownHook(func(ctx context.Context, db *bun.DB) error {
	return db.Close()
})
```

## Controllers and routes {#routes}

```go
func (*UserController) Constructor(service *UserService) *UserController {
	return &UserController{service: service}
}

type CreateUser struct {
	Name string `json:"name"`
}

func (*UserController) RegisterRoutes(r *api.Registry) {
	users := r.Group("/users", api.Tags("Users"))
	users.GET("/:id", func(id input.Path[int64]) httpx.Response[map[string]int64] {
		return httpx.Response[map[string]int64]{Body: map[string]int64{"id": *id}}
	})
	users.POST("/", func(body input.Body[CreateUser]) httpx.Response[CreateUser] {
		return httpx.Response[CreateUser]{Body: *body, Options: httpx.ResponseOptions{Status: 201}}
	})
}
```

Prepare collects and freezes RegisterRoutes on Controller-role instances. Registry and Group take path, handler, options... and support GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS. Overlapping routes for the same method are rejected. app.Route, unmarked object registration, and route.WithInterceptors are deprecated compatibility APIs.

<span id="event-publishing"></span>

## Execution and resources {#lifecycle}

```go
type App interface {
	Constructor(...any)
	// Deprecated: use RegisterRoutes.
	Route(string, string, any, ...api.Option)
	Interceptor(...core.Interceptor)
	InterceptorFor(boot.InterceptorScope, ...core.Interceptor)
	WebSocketInterceptor(...core.WebSocketInterceptor)
	WebSocketUpgradeInterceptor(...core.WebSocketUpgradeInterceptor)
	RegisterTransport(core.CustomTransport)
	Validate(boot.Options) error
	Prepare(context.Context, boot.Options) (PreparedApplication, error)
	Run(boot.Options) error
	RunContext(context.Context, boot.Options) error
	Consumers() Registrar
	WebSocket() Registrar
}
type Registrar interface{ Register(string, any) error }
type PreparedApplication interface {
	HTTPAdapter() httpcontract.HTTPAdapter
	Close(context.Context) error
}
```

Validate checks configuration without executing constructors. Prepare executes DI, route collection, and required external initialization but starts no listener or consumer loop. The caller must Close the prepared result. Run/RunContext manage preparation, serving, and graceful shutdown. A nil HTTP option disables the HTTP runtime. Register validation with WithValidator; there is no boot switch that invokes arbitrary DTO methods.

[DI example](/en/learn/tutorial/3-dependency-injection) | [Platforms](/en/learn/getting-started/platforms) | [OpenAPI](/en/reference/api/openapi)

## HTTP runtime options {#boot-options}

boot.Options.Address is the listener address; EnableGracefulShutdown and ShutdownTimeout control shutdown. HTTP nil disables HTTP. Register event platforms separately through WithEventAdapter. Zero HTTP timeouts and sizes choose defaults; only a negative MaxBodyBytes disables its limit.

```go
options := boot.Options{
	Address:                ":8080",
	EnableGracefulShutdown: true,
	ShutdownTimeout:        10 * time.Second,
	HTTP: &boot.HTTPOptions{
		GlobalPrefix:         "/api",
		ReadHeaderTimeout:    5 * time.Second,
		ReadTimeout:          30 * time.Second,
		WriteTimeout:         30 * time.Second,
		IdleTimeout:          60 * time.Second,
		MaxHeaderBytes:       1 << 20,
		MaxBodyBytes:         8 << 20,
		MultipartMemoryBytes: 4 << 20,
	},
}
```

| HTTPOptions | Type |
| --- | --- |
| TLS | *tls.Config |
| OpenAPI | boot.OpenAPIOptions |
| GlobalPrefix | string |
| DisableRecover | bool |
| ReadHeaderTimeout / ReadTimeout / WriteTimeout / IdleTimeout | time.Duration |
| MaxHeaderBytes | int |
| MaxBodyBytes / MultipartMemoryBytes | int64 |
| WebSocket | boot.WebSocketOptions |

Pass a tls.Config with certificates for TLS; nil uses plaintext HTTP. DisableRecover support depends on platform capabilities. The multipart memory budget is not a total request-memory cap. See [security settings](/en/reference/security-configuration) for limits, WebSocket and transport security, and [OpenAPI](/en/reference/api/openapi) for schema options.

## WebSocket

Register connection checks with `api.WebSocketUpgradeInterceptors(auth)`. Use `api.WebSocketInterceptors(limit)` for per-frame checks.

`PreMessage` → `PostMessage` → `BeforeMessageCompletion` → `AfterMessageCompletion`

[Kafka](/en/reference/examples/msa) / [WebSocket](/en/reference/examples/websocket) / [BeforeUpgrade](/en/reference/security-configuration) / [DI](/en/learn/tutorial/5-database)

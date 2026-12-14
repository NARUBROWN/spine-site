# 执行管道

::: info 0.7.6
本文以 0.7.6 API 为准。已发布标签和兼容平台请查看[版本列表](/zh-Hans/community/versions)。
:::

## 执行顺序 {#order}

```mermaid
flowchart TD
    Request["HTTP 请求"]
    Context["创建执行上下文"]
    GlobalPre["全局 PreHandle"]
    Router["选择路由"]
    RoutePre["路由 PreHandle"]
    Binding["输入绑定和验证"]
    Handler["调用处理器"]
    Prepare["准备成功响应并执行成功钩子"]
    Post["PostHandle<br/>先路由后全局，各自逆序"]
    Before["BeforeResponse<br/>仅对 PreHandle 成功的对象逆序执行"]
    Flush["处理错误响应并发送响应"]
    After["AfterCompletion<br/>先路由后全局，各自逆序"]
    Cleanup["清理执行存储和 multipart 资源"]
    Request --> Context --> GlobalPre --> Router --> RoutePre --> Binding --> Handler --> Prepare --> Post --> Before --> Flush --> After --> Cleanup
```

全局和路由 PreHandle 均在正文绑定前执行，可在解析前拒绝认证失败的请求。PostHandle 用于成功后处理。BeforeResponse 仅对 PreHandle 成功的拦截器逆序执行，并接收序列化、Cookie 和状态码校验错误。在此提交或回滚并返回失败。未执行到 PreHandle 的拦截器也可能收到 AfterCompletion，应先检查资源是否存在。

## 契约 {#contract}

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

## 应用范围 {#scope}

本站示例中，所有拦截器都先通过 `app.Constructor` 注册。实现 `Constructor` 方法的自定义拦截器使用 `constructor.Interceptor(&Auth{})` 注册，应用时传入 `(*Auth)(nil)` 这样的 typed nil，从容器获取实例。不要直接向应用 API 传入 `&Auth{}`：当前实现会跳过构造方法并直接执行该对象。注册和指定应用范围是两个独立步骤。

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

在 DI 中注册 Auth 和 Audit。路由继承分组策略，先执行 Auth。与 WebSocket 共用时，通过 `app.InterceptorFor(boot.InterceptorHTTP, ...)` 限定全局 HTTP 钩子的范围。

<span id="error-responses"></span>

## 错误与事务 {#errors}

处理器与拦截器同时失败时，HTTP 响应优先使用拦截器错误。最后一个失败的 BeforeResponse 决定响应，先前错误仍保留给完成钩子。HTTPError 仅允许 400～599；普通错误或无效状态返回隐藏内部详情的 500。DB 提交、事件发布与套接字发送不属于同一个原子事务。

[完整示例](/zh-Hans/learn/tutorial/4-interceptor) | [事务](/zh-Hans/learn/tutorial/6-transaction)

## WebSocket

使用 `api.WebSocketUpgradeInterceptors(auth)` 注册连接认证，使用 `api.WebSocketInterceptors(limit)` 逐帧检查。

`PreMessage` → `PostMessage` → `BeforeMessageCompletion` → `AfterMessageCompletion`

[Kafka](/zh-Hans/reference/examples/msa) / [WebSocket](/zh-Hans/reference/examples/websocket) / [BeforeUpgrade](/zh-Hans/reference/security-configuration) / [DI](/zh-Hans/learn/tutorial/5-database)

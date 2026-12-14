# 執行管線

::: info 0.7.6
本文以 0.7.6 API 為準。已發布標籤與相容平台請查看[版本列表](/zh-Hant/community/versions)。
:::

## 執行順序 {#order}

```mermaid
flowchart TD
    Request["HTTP 請求"]
    Context["建立執行上下文"]
    GlobalPre["全域 PreHandle"]
    Router["選擇路由"]
    RoutePre["路由 PreHandle"]
    Binding["輸入綁定和驗證"]
    Handler["呼叫處理器"]
    Prepare["準備成功回應並執行成功掛鉤"]
    Post["PostHandle<br/>先路由後全域，各自逆序"]
    Before["BeforeResponse<br/>僅對 PreHandle 成功的物件逆序執行"]
    Flush["處理錯誤回應並傳送回應"]
    After["AfterCompletion<br/>先路由後全域，各自逆序"]
    Cleanup["清理執行儲存和 multipart 資源"]
    Request --> Context --> GlobalPre --> Router --> RoutePre --> Binding --> Handler --> Prepare --> Post --> Before --> Flush --> After --> Cleanup
```

全域與路由 PreHandle 均在本文綁定前執行，可在解析前拒絕認證失敗的請求。PostHandle 用於成功後處理。BeforeResponse 僅對 PreHandle 成功的攔截器逆序執行，並接收序列化、Cookie 與狀態碼驗證錯誤。在此提交或回滾並回傳失敗。未執行到 PreHandle 的攔截器也可能收到 AfterCompletion，應先檢查資源是否存在。

## 契約 {#contract}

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

## 套用範圍 {#scope}

本站範例中，所有攔截器都先透過 `app.Constructor` 註冊。實作 `Constructor` 方法的自訂攔截器使用 `constructor.Interceptor(&Auth{})` 註冊，套用時傳入 `(*Auth)(nil)` 這樣的 typed nil，從容器取得實例。不要直接向套用 API 傳入 `&Auth{}`：目前實作會略過建構方法並直接執行該物件。註冊和指定套用範圍是兩個獨立步驟。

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

在 DI 中註冊 Auth 和 Audit。路由繼承群組策略，先執行 Auth。與 WebSocket 共用時，透過 `app.InterceptorFor(boot.InterceptorHTTP, ...)` 限定全域 HTTP 掛鉤的範圍。

<span id="error-responses"></span>

## 錯誤與交易 {#errors}

處理器與攔截器同時失敗時，HTTP 回應優先使用攔截器錯誤。最後一個失敗的 BeforeResponse 決定回應，先前錯誤仍保留給完成鉤子。HTTPError 僅允許 400～599；一般錯誤或無效狀態回傳隱藏內部詳情的 500。DB 提交、事件發布與通訊端傳送不屬於同一個原子交易。

[完整範例](/zh-Hant/learn/tutorial/4-interceptor) | [交易](/zh-Hant/learn/tutorial/6-transaction)

## WebSocket

使用 `api.WebSocketUpgradeInterceptors(auth)` 註冊連線驗證，使用 `api.WebSocketInterceptors(limit)` 逐幀檢查。

`PreMessage` → `PostMessage` → `BeforeMessageCompletion` → `AfterMessageCompletion`

[Kafka](/zh-Hant/reference/examples/msa) / [WebSocket](/zh-Hant/reference/examples/websocket) / [BeforeUpgrade](/zh-Hant/reference/security-configuration) / [DI](/zh-Hant/learn/tutorial/5-database)

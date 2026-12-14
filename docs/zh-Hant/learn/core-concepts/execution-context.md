# 執行上下文

HTTP 每個請求使用 `spinectx.Ctx`，WebSocket 每幀使用 `spinectx.WebSocketCtx`，消費者每次投遞使用 `spinectx.EventCtx`。後兩者實作了 `context.Context`，可直接傳給服務。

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

HTTP 處理器需要請求上下文時，可以在任意位置宣告 `spine.Ctx` 參數。 攔截器接收 `github.com/NARUBROWN/spine/pkg/spine.Ctx`。與根應用套件一起匯入時使用 `spinectx` 別名。向服務與儲存庫傳遞 `ctx.ExecutionContext().Context()` 回傳的標準 Go context。仍相容直接注入 context.Context 的舊處理器。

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

| getter | 可用操作 |
| --- | --- |
| `ExecutionContext()` | Go context 與每次執行的 Get/Set |
| `HTTPRequestContext()` | Method, Path, Param, Query, Header, MultipartForm |
| `HTTPResponseContext()` | SetHeader, AddHeader, IsCommitted, WriteStatus/JSON/String/Bytes |

## 執行上下文 {#lifetime}

HTTP 透過 `ExecutionContext()` 呼叫 `Get` 和 `Set`，訊息內容可直接呼叫。值只在本次執行中共用。幀結束時取消該幀的上下文並保留連線。清理投遞上下文後，執行環境在成功時傳送 ACK，出錯或發生 panic 時傳送 NACK。背景工作應使用獨立的上下文。

## WebSocket {#websocket-request-context}

使用 `api.WebSocketUpgradeInterceptors(auth)` 註冊連線驗證，使用 `api.WebSocketInterceptors(limit)` 逐幀檢查。

```go
r.WS("/chat", func(ctx spinectx.WebSocketCtx, msg input.Message[ChatMessage]) error {
	return c.service.Handle(ctx, msg.Value)
}, api.WebSocketUpgradeInterceptors(auth), api.WebSocketInterceptors(limit))
```

## publish.Publisher {#event-publishing}

應用程式注入的 `publish.Publisher` 的 `Event` 會立即傳送並等待所有發布端回報結果。請處理回傳的錯誤。後續回應失敗也無法撤銷已傳送的事件。

[Kafka](/zh-Hant/reference/examples/msa) / [WebSocket](/zh-Hant/reference/examples/websocket) / [BeforeUpgrade](/zh-Hant/reference/security-configuration) / [DI](/zh-Hant/learn/tutorial/5-database) / [移轉至 0.7.6](/zh-Hant/learn/migration/v0.7.6)

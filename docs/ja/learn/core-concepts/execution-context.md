# 実行コンテキスト

HTTP はリクエストごとに `spinectx.Ctx`、WebSocket はフレームごとに `spinectx.WebSocketCtx`、コンシューマーは配信ごとに `spinectx.EventCtx` を受け取ります。後者の二つは `context.Context` を実装し、そのままサービスに渡せます。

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

HTTP ハンドラーでリクエストコンテキストが必要な場合は、任意の位置に `spine.Ctx` パラメーターを宣言します。 インターセプターは `github.com/NARUBROWN/spine/pkg/spine.Ctx` を受け取ります。ルートパッケージと併用するときは `spinectx` という別名を使います。サービスやリポジトリには `ctx.ExecutionContext().Context()` で得た標準 Go context を渡します。従来の context.Context 注入も互換対応しています。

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

| getter | 利用できる操作 |
| --- | --- |
| `ExecutionContext()` | Go context と実行単位の Get/Set |
| `HTTPRequestContext()` | Method, Path, Param, Query, Header, MultipartForm |
| `HTTPResponseContext()` | SetHeader, AddHeader, IsCommitted, WriteStatus/JSON/String/Bytes |

## 実行コンテキスト {#lifetime}

HTTP では `ExecutionContext()`、メッセージでは直接 `Get` と `Set` を呼びます。値は一回の実行だけで共有します。フレーム終了時は接続を維持し、コンテキストを取り消します。配信の後処理後にランタイムが成功時は ACK、エラーやパニック時は NACK を返します。バックグラウンド処理には専用のコンテキストを使います。

## WebSocket {#websocket-request-context}

接続認証は `api.WebSocketUpgradeInterceptors(auth)`、フレームごとの検査は `api.WebSocketInterceptors(limit)` で登録します。

```go
r.WS("/chat", func(ctx spinectx.WebSocketCtx, msg input.Message[ChatMessage]) error {
	return c.service.Handle(ctx, msg.Value)
}, api.WebSocketUpgradeInterceptors(auth), api.WebSocketInterceptors(limit))
```

## publish.Publisher {#event-publishing}

アプリが注入する `publish.Publisher` の `Event` はすぐに送信し、選択した発行先の結果を待ちます。戻り値のエラーを処理してください。後で応答に失敗しても送信済みのイベントは取り消せません。

[Kafka](/ja/reference/examples/msa) / [WebSocket](/ja/reference/examples/websocket) / [BeforeUpgrade](/ja/reference/security-configuration) / [DI](/ja/learn/tutorial/5-database) / [0.8.0 への移行](/ja/learn/migration/v0.8.0)

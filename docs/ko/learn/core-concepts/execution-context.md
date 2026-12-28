# 실행 컨텍스트

HTTP는 요청마다 `spinectx.Ctx`를 제공합니다. WebSocket은 프레임마다 `spinectx.WebSocketCtx`, 이벤트 소비자는 메시지마다 `spinectx.EventCtx`를 받습니다. 두 메시지 컨텍스트는 `context.Context`를 구현하므로 서비스에 그대로 전달할 수 있습니다.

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

HTTP 핸들러는 요청 컨텍스트가 필요할 때 `spine.Ctx`를 파라미터로 선언합니다. 파라미터의 위치는 자유롭습니다. 인터셉터는 `github.com/NARUBROWN/spine/pkg/spine.Ctx`를 받습니다. 루트 앱 패키지와 함께 가져오면 `spinectx` 별칭을 사용합니다. 서비스와 저장소에는 `ctx.ExecutionContext().Context()`로 얻은 표준 Go context를 전달합니다. 직접 context.Context를 주입하는 기존 핸들러는 호환 지원합니다.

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

| 조회 | 제공하는 기능 |
| --- | --- |
| `ExecutionContext()` | Go context, 실행별 Get/Set |
| `HTTPRequestContext()` | Method, Path, Param, Query, Header, MultipartForm |
| `HTTPResponseContext()` | SetHeader, AddHeader, IsCommitted, WriteStatus/JSON/String/Bytes |

## 실행 컨텍스트 {#lifetime}

HTTP에서는 `ExecutionContext()`로, 메시지에서는 직접 `Get`과 `Set`을 호출합니다. 저장한 값은 한 번의 실행에서만 공유됩니다. 프레임 종료 시 연결은 유지되고 해당 컨텍스트만 취소됩니다. 소비자는 컨텍스트 정리 후 런타임이 성공 시 ACK, 오류나 패닉 시 NACK을 처리합니다. 백그라운드 작업에는 별도 컨텍스트를 사용하세요.

## WebSocket {#websocket-request-context}

연결 인증은 `api.WebSocketUpgradeInterceptors(auth)`로 등록합니다. `api.WebSocketInterceptors(limit)`는 프레임별로 실행됩니다.

```go
r.WS("/chat", func(ctx spinectx.WebSocketCtx, msg input.Message[ChatMessage]) error {
	return c.service.Handle(ctx, msg.Value)
}, api.WebSocketUpgradeInterceptors(auth), api.WebSocketInterceptors(limit))
```

## publish.Publisher {#event-publishing}

앱이 주입한 `publish.Publisher`의 `Event`는 즉시 전송하고 선택된 어댑터의 발행 결과를 기다립니다. 반환 오류를 처리하세요. 이후 응답이 실패해도 이미 전송한 이벤트는 취소되지 않습니다.

[Kafka](/ko/reference/examples/msa) / [WebSocket](/ko/reference/examples/websocket) / [BeforeUpgrade](/ko/reference/security-configuration) / [DI](/ko/learn/tutorial/5-database) / [0.8.0으로 전환하기](/ko/learn/migration/v0.8.0)

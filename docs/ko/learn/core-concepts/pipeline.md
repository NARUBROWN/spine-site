# 실행 파이프라인

::: info 0.7.6
0.7.6 API 기준의 문서입니다. 설치 가능한 태그와 호환 플랫폼은 [버전 현황](/ko/community/versions)에서 확인하세요.
:::

## 실행 순서 {#order}

```mermaid
flowchart TD
    Request["HTTP 요청"]
    Context["실행 컨텍스트 생성"]
    GlobalPre["전역 PreHandle"]
    Router["라우트 선택"]
    RoutePre["라우트 PreHandle"]
    Binding["입력 바인딩과 검증"]
    Handler["핸들러 호출"]
    Prepare["성공 응답 준비와 후처리 훅"]
    Post["PostHandle<br/>라우트, 전역 순서로 역순 실행"]
    Before["BeforeResponse<br/>PreHandle 성공 대상만 역순 실행"]
    Flush["오류 응답 처리와 응답 전송"]
    After["AfterCompletion<br/>라우트, 전역 순서로 역순 실행"]
    Cleanup["실행 저장소와 multipart 정리"]
    Request --> Context --> GlobalPre --> Router --> RoutePre --> Binding --> Handler --> Prepare --> Post --> Before --> Flush --> After --> Cleanup
```

전역과 라우트 PreHandle이 모두 본문 바인딩 전에 실행합니다. 인증 오류는 본문 파싱 전에 반환할 수 있습니다. PostHandle은 성공 후처리이며, BeforeResponse는 PreHandle이 성공한 인터셉터만 역순으로 실행합니다. 응답 준비 중 직렬화, 쿠키와 상태 검증 오류도 BeforeResponse에 전달합니다. 커밋과 롤백은 여기에서 수행하고 오류를 반환합니다. AfterCompletion은 PreHandle에 도달하지 않은 인터셉터에도 호출될 수 있으므로 자원이 있는지 확인합니다.

## 계약 {#contract}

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

## 적용 범위 {#scope}

이 사이트의 예제에서는 모든 인터셉터를 먼저 `app.Constructor`에 등록합니다. `Constructor` 메서드를 구현한 사용자 인터셉터는 `constructor.Interceptor(&Auth{})`로 등록하고, 적용할 때는 `(*Auth)(nil)`처럼 typed nil을 전달해 컨테이너에서 조회합니다. `&Auth{}`를 적용 API에 직접 전달하면 현재 구현에서는 생성자를 거치지 않은 객체가 실행되므로 사용하지 않습니다. 등록과 적용 범위 지정은 별도 단계입니다.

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

Auth와 Audit을 DI에 등록하면 그룹 정책을 상속한 라우트에서 Auth가 먼저 실행됩니다. HTTP와 WebSocket을 함께 사용하면 HTTP 전역 훅의 범위를 `app.InterceptorFor(boot.InterceptorHTTP, ...)`로 명시하세요.

<span id="error-responses"></span>

## 오류와 트랜잭션 {#errors}

핸들러와 인터셉터가 함께 실패하면 HTTP 응답은 인터셉터 오류를 우선합니다. 여러 BeforeResponse가 실패하면 실행 순서상 마지막 오류가 응답을 결정하고 이전 오류도 완료 훅에 보존합니다. HTTPError는 400~599만 허용하며 일반 오류와 잘못된 상태는 내부 원문을 숨긴 500입니다. DB 커밋과 이벤트 발행 및 소켓 전송은 하나의 원자적 트랜잭션이 아닙니다.

[전체 예제](/ko/learn/tutorial/4-interceptor) | [트랜잭션](/ko/learn/tutorial/6-transaction)

## WebSocket

연결 인증은 `api.WebSocketUpgradeInterceptors(auth)`로 등록합니다. `api.WebSocketInterceptors(limit)`는 프레임별로 실행됩니다.

`PreMessage` → `PostMessage` → `BeforeMessageCompletion` → `AfterMessageCompletion`

[Kafka](/ko/reference/examples/msa) / [WebSocket](/ko/reference/examples/websocket) / [BeforeUpgrade](/ko/reference/security-configuration) / [DI](/ko/learn/tutorial/5-database)

# 플랫폼과 DTO 검증 선택

Spine `v0.8.0`은 HTTP, WebSocket, 이벤트와 DTO 검증의 공개 계약을 코어에 두고 구현을 독립 모듈로 선택합니다. 필요한 구현만 앱에 연결할 수 있습니다.

[fasthttp (Preview)](/ko/learn/cli/projects#fasthttp) / [PUBLISH_DESTINATIONS](/ko/learn/cli/migration#destinations)

## CLI로 선택하기

[CLI 설치](/ko/learn/getting-started/installation)에서 정식 Spine CLI를 설치하세요. 이 예제는 CLI `v0.4.7`과 코어 `v0.8.0`으로 확인했습니다.

```sh
spine new http-app --module example.com/http-app --channel main --platform nethttp --no-interactive
spine new chat-app --module example.com/chat-app --channel main --platform nethttp --websocket-platform gorilla --no-interactive
spine new worker --module example.com/worker --channel main --platform none --event-platform events:nats --no-interactive
spine new validated-app --module example.com/validated-app --channel main --validator playground --no-interactive
```

기본 HTTP 플랫폼은 Echo이며, WebSocket, 이벤트, validator와 프론트엔드는 기본적으로 선택하지 않습니다. `--platform none`은 이벤트 워커를 만들며 이벤트 플랫폼이 필요합니다. WebSocket은 HTTP 플랫폼이 필요합니다. `--event-platform`은 여러 번 지정할 수 있습니다.

CLI와 코어는 Go 1.25.5 이상이 필요합니다. playground validator와 NATS 플랫폼은 Go 1.26 이상이 필요합니다. 선택한 버전은 `go.mod`와 `spine.toml`에서 확인하세요. `--skip-install`도 버전 조회가 필요하지만 설치와 빌드는 생략합니다.

## 공개 계약과 구현

HTTP는 `contract/http`와 Echo 또는 net/http, WebSocket은 `contract/websocket`과 Gorilla를 사용합니다. 이벤트는 `contract/event`와 Kafka, RabbitMQ 또는 NATS를, 검증은 `contract/validator`와 playground를 사용할 수 있습니다. HTTP 플랫폼을 선택해도 WebSocket 구현은 자동으로 추가되지 않습니다.

앱은 `spine.New(...)`에 HTTP와 WebSocket 옵션, `spine.WithEventAdapter`와 `spine.WithValidator`를 전달합니다. 생성된 앱의 조립 코드를 확인하고 factory 오류를 처리하세요. 기존 `adapter` 호환 경로는 Deprecated이며 HTTP v2 구현이 v3로 자동 변환되지는 않습니다.

## DTO 검증

`--validator playground`로 만든 앱은 바인딩한 DTO를 핸들러 전에 검증합니다. 검증기를 등록하지 않으면 `validate` 태그는 실행되지 않습니다. 다음은 요청 DTO 예제입니다.

```go
type CreateUserRequest struct {
	Email string `json:"email" validate:"required,email"`
	Age   int    `json:"age" validate:"gte=18"`
}
```

규칙 위반은 HTTP 400, WebSocket 1008 종료 또는 소비자 실패 정책으로 처리됩니다. HTTP 오류의 필드 경로와 명세 범위는 사용하는 validator 계약에 따릅니다.

## 업데이트와 확인

`spine update`는 프로젝트에 기록된 의존성 채널을 유지하며 CLI 실행 파일이나 앱 소스를 바꾸지 않습니다. 먼저 변경 계획과 base hash를 검토하고 출력 안내에 따라 적용하세요. 외부 DB, WebSocket과 브로커 동작은 실제 환경에서 별도로 검증합니다.

```sh
spine update --dry-run
```

[릴리스 채널과 설치](/ko/community/release-channels), [입력 전환](/ko/learn/migration/v0.7.5), [HTTP v3와 부팅 옵션](/ko/learn/migration/v0.7.5)을 참고하세요.

## spine g websocket

위에서 생성한 `chat-app`에 채팅 경로를 추가합니다. 첫 명령으로 변경 범위를 확인한 뒤 두 번째 명령으로 파일을 생성합니다.

```sh
cd chat-app
spine g websocket chat --path /ws/chat --field message:string --dry-run
spine g websocket chat --path /ws/chat --field message:string
```

다음 코드로 `src/websocket/chat/chat_handler.go`의 콜백 본문을 교체하고 사용하지 않는 `errors` import를 지우세요. 생성된 컨트롤러는 이미 등록되어 있습니다.

```go
return s.sender.Send(ctx, connectionID.Value, ws.TextMessage, []byte(message.Value.Message))
```

```sh
gofmt -w src/websocket/chat/chat_handler.go
spine verify
```

## Kafka v0.2.0

주문 앱에는 `config.Publish = true`, `config.Consume = false`를 설정합니다. 재고 워커는 두 값을 반대로 설정합니다. Kafka v0.2.0에서는 `Event`의 두 번째 인자가 논리 토픽입니다.

앱이 주입한 `publish.Publisher`의 `Event`는 즉시 전송하고 선택된 어댑터의 발행 결과를 기다립니다. 반환 오류를 처리하세요. 이후 응답이 실패해도 이미 전송한 이벤트는 취소되지 않습니다.

[Kafka](/ko/reference/examples/msa) / [WebSocket](/ko/reference/examples/websocket) / [BeforeUpgrade](/ko/reference/security-configuration) / [DI](/ko/learn/tutorial/5-database)

---

[프로젝트 생성과 업데이트](/ko/learn/cli/projects) / [React CSR과 환경 변수](/ko/learn/cli/frontend) / [CLI v0.4.6에서 v0.4.7로](/ko/learn/cli/migration)

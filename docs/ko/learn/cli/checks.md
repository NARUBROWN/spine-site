# 프로젝트 검사와 오류 해결

프로젝트 루트에서 환경, 등록 경로, 계약 순으로 확인합니다. `/health`는 기본 HTTP 앱의 예입니다.

```sh
spine doctor
spine inspect
spine explain http GET /health
spine contract check
spine verify
```

`inspect`로 구성을 파악하고 `explain`으로 핸들러와 등록 위치를 찾습니다. `contract check`는 정적 분석을 수행합니다. `verify`는 여기에 gofmt, go vet, Go 테스트를 추가합니다. 실제 DB와 브로커 연결은 별도로 확인하세요.

CLI v0.4.7은 마운트 루트에서 소스를 찾고 net/http의 `WithMiddleware`를 인식합니다. `check`와 `verify`의 서식 검사는 숨김 폴더, 중첩 모듈과 현재 빌드에서 제외된 파일을 건너뜁니다. `update --dry-run`은 임시 빌드에서 상위 Git 저장소의 상태를 기록하지 않습니다.

`Validate` 또는 `Prepare`에서 `INTERCEPTOR_UNREGISTERED`가 나오면 해당 타입을 등록하세요. `INTERCEPTOR_DEPENDENCIES_INVALID`는 생성자에 필요한 의존성을 확인하라는 뜻입니다.

## 진단별 조치

`HTTP_INPUT_CONTRACT_INVALID`가 발생하면 입력 래퍼와 DTO 태그를 확인하세요. CLI는 외부 별칭, 익명 포인터 임베딩, 제네릭 입력을 해석하고 XML 경로 충돌과 폼 필드를 검사합니다. Authorization과 Cookie는 일반 목록 대신 단일 값으로 받으세요.

`HTTP_RETURN_UNSUPPORTED`이면 HTTP 응답을 하나만 반환하고 필요하면 error를 추가합니다. `httpx.Response[T]`의 본문도 직렬화할 수 있어야 합니다.

`EVENT_PUBLISHER_RESERVED` 또는 `WEBSOCKET_SENDER_RESERVED`이면 직접 등록한 생성자를 제거하고 앱이 제공하는 `publish.Publisher`와 `ws.Sender`를 주입받으세요. 정적 분석은 `(T, error)` 반환과 타입 별칭을 인식합니다. 어댑터를 판별할 때 `WithShutdownHook` 콜백을 실행하지 않습니다.

## WebSocket / Event

`CONSUMER_PARAMETER_UNSUPPORTED`이면 소비자에 `spine.EventCtx`를 선언하세요. HTTP는 `spine.Ctx`, WebSocket은 `spine.WebSocketCtx` 또는 `context.Context`를 사용합니다.

```sh
spine contract probe
```

`registration parity complete: false`와 `unobserved WebSocket callbacks`가 표시되면 경고에 나온 경로에서 송수신을 직접 확인합니다. 공개 등록 API로는 `r.WS` 콜백을 관찰할 수 없습니다.

---

[코드 생성과 라우트 등록](/ko/learn/cli/generate) / [API 명세 내보내기](/ko/learn/cli/export) / [WebSocket](/ko/reference/examples/websocket) / [AI 에이전트와 자동화](/ko/learn/cli/agents)

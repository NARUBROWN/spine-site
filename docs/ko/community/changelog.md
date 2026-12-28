# 릴리스 노트

현재 API 사용법은 [0.8.0 전환 안내](/ko/learn/migration/v0.8.0)에서 확인하세요. 아래 발행 정보와 과거 릴리스 기록은 각 태그 기준입니다.

[저장소별 버전 현황](/ko/community/versions)에서 최신 태그와 다음 목표 버전을 확인하세요.

Preview, RC, 정식 채널의 선택과 발행 절차는 [릴리스 채널과 설치](/ko/community/release-channels)에서 확인하세요.

## Spine v0.8.0 / CLI v0.4.7

v0.8.0부터 HTTP, WebSocket 프레임과 업그레이드 인터셉터는 전역과 라우트 모두 `app.Constructor`에 등록해야 합니다. 적용할 때 `&Auth{}`와 `(*Auth)(nil)`은 모두 타입만 지정합니다. 컨테이너가 등록된 인스턴스를 주입하므로 설정값은 생성자에서 받으세요.

`spine.WithEventPublishDestinations`로 어댑터별 목적지를 지정합니다. 특정 호출에만 어댑터를 지정하려면 `publish.WithAdapters`를 사용하세요. 목적지에 맞는 발행자가 없으면 `publish.ErrDestinationUnrouted`, 지정한 어댑터가 없으면 `publish.ErrUnknownAdapter`가 반환됩니다.

`spine.WithLogger`에 `*slog.Logger`를 전달할 수 있습니다. HTTP 패닉과 처리되지 않은 5xx 오류는 `ERROR`로 기록됩니다. 종료 시간은 단계별로 배분되므로 HTTP 요청과 메시지가 처리되는 중에 종료를 시험하세요.

CLI v0.4.7은 마운트 루트에서 소스를 찾고 net/http의 `WithMiddleware`를 인식합니다. `check`와 `verify`의 서식 검사는 숨김 폴더, 중첩 모듈과 현재 빌드에서 제외된 파일을 건너뜁니다. `update --dry-run`은 임시 빌드에서 상위 Git 저장소의 상태를 기록하지 않습니다.

[Spine v0.7.6에서 v0.8.0으로 전환하기](/ko/learn/migration/v0.8.0) / [CLI v0.4.7](/ko/learn/cli/migration)

[Core v0.8.0](https://github.com/NARUBROWN/spine/releases/tag/v0.8.0) / [CLI v0.4.7](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.7)

## Spine v0.7.6 / CLI v0.4.6

HTTP는 요청마다 `spinectx.Ctx`를 제공합니다. WebSocket은 프레임마다 `spinectx.WebSocketCtx`, 이벤트 소비자는 메시지마다 `spinectx.EventCtx`를 받습니다. 두 메시지 컨텍스트는 `context.Context`를 구현하므로 서비스에 그대로 전달할 수 있습니다.

앱이 주입한 `publish.Publisher`의 `Event`는 즉시 전송하고 모든 발행 결과를 기다립니다. 반환 오류를 처리하세요. 이후 응답이 실패해도 이미 전송한 이벤트는 취소되지 않습니다.

CLI v0.4.6에서 새 앱의 기본 의존성 채널은 설치한 CLI 태그를 따릅니다. 정식은 `main`, RC는 `rc`, Preview는 `preview`입니다. `--channel`로 직접 선택할 수 있습니다.

[0.7.6으로 전환하기](/ko/learn/migration/v0.7.6)

CLI v0.4.5는 Preview만 발행됐습니다. 정식 v0.4.6에는 Cloud 인증과 배포, React 루트 `.env` 공유, fasthttp Preview 지원, OpenAPI `--prepare`와 WebSocket 등록 진단이 포함됩니다. CI와 릴리스 도구는 Go로 이전했습니다.

[CLI v0.4.4에서 v0.4.6으로](/ko/learn/cli/migration) / [Spine Cloud 인증과 배포](/ko/learn/cli/cloud) / [React CSR과 환경 변수](/ko/learn/cli/frontend) / [API 명세 내보내기](/ko/learn/cli/export)

[CLI v0.4.6](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.6) / [v0.4.4 → v0.4.6](https://github.com/NARUBROWN/spine-cli/compare/v0.4.4...v0.4.6)

## Spine v0.7.5 / CLI v0.4.4

Spine `v0.7.5`는 HTTP 입력을 `input.Path`, `input.Query`, `input.Header`, `input.Body`로 선언합니다. HTTP, 이벤트, WebSocket 핸들러와 인터셉터는 공통 `spine.Ctx`를 사용합니다.

CLI `v0.4.4`는 이 입력 계약을 검사하고 생성 코드와 OpenAPI에 반영합니다. 새 HTTP 앱의 정식 의존성 채널에서 코어 `v0.7.5`와 Echo 플랫폼 `v0.2.1`을 선택합니다.

Go 모듈에서 철회된 `v0.7.0`, `v0.7.1`, `v0.7.2-preview.1`을 사용 중이면 `v0.7.5`로 갱신하세요.

- [Spine v0.7.5 릴리스](https://github.com/NARUBROWN/spine/releases/tag/v0.7.5)
- [CLI v0.4.4 릴리스](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.4)
- [0.7.5 전환 안내](/ko/learn/migration/v0.7.5)

## Spine v0.7.1

Spine `v0.7.1`은 컨트롤러 라우트와 역할별 생성자, 출처별 HTTP 입력, 런타임 OpenAPI와 HTTP v3를 제공합니다. 이전 입력 API는 호환되지만 Deprecated이며 새 입력과 같은 핸들러에서 혼용할 수 없습니다.

[0.7.5 전환 안내](/ko/learn/migration/v0.7.5#from-v071)와 [런타임 OpenAPI](/ko/reference/api/openapi)를 참고하세요. CLI 버전과 앱 의존성은 별도로 선택합니다. 설치한 CLI는 `spine version`, 실제 의존성은 `go.mod`에서 확인하세요. 아래 항목은 해당 버전의 과거 기록입니다.

## Preview CLI @preview {#cli-preview-branch}

CLI는 `@preview`로 설치할 수 있습니다. 앱 의존성은 CLI 채널과 별도로 `spine new --channel preview`, `rc`, `main` 중에서 선택합니다. Preview 채널은 선택한 의존성의 이동하는 `@preview` 브랜치를 조회합니다. 재현하려면 앱 소스와 `go.mod`, `go.sum`을 보관하세요.

```bash
go install github.com/NARUBROWN/spine-cli/cmd/spine@preview
spine version
```

## Spine v0.6.5 / CLI v0.4.2

HTTP, WebSocket, 이벤트와 DTO 검증의 공개 계약을 `contract/`로 통합했습니다. `spine.New(...)`에서 독립 플랫폼을 선택하며 Kafka, RabbitMQ boot 옵션은 제거했습니다. CLI 0.4.2는 구현 선택과 v0.6.5 레시피를 생성합니다.

[플랫폼과 DTO 검증 선택](/ko/learn/getting-started/platforms)

## Spine v0.6.0

Spine v0.6.0의 공개 API와 런타임은 다음 기능을 제공합니다.

- HTTP 계약과 Echo 구현을 분리하고 `spine-echo-platform`으로 HTTP 앱 생성
- CLI `v0.4.0`의 기본 `new`에서 플랫폼 설치, 정적 계약 검사와 빌드 수행

- `BeforeResponse`를 포함한 4단계 인터셉터와 전송 전에 준비하는 HTTP 응답
- 네트워크에 연결하지 않고 설정을 검사하며 구조화된 `boot.ConfigError`를 반환하는 `App.Validate`
- `InterceptorFor`를 이용한 HTTP와 WebSocket 인터셉터의 적용 범위 지정
- Kafka의 TLS와 컨슈머 재시도 설정, ACK/NACK 실패 후 리더 재생성과 안전한 종료
- RabbitMQ의 암호화된 연결, 영속 메시지 발행 확인, prefetch, 실패 정책과 DLX
- WebSocket의 동일 출처 검사, 신뢰하는 프록시 설정, 연결 수 제한과 업그레이드 전 인증
- 인증 정보를 포함하는 CORS 요청과 쿠키 설정의 엄격한 검증
- 부팅 중 준비 상태 검사와 정해진 순서에 따른 종료
- 안전한 DI 싱글턴 해석, 라우터 대체 처리와 인자 변환

운영 환경의 기본값과 제약은 [보안 설정](/ko/reference/security-configuration)에서 확인하세요.

## Spine CLI v0.4.1

공식 설치 경로는 `github.com/NARUBROWN/spine-cli/cmd/spine`, 호출 명령은 `spine`으로 안내합니다. 기존 앱의 마이그레이션 가이드와 오프라인 계약 검사의 모듈 캐시 준비 절차를 추가한 패치이며, CLI v0.4.0의 명령과 생성 동작은 유지합니다.

- [CLI v0.4.1 릴리스](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.1)
- [기존 앱 마이그레이션 가이드](https://github.com/NARUBROWN/spine-cli/blob/v0.4.1/migration/v0.4.0.md)

## Spine CLI v0.4.0

CLI v0.4.0은 Spine v0.6.0, Echo 플랫폼 v0.1.0과 HTTP 어댑터 v2 계약을 지원합니다.

- [CLI 설치](/ko/learn/getting-started/installation)
- [첫 앱 만들기](/ko/learn/getting-started/first-app)

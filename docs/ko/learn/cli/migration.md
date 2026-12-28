# CLI v0.4.6에서 v0.4.7로

CLI v0.4.7은 마운트 루트에서 소스를 찾고 net/http의 `WithMiddleware`를 인식합니다. `check`와 `verify`의 서식 검사는 숨김 폴더, 중첩 모듈과 현재 빌드에서 제외된 파일을 건너뜁니다. `update --dry-run`은 임시 빌드에서 상위 Git 저장소의 상태를 기록하지 않습니다.

[Spine v0.7.6에서 v0.8.0으로 전환하기](/ko/learn/migration/v0.8.0)

현재 프로젝트에서 `spine update --dry-run`으로 의존성 변경을 확인하세요. 변경을 적용하려면 `spine update`를 실행합니다.

```sh
go install github.com/NARUBROWN/spine-cli/cmd/spine@v0.4.7
spine version
spine update --dry-run
```

[`spine update` / 프로젝트 생성과 업데이트](/ko/learn/cli/projects)

## 코드 호환성

기존 `go.mod`와 `go.sum`을 보관하세요. 최신 코어를 선택하면 legacy 레이아웃에서도 `constructor.Controller`와 `RegisterRoutes`를 생성합니다. 같은 컨트롤러의 기존 팩터리 등록은 재생성 전에 전환하세요.

코어 v0.8.0에서는 WebSocket 생성기가 `r.WS`, `input.Message[T]`와 `ws.Sender`를 사용합니다. 소비자에는 `spine.EventCtx`를 선언하세요. 선택한 코어 소스에 따라 생성 결과가 달라집니다.

## Kafka / RabbitMQ / NATS {#destinations}

선택한 플랫폼의 설정 타입에 `PublishDestinations`가 있을 때만 CLI가 다음 형태의 환경 변수를 생성합니다. 아래는 기본 이름으로 등록한 Kafka 예시입니다. 정식 Kafka v0.2.0은 기존 `Publish`와 `Consume` 설정을 유지하세요.

```dotenv
SPINE_KAFKA_PUBLISH_DESTINATIONS=order.created,order.cancelled
```

지원 버전에서는 목록이 비어 있으면 소비만 활성화됩니다. `a,,b`처럼 항목 사이가 비면 설정 오류입니다. 생성된 `internal/application/platform_config.go`에서 접두사와 처리 방식을 확인하세요.

## 검증과 복구

`spine contract check`와 `spine verify`를 실행하고 실제 요청과 메시지 처리를 확인하세요. CLI를 이전 버전으로 재설치해도 앱 파일은 유지됩니다. 앱은 저장한 Git 이력에서 복구하세요.

---

[Spine v0.8.0](/ko/learn/migration/v0.8.0) / [프로젝트 생성과 업데이트](/ko/learn/cli/projects) / [프로젝트 검사와 오류 해결](/ko/learn/cli/checks) / [API 명세 내보내기](/ko/learn/cli/export)

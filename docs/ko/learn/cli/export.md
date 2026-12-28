# API 명세 내보내기

`spine.toml`이 있는 폴더에서 실행합니다. 코드 검토에는 정적 명세를 사용하고 등록된 컨트롤러와 검증기 설정을 확인하려면 런타임 명세와 비교합니다.

## OpenAPI

```sh
spine contract export --format openapi --source static --output static.json
spine contract export --format openapi --source runtime --prepare --output runtime.json
```

기본값인 `static`은 앱을 실행하지 않습니다. JSON, XML, 폼, multipart와 문자열 응답의 `text/plain`을 구분합니다. 사용자 정의 XML 디코더나 조건부 필수 규칙은 런타임 결과에서 확인하세요.

`runtime`은 `BuildApplication`을 실행합니다. `controller routes are not collected`가 나오면 `--prepare`를 추가하세요. CLI가 앱을 준비하고 Registry 경로를 수집한 뒤 닫습니다. 리스너는 열지 않지만 생성자와 외부 연결 초기화가 실행될 수 있습니다.

`shop` 예제의 두 파일에서 `paths` 아래 `/health`와 `/users/{id}`를 확인하세요.

## AsyncAPI

이벤트 앱의 AsyncAPI는 정적 내보내기만 지원합니다. `--prepare`는 런타임 OpenAPI 전용입니다.

```sh
spine contract export --format asyncapi --output asyncapi.json
```

---

[코드 생성과 라우트 등록](/ko/learn/cli/generate) / [OpenAPI](/ko/reference/api/openapi)

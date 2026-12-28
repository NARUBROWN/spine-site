# 코드 생성과 라우트 등록

`shop` 루트에서 사용자 조회 경로를 추가합니다. `g`는 `generate`의 별칭입니다. 먼저 파일 변경 계획을 확인하세요.

```sh
spine g resource account/user --dry-run
spine g resource account/user
spine g dto account/create-user --field name:string
```

`resource`는 같은 그룹에 domain, repository, service, controller를 생성하고 DI에 등록합니다. 각 역할은 `spine g domain`, `repository`, `service`, `controller`로 따로 생성할 수도 있습니다. DTO와 경로는 별도로 추가합니다. `g slice`는 legacy 전용입니다.

## GET /users/:id

`src/controller/account/user_controller.go`에서 기존 import 블록에 아래 두 패키지를 추가하고 파일 끝에 메서드를 작성합니다. 예제는 경로에서 받은 ID를 그대로 반환합니다.

```go
import (
    "github.com/NARUBROWN/spine/pkg/httpx"
    "github.com/NARUBROWN/spine/pkg/input"
)

func (c *UserController) Get(id input.Path[int64]) httpx.Response[int64] {
    return httpx.Response[int64]{Body: *id}
}
```

```sh
gofmt -w src/controller/account/user_controller.go
spine g route get-user --method GET --path /users/:id --handler src/controller/account:UserController.Get
spine verify
spine dev
```

다른 터미널에서 `curl http://localhost:8080/users/42`로 `42`를 확인합니다. 생성기가 `RegisterRoutes`를 갱신하므로 같은 경로를 직접 추가하지 마세요.

## 생성 전 검사

그룹 이름은 유효한 Go import 경로여야 합니다. 중첩 그룹도 가능합니다. Registry 방식은 CONNECT와 TRACE를 파일 변경 전에 거부합니다. 스칼라 Path 인자는 경로 변수 순서와 개수를 맞추고 Path DTO에는 필요한 필드만 선언할 수 있습니다.

## WebSocket / Event

각 플랫폼을 선택한 앱에서 해당 명령만 실행합니다. 생성된 핸들러의 미구현 오류를 실제 처리 코드로 바꾸세요.

```sh
spine g websocket chat --path /ws/chat --field message:string
spine g consumer order --topic order.created --field order_id:int64
```

WebSocket은 절대 정적 경로와 필드가 필요합니다. 소비자는 가져온 패키지의 문자열 상수를 구독 이름으로 사용할 수 있습니다. CLI는 프로젝트의 상대 `replace`를 따라가며 선택된 코어의 메시지 타입을 확인합니다.

---

[프로젝트 생성과 업데이트](/ko/learn/cli/projects) / [개발 서버와 빌드](/ko/learn/cli/build) / [프로젝트 검사와 오류 해결](/ko/learn/cli/checks) / [WebSocket](/ko/reference/examples/websocket) / [Kafka](/ko/reference/examples/msa)

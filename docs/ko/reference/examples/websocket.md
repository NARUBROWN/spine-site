# WebSocket 메시지 송수신

현재 연결로 메시지를 돌려주는 독립 예제입니다. 다른 연결에 방송하려면 별도의 연결 수명과 송신 정책을 가진 허브를 설계합니다.

## 설치와 코드

```sh
go mod init example.com/spine-websocket
go get github.com/NARUBROWN/spine@v0.8.0 github.com/NARUBROWN/spine-echo-platform@v0.2.1 github.com/NARUBROWN/spine-gorilla-platform@v0.2.0
```

Go 1.26 이상에서 다음 코드를 `main.go`로 저장하세요. `r.WS`는 프레임마다 콜백을 실행합니다. `input.Message[T]`의 `Value`를 읽고 앱이 주입한 `ws.Sender`로 해당 연결에 응답합니다.

```go
package main

import (
	"encoding/json"
	"github.com/NARUBROWN/spine"
	echoplatform "github.com/NARUBROWN/spine-echo-platform"
	gorillaplatform "github.com/NARUBROWN/spine-gorilla-platform"
	"github.com/NARUBROWN/spine/pkg/api"
	"github.com/NARUBROWN/spine/pkg/boot"
	"github.com/NARUBROWN/spine/pkg/constructor"
	"github.com/NARUBROWN/spine/pkg/httpx"
	"github.com/NARUBROWN/spine/pkg/input"
	spinectx "github.com/NARUBROWN/spine/pkg/spine"
	"github.com/NARUBROWN/spine/pkg/ws"
	"log"
	"strings"
	"time"
)

type ChatMessage struct {
	Message string `json:"message"`
}
type ChatEvent struct {
	Type    string `json:"type"`
	From    string `json:"from"`
	Message string `json:"message"`
	At      string `json:"at"`
}
type HealthController struct{}

func (*HealthController) Constructor() *HealthController { return &HealthController{} }
func (*HealthController) RegisterRoutes(r *api.Registry) {
	r.GET("/health", func() httpx.Response[map[string]string] {
		return httpx.Response[map[string]string]{Body: map[string]string{"status": "ok"}}
	})
}

type ChatSocket struct{ sender ws.Sender }

func (*ChatSocket) Constructor(sender ws.Sender) *ChatSocket {
	return &ChatSocket{sender: sender}
}

func (c *ChatSocket) RegisterRoutes(r *api.Registry) {
	r.WS("/ws/chat", func(ctx spinectx.WebSocketCtx, id ws.ConnectionID, msg input.Message[ChatMessage]) error {
		text := strings.TrimSpace(msg.Value.Message)
		if text == "" {
			return nil
		}
		payload, err := json.Marshal(ChatEvent{Type: "message", From: id.Value, Message: text, At: time.Now().UTC().Format(time.RFC3339)})
		if err != nil {
			return err
		}
		return c.sender.Send(ctx, id.Value, ws.TextMessage, payload)
	})
}

func BuildApplication() (spine.App, boot.Options, error) {
	app := spine.New(echoplatform.Option(), gorillaplatform.Option())
	app.Constructor(constructor.Controller(&HealthController{}), constructor.Controller(&ChatSocket{}))
	return app, boot.Options{Address: ":8080", EnableGracefulShutdown: true, HTTP: &boot.HTTPOptions{
		WebSocket: boot.WebSocketOptions{MaxConnections: 1024, MaxMessageBytes: 1 << 20,
			HandshakeTimeout: 10 * time.Second, ReadTimeout: 60 * time.Second, WriteTimeout: 10 * time.Second, PingInterval: 30 * time.Second},
	}}, nil
}
func main() {
	app, options, err := BuildApplication()
	if err != nil {
		log.Fatal(err)
	}
	if err := app.Validate(options); err != nil {
		log.Fatal(err)
	}
	if err := app.Run(options); err != nil {
		log.Fatal(err)
	}
}
```

연결이 없으면 `ws.ErrConnectionNotFound`, 종료 중에는 `ws.ErrSenderClosed`가 반환됩니다. 전송 성공은 서버의 쓰기 완료를 의미합니다. 클라이언트의 처리 결과가 필요하면 별도의 확인 메시지를 정의하세요.

```sh
go run .
```

## 브라우저 확인

`http://localhost:8080/health`에서 열린 탭의 개발자 콘솔에서 실행합니다. 콘솔에 message: "hello"가 있는 이벤트가 출력됩니다. 다른 탭에는 전송하지 않습니다.

```js
const socket = new WebSocket('ws://localhost:8080/ws/chat')
socket.onmessage = (event) => console.log(JSON.parse(event.data))
socket.onopen = () => socket.send(JSON.stringify({ message: 'hello' }))
```

## 인증과 제한

연결 인증은 `api.WebSocketUpgradeInterceptors(auth)`로 등록합니다. `api.WebSocketInterceptors(limit)`는 프레임별로 실행됩니다.

## 참조

[인터셉터](/ko/reference/api/interceptor) / [보안 설정](/ko/reference/security-configuration)

---

[프로젝트 검사와 오류 해결](/ko/learn/cli/checks)

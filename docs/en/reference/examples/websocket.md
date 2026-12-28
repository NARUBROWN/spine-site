# WebSocket messages

This standalone example echoes to the current connection. Broadcasting needs a separate hub with connection lifetime and sending policies.

## Install and code

```sh
go mod init example.com/spine-websocket
go get github.com/NARUBROWN/spine@v0.8.0 github.com/NARUBROWN/spine-echo-platform@v0.2.1 github.com/NARUBROWN/spine-gorilla-platform@v0.2.0
```

Save this as `main.go` with Go 1.26 or later. The `r.WS` callback reads each frame from `input.Message[T].Value` and replies to its connection ID through the injected `ws.Sender`.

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

A missing connection returns `ws.ErrConnectionNotFound`. Shutdown rejects new sends with `ws.ErrSenderClosed`. Success confirms a server write. Define an acknowledgement message if you need proof of client processing.

```sh
go run .
```

## Browser check

Run in the developer console of a tab opened at `http://localhost:8080/health`. The console receives an event with message: "hello". Other tabs do not receive it.

```js
const socket = new WebSocket('ws://localhost:8080/ws/chat')
socket.onmessage = (event) => console.log(JSON.parse(event.data))
socket.onopen = () => socket.send(JSON.stringify({ message: 'hello' }))
```

## Authentication and limits

Register connection checks with `api.WebSocketUpgradeInterceptors(auth)`. Use `api.WebSocketInterceptors(limit)` for per-frame checks.

## References

[Interceptors](/en/reference/api/interceptor) / [Security](/en/reference/security-configuration)

---

[Check and troubleshoot a project](/en/learn/cli/checks)

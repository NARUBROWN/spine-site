# WebSocket 消息收发

此独立示例向当前连接回送消息。广播需要另行设计连接生命周期和发送策略的 hub。

## 安装与代码

```sh
go mod init example.com/spine-websocket
go get github.com/NARUBROWN/spine@v0.8.0 github.com/NARUBROWN/spine-echo-platform@v0.2.1 github.com/NARUBROWN/spine-gorilla-platform@v0.2.0
```

使用 Go 1.26 或更高版本，将代码保存为 `main.go`。`r.WS` 回调逐帧读取 `input.Message[T].Value`，通过注入的 `ws.Sender` 向指定连接回复。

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

连接不存在时返回 `ws.ErrConnectionNotFound`，关闭期间返回 `ws.ErrSenderClosed`。发送成功表示服务器完成写入。如需确认客户端已处理，请定义确认消息。

```sh
go run .
```

## 浏览器验证

在打开 `http://localhost:8080/health` 的标签页开发者控制台运行，收到 message: "hello" 的事件。其他标签页不会收到。

```js
const socket = new WebSocket('ws://localhost:8080/ws/chat')
socket.onmessage = (event) => console.log(JSON.parse(event.data))
socket.onopen = () => socket.send(JSON.stringify({ message: 'hello' }))
```

## 认证与限制

使用 `api.WebSocketUpgradeInterceptors(auth)` 注册连接认证，使用 `api.WebSocketInterceptors(limit)` 逐帧检查。

## 参考

[拦截器](/zh-Hans/reference/api/interceptor) / [安全设置](/zh-Hans/reference/security-configuration)

---

[项目检查与排错](/zh-Hans/learn/cli/checks)

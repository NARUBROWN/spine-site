# WebSocket 訊息收發

此獨立範例向目前連線回送訊息。廣播須另行設計連線生命週期與傳送策略的 hub。

## 安裝與程式碼

```sh
go mod init example.com/spine-websocket
go get github.com/NARUBROWN/spine@v0.8.0 github.com/NARUBROWN/spine-echo-platform@v0.2.1 github.com/NARUBROWN/spine-gorilla-platform@v0.2.0
```

使用 Go 1.26 以上版本，將程式碼儲存為 `main.go`。`r.WS` 回呼逐幀讀取 `input.Message[T].Value`，透過注入的 `ws.Sender` 向指定連線回覆。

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

連線不存在時回傳 `ws.ErrConnectionNotFound`，關閉期間回傳 `ws.ErrSenderClosed`。傳送成功表示伺服器完成寫入。如需確認用戶端已處理，請定義確認訊息。

```sh
go run .
```

## 瀏覽器驗證

在開啟 `http://localhost:8080/health` 的分頁開發者主控台執行，收到 message: "hello" 的事件。其他分頁不會收到。

```js
const socket = new WebSocket('ws://localhost:8080/ws/chat')
socket.onmessage = (event) => console.log(JSON.parse(event.data))
socket.onopen = () => socket.send(JSON.stringify({ message: 'hello' }))
```

## 驗證與限制

使用 `api.WebSocketUpgradeInterceptors(auth)` 註冊連線驗證，使用 `api.WebSocketInterceptors(limit)` 逐幀檢查。

## 參考

[攔截器](/zh-Hant/reference/api/interceptor) / [安全設定](/zh-Hant/reference/security-configuration)

---

[專案檢查與疑難排解](/zh-Hant/learn/cli/checks)

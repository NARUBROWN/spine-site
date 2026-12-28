# WebSocket メッセージ送受信

現在の接続にメッセージを返す独立例です。配信には接続寿命と送信方針を持つ別のハブを設計します。

## インストールとコード

```sh
go mod init example.com/spine-websocket
go get github.com/NARUBROWN/spine@v0.8.0 github.com/NARUBROWN/spine-echo-platform@v0.2.1 github.com/NARUBROWN/spine-gorilla-platform@v0.2.0
```

Go 1.26 以降で次のコードを `main.go` に保存します。`r.WS` のコールバックはフレームごとに `input.Message[T].Value` を読み、注入された `ws.Sender` で指定した接続に返信します。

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

接続がなければ `ws.ErrConnectionNotFound`、終了中は `ws.ErrSenderClosed` を返します。成功はサーバーの書き込み完了を示します。クライアントでの処理確認には応答メッセージを定義します。

```sh
go run .
```

## ブラウザー確認

`http://localhost:8080/health` で開いたタブの開発者コンソールで実行します。message: "hello" のイベントが表示されます。ほかのタブには送りません。

```js
const socket = new WebSocket('ws://localhost:8080/ws/chat')
socket.onmessage = (event) => console.log(JSON.parse(event.data))
socket.onopen = () => socket.send(JSON.stringify({ message: 'hello' }))
```

## 認証と制限

接続認証は `api.WebSocketUpgradeInterceptors(auth)`、フレームごとの検査は `api.WebSocketInterceptors(limit)` で登録します。

## 参照

[インターセプター](/ja/reference/api/interceptor) / [セキュリティ設定](/ja/reference/security-configuration)

---

[プロジェクトの検査と問題解決](/ja/learn/cli/checks)

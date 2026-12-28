# 程式碼產生與路由註冊

在 `shop` 根目錄新增使用者查詢路由。`g` 是 `generate` 的別名。先預覽檔案變更。

```sh
spine g resource account/user --dry-run
spine g resource account/user
spine g dto account/create-user --field name:string
```

`resource` 在同一群組建立 domain、repository、service 和 controller 並設定 DI。可用 `spine g domain`、`repository`、`service` 或 `controller` 分別產生。DTO 和路由需另加。`g slice` 僅支援 legacy。

## GET /users/:id

在 `src/controller/account/user_controller.go` 現有的 import 加入這兩個套件，在檔案末尾新增方法。此方法回傳路徑中的 ID。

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

在另一個終端機執行 `curl http://localhost:8080/users/42`，應回傳 `42`。產生器會更新 `RegisterRoutes`，請勿重複註冊。

## 產生前檢查

群組名稱需構成有效的 Go 匯入路徑，可巢狀排列。Registry 在寫入檔案前拒絕 CONNECT 和 TRACE。純量 Path 參數需符合路徑變數的數量和順序，Path DTO 可選部分欄位。

## WebSocket / Event

在已設定對應平台的應用程式中執行相應命令，將產生的未實作錯誤換成業務邏輯。

```sh
spine g websocket chat --path /ws/chat --field message:string
spine g consumer order --topic order.created --field order_id:int64
```

WebSocket 需要靜態絕對路徑和欄位。消費者可用其他套件匯出的字串常數訂閱。CLI 依相對 `replace` 解析所選核心的訊息型別。

---

[建立與更新專案](/zh-Hant/learn/cli/projects) / [開發伺服器與建置](/zh-Hant/learn/cli/build) / [專案檢查與疑難排解](/zh-Hant/learn/cli/checks) / [WebSocket](/zh-Hant/reference/examples/websocket) / [Kafka](/zh-Hant/reference/examples/msa)

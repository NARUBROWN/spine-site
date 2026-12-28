# Spine Cloud 驗證與部署

這是 CLI v0.4.7 的實驗功能。部署會建立或更新應用程式，成功後輸出公開 URL。部署前請確認專案與帳號。

## 1. 登入

```sh
spine cloud auth login
spine cloud auth status
```

在瀏覽器核准一次性代碼。CLI 將工作階段保存在系統認證存放區並視需要更新。沒有工作階段時部署會啟動登入流程。

## 2. 準備建置

在 `spine.toml` 所在目錄執行 `spine verify`。CLI 以 `CGO_ENABLED=0` 建置 Linux ARM64 靜態執行檔。Echo 或 net/http 配有前端時請先安裝 npm 相依套件。含內嵌資源在內上限為 32 MiB。

官方部署 API 可能收到執行檔、SHA-256 校驗值、請求 ID 和由網路介面卡硬體位址計算的雜湊識別碼。使用 React 時請檢查根目錄 `.env` 的公開值。

## 3. 部署與狀態檢查

```sh
spine deploy
```

預設從模組路徑末段產生名稱，尋找或建立應用程式。如需指定現有應用程式，請改用 `spine deploy --app <app-id>`。可透過 `--api <https-origin>` 或 `SPINE_CLOUD_API_URL` 指定部署 API。

保留請求 ID。提交後每兩秒查詢一次，最多兩分鐘。逾時後查看儀表板。提交結果不明時使用相同的 `--request-id <uuid>` 重試。依提示處理名稱衝突、配額或資源不足。

執行 `spine cloud auth logout` 撤銷目前工作階段。

---

[React CSR 與環境變數](/zh-Hant/learn/cli/frontend) / [專案檢查與疑難排解](/zh-Hant/learn/cli/checks)

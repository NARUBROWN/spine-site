# 專案檢查與疑難排解

在專案根目錄依序檢查環境、路由註冊和契約。預設 HTTP 應用程式包含 `/health`。

```sh
spine doctor
spine inspect
spine explain http GET /health
spine contract check
spine verify
```

`inspect` 查看結構，`explain` 定位處理器及註冊位置。`contract check` 進行靜態分析，`verify` 還執行 gofmt、go vet 和 Go 測試。請另行驗證資料庫與訊息代理的連線。

CLI v0.4.7 可掃描掛載根目錄並辨識 net/http 的 `WithMiddleware`。`check` 和 `verify` 的格式檢查會略過隱藏目錄、巢狀模組和目前建置排除的檔案。`update --dry-run` 暫時建置不寫入 Git 資訊。

若 `Validate` 或 `Prepare` 回報 `INTERCEPTOR_UNREGISTERED`，請註冊缺少的型別。出現 `INTERCEPTOR_DEPENDENCIES_INVALID` 時，請檢查建構方法的相依項目。

## 診斷與處理

遇到 `HTTP_INPUT_CONTRACT_INVALID` 時檢查輸入包裝型別與 DTO 標籤。CLI 解析外部別名、嵌入指標和泛型輸入，檢查 XML 路徑衝突及表單欄位。Authorization 和 Cookie 應繫結單值。

出現 `HTTP_RETURN_UNSUPPORTED` 時最多回傳一個 HTTP 回應，可附加 error。確認 `httpx.Response[T]` 的內容可序列化。

遇到 `EVENT_PUBLISHER_RESERVED` 或 `WEBSOCKET_SENDER_RESERVED` 時移除自訂提供者，注入應用程式提供的 `publish.Publisher` 和 `ws.Sender`。靜態分析識別 `(T, error)` 和型別別名，偵測介面卡時不執行 `WithShutdownHook` 回呼。

## WebSocket / Event

出現 `CONSUMER_PARAMETER_UNSUPPORTED` 時，消費者應使用 `spine.EventCtx`。HTTP 使用 `spine.Ctx`，WebSocket 使用 `spine.WebSocketCtx` 或 `context.Context`。

```sh
spine contract probe
```

看到 `registration parity complete: false` 和 `unobserved WebSocket callbacks` 時，請實測警告中路徑的收發。公開註冊 API 無法觀察 `r.WS` 回呼。

---

[程式碼產生與路由註冊](/zh-Hant/learn/cli/generate) / [匯出 API 規格](/zh-Hant/learn/cli/export) / [WebSocket](/zh-Hant/reference/examples/websocket) / [AI 代理與自動化](/zh-Hant/learn/cli/agents)

# 版本說明

目前 API 用法參見 [0.8.0 移轉指南](/zh-Hant/learn/migration/v0.8.0)。下方發布資訊與歷史記錄以各自標籤為準。

最新標籤與下一目標版本請查看[版本概覽](/zh-Hant/community/versions)。

Preview、RC、穩定版的選擇與發佈流程，請參閱[發佈通道與安裝](/zh-Hant/community/release-channels)。

## Spine v0.8.0 / CLI v0.4.7

從 v0.8.0 起，HTTP、WebSocket 訊框和升級攔截器無論是全域或路由層級都必須透過 `app.Constructor` 註冊。套用時 `&Auth{}` 和 `(*Auth)(nil)` 都只代表型別。容器提供已註冊的執行個體，請透過建構方法傳入設定。

用 `spine.WithEventPublishDestinations` 為各介接器指定目的地，用 `publish.WithAdapters` 為單次呼叫選擇介接器。目的地沒有相符項目時回傳 `publish.ErrDestinationUnrouted`，介接器名稱未知時回傳 `publish.ErrUnknownAdapter`。

將 `*slog.Logger` 傳入 `spine.WithLogger`。HTTP panic 和未處理的 5xx 會記錄為 `ERROR`。關閉時間按階段分配，請在處理請求與訊息時測試關閉流程。

CLI v0.4.7 可掃描掛載根目錄並辨識 net/http 的 `WithMiddleware`。`check` 和 `verify` 的格式檢查會略過隱藏目錄、巢狀模組和目前建置排除的檔案。`update --dry-run` 暫時建置不寫入 Git 資訊。

[從 Spine v0.7.6 移轉至 v0.8.0](/zh-Hant/learn/migration/v0.8.0) / [CLI v0.4.7](/zh-Hant/learn/cli/migration)

[Core v0.8.0](https://github.com/NARUBROWN/spine/releases/tag/v0.8.0) / [CLI v0.4.7](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.7)

## Spine v0.7.6 / CLI v0.4.6

HTTP 每個請求使用 `spinectx.Ctx`，WebSocket 每幀使用 `spinectx.WebSocketCtx`，消費者每次投遞使用 `spinectx.EventCtx`。後兩者實作了 `context.Context`，可直接傳給服務。

應用程式注入的 `publish.Publisher` 的 `Event` 會立即傳送並等待所有發布端回報結果。請處理回傳的錯誤。後續回應失敗也無法撤銷已傳送的事件。

CLI v0.4.6 依已安裝的 CLI 標籤選擇新專案的相依套件來源。正式版使用 `main`，RC 使用 `rc`，Preview 使用 `preview`。可用 `--channel` 覆寫預設值。

[移轉至 0.7.6](/zh-Hant/learn/migration/v0.7.6)

CLI v0.4.5 僅發布 Preview。正式版 v0.4.6 新增 Cloud 驗證與部署、React 根目錄 `.env` 共用、fasthttp Preview 支援、OpenAPI `--prepare` 和 WebSocket 註冊診斷。CI 與發布工具移轉至 Go。

[CLI v0.4.7](/zh-Hant/learn/cli/migration) / [Spine Cloud 驗證與部署](/zh-Hant/learn/cli/cloud) / [React CSR 與環境變數](/zh-Hant/learn/cli/frontend) / [匯出 API 規格](/zh-Hant/learn/cli/export)

[CLI v0.4.6](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.6) / [v0.4.4 → v0.4.6](https://github.com/NARUBROWN/spine-cli/compare/v0.4.4...v0.4.6)

## Spine v0.7.5 / CLI v0.4.4

Spine `v0.7.5` 使用 `input.Path`、`input.Query`、`input.Header` 和 `input.Body` 宣告 HTTP 輸入。HTTP、事件與 WebSocket 的處理器和攔截器共用 `spine.Ctx`。

CLI `v0.4.4` 檢查輸入契約，並將契約反映在產生的程式碼與 OpenAPI 中。正式版相依套件通道為新的 HTTP 應用程式選擇核心 `v0.7.5` 和 Echo 平台 `v0.2.1`。

如果應用程式使用已撤回的 Go 模組版本 `v0.7.0`、`v0.7.1` 或 `v0.7.2-preview.1`，請升級至 `v0.7.5`。

- [Spine v0.7.5 發布](https://github.com/NARUBROWN/spine/releases/tag/v0.7.5)
- [CLI v0.4.4 發布](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.4)
- [0.7.5 移轉指南](/zh-Hant/learn/migration/v0.7.5)

## Spine v0.7.1

Spine `v0.7.1` 提供控制器路由、依角色註冊建構函式、依來源區分的 HTTP 輸入、執行階段 OpenAPI 和 HTTP v3。舊輸入 API 維持相容但已棄用，同一處理器不能混用新舊輸入。

請參閱 [0.7.5 移轉指南](/zh-Hant/learn/migration/v0.7.5#from-v071)和[執行階段 OpenAPI](/zh-Hant/reference/api/openapi)。CLI 版本與應用程式相依套件分別選擇。透過 `spine version` 檢查 CLI，在 `go.mod` 中確認相依套件。以下條目記錄各版本的歷史情況。

## Preview CLI @preview {#cli-preview-branch}

CLI 可以使用 `@preview` 安裝。應用程式相依套件透過 `spine new --channel preview`、`rc` 或 `main` 單獨選擇。Preview 通道從所選相依套件的移動 `@preview` 分支解析版本。保留應用程式原始碼、`go.mod` 和 `go.sum` 以便重現。

```bash
go install github.com/NARUBROWN/spine-cli/cmd/spine@preview
spine version
```

## Spine v0.6.5 / CLI v0.4.2

HTTP、WebSocket、事件與 DTO 驗證的公開契約統一到 `contract/`。透過 `spine.New(...)` 選擇獨立平台；Kafka/RabbitMQ boot 選項已移除。CLI 0.4.2 產生實作選擇與 v0.6.5 配方。

[選擇平台與 DTO 驗證](/zh-Hant/learn/getting-started/platforms)

## Spine v0.6.0

Spine v0.6.0 的公開 API 與執行階段提供以下功能。

- 分離 HTTP 契約與 Echo 實作，透過 `spine-echo-platform` 建立 HTTP 應用程式
- CLI `v0.4.0` 的預設 `new` 完成平台安裝、靜態契約檢查與建置

- 包含 `BeforeResponse` 的 4 階段攔截器，以及在傳送前準備的 HTTP 回應
- 不連接網路即可檢查設定，並回傳結構化 `boot.ConfigError` 的 `App.Validate`
- 使用 `InterceptorFor` 指定 HTTP 與 WebSocket 攔截器的套用範圍
- Kafka 的 TLS 與消費者重試設定、ACK/NACK 失敗後重建讀取器，以及安全關閉
- RabbitMQ 的加密連線、持久化訊息發佈確認、prefetch、失敗策略與 DLX
- WebSocket 的同源檢查、受信任代理設定、連線數限制，以及升級前驗證
- 嚴格驗證包含認證資訊的 CORS 請求與 Cookie 設定
- 啟動期間的就緒狀態檢查，以及依指定順序關閉
- 安全的 DI 單例解析、路由器的後備處理與引數轉換

正式環境的預設值與限制，請參閱[安全性設定](/zh-Hant/reference/security-configuration)。

## Spine CLI v0.4.1

官方安裝路徑為 `github.com/NARUBROWN/spine-cli/cmd/spine`，呼叫指令為 `spine`。此修補版本新增既有應用程式遷移指南，以及離線契約檢查所需的模組快取準備步驟；CLI v0.4.0 的指令與產生行為保持不變。

- [CLI v0.4.1 發行說明](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.1)
- [既有應用程式遷移指南](https://github.com/NARUBROWN/spine-cli/blob/v0.4.1/migration/v0.4.0.md)

## Spine CLI v0.4.0

CLI v0.4.0 支援 Spine v0.6.0、Echo 平台 v0.1.0 與 HTTP 配接器 v2 契約。

- [安裝 CLI](/zh-Hant/learn/getting-started/installation)
- [建立第一個應用程式](/zh-Hant/learn/getting-started/first-app)

# 從 CLI v0.4.6 升級至 v0.4.7

CLI v0.4.7 可掃描掛載根目錄並辨識 net/http 的 `WithMiddleware`。`check` 和 `verify` 的格式檢查會略過隱藏目錄、巢狀模組和目前建置排除的檔案。`update --dry-run` 暫時建置不寫入 Git 資訊。

[從 Spine v0.7.6 移轉至 v0.8.0](/zh-Hant/learn/migration/v0.8.0)

在專案中執行 `spine update --dry-run` 查看相依項目的變更。確認後執行 `spine update` 套用變更。

```sh
go install github.com/NARUBROWN/spine-cli/cmd/spine@v0.4.7
spine version
spine update --dry-run
```

[`spine update` / 建立與更新專案](/zh-Hant/learn/cli/projects)

## 原始碼相容性

保留原本的 `go.mod` 和 `go.sum`。使用新核心時，legacy 配置也會產生 `constructor.Controller` 和 `RegisterRoutes`。重新產生前請移轉同一控制器的舊工廠註冊。

核心 v0.8.0 的 WebSocket 產生器使用 `r.WS`、`input.Message[T]` 和 `ws.Sender`。消費者宣告 `spine.EventCtx`。產生結果取決於所選核心原始碼。

## Kafka / RabbitMQ / NATS {#destinations}

只有所選平台的設定型別包含 `PublishDestinations` 才產生目的地環境變數。下例使用 Kafka 預設註冊名稱。正式版 Kafka v0.2.0 繼續使用 `Publish` 和 `Consume`。

```dotenv
SPINE_KAFKA_PUBLISH_DESTINATIONS=order.created,order.cancelled
```

支援此功能的版本在清單為空時僅消費。`a,,b` 等空項會導致設定錯誤。請在產生的 `internal/application/platform_config.go` 中確認前綴與行為。

## 驗證與還原

執行 `spine contract check` 和 `spine verify`，再實測請求與訊息。重裝舊 CLI 不會還原應用程式檔案，請從 Git 歷史還原。

---

[Spine v0.8.0](/zh-Hant/learn/migration/v0.8.0) / [建立與更新專案](/zh-Hant/learn/cli/projects) / [專案檢查與疑難排解](/zh-Hant/learn/cli/checks) / [匯出 API 規格](/zh-Hant/learn/cli/export)

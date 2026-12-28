# 建立與更新專案

使用 CLI v0.4.7 建立 `shop` 並傳送 HTTP 請求驗證。需要 Go 1.25.5 以上版本，並將 Go 執行檔目錄加入 PATH。

```sh
go install github.com/NARUBROWN/spine-cli/cmd/spine@v0.4.7
spine version
spine new shop --module example.com/shop --channel main --no-interactive
cd shop
spine dev
```

在另一個終端機執行 `curl http://localhost:8080/health`，應回傳 `{"status":"ok"}`。按 Ctrl+C 停止服務。

## 管道與配置

新專案使用 `layered-v1`。未指定 layout 的舊專案採用 legacy 規則。可用 `--interactive` 選擇平台，或搭配 `--no-interactive` 直接指定。

正式版預設使用 `main`，RC 使用 `rc`，Preview 與本機開發組建使用 `preview`。`--channel` 優先。請查看 `spine.toml` 中的管道和 `go.mod` 中的實際版本。

## 更新相依套件

```sh
spine update --dry-run
spine update
go list -m github.com/NARUBROWN/spine
spine verify
```

先檢查計畫再套用。`update` 保留管道並更新 `go.mod` 和 `go.sum`，CLI 與原始碼保持不變。舊版 `platform-contracts-preview` 缺少 `dependency_channel` 時使用 preview。

## fasthttp (Preview) {#fasthttp}

```sh
spine new fast-test --module example.com/fast-test --platform fasthttp --channel preview --no-interactive --dry-run
```

在獨立目錄執行。實驗性的 fasthttp 需要 Go 1.26 以上，也可在精靈中選擇。不支援 WebSocket 升級與前端靜態服務整合。`--dry-run` 驗證暫存專案，移除此選項後建立應用程式。

---

[程式碼產生與路由註冊](/zh-Hant/learn/cli/generate) / [版本概覽](/zh-Hant/community/versions) / [從 CLI v0.4.6 升級至 v0.4.7](/zh-Hant/learn/cli/migration)

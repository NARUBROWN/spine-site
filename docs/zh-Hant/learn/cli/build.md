# 開發伺服器與建置

在 `shop` 根目錄啟動開發伺服器。CLI 監看變更，重新建置並重新啟動應用程式。

```sh
spine dev
```

在另一個終端機用 `curl http://localhost:8080/health` 檢查，按 Ctrl+C 停止。使用 `spine run` 以正式模式執行，不監看檔案。

## 測試與執行檔

`spine test` 執行 Go 測試。`spine check` 也檢查格式並執行 vet。部署前用 `spine verify` 加入靜態契約檢查。

```sh
spine verify
spine build
./bin/shop
```

範例適用於 Linux 和 macOS。`spine build` 產生本機執行檔。部署至 Cloud 需另用部署命令。

---

[建立與更新專案](/zh-Hant/learn/cli/projects) / [專案檢查與疑難排解](/zh-Hant/learn/cli/checks) / [React CSR 與環境變數](/zh-Hant/learn/cli/frontend) / [Spine Cloud 驗證與部署](/zh-Hant/learn/cli/cloud)

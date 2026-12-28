# 匯出 API 規格

在 `spine.toml` 所在目錄執行。先檢閱靜態規格，再與執行時結果比對，檢查控制器路由和驗證器設定。

## OpenAPI

```sh
spine contract export --format openapi --source static --output static.json
spine contract export --format openapi --source runtime --prepare --output runtime.json
```

預設 `static` 只讀取原始碼，區分 JSON、XML、表單、multipart 與字串回應的 `text/plain`。自訂 XML 解碼器和條件必填規則需搭配執行時結果檢查。

`runtime` 執行 `BuildApplication`。遇到 `controller routes are not collected` 時加上 `--prepare`。CLI 準備應用程式、收集 Registry 路由後關閉應用程式。不會啟動監聽器，但可能執行建構函式並連接外部資源。

在 `shop` 的兩個檔案中檢查 `paths` 是否包含 `/health` 和 `/users/{id}`。

## AsyncAPI

事件應用程式僅支援靜態匯出 AsyncAPI。`--prepare` 僅用於執行時 OpenAPI。

```sh
spine contract export --format asyncapi --output asyncapi.json
```

---

[程式碼產生與路由註冊](/zh-Hant/learn/cli/generate) / [OpenAPI](/zh-Hant/reference/api/openapi)

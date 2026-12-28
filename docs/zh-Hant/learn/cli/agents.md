# AI 代理與自動化

以 JSON 查看已安裝 CLI 的功能和專案設定，再檢閱變更計畫。

```sh
spine capabilities --json
spine schema --json
spine context --json
spine inspect --json
```

`capabilities` 提供穩定性與限制，`schema` 說明參數和副作用，`context` 提供代理所需資訊，`inspect` 回傳專案分析。檢查結束碼與 `ok` 後讀取 `result`。

## 檢閱變更計畫

```sh
spine g domain product --field name:string --dry-run --json
```

檢查 `result.changes` 和 `result.diff`。將下方預留位置換成同一計畫的 `result.base_hash`。雜湊值變更時重新檢閱。

```sh
spine g domain product --field name:string --if-match "<base_hash>" --json
spine contract check --json
spine verify
```

## WebSocket JSON

```sh
spine contract probe --json
```

`WEBSOCKET_RUNTIME_REGISTRATION_UNOBSERVABLE` 表示公開註冊 API 無法觀察 `r.WS` 回呼。即使 `ok=true`，只要 `registration_parity_complete=false`，就要連接 `unobserved_websockets` 中的路徑測試收發。

---

[程式碼產生與路由註冊](/zh-Hant/learn/cli/generate) / [專案檢查與疑難排解](/zh-Hant/learn/cli/checks)

# AI エージェントと自動化

インストール済み CLI の機能と構成を JSON で確認してから変更計画を確認します。

```sh
spine capabilities --json
spine schema --json
spine context --json
spine inspect --json
```

`capabilities` は安定性と制約、`schema` は引数と副作用、`context` はエージェント用情報、`inspect` は解析結果を返します。終了コードと `ok` を確認し `result` を読みます。

## 変更計画の確認

```sh
spine g domain product --field name:string --dry-run --json
```

`result.changes` と `result.diff` を確認します。以下のプレースホルダーを同じ計画の `result.base_hash` に置き換えます。ハッシュが変われば再確認します。

```sh
spine g domain product --field name:string --if-match "<base_hash>" --json
spine contract check --json
spine verify
```

## WebSocket JSON

```sh
spine contract probe --json
```

`WEBSOCKET_RUNTIME_REGISTRATION_UNOBSERVABLE` は公開登録 API から `r.WS` が見えないという警告です。`ok=true` でも `registration_parity_complete=false` なら `unobserved_websockets` の各パスに接続し送受信を確認します。

---

[コード生成とルート登録](/ja/learn/cli/generate) / [プロジェクトの検査と問題解決](/ja/learn/cli/checks)

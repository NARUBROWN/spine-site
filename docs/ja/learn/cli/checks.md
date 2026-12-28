# プロジェクトの検査と問題解決

ルートで環境、経路の登録、契約の順に調べます。`/health` は既定の HTTP アプリの例です。

```sh
spine doctor
spine inspect
spine explain http GET /health
spine contract check
spine verify
```

`inspect` で構成、`explain` でハンドラーと登録箇所を確認します。`contract check` は静的解析を行い、`verify` はさらに gofmt、go vet、Go テストを実行します。DB とブローカーの接続は別途確認します。

CLI v0.4.7 はマウントルートを探索し、net/http の `WithMiddleware` を認識します。`check` と `verify` の書式検査では隠しディレクトリ、入れ子のモジュール、ビルド対象外のファイルを除外します。`update --dry-run` の一時ビルドでは Git 情報を埋め込みません。

`Validate` または `Prepare` で `INTERCEPTOR_UNREGISTERED` が出たら型を登録します。`INTERCEPTOR_DEPENDENCIES_INVALID` の場合はコンストラクター引数の依存先を確認します。

## 診断への対処

`HTTP_INPUT_CONTRACT_INVALID` では入力ラッパーと DTO タグを確認します。外部の型別名、埋め込みポインター、ジェネリック入力を解決し、XML パスの競合とフォーム項目を検査します。Authorization と Cookie は単一値で受け取ります。

`HTTP_RETURN_UNSUPPORTED` では HTTP 応答を一つまでにし、必要なら error を返します。`httpx.Response[T]` の本文もシリアライズ可能にします。

`EVENT_PUBLISHER_RESERVED` または `WEBSOCKET_SENDER_RESERVED` では独自の登録を外し、アプリの `publish.Publisher` と `ws.Sender` を注入します。静的解析は `(T, error)` と型別名に対応します。アダプター判定で `WithShutdownHook` は実行しません。

## WebSocket / Event

`CONSUMER_PARAMETER_UNSUPPORTED` では購読側を `spine.EventCtx` にします。HTTP は `spine.Ctx`、WebSocket は `spine.WebSocketCtx` または `context.Context` です。

```sh
spine contract probe
```

`registration parity complete: false` と `unobserved WebSocket callbacks` が出たら警告の経路で送受信を確認します。公開登録 API では `r.WS` を観測できません。

---

[コード生成とルート登録](/ja/learn/cli/generate) / [API 仕様の出力](/ja/learn/cli/export) / [WebSocket](/ja/reference/examples/websocket) / [AI エージェントと自動化](/ja/learn/cli/agents)

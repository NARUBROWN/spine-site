# API 仕様の出力

`spine.toml` のある場所で実行します。まず静的な仕様を確認し、実行時の出力と比較してコントローラーの経路と検証器の設定を調べます。

## OpenAPI

```sh
spine contract export --format openapi --source static --output static.json
spine contract export --format openapi --source runtime --prepare --output runtime.json
```

既定の `static` はアプリを実行せず、JSON、XML、フォーム、multipart、文字列応答の `text/plain` を区別します。独自の XML デコーダーや条件付き必須項目は実行時にも確認します。

`runtime` は `BuildApplication` を実行します。`controller routes are not collected` が出たら `--prepare` を追加します。準備後に Registry の経路を収集して閉じます。待ち受けは開始しませんが、生成処理や外部接続の初期化が走る場合があります。

`shop` の両ファイルで `paths` に `/health` と `/users/{id}` があるか確認します。

## AsyncAPI

イベントアプリの AsyncAPI は静的出力のみです。`--prepare` は実行時 OpenAPI 専用です。

```sh
spine contract export --format asyncapi --output asyncapi.json
```

---

[コード生成とルート登録](/ja/learn/cli/generate) / [OpenAPI](/ja/reference/api/openapi)

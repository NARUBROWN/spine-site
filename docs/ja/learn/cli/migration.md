# CLI v0.4.6 から v0.4.7 へ

CLI v0.4.7 はマウントルートを探索し、net/http の `WithMiddleware` を認識します。`check` と `verify` の書式検査では隠しディレクトリ、入れ子のモジュール、ビルド対象外のファイルを除外します。`update --dry-run` の一時ビルドでは Git 情報を埋め込みません。

[Spine v0.7.6 から v0.8.0 への移行](/ja/learn/migration/v0.8.0)

プロジェクトで `spine update --dry-run` を実行して依存関係の変更を確認し、適用する場合は `spine update` を実行します。

```sh
go install github.com/NARUBROWN/spine-cli/cmd/spine@v0.4.7
spine version
spine update --dry-run
```

[`spine update` / プロジェクトの作成と更新](/ja/learn/cli/projects)

## ソース互換性

元の `go.mod` と `go.sum` を保存します。新しいコアでは legacy でも `constructor.Controller` と `RegisterRoutes` を生成します。同じコントローラーの既存登録を移行してから再生成します。

コア v0.8.0 では WebSocket に `r.WS`、`input.Message[T]`、`ws.Sender` を使います。購読側には `spine.EventCtx` を宣言します。生成結果は選択したコアに依存します。

## Kafka / RabbitMQ / NATS {#destinations}

選択した設定型に `PublishDestinations` がある場合のみ環境変数を生成します。以下は Kafka の既定の登録名の例です。安定版 Kafka v0.2.0 は `Publish` と `Consume` を使います。

```dotenv
SPINE_KAFKA_PUBLISH_DESTINATIONS=order.created,order.cancelled
```

対応版では空の一覧なら購読のみです。`a,,b` のような空項目は設定エラーです。生成された `internal/application/platform_config.go` で接頭辞と処理を確認します。

## 検証と復元

`spine contract check` と `spine verify` を実行し、実際の通信を確認します。CLI を戻してもアプリは変わらないため、保存した Git の履歴から復元します。

---

[Spine v0.8.0](/ja/learn/migration/v0.8.0) / [プロジェクトの作成と更新](/ja/learn/cli/projects) / [プロジェクトの検査と問題解決](/ja/learn/cli/checks) / [API 仕様の出力](/ja/learn/cli/export)

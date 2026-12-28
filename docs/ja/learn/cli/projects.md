# プロジェクトの作成と更新

CLI v0.4.7 で `shop` を作成し、HTTP リクエストで動作を確認します。Go 1.25.5 以上を用意し、Go の実行ファイルのディレクトリを PATH に追加します。

```sh
go install github.com/NARUBROWN/spine-cli/cmd/spine@v0.4.7
spine version
spine new shop --module example.com/shop --channel main --no-interactive
cd shop
spine dev
```

別の端末で `curl http://localhost:8080/health` を実行すると `{"status":"ok"}` が返ります。Ctrl+C で停止します。

## チャンネルとレイアウト

新規作成時は `layered-v1`、layout 未指定の既存プロジェクトは legacy です。`--interactive` で選択するか、`--no-interactive` と各オプションを指定します。

安定版は `main`、RC は `rc`、Preview とローカル開発ビルドは `preview` が既定です。`--channel` が優先されます。選択したチャンネルは `spine.toml`、解決したバージョンは `go.mod` で確認します。

## 依存関係の更新

```sh
spine update --dry-run
spine update
go list -m github.com/NARUBROWN/spine
spine verify
```

計画を確認してから適用します。`update` は既存のチャンネルを保ち、`go.mod` と `go.sum` を更新します。CLI とソースは変更しません。旧 `platform-contracts-preview` で `dependency_channel` がなければ preview を使います。

## fasthttp (Preview) {#fasthttp}

```sh
spine new fast-test --module example.com/fast-test --platform fasthttp --channel preview --no-interactive --dry-run
```

別の作業場所で実行します。実験段階の fasthttp は Go 1.26 以上が必要で、対話画面でも選択できます。WebSocket へのアップグレードとフロントエンド配信の統合は未対応です。`--dry-run` で一時プロジェクトを検証し、実際に作成する際は外します。

---

[コード生成とルート登録](/ja/learn/cli/generate) / [バージョン一覧](/ja/community/versions) / [CLI v0.4.6 から v0.4.7 へ](/ja/learn/cli/migration)

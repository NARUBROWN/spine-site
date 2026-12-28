# 開発サーバーとビルド

`shop` のルートで開発サーバーを起動します。CLI は変更を監視し、再ビルドしてアプリを再起動します。

```sh
spine dev
```

別の端末で `curl http://localhost:8080/health` を確認し、Ctrl+C で停止します。変更を監視せず本番モードで動かすには `spine run` を使います。

## テストと実行ファイル

`spine test` は Go テストを、`spine check` はさらに書式と vet を確認します。デプロイ前は静的契約検査も含む `spine verify` を使います。

```sh
spine verify
spine build
./bin/shop
```

上の例は Linux と macOS 用です。`spine build` はローカルの実行ファイルを作ります。Cloud へのデプロイは別のコマンドです。

---

[プロジェクトの作成と更新](/ja/learn/cli/projects) / [プロジェクトの検査と問題解決](/ja/learn/cli/checks) / [React CSR と環境変数](/ja/learn/cli/frontend) / [Spine Cloud の認証とデプロイ](/ja/learn/cli/cloud)

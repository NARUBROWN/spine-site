# Spine Cloud の認証とデプロイ

CLI v0.4.7 の実験機能です。アプリを作成または更新し、成功すると公開 URL を表示します。対象のプロジェクトとアカウントを確認してください。

## 1. ログイン

```sh
spine cloud auth login
spine cloud auth status
```

ブラウザーでワンタイムコードを承認します。CLI はシステムの資格情報ストアにセッションを保存し、必要に応じて更新します。未認証でデプロイするとログインが始まります。

## 2. ビルドの準備

`spine.toml` のある場所で `spine verify` を実行します。CLI は `CGO_ENABLED=0` で Linux ARM64 の静的実行ファイルを作成します。Echo または net/http でフロントエンドを使う場合は先に npm の依存関係をインストールします。埋め込み資産を含めて上限は 32 MiB です。

公式 API には実行ファイル、SHA-256、リクエスト ID、ネットワークアダプターのハードウェアアドレスから計算したハッシュ識別子が送信される場合があります。React ではルートの `.env` の公開範囲も確認します。

## 3. デプロイと状態確認

```sh
spine deploy
```

既定ではモジュールパスの末尾からアプリ名を作り、検索または作成します。既存アプリを指定する場合は代わりに `spine deploy --app <app-id>` を使います。API は `--api <https-origin>` または `SPINE_CLOUD_API_URL` で指定します。

リクエスト ID を控えます。受付後は 2 秒ごとに最長 2 分確認します。時間切れの場合はダッシュボードを確認し、送信結果が不明なら同じ `--request-id <uuid>` で再試行します。名前の競合、上限、リソース不足はメッセージを確認します。

`spine cloud auth logout` で現在のセッションを無効にします。

---

[React CSR と環境変数](/ja/learn/cli/frontend) / [プロジェクトの検査と問題解決](/ja/learn/cli/checks)

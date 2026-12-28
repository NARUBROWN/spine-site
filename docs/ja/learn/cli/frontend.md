# React CSR と環境変数

Echo アプリに React を追加します。Go、Node.js、npm を用意し、新しいディレクトリで始めます。

```sh
spine new portal --module example.com/portal --frontend react --channel main --no-interactive --skip-install
cd portal
npm --prefix frontend install
go mod tidy
```

`--skip-install` はインストールとビルドを省略します。`--frontend-root web` なら npm のパスも web にします。出力先は既定で `bin/frontend`、API 接頭辞は `/api` です。

## .env

::: warning

ルートの `.env` の値はブラウザーに配信される場合があります。公開可能な値だけを置き、DB パスワード、秘密鍵、トークンはサーバー専用の設定に分けます。
:::

`spine.toml` と同じ場所の `.env` に次の行を追加します。

```dotenv
API_URL=/api
```

`frontend/src/main.tsx` の import の下に追加します。

```ts
console.log(import.meta.env.API_URL)
```

`spine dev` を実行し、`http://localhost:8080/` のコンソールで `/api` を確認します。ファイルの作成、編集、削除で再ビルドされるのでページを更新します。

## Build

ルートに記載した名前だけが対象で、同名のプロセス環境変数が優先されます。接頭辞は不要です。値は文字列、未定義のキーは `undefined` です。`frontend/.env` と `.env.*` は読みません。サーバーの設定はアプリで管理します。

`spine run`、`spine build`、`spine deploy` はビルド時の値を使います。変更後は再ビルドします。

---

[セキュリティ設定](/ja/reference/security-configuration) / [Spine Cloud の認証とデプロイ](/ja/learn/cli/cloud)

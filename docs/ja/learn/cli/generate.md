# コード生成とルート登録

`shop` のルートでユーザー照会用の経路を追加します。`g` は `generate` の別名です。まず変更内容を確認します。

```sh
spine g resource account/user --dry-run
spine g resource account/user
spine g dto account/create-user --field name:string
```

`resource` は同じグループに domain、repository、service、controller を生成し、DI を設定します。`spine g domain`、`repository`、`service`、`controller` で個別にも生成できます。DTO とルートは別に追加します。`g slice` は legacy 専用です。

## GET /users/:id

`src/controller/account/user_controller.go` の既存の import に次のパッケージを追加し、末尾にメソッドを書きます。パスの ID をそのまま返します。

```go
import (
    "github.com/NARUBROWN/spine/pkg/httpx"
    "github.com/NARUBROWN/spine/pkg/input"
)

func (c *UserController) Get(id input.Path[int64]) httpx.Response[int64] {
    return httpx.Response[int64]{Body: *id}
}
```

```sh
gofmt -w src/controller/account/user_controller.go
spine g route get-user --method GET --path /users/:id --handler src/controller/account:UserController.Get
spine verify
spine dev
```

別の端末で `curl http://localhost:8080/users/42` を実行し、`42` を確認します。生成時に `RegisterRoutes` を更新するので重複登録を避けてください。

## 生成前の検査

グループには有効な Go のインポートパスを使います。階層化も可能です。Registry では書き込み前に CONNECT と TRACE を拒否します。スカラーの Path 引数は変数の順番と数を合わせ、Path DTO なら一部だけを選べます。

## WebSocket / Event

各プラットフォームを選択したアプリで対応するコマンドを実行し、生成されたハンドラーの未実装エラーを処理コードに置き換えます。

```sh
spine g websocket chat --path /ws/chat --field message:string
spine g consumer order --topic order.created --field order_id:int64
```

WebSocket には絶対静的パスとフィールドが必要です。購読名には他パッケージの文字列定数を使えます。CLI は相対 `replace` をたどってコアのメッセージ型を調べます。

---

[プロジェクトの作成と更新](/ja/learn/cli/projects) / [開発サーバーとビルド](/ja/learn/cli/build) / [プロジェクトの検査と問題解決](/ja/learn/cli/checks) / [WebSocket](/ja/reference/examples/websocket) / [Kafka](/ja/reference/examples/msa)

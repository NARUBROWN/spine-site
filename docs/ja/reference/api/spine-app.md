# spine.App API

::: info 0.8.0
0.8.0 API を対象とする文書です。公開タグと対応プラットフォームは[バージョン一覧](/ja/community/versions)で確認してください。
:::

アプリの構成、実行、準備済みリソースの所有権を説明します。以下の断片では必要な型と import があるものとします。

## v0.8.0

v0.8.0 では HTTP、WebSocket フレーム、アップグレードの各インターセプターを、グローバルでもルート単位でも `app.Constructor` に登録します。適用時の `&Auth{}` と `(*Auth)(nil)` は型だけを示します。コンテナーが登録済みのインスタンスを渡すため、設定値はコンストラクターで受け取ります。

`spine.WithEventPublishDestinations` でアダプターごとに宛先を設定し、呼び出し単位の選択には `publish.WithAdapters` を使います。宛先に一致する発行先がなければ `publish.ErrDestinationUnrouted`、未知のアダプター名なら `publish.ErrUnknownAdapter` が返ります。

`spine.WithLogger` に `*slog.Logger` を渡せます。HTTP のパニックと未処理の 5xx は `ERROR` として記録されます。終了時間は段階ごとに配分されるため、リクエストやメッセージの処理中に終了を試してください。

[Spine v0.7.6 から v0.8.0 への移行](/ja/learn/migration/v0.8.0)

<span id="platform-options"></span>

## 構成 {#composition}

```go
func BuildApplication() (spine.App, boot.Options, error) {
	engine, err := playground.New()
	if err != nil {
		return nil, boot.Options{}, err
	}
	app := spine.New(echoplatform.Option(), spine.WithValidator(engine))
	app.Constructor(
		constructor.Custom(database.NewDB),
		constructor.Repository(&UserRepository{}),
		constructor.Service(&UserService{}),
		constructor.Controller(&UserController{}),
		constructor.Interceptor(&TxInterceptor{}),
	)
	app.InterceptorFor(boot.InterceptorHTTP, (*TxInterceptor)(nil))
	return app, boot.Options{
		Address: ":8080",
		HTTP: &boot.HTTPOptions{
			OpenAPI: boot.OpenAPIOptions{Enabled: true},
		},
		EnableGracefulShutdown: true,
	}, nil
}
```

## 生成契約 {#constructors}

生成メソッドと `constructor.Custom` に渡す関数は `T` または `(T, error)` を返せます。エラーがあれば準備を中止します。可変長引数は使えません。インターフェースは完全一致を優先し、なければ代入可能な候補が一つ必要です。

終了処理は `spine.WithShutdownHook` で登録します。発行元を閉じる前に登録順で実行されます。任意の `Close` は自動実行されません。

```go
spine.WithShutdownHook(func(ctx context.Context, db *bun.DB) error {
	return db.Close()
})
```

## コントローラーとルート {#routes}

```go
func (*UserController) Constructor(service *UserService) *UserController {
	return &UserController{service: service}
}

type CreateUser struct {
	Name string `json:"name"`
}

func (*UserController) RegisterRoutes(r *api.Registry) {
	users := r.Group("/users", api.Tags("Users"))
	users.GET("/:id", func(id input.Path[int64]) httpx.Response[map[string]int64] {
		return httpx.Response[map[string]int64]{Body: map[string]int64{"id": *id}}
	})
	users.POST("/", func(body input.Body[CreateUser]) httpx.Response[CreateUser] {
		return httpx.Response[CreateUser]{Body: *body, Options: httpx.ResponseOptions{Status: 201}}
	})
}
```

Prepare は Controller 役割のインスタンスから RegisterRoutes を収集して固定します。Registry と Group は path, handler, options... の順で GET/POST/PUT/PATCH/DELETE/HEAD/OPTIONS に対応します。同一メソッドで重複する経路は拒否します。app.Route、役割なしのオブジェクト登録、route.WithInterceptors は非推奨の互換 API です。

<span id="event-publishing"></span>

## 実行とリソース {#lifecycle}

```go
type App interface {
	Constructor(...any)
	// Deprecated: use RegisterRoutes.
	Route(string, string, any, ...api.Option)
	Interceptor(...core.Interceptor)
	InterceptorFor(boot.InterceptorScope, ...core.Interceptor)
	WebSocketInterceptor(...core.WebSocketInterceptor)
	WebSocketUpgradeInterceptor(...core.WebSocketUpgradeInterceptor)
	RegisterTransport(core.CustomTransport)
	Validate(boot.Options) error
	Prepare(context.Context, boot.Options) (PreparedApplication, error)
	Run(boot.Options) error
	RunContext(context.Context, boot.Options) error
	Consumers() Registrar
	WebSocket() Registrar
}
type Registrar interface{ Register(string, any) error }
type PreparedApplication interface {
	HTTPAdapter() httpcontract.HTTPAdapter
	Close(context.Context) error
}
```

Validate は生成関数を実行せずに構成を検証します。Prepare は DI、登録収集、必要な外部初期化を実行しますが listener や consumer ループは開始しません。呼び出し側が準備結果を Close します。Run/RunContext は準備、実行、正常終了を管理します。HTTP が nil なら HTTP は無効です。検証器は WithValidator で登録し、任意の DTO メソッドを呼ぶ boot スイッチはありません。

[DI の例](/ja/learn/tutorial/3-dependency-injection) | [プラットフォーム](/ja/learn/getting-started/platforms) | [OpenAPI](/ja/reference/api/openapi)

## HTTP 実行オプション {#boot-options}

boot.Options.Address はリスナーのアドレスで、EnableGracefulShutdown と ShutdownTimeout は終了方針です。HTTP が nil なら HTTP を実行しません。イベントは WithEventAdapter で別に登録します。HTTP の時間とサイズの 0 は既定値を選び、負の MaxBodyBytes だけが本文制限を解除します。

```go
options := boot.Options{
	Address:                ":8080",
	EnableGracefulShutdown: true,
	ShutdownTimeout:        10 * time.Second,
	HTTP: &boot.HTTPOptions{
		GlobalPrefix:         "/api",
		ReadHeaderTimeout:    5 * time.Second,
		ReadTimeout:          30 * time.Second,
		WriteTimeout:         30 * time.Second,
		IdleTimeout:          60 * time.Second,
		MaxHeaderBytes:       1 << 20,
		MaxBodyBytes:         8 << 20,
		MultipartMemoryBytes: 4 << 20,
	},
}
```

| HTTPOptions | Type |
| --- | --- |
| TLS | *tls.Config |
| OpenAPI | boot.OpenAPIOptions |
| GlobalPrefix | string |
| DisableRecover | bool |
| ReadHeaderTimeout / ReadTimeout / WriteTimeout / IdleTimeout | time.Duration |
| MaxHeaderBytes | int |
| MaxBodyBytes / MultipartMemoryBytes | int64 |
| WebSocket | boot.WebSocketOptions |

TLS は証明書を読み込んだ tls.Config を渡し、nil は平文 HTTP です。DisableRecover はプラットフォーム capability に依存します。multipart メモリ予算はリクエスト全体の上限ではありません。制限、WebSocket、転送保護は[セキュリティ設定](/ja/reference/security-configuration)、仕様は [OpenAPI](/ja/reference/api/openapi)を参照してください。

## WebSocket

接続認証は `api.WebSocketUpgradeInterceptors(auth)`、フレームごとの検査は `api.WebSocketInterceptors(limit)` で登録します。

`PreMessage` → `PostMessage` → `BeforeMessageCompletion` → `AfterMessageCompletion`

[Kafka](/ja/reference/examples/msa) / [WebSocket](/ja/reference/examples/websocket) / [BeforeUpgrade](/ja/reference/security-configuration) / [DI](/ja/learn/tutorial/5-database)

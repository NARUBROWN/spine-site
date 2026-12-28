# 代码生成与路由注册

在 `shop` 根目录添加用户查询路由。`g` 是 `generate` 的别名。先预览文件变更。

```sh
spine g resource account/user --dry-run
spine g resource account/user
spine g dto account/create-user --field name:string
```

`resource` 在同一组创建 domain、repository、service 和 controller 并配置 DI。可用 `spine g domain`、`repository`、`service` 或 `controller` 分别生成。DTO 和路由需另加。`g slice` 仅支持 legacy。

## GET /users/:id

在 `src/controller/account/user_controller.go` 已有的 import 中添加这两个包，在文件末尾添加方法。该方法返回路径中的 ID。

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

在另一终端运行 `curl http://localhost:8080/users/42`，应返回 `42`。生成器会更新 `RegisterRoutes`，请勿重复注册。

## 生成前检查

组名需构成有效的 Go 导入路径，可嵌套。Registry 在写文件前拒绝 CONNECT 和 TRACE。标量 Path 参数需匹配路径变量的数量和顺序，Path DTO 可选部分字段。

## WebSocket / Event

在已配置对应平台的应用中执行相应命令，并将生成的未实现错误替换为业务逻辑。

```sh
spine g websocket chat --path /ws/chat --field message:string
spine g consumer order --topic order.created --field order_id:int64
```

WebSocket 需要静态绝对路径和字段。消费者可用其他包导出的字符串常量订阅。CLI 跟随相对 `replace` 解析所选核心的消息类型。

---

[创建与更新项目](/zh-Hans/learn/cli/projects) / [开发服务器与构建](/zh-Hans/learn/cli/build) / [项目检查与排错](/zh-Hans/learn/cli/checks) / [WebSocket](/zh-Hans/reference/examples/websocket) / [Kafka](/zh-Hans/reference/examples/msa)

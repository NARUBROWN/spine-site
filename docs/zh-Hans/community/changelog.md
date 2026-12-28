# 发布说明

当前 API 用法参见 [0.8.0 迁移指南](/zh-Hans/learn/migration/v0.8.0)。下方发布信息与历史记录以各自标签为准。

最新标签和下一目标版本请查看[版本概览](/zh-Hans/community/versions)。

Preview、RC、稳定版的选择与发布流程，请参阅[发布渠道与安装](/zh-Hans/community/release-channels)。

## Spine v0.8.0 / CLI v0.4.7

从 v0.8.0 起，HTTP、WebSocket 帧和升级拦截器无论是全局还是路由级都必须通过 `app.Constructor` 注册。应用时 `&Auth{}` 和 `(*Auth)(nil)` 都只标识类型。容器提供已注册的实例，请通过构造方法传入配置。

用 `spine.WithEventPublishDestinations` 为各适配器指定目标，用 `publish.WithAdapters` 为单次调用选择适配器。目标没有匹配项时返回 `publish.ErrDestinationUnrouted`，适配器名称未知时返回 `publish.ErrUnknownAdapter`。

向 `spine.WithLogger` 传入 `*slog.Logger`。HTTP panic 和未处理的 5xx 会记录为 `ERROR`。关闭时间按阶段分配，请在处理请求和消息时测试关闭流程。

CLI v0.4.7 可扫描挂载根目录并识别 net/http 的 `WithMiddleware`。`check` 和 `verify` 的格式检查会跳过隐藏目录、嵌套模块和当前构建排除的文件。`update --dry-run` 临时构建不写入 Git 信息。

[从 Spine v0.7.6 迁移到 v0.8.0](/zh-Hans/learn/migration/v0.8.0) / [CLI v0.4.7](/zh-Hans/learn/cli/migration)

[Core v0.8.0](https://github.com/NARUBROWN/spine/releases/tag/v0.8.0) / [CLI v0.4.7](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.7)

## Spine v0.7.6 / CLI v0.4.6

HTTP 每个请求使用 `spinectx.Ctx`，WebSocket 每帧使用 `spinectx.WebSocketCtx`，消费者每次投递使用 `spinectx.EventCtx`。后两者实现了 `context.Context`，可直接传给服务。

应用注入的 `publish.Publisher` 的 `Event` 会立即发送并等待所有发布端返回结果。请处理返回的错误。后续响应失败也无法撤销已发送的事件。

CLI v0.4.6 根据已安装的 CLI 标签选择新项目的依赖渠道。正式版使用 `main`，RC 使用 `rc`，Preview 使用 `preview`。可用 `--channel` 覆盖默认值。

[迁移到 0.7.6](/zh-Hans/learn/migration/v0.7.6)

CLI v0.4.5 仅发布 Preview。正式版 v0.4.6 新增 Cloud 认证与部署、React 根目录 `.env` 共享、fasthttp Preview 支持、OpenAPI `--prepare` 和 WebSocket 注册诊断。CI 与发布工具迁移到 Go。

[CLI v0.4.7](/zh-Hans/learn/cli/migration) / [Spine Cloud 认证与部署](/zh-Hans/learn/cli/cloud) / [React CSR 与环境变量](/zh-Hans/learn/cli/frontend) / [导出 API 规范](/zh-Hans/learn/cli/export)

[CLI v0.4.6](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.6) / [v0.4.4 → v0.4.6](https://github.com/NARUBROWN/spine-cli/compare/v0.4.4...v0.4.6)

## Spine v0.7.5 / CLI v0.4.4

Spine `v0.7.5` 使用 `input.Path`、`input.Query`、`input.Header` 和 `input.Body` 声明 HTTP 输入。HTTP、事件和 WebSocket 的处理器与拦截器共用 `spine.Ctx`。

CLI `v0.4.4` 检查输入契约，并在生成的代码和 OpenAPI 中体现该契约。正式依赖通道为新 HTTP 应用选择核心 `v0.7.5` 和 Echo 平台 `v0.2.1`。

如果应用使用已撤回的 Go 模块版本 `v0.7.0`、`v0.7.1` 或 `v0.7.2-preview.1`，请升级到 `v0.7.5`。

- [Spine v0.7.5 发布](https://github.com/NARUBROWN/spine/releases/tag/v0.7.5)
- [CLI v0.4.4 发布](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.4)
- [0.7.5 迁移指南](/zh-Hans/learn/migration/v0.7.5)

## Spine v0.7.1

Spine `v0.7.1` 提供控制器路由、按角色注册构造函数、按来源划分的 HTTP 输入、运行时 OpenAPI 和 HTTP v3。旧输入 API 保持兼容但已弃用，同一处理器不能混用新旧输入。

请参阅 [0.7.5 迁移指南](/zh-Hans/learn/migration/v0.7.5#from-v071)和[运行时 OpenAPI](/zh-Hans/reference/api/openapi)。CLI 版本和应用依赖分别选择。通过 `spine version` 检查 CLI，在 `go.mod` 中确认依赖。以下条目记录各版本的历史情况。

## Preview CLI @preview {#cli-preview-branch}

CLI 可以使用 `@preview` 安装。应用依赖通过 `spine new --channel preview`、`rc` 或 `main` 单独选择。Preview 渠道从所选依赖的移动 `@preview` 分支解析版本。保留应用源码、`go.mod` 和 `go.sum` 以便重现。

```bash
go install github.com/NARUBROWN/spine-cli/cmd/spine@preview
spine version
```

## Spine v0.6.5 / CLI v0.4.2

HTTP、WebSocket、事件和 DTO 验证的公共契约统一到 `contract/`。通过 `spine.New(...)` 选择独立平台；Kafka/RabbitMQ boot 选项已删除。CLI 0.4.2 生成实现选择和 v0.6.5 配方。

[选择平台与 DTO 验证](/zh-Hans/learn/getting-started/platforms)

## Spine v0.6.0

Spine v0.6.0 的公开 API 和运行时提供以下功能。

- 分离 HTTP 契约与 Echo 实现，通过 `spine-echo-platform` 创建 HTTP 应用
- CLI `v0.4.0` 的默认 `new` 完成平台安装、静态契约检查和构建

- 包含 `BeforeResponse` 的四阶段拦截器，以及在发送前完成准备的 HTTP 响应
- 无需连接网络即可检查配置，并返回结构化 `boot.ConfigError` 的 `App.Validate`
- 使用 `InterceptorFor` 指定 HTTP 和 WebSocket 拦截器的适用范围
- Kafka 的 TLS 和消费者重试配置、ACK/NACK 失败后重建读取器，以及安全关闭
- RabbitMQ 的加密连接、持久消息发布确认、prefetch、失败策略和 DLX
- WebSocket 的同源检查、受信任代理配置、连接数限制和升级前认证
- 严格验证携带凭据的 CORS 请求和 Cookie 配置
- 启动时的就绪检查，以及按规定顺序关闭
- 安全的 DI 单例解析、路由器回退处理和参数转换

生产环境的默认值和限制请参阅[安全配置](/zh-Hans/reference/security-configuration)。

## Spine CLI v0.4.1

官方安装路径为 `github.com/NARUBROWN/spine-cli/cmd/spine`，调用命令为 `spine`。此补丁新增既有应用迁移指南，以及离线契约检查所需的模块缓存准备步骤；CLI v0.4.0 的命令和生成行为保持不变。

- [CLI v0.4.1 发布说明](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.1)
- [既有应用迁移指南](https://github.com/NARUBROWN/spine-cli/blob/v0.4.1/migration/v0.4.0.md)

## Spine CLI v0.4.0

CLI v0.4.0 支持 Spine v0.6.0、Echo 平台 v0.1.0 和 HTTP 适配器 v2 契约。

- [安装 CLI](/zh-Hans/learn/getting-started/installation)
- [创建第一个应用](/zh-Hans/learn/getting-started/first-app)

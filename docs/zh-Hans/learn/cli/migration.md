# 从 CLI v0.4.6 升级到 v0.4.7

CLI v0.4.7 可扫描挂载根目录并识别 net/http 的 `WithMiddleware`。`check` 和 `verify` 的格式检查会跳过隐藏目录、嵌套模块和当前构建排除的文件。`update --dry-run` 临时构建不写入 Git 信息。

[从 Spine v0.7.6 迁移到 v0.8.0](/zh-Hans/learn/migration/v0.8.0)

在项目中运行 `spine update --dry-run` 查看依赖变化。确认后运行 `spine update` 应用更改。

```sh
go install github.com/NARUBROWN/spine-cli/cmd/spine@v0.4.7
spine version
spine update --dry-run
```

[`spine update` / 创建与更新项目](/zh-Hans/learn/cli/projects)

## 源码兼容性

保留原有 `go.mod` 和 `go.sum`。使用新核心时，legacy 布局也会生成 `constructor.Controller` 和 `RegisterRoutes`。重新生成前请迁移同一控制器的旧工厂注册。

核心 v0.8.0 的 WebSocket 生成器使用 `r.WS`、`input.Message[T]` 和 `ws.Sender`。消费者声明 `spine.EventCtx`。生成结果取决于所选核心源码。

## Kafka / RabbitMQ / NATS {#destinations}

只有所选平台的配置类型包含 `PublishDestinations` 才生成目标环境变量。下例使用 Kafka 默认注册名。正式版 Kafka v0.2.0 继续使用 `Publish` 和 `Consume`。

```dotenv
SPINE_KAFKA_PUBLISH_DESTINATIONS=order.created,order.cancelled
```

支持此功能的版本在列表为空时仅消费。`a,,b` 等空项会导致配置错误。请在生成的 `internal/application/platform_config.go` 中检查前缀和行为。

## 验证与回退

执行 `spine contract check` 和 `spine verify`，再实测请求和消息。重装旧 CLI 不会恢复应用文件，需从 Git 历史恢复。

---

[Spine v0.8.0](/zh-Hans/learn/migration/v0.8.0) / [创建与更新项目](/zh-Hans/learn/cli/projects) / [项目检查与排错](/zh-Hans/learn/cli/checks) / [导出 API 规范](/zh-Hans/learn/cli/export)

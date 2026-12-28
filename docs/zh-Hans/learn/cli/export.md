# 导出 API 规范

在 `spine.toml` 所在目录执行。先审查静态规范，再与运行时结果对比，检查控制器路由和验证器设置。

## OpenAPI

```sh
spine contract export --format openapi --source static --output static.json
spine contract export --format openapi --source runtime --prepare --output runtime.json
```

默认 `static` 只读取源码，区分 JSON、XML、表单、multipart 和字符串响应的 `text/plain`。自定义 XML 解码器和条件必填规则需结合运行时结果检查。

`runtime` 执行 `BuildApplication`。遇到 `controller routes are not collected` 时加上 `--prepare`。CLI 准备应用、收集 Registry 路由后关闭应用。不会启动监听器，但可能执行构造函数并连接外部资源。

在 `shop` 的两个文件中检查 `paths` 是否包含 `/health` 和 `/users/{id}`。

## AsyncAPI

事件应用仅支持静态导出 AsyncAPI。`--prepare` 仅用于运行时 OpenAPI。

```sh
spine contract export --format asyncapi --output asyncapi.json
```

---

[代码生成与路由注册](/zh-Hans/learn/cli/generate) / [OpenAPI](/zh-Hans/reference/api/openapi)

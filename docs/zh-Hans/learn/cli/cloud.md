# Spine Cloud 认证与部署

这是 CLI v0.4.7 的实验功能。部署会创建或更新应用，成功后输出公开 URL。部署前请确认项目与账号。

## 1. 登录

```sh
spine cloud auth login
spine cloud auth status
```

在浏览器中批准一次性代码。CLI 将会话保存在系统凭据存储中并按需刷新。无会话时部署会启动登录流程。

## 2. 准备构建

在 `spine.toml` 所在目录运行 `spine verify`。CLI 以 `CGO_ENABLED=0` 构建 Linux ARM64 静态可执行文件。Echo 或 net/http 配有前端时请先安装 npm 依赖。含嵌入资源在内上限为 32 MiB。

官方部署 API 可能收到可执行文件、SHA-256 校验值、请求 ID 以及由网卡硬件地址计算的哈希标识。使用 React 时请检查根目录 `.env` 中的公开值。

## 3. 部署与状态检查

```sh
spine deploy
```

默认从模块路径末段生成名称，查找或创建应用。如需指定现有应用，请改用 `spine deploy --app <app-id>`。可通过 `--api <https-origin>` 或 `SPINE_CLOUD_API_URL` 指定部署 API。

保留请求 ID。提交后每两秒查询一次，最多两分钟。超时后查看控制台。提交结果不明时使用相同的 `--request-id <uuid>` 重试。按提示处理名称冲突、配额或资源不足。

运行 `spine cloud auth logout` 撤销当前会话。

---

[React CSR 与环境变量](/zh-Hans/learn/cli/frontend) / [项目检查与排错](/zh-Hans/learn/cli/checks)

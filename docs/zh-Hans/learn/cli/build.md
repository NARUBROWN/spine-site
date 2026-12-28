# 开发服务器与构建

在 `shop` 根目录启动开发服务器。CLI 监视更改，重新构建并重启应用。

```sh
spine dev
```

在另一终端用 `curl http://localhost:8080/health` 检查，按 Ctrl+C 停止。使用 `spine run` 以生产模式运行，不监视文件。

## 测试与可执行文件

`spine test` 运行 Go 测试。`spine check` 还检查格式并执行 vet。部署前用 `spine verify` 加入静态契约检查。

```sh
spine verify
spine build
./bin/shop
```

示例适用于 Linux 和 macOS。`spine build` 生成本地可执行文件。部署到 Cloud 需另用部署命令。

---

[创建与更新项目](/zh-Hans/learn/cli/projects) / [项目检查与排错](/zh-Hans/learn/cli/checks) / [React CSR 与环境变量](/zh-Hans/learn/cli/frontend) / [Spine Cloud 认证与部署](/zh-Hans/learn/cli/cloud)

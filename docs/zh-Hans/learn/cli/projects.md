# 创建与更新项目

使用 CLI v0.4.7 创建 `shop` 并发送 HTTP 请求验证。需要 Go 1.25.5 或更高版本，并将 Go 二进制目录加入 PATH。

```sh
go install github.com/NARUBROWN/spine-cli/cmd/spine@v0.4.7
spine version
spine new shop --module example.com/shop --channel main --no-interactive
cd shop
spine dev
```

在另一终端运行 `curl http://localhost:8080/health`，应返回 `{"status":"ok"}`。按 Ctrl+C 停止服务。

## 渠道与布局

新项目使用 `layered-v1`。未指定 layout 的旧项目采用 legacy 规则。可用 `--interactive` 选择平台，或配合 `--no-interactive` 直接指定。

正式版默认使用 `main`，RC 使用 `rc`，Preview 和本地开发构建使用 `preview`。`--channel` 优先。查看 `spine.toml` 中的渠道和 `go.mod` 中的实际版本。

## 更新依赖

```sh
spine update --dry-run
spine update
go list -m github.com/NARUBROWN/spine
spine verify
```

先检查计划再应用。`update` 保留渠道并更新 `go.mod` 和 `go.sum`，CLI 和源码保持不变。旧版 `platform-contracts-preview` 缺少 `dependency_channel` 时使用 preview。

## fasthttp (Preview) {#fasthttp}

```sh
spine new fast-test --module example.com/fast-test --platform fasthttp --channel preview --no-interactive --dry-run
```

在单独的目录中运行。实验性 fasthttp 需要 Go 1.26 以上，也可以在向导中选择。不支持 WebSocket 升级和前端静态服务集成。`--dry-run` 验证临时项目，移除此选项后创建应用。

---

[代码生成与路由注册](/zh-Hans/learn/cli/generate) / [版本概览](/zh-Hans/community/versions) / [从 CLI v0.4.6 升级到 v0.4.7](/zh-Hans/learn/cli/migration)

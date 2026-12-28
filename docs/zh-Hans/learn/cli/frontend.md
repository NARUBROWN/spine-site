# React CSR 与环境变量

为 Echo 应用添加 React 前端。安装 Go、Node.js 和 npm 后在新目录开始。

```sh
spine new portal --module example.com/portal --frontend react --channel main --no-interactive --skip-install
cd portal
npm --prefix frontend install
go mod tidy
```

`--skip-install` 跳过安装和构建。使用 `--frontend-root web` 时也要修改 npm 路径。默认输出目录为 `bin/frontend`，API 前缀为 `/api`。

## .env

::: warning

根目录 `.env` 中的值可能进入浏览器包。只放可公开的值。数据库密码、私钥和令牌应保存在服务器专用配置中。
:::

在 `spine.toml` 同级的 `.env` 中加入以下内容。

```dotenv
API_URL=/api
```

在 `frontend/src/main.tsx` 的导入语句后添加以下代码。

```ts
console.log(import.meta.env.API_URL)
```

运行 `spine dev`，在 `http://localhost:8080/` 的浏览器控制台查看 `/api`。创建、修改或删除文件会触发重新构建，刷新页面即可查看变化。

## Build

仅读取根文件声明的名称，同名进程变量优先。无需前缀。值是字符串，缺失键为 `undefined`。忽略 `frontend/.env` 和 `.env.*`。服务端配置由应用管理。

`spine run`、`spine build` 和 `spine deploy` 使用构建时的值，修改后请重新构建。

---

[安全配置](/zh-Hans/reference/security-configuration) / [Spine Cloud 认证与部署](/zh-Hans/learn/cli/cloud)

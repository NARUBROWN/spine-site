# React CSR and environment variables

Add a React frontend to an Echo app. Start in a fresh directory with Go, Node.js and npm installed.

```sh
spine new portal --module example.com/portal --frontend react --channel main --no-interactive --skip-install
cd portal
npm --prefix frontend install
go mod tidy
```

`--skip-install` skips dependency installation and the build. If you choose `--frontend-root web`, use web in the npm command too. The default output is `bin/frontend` and the API prefix is `/api`.

## .env

::: warning

Values declared in the root `.env` can reach the browser bundle. Include only public values. Keep database passwords, private keys and tokens in server-only configuration.
:::

Add this line to `.env` next to `spine.toml`.

```dotenv
API_URL=/api
```

Insert this below the imports in `frontend/src/main.tsx`.

```ts
console.log(import.meta.env.API_URL)
```

Run `spine dev` and look for `/api` in the browser console at `http://localhost:8080/`. Creating, editing or deleting the file triggers a rebuild. Refresh the page to see the change.

## Build

Only names declared in the root file are read. Matching process variables take precedence. No prefix is required. Values are strings and missing keys are `undefined`. The builder ignores `frontend/.env` and `.env.*`. The app manages server configuration.

`spine run`, `spine build` and `spine deploy` capture values at build time. Rebuild after changing them.

---

[Security configuration](/en/reference/security-configuration) / [Sign in and deploy to Spine Cloud](/en/learn/cli/cloud)

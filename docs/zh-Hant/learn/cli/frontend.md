# React CSR 與環境變數

為 Echo 應用程式加入 React 前端。安裝 Go、Node.js 和 npm 後在新目錄開始。

```sh
spine new portal --module example.com/portal --frontend react --channel main --no-interactive --skip-install
cd portal
npm --prefix frontend install
go mod tidy
```

`--skip-install` 跳過安裝和建置。使用 `--frontend-root web` 時也要修改 npm 路徑。預設輸出目錄為 `bin/frontend`，API 前綴為 `/api`。

## .env

::: warning

根目錄 `.env` 中的值可能納入瀏覽器套件。僅放可公開的值。資料庫密碼、私密金鑰和權杖應保存在伺服器專用設定中。
:::

在 `spine.toml` 同層的 `.env` 中加入以下內容。

```dotenv
API_URL=/api
```

在 `frontend/src/main.tsx` 的匯入陳述式後加入以下程式碼。

```ts
console.log(import.meta.env.API_URL)
```

執行 `spine dev`，在 `http://localhost:8080/` 的瀏覽器主控台查看 `/api`。建立、修改或刪除檔案會觸發重新建置，重新整理頁面即可查看變更。

## Build

僅讀取根檔案宣告的名稱，同名程序變數優先。無需前綴。值是字串，缺少的鍵為 `undefined`。忽略 `frontend/.env` 和 `.env.*`。伺服器設定由應用程式管理。

`spine run`、`spine build` 和 `spine deploy` 使用建置時的值，修改後請重新建置。

---

[安全性設定](/zh-Hant/reference/security-configuration) / [Spine Cloud 驗證與部署](/zh-Hant/learn/cli/cloud)

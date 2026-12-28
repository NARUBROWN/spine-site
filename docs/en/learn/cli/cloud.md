# Sign in and deploy to Spine Cloud

This feature is experimental in CLI v0.4.7. Deployment creates or updates an app and prints a public URL on success. Check your project and account before deploying.

## 1. Sign in

```sh
spine cloud auth login
spine cloud auth status
```

Approve the one-time code in your browser. The CLI stores the session in the system credential store and refreshes it as needed. Deploying without a session starts sign-in.

## 2. Prepare the build

Run `spine verify` beside `spine.toml`. The CLI builds a static Linux ARM64 executable with `CGO_ENABLED=0`. For a frontend on Echo or net/http, install npm dependencies first. The 32 MiB limit includes embedded assets.

The official deployment API can receive the binary, SHA-256 checksum, request ID and hashed identifiers derived from network adapter hardware addresses. With React, review the public values in the root `.env`.

## 3. Deploy and check status

```sh
spine deploy
```

By default the CLI derives a name from the last module path segment and finds or creates the app. To target an existing app, use `spine deploy --app <app-id>` instead. Select a deployment API with `--api <https-origin>` or `SPINE_CLOUD_API_URL`.

Save the request ID. After submission the CLI polls every two seconds for up to two minutes. Check the dashboard on timeout. If submission is uncertain, retry with the same `--request-id <uuid>`. Follow the service message for name conflicts, quotas or resource limits.

Run `spine cloud auth logout` to revoke the current session.

---

[React CSR and environment variables](/en/learn/cli/frontend) / [Check and troubleshoot a project](/en/learn/cli/checks)

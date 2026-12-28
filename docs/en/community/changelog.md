# Release notes

For current API usage, see the [0.8.0 migration guide](/en/learn/migration/v0.8.0). Publication details and past release records below refer to their individual tags.

See the [version catalog](/en/community/versions) for the latest tags and next target versions.

See [Release channels and installation](/en/community/release-channels) to choose Preview, RC, or stable and understand the publication process.

## Spine v0.8.0 / CLI v0.4.7

`v0.8.0` requires registration through `app.Constructor` for every global and route interceptor, including HTTP, WebSocket frames and upgrades. At the point of use, both `&Auth{}` and `(*Auth)(nil)` identify a type. The container supplies the registered instance and ignores marker fields. Pass configuration through the constructor.

Use `spine.WithEventPublishDestinations` to map destinations to an adapter or `publish.WithAdapters` to select adapters for one call. An unmatched destination returns `publish.ErrDestinationUnrouted`. An unknown adapter name returns `publish.ErrUnknownAdapter`.

Pass a `*slog.Logger` to `spine.WithLogger`. HTTP panics and unhandled 5xx errors produce `ERROR` records. Shutdown now divides the deadline across phases. Test shutdown with requests and messages in flight.

CLI v0.4.7 scans mounted project roots and recognizes net/http `WithMiddleware`. Formatting in `check` and `verify` skips hidden directories, nested modules and files excluded from the current build. Temporary builds for `update --dry-run` omit VCS stamping.

[Migrate from Spine v0.7.6 to v0.8.0](/en/learn/migration/v0.8.0) / [CLI v0.4.7](/en/learn/cli/migration)

[Core v0.8.0](https://github.com/NARUBROWN/spine/releases/tag/v0.8.0) / [CLI v0.4.7](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.7)

## Spine v0.7.6 / CLI v0.4.6

HTTP provides a `spinectx.Ctx` per request. WebSocket supplies a `spinectx.WebSocketCtx` per frame and consumers receive a `spinectx.EventCtx` per delivery. Both message contexts implement `context.Context` and can be passed directly to services.

The injected `publish.Publisher` sends immediately. Its `Event` method waits for all publishers. Handle the returned error. A later response failure cannot undo a confirmed send.

With CLI v0.4.6, new apps follow the installed CLI tag. Stable defaults to `main`, RC to `rc` and Preview to `preview`. Override the default with `--channel`.

[Migrate to 0.7.6](/en/learn/migration/v0.7.6)

CLI v0.4.5 shipped as Preview only. Stable v0.4.6 adds Cloud sign-in and deployment, root `.env` sharing for React, fasthttp Preview support, OpenAPI `--prepare` and WebSocket registration diagnostics. CI and release tooling moved to Go.

[CLI v0.4.7](/en/learn/cli/migration) / [Sign in and deploy to Spine Cloud](/en/learn/cli/cloud) / [React CSR and environment variables](/en/learn/cli/frontend) / [Export API specifications](/en/learn/cli/export)

[CLI v0.4.6](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.6) / [v0.4.4 → v0.4.6](https://github.com/NARUBROWN/spine-cli/compare/v0.4.4...v0.4.6)

## Spine v0.7.5 / CLI v0.4.4

Spine `v0.7.5` declares HTTP inputs with `input.Path`, `input.Query`, `input.Header`, and `input.Body`. HTTP, event, and WebSocket handlers and interceptors use a shared `spine.Ctx`.

CLI `v0.4.4` checks the input contract and uses it in generated code and OpenAPI. The stable dependency channel selects core `v0.7.5` and Echo platform `v0.2.1` for new HTTP apps.

Upgrade to `v0.7.5` if your app uses the retracted Go module versions `v0.7.0`, `v0.7.1`, or `v0.7.2-preview.1`.

- [Spine v0.7.5 release](https://github.com/NARUBROWN/spine/releases/tag/v0.7.5)
- [CLI v0.4.4 release](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.4)
- [0.7.5 migration guide](/en/learn/migration/v0.7.5)

## Spine v0.7.1

Spine `v0.7.1` provides controller routes, constructor roles, source-specific HTTP inputs, runtime OpenAPI, and HTTP v3. Legacy input APIs remain compatible but are deprecated and cannot be mixed with new inputs in one handler.

See the [0.7.5 migration guide](/en/learn/migration/v0.7.5#from-v071) and [runtime OpenAPI](/en/reference/api/openapi). Select the CLI version separately from app dependencies. Check the installed CLI with `spine version` and resolved dependencies in `go.mod`. The entries below record the named historical versions.

## Preview CLI @preview {#cli-preview-branch}

Install the CLI with `@preview` if desired. Choose application dependencies independently with `spine new --channel preview`, `rc`, or `main`. The Preview channel resolves the selected dependencies from moving `@preview` branches. Keep app source, `go.mod`, and `go.sum` for reproducibility.

```bash
go install github.com/NARUBROWN/spine-cli/cmd/spine@preview
spine version
```

## Spine v0.6.5 / CLI v0.4.2

Public HTTP, WebSocket, event, and DTO validation contracts now live under `contract/`. Select independent platforms through `spine.New(...)`; Kafka/RabbitMQ boot options were removed. CLI 0.4.2 generates implementation selections and the v0.6.5 recipe.

[Select platforms and DTO validation](/en/learn/getting-started/platforms)

## Spine v0.6.0

The public API and runtime in Spine v0.6.0 provide the following features.

- Separate the HTTP contract from Echo and create HTTP apps through `spine-echo-platform`
- CLI `v0.4.0` installs the platform, checks the static contract, and builds the app through default `new`

- Four interceptor stages, including `BeforeResponse`, and HTTP responses prepared before transmission
- `App.Validate`, which checks configuration without connecting to the network and returns a structured `boot.ConfigError`
- HTTP and WebSocket interceptor scoping with `InterceptorFor`
- Kafka TLS and consumer retry settings, reader recreation after ACK/NACK failures, and safe shutdown
- RabbitMQ encrypted connections, persistent message publisher confirms, prefetch, failure policies, and DLX
- WebSocket same-origin checks, trusted proxy settings, connection limits, and authentication before upgrade
- Strict validation of credentialed CORS requests and cookie settings
- Readiness checks during boot and shutdown in a defined order
- Safe DI singleton resolution, router fallback handling, and argument conversion

See [Security configuration](/en/reference/security-configuration) for production defaults and constraints.

## Spine CLI v0.4.1

The official installation path is `github.com/NARUBROWN/spine-cli/cmd/spine`, and the executable command is `spine`. This patch adds an existing-app migration guide and module cache preparation for offline contract inspection while preserving CLI v0.4.0 commands and generation behavior.

- [CLI v0.4.1 release](https://github.com/NARUBROWN/spine-cli/releases/tag/v0.4.1)
- [Existing-app migration guide](https://github.com/NARUBROWN/spine-cli/blob/v0.4.1/migration/v0.4.0.md)

## Spine CLI v0.4.0

CLI v0.4.0 supports Spine v0.6.0, Echo platform v0.1.0, and the HTTP adapter v2 contract.

- [Install the CLI](/en/learn/getting-started/installation)
- [Build your first app](/en/learn/getting-started/first-app)

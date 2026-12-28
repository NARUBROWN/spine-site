# Check and troubleshoot a project

Check the environment, route registration and contracts from the project root. The default HTTP app includes `/health`.

```sh
spine doctor
spine inspect
spine explain http GET /health
spine contract check
spine verify
```

Use `inspect` for project structure and `explain` to locate a handler and its registration. `contract check` runs static analysis. `verify` adds gofmt, go vet and Go tests. Check live databases and brokers separately.

CLI v0.4.7 scans mounted project roots and recognizes net/http `WithMiddleware`. Formatting in `check` and `verify` skips hidden directories, nested modules and files excluded from the current build. Temporary builds for `update --dry-run` omit VCS stamping.

If `Validate` or `Prepare` reports `INTERCEPTOR_UNREGISTERED`, register the missing type. For `INTERCEPTOR_DEPENDENCIES_INVALID`, check the providers for its constructor arguments.

## Resolve diagnostics

For `HTTP_INPUT_CONTRACT_INVALID`, check input wrappers and DTO tags. The CLI resolves external aliases, embedded pointers and generic inputs, then checks XML path collisions and form fields. Bind Authorization and Cookie as single values.

For `HTTP_RETURN_UNSUPPORTED`, return at most one HTTP response with an optional error. Check that the body of `httpx.Response[T]` can be serialized.

For `EVENT_PUBLISHER_RESERVED` or `WEBSOCKET_SENDER_RESERVED`, remove custom providers and inject the app’s `publish.Publisher` and `ws.Sender`. Static inspection recognizes `(T, error)` and type aliases. Adapter detection does not execute `WithShutdownHook` callbacks.

## WebSocket / Event

For `CONSUMER_PARAMETER_UNSUPPORTED`, declare `spine.EventCtx` in the consumer. Use `spine.Ctx` for HTTP and `spine.WebSocketCtx` or `context.Context` for WebSocket.

```sh
spine contract probe
```

If you see `registration parity complete: false` and `unobserved WebSocket callbacks`, test the paths in the warning with real messages. The public registration API cannot observe `r.WS` callbacks.

---

[Generate code and register routes](/en/learn/cli/generate) / [Export API specifications](/en/learn/cli/export) / [WebSocket](/en/reference/examples/websocket) / [AI agents and automation](/en/learn/cli/agents)

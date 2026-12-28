# AI agents and automation

Read the installed CLI’s capabilities and project configuration as JSON before reviewing a change plan.

```sh
spine capabilities --json
spine schema --json
spine context --json
spine inspect --json
```

Read stability and limits from `capabilities`, arguments and effects from `schema`, agent context from `context` and project analysis from `inspect`. Check the exit code and `ok` before reading `result`.

## Review a change plan

```sh
spine g domain product --field name:string --dry-run --json
```

Review `result.changes` and `result.diff`. Replace the placeholder below with `result.base_hash` from the same plan. If the hash changes, review a fresh plan.

```sh
spine g domain product --field name:string --if-match "<base_hash>" --json
spine contract check --json
spine verify
```

## WebSocket JSON

```sh
spine contract probe --json
```

`WEBSOCKET_RUNTIME_REGISTRATION_UNOBSERVABLE` means the public registration API cannot expose an `r.WS` callback. Even with `ok=true`, if `registration_parity_complete=false`, connect to the paths in `unobserved_websockets` and test both directions.

---

[Generate code and register routes](/en/learn/cli/generate) / [Check and troubleshoot a project](/en/learn/cli/checks)

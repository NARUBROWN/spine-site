# Export API specifications

Run in the directory containing `spine.toml`. Review the static document first, then compare it with runtime output to check controller routes and validator configuration.

## OpenAPI

```sh
spine contract export --format openapi --source static --output static.json
spine contract export --format openapi --source runtime --prepare --output runtime.json
```

The default `static` mode reads source without running the app. It distinguishes JSON, XML, forms, multipart and `text/plain` string responses. Check runtime output for custom XML decoders and conditional requirements.

`runtime` executes `BuildApplication`. If you see `controller routes are not collected`, add `--prepare`. The CLI prepares the app, collects Registry routes and closes it. No listener starts, but constructors and external initialization can run.

In both files from the `shop` example, check `paths` for `/health` and `/users/{id}`.

## AsyncAPI

Event apps support static AsyncAPI export only. `--prepare` requires runtime OpenAPI.

```sh
spine contract export --format asyncapi --output asyncapi.json
```

---

[Generate code and register routes](/en/learn/cli/generate) / [OpenAPI](/en/reference/api/openapi)

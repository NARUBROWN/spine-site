# Create and update projects

Create `shop` with CLI v0.4.7 and check it with an HTTP request. Use Go 1.25.5 or later and add the Go binary directory to PATH.

```sh
go install github.com/NARUBROWN/spine-cli/cmd/spine@v0.4.7
spine version
spine new shop --module example.com/shop --channel main --no-interactive
cd shop
spine dev
```

In a second terminal, run `curl http://localhost:8080/health`. Expect `{"status":"ok"}`. Stop the server with Ctrl+C.

## Channels and layouts

New projects use `layered-v1`. Projects without a layout use legacy rules. Choose providers with `--interactive` or specify them with `--no-interactive`.

Stable CLI tags default to `main`, RC tags to `rc`, and Preview or local development builds to `preview`. Override with `--channel`. Check the channel in `spine.toml` and resolved versions in `go.mod`.

## Update dependencies

```sh
spine update --dry-run
spine update
go list -m github.com/NARUBROWN/spine
spine verify
```

Review the plan before applying it. `update` keeps the project channel and updates `go.mod` and `go.sum`. The CLI and app source stay unchanged. Older `platform-contracts-preview` projects without `dependency_channel` use preview.

## fasthttp (Preview) {#fasthttp}

```sh
spine new fast-test --module example.com/fast-test --platform fasthttp --channel preview --no-interactive --dry-run
```

Run in a separate workspace. The experimental fasthttp adapter requires Go 1.26 or later and appears in the wizard. It supports neither WebSocket upgrades nor integrated frontend serving. `--dry-run` checks a temporary project. Remove it to create the app.

---

[Generate code and register routes](/en/learn/cli/generate) / [Versions](/en/community/versions) / [Upgrade CLI v0.4.6 to v0.4.7](/en/learn/cli/migration)

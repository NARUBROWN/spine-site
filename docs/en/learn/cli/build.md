# Development server and builds

Use the development server while editing the `shop` project. The CLI watches for changes, rebuilds and restarts the app.

```sh
spine dev
```

Check `curl http://localhost:8080/health` in another terminal, then stop the server with Ctrl+C. Use `spine run` for production mode without file watching.

## Tests and executable

`spine test` runs Go tests. `spine check` also checks formatting and runs vet. Use `spine verify` before deployment to include static contract checks.

```sh
spine verify
spine build
./bin/shop
```

The example uses Linux or macOS. `spine build` produces a local binary. Cloud deployment is a separate command.

---

[Create and update projects](/en/learn/cli/projects) / [Check and troubleshoot a project](/en/learn/cli/checks) / [React CSR and environment variables](/en/learn/cli/frontend) / [Sign in and deploy to Spine Cloud](/en/learn/cli/cloud)

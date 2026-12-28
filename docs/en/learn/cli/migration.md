# Upgrade CLI v0.4.6 to v0.4.7

CLI v0.4.7 scans mounted project roots and recognizes net/http `WithMiddleware`. Formatting in `check` and `verify` skips hidden directories, nested modules and files excluded from the current build. Temporary builds for `update --dry-run` omit VCS stamping.

[Migrate from Spine v0.7.6 to v0.8.0](/en/learn/migration/v0.8.0)

Run `spine update --dry-run` in the project to review dependency changes. Run `spine update` to apply them.

```sh
go install github.com/NARUBROWN/spine-cli/cmd/spine@v0.4.7
spine version
spine update --dry-run
```

[`spine update` / Create and update projects](/en/learn/cli/projects)

## Source compatibility

Keep the original `go.mod` and `go.sum`. With a current core, even legacy projects generate `constructor.Controller` and `RegisterRoutes`. Migrate an existing factory registration for the same controller before regenerating.

With core v0.8.0 the WebSocket generator uses `r.WS`, `input.Message[T]` and `ws.Sender`. Declare `spine.EventCtx` for consumers. Generated signatures depend on the selected core source.

## Kafka / RabbitMQ / NATS {#destinations}

The CLI generates a destination variable only when the selected platform config exposes `PublishDestinations`. This example uses the default Kafka registration name. Keep the existing `Publish` and `Consume` flags for stable Kafka v0.2.0.

```dotenv
SPINE_KAFKA_PUBLISH_DESTINATIONS=order.created,order.cancelled
```

On supported versions an empty list selects consumption only. Empty entries such as `a,,b` cause a configuration error. Check the prefix and behavior in the generated `internal/application/platform_config.go`.

## Verify and roll back

Run `spine contract check` and `spine verify`, then exercise real requests and messages. Reinstalling the earlier CLI leaves project files in place. Restore the app from its saved Git revision.

---

[Spine v0.8.0](/en/learn/migration/v0.8.0) / [Create and update projects](/en/learn/cli/projects) / [Check and troubleshoot a project](/en/learn/cli/checks) / [Export API specifications](/en/learn/cli/export)

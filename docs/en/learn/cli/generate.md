# Generate code and register routes

Add a user lookup route from the `shop` root. `g` is short for `generate`. Preview the file changes first.

```sh
spine g resource account/user --dry-run
spine g resource account/user
spine g dto account/create-user --field name:string
```

`resource` creates a domain, repository, service and controller in one group and wires the dependencies. You can also generate each role using `spine g domain`, `repository`, `service` or `controller`. Add DTOs and routes separately. `g slice` requires legacy.

## GET /users/:id

In `src/controller/account/user_controller.go`, add these packages to the existing import block and append the method. It echoes the ID from the path.

```go
import (
    "github.com/NARUBROWN/spine/pkg/httpx"
    "github.com/NARUBROWN/spine/pkg/input"
)

func (c *UserController) Get(id input.Path[int64]) httpx.Response[int64] {
    return httpx.Response[int64]{Body: *id}
}
```

```sh
gofmt -w src/controller/account/user_controller.go
spine g route get-user --method GET --path /users/:id --handler src/controller/account:UserController.Get
spine verify
spine dev
```

Run `curl http://localhost:8080/users/42` in another terminal and expect `42`. The generator updates `RegisterRoutes`. Register the route only once.

## Preflight checks

Groups must form a valid Go import path. Nested groups are supported. Registry routes reject CONNECT and TRACE before writing files. Match scalar Path arguments to route keys in order and count. Path DTOs may select a subset.

## WebSocket / Event

Run each command in an app configured for that platform. Replace the generated handler’s unimplemented error with your logic.

```sh
spine g websocket chat --path /ws/chat --field message:string
spine g consumer order --topic order.created --field order_id:int64
```

WebSocket requires an absolute static path and a field. Consumers can subscribe using a string constant imported from another package. The CLI follows relative `replace` directives to check the selected core’s message types.

---

[Create and update projects](/en/learn/cli/projects) / [Development server and builds](/en/learn/cli/build) / [Check and troubleshoot a project](/en/learn/cli/checks) / [WebSocket](/en/reference/examples/websocket) / [Kafka](/en/reference/examples/msa)

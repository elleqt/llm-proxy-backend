# Backend development

Use the Go version in [`go.mod`](../go.mod). The full test suite needs Docker for PostgreSQL containers. For a local process, set `LLMPROXY_DATABASE_URL`, `LLMPROXY_CREDENTIALS_KEY`, and either `LLMPROXY_PUBLIC_API_URL` or `LLMPROXY_WEB_ADDR=off`. Point the runtime and auth directories to writable paths. For the whole stack, use the [Compose source-build override](deployment.md#build-from-source).

| Command | Purpose |
| --- | --- |
| `make build` | Build Go packages. |
| `make test` | Run all Go tests with the race detector. |
| `go test ./test/e2e/... -race` | Exercise listeners and gateway behavior in full-process tests. |
| `make generate` | Refresh application mocks and types generated from OpenAPI. |
| `go vet ./...`, `make lint` | Run static checks. |
| `scripts/check-readme-compose.sh` | Check that the README's inline example matches the minimal Compose file byte for byte. |

The [OpenAPI document](../api/openapi.yaml) is the source of truth for the browser API. When it changes, regenerate the backend types and sync the contract in the frontend repository. The Go service wiring lives in [boot](../internal/boot/boot.go), HTTP routing in [the web router](../internal/iface/http/router.go), and LLM API enforcement in [the policy gate](../internal/infra/gateway/policy_gate.go).

See [repository conventions](../AGENTS.md), [CI](../.github/workflows/ci.yml) and [releasing](../RELEASING.md). The project is [MIT licensed](../LICENSE). Use the [security policy](../SECURITY.md) for private vulnerability reports. Use of subscription accounts is subject to the vendor's terms.

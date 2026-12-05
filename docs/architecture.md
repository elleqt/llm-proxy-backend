# Architecture

The Go backend embeds CLIProxyAPI and runs three listeners in one process. The [frontend](https://github.com/elleqt/llm-proxy-frontend) serves the browser app and proxies its API calls. PostgreSQL holds user accounts, token and session records, usage, settings and encrypted vendor credentials.

| Listener | Clients and authentication | Default |
| --- | --- | --- |
| LLM gateway | Client tools send the key issued by llm-proxy. The policy gate checks the route and model before forwarding. | `:8080` |
| Web API | Frontend nginx forwards `/api/*`. Signed-in endpoints use the browser session cookie. | `127.0.0.1:8081` |
| Metrics | Prometheus scrapes `/metrics` over a private network. | `127.0.0.1:9090` |

The gateway can run without the web listener by setting `LLMPROXY_WEB_ADDR=off`. See [environment variables](configuration.md) and [network layout](deployment.md).

## Request lifecycle

1. The gateway classifies the route, resolves the key and loads the owner's policy. Model requests must pass the model allow-list and any effective spend limits. Listing requests are filtered to the caller's permitted models.
2. CLIProxyAPI routes allowed requests to a vendor account. The customer-facing model name can be an alias, and several accounts can serve it.
3. The usage sink receives the upstream usage record, attributes it to the caller and serving provider, estimates cost and writes usage to PostgreSQL. [Metrics](metrics.md) provide aggregate views of requests, usage and quota observations.

The web API uses local or OIDC sign-in and separates ordinary session access from administrator access. The [OpenAPI document](../api/openapi.yaml) describes this browser-facing API. The [gateway route table](../internal/infra/gateway/routes.go) describes the separate LLM API.

On startup the backend validates environment settings and applies database migrations before serving. On shutdown it stops accepting requests, drains the gateway and flushes queued usage within the configured shutdown grace. See [startup and shutdown wiring](../internal/boot/boot.go).

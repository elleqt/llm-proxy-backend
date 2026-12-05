# Environment variables

Set these on the backend process or in the backend service's `environment` in Compose. The Go process reads its environment. In Compose, `.env` can supply interpolation values when the Compose file references them.

## Database, listeners and runtime

| Variable | Process default | Purpose |
| --- | --- | --- |
| `LLMPROXY_DATABASE_URL` | Required | PostgreSQL connection URL. |
| `PGPASSWORD` | Unset by the backend | Password for the PostgreSQL driver when it is omitted from the URL. Match the database user's password. |
| `LLMPROXY_CREDENTIALS_KEY` | Required | Vendor credential encryption key, at least 32 bytes. Keep it with deployment secrets. |
| `LLMPROXY_LISTEN_ADDR` | `:8080` | LLM API listen address. |
| `LLMPROXY_WEB_ADDR` | `127.0.0.1:8081` | Browser API address. Use `off` to disable it. |
| `LLMPROXY_METRICS_ADDR` | `127.0.0.1:9090` | Private Prometheus listener. |
| `LLMPROXY_PUBLIC_API_URL` | Required with the web API | Absolute HTTP(S) base URL clients use for LLM requests. |
| `LLMPROXY_RUNTIME_DIR` | `/var/lib/llmproxy/runtime` | Working directory passed to CLIProxyAPI. |
| `LLMPROXY_AUTH_DIR` | `/var/lib/llmproxy/auths` | Temporary vendor OAuth handoff directory. |
| `LLMPROXY_LOG_FORMAT` | `text` | Structured text or `json` process logs. |
| `MANAGEMENT_PASSWORD` | Unset | Leave unset. A non-blank value prevents startup. |

## Users and sessions

| Variable | Process default | Purpose |
| --- | --- | --- |
| `LLMPROXY_BOOTSTRAP_ADMIN_EMAIL` | Unset | Creates a local administrator when none exists. The shipped Compose files use `admin@example.com`. |
| `LLMPROXY_PASSWORD_HASH_CONCURRENCY` | CPU count | Concurrent password hashing limit. |
| `LLMPROXY_LOCAL_LOGIN` | `true` | Enable password sign-in. |
| `LLMPROXY_COOKIE_SECURE` | `true` | Send cookies only over HTTPS. The local Compose examples set this to `false`. |
| `LLMPROXY_SESSION_KEY` | Required for OIDC with the web API | At least 32 bytes to protect the OIDC sign-in challenge cookie. |

## OIDC

| Variable | Process default | Purpose |
| --- | --- | --- |
| `LLMPROXY_OIDC_ISSUER` | Unset | Setting an issuer enables OIDC configuration. |
| `LLMPROXY_OIDC_CLIENT_ID` | Required with issuer | OIDC client identifier. |
| `LLMPROXY_OIDC_CLIENT_SECRET` | Required with issuer | Confidential client secret. |
| `LLMPROXY_OIDC_REDIRECT_URL` | Required with issuer | Absolute callback URL on the public web origin. |
| `LLMPROXY_OIDC_REQUIRED_GROUP` | Unset | Require a specific identity-provider group. |
| `LLMPROXY_OIDC_ALLOW_SIGNUP` | `false` | Create regular accounts on first federated sign-in. |
| `LLMPROXY_OIDC_DEFAULT_POLICY` | Unset | Comma-separated starting rules for sign-ups without group mapping. |
| `LLMPROXY_OIDC_GROUP_POLICY` | Unset | Group-to-rule mapping, with entries separated by semicolons. |
| `LLMPROXY_OIDC_GROUPS_CLAIM` | `groups` | ID token claim that contains group names. |
| `LLMPROXY_OIDC_DISPLAY_NAME` | Unset | Identity-provider name in the sign-in button. |

## Catalogues

| Variable | Process default | Purpose |
| --- | --- | --- |
| `LLMPROXY_MODEL_CATALOG_UPDATES` | `on` | Use `off` to select the built-in model catalogue. |
| `LLMPROXY_PRICES_CATALOG_URL` | oh-my-pi model catalogue | Use an HTTP(S) catalogue URL or `off` for manual prices only. |
| `LLMPROXY_PRICES_CATALOG_INTERVAL` | `6h` | Price refresh interval, at least `5m` when enabled. |

CLIProxyAPI checks the Grok CLI version at npm and the Antigravity Hub release manifest at startup and periodically, including when model catalogue updates are off. These version checks use the configured outbound proxy when present and fall back to built-in or cached versions when a fetch fails. See [gateway settings](gateway-settings.md).

The [configuration loader](../internal/config/config.go) defines defaults and validation. The [full Compose file](../docker-compose.yml) shows settings for its networks and containers. Set `POSTGRES_USER`, `POSTGRES_DB` and `POSTGRES_PASSWORD` on PostgreSQL, and `BACKEND_ORIGIN` and `REAL_IP_FROM` on the frontend where appropriate.

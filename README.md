# llm-proxy

llm-proxy is a self-hosted gateway for teams that share Claude and ChatGPT subscriptions or OpenAI-compatible APIs. Each user issues and revokes their own API keys and can see their usage. Administrators manage provider accounts, model access and spending from the [web interface](https://github.com/elleqt/llm-proxy-frontend). The gateway also exposes Prometheus metrics.

### Per-user spend limits

Administrators can set default limits for everyone and override or disable them for individual users. Several windows can apply at once, for example $10 per 2 hours and $30 per 24 hours. Limits use estimated request cost. Once any window is exhausted, new requests are blocked until it resets. Users can see how much of each limit they have used and when it resets.

### Sign-in with an identity provider (OIDC)

Users can sign in with a local password or an OpenID Connect provider such as Keycloak or Entra ID. To enable OIDC, register a confidential client with the authorization code flow and set its redirect URI to `https://<web-host>/api/auth/oidc/callback`. In the backend environment, set the issuer, client ID, client secret, redirect URL and session key using the variables below.

You can require a group, allow account creation on first sign-in and map identity-provider groups to model access rules. The backend reads groups from the ID token and reapplies group policies at each sign-in. Set `LLMPROXY_LOCAL_LOGIN=false` for OIDC-only sign-in.

## Screenshots

| | |
|---|---|
| ![Sign-in page](https://raw.githubusercontent.com/elleqt/llm-proxy-frontend/main/docs/screenshots/login.png)<br>Sign-in: local password and/or identity provider | ![Cabinet](https://raw.githubusercontent.com/elleqt/llm-proxy-frontend/main/docs/screenshots/cabinet.png)<br>Cabinet: your keys, usage and spend limits |
| ![Connect page](https://raw.githubusercontent.com/elleqt/llm-proxy-frontend/main/docs/screenshots/connect.png)<br>Connect: client setup with your key filled in | ![Admin: users](https://raw.githubusercontent.com/elleqt/llm-proxy-frontend/main/docs/screenshots/admin-users.png)<br>Admin: users and service accounts |
| ![Admin: one user](https://raw.githubusercontent.com/elleqt/llm-proxy-frontend/main/docs/screenshots/admin-user.png)<br>Admin: one user's access rules, spend limits, keys and activity | ![Admin: providers](https://raw.githubusercontent.com/elleqt/llm-proxy-frontend/main/docs/screenshots/admin-providers.png)<br>Admin: vendor accounts and quota |
| ![Admin: settings](https://raw.githubusercontent.com/elleqt/llm-proxy-frontend/main/docs/screenshots/admin-settings.png)<br>Admin: gateway settings, default spend limits, what users see, prices | ![Cabinet, light theme](https://raw.githubusercontent.com/elleqt/llm-proxy-frontend/main/docs/screenshots/cabinet-light.png)<br>Cabinet in the light theme |

## Documentation

- [Getting started](docs/getting-started.md) · [Client setup](docs/clients.md) · [Architecture](docs/architecture.md)
- [Accounts and keys](docs/accounts.md) · [OIDC](docs/oidc.md) · [Spend limits](docs/spend-limits.md)
- [Providers](docs/providers.md) · [Routing](docs/routing.md) · [Gateway settings](docs/gateway-settings.md)
- [Usage and pricing](docs/usage-and-pricing.md) · [Metrics](docs/metrics.md)
- [Deployment](docs/deployment.md) · [Configuration](docs/configuration.md) · [Security](docs/security.md) · [Upgrades](docs/upgrades.md) · [Development](docs/development.md)

## Docker Compose

<!-- readme-sync: docker-compose.minimal.yml -->
```yaml
# llm-proxy, minimal version: only what the stack needs to start and to sign in
# over plain http. docker-compose.yml has every setting, with comments.
services:
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: llmproxy
      # CHANGE ME: the same value as PGPASSWORD below. Postgres takes it only on its
      # first start, with an empty volume.
      POSTGRES_PASSWORD: change-me-db-password
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "llmproxy"]
      interval: 5s
      timeout: 3s
      retries: 10

  backend:
    # Keep one version for both images.
    image: yoonaowo/llm-proxy-backend:0.8.11
    environment:
      LLMPROXY_DATABASE_URL: postgres://llmproxy@postgres:5432/llmproxy?sslmode=disable
      # CHANGE ME: the same value as POSTGRES_PASSWORD above.
      PGPASSWORD: change-me-db-password
      # CHANGE ME (openssl rand -hex 32), best before adding vendor accounts: the
      # placeholder works but is public, and the backend warns while it is set. The key
      # encrypts the vendor accounts in the database; changing or losing it means
      # signing them in again.
      LLMPROXY_CREDENTIALS_KEY: change-me-credentials-key-at-least-32-bytes
      LLMPROXY_WEB_ADDR: ":8081"
      LLMPROXY_PUBLIC_API_URL: http://localhost:8080
      LLMPROXY_COOKIE_SECURE: "false"
      LLMPROXY_BOOTSTRAP_ADMIN_EMAIL: admin@example.com
    ports:
      - "8080:8080"
    depends_on:
      postgres:
        condition: service_healthy

  frontend:
    image: yoonaowo/llm-proxy-frontend:0.8.11
    ports:
      - "8081:8080"

volumes:
  pgdata:
```

Save as `docker-compose.yml`, replace both database password placeholders with the same value and generate the credentials key with `openssl rand -hex 32`. Run `docker compose up -d` and open <http://localhost:8081>. The backend logs the initial admin password. See [the full Compose file](docker-compose.yml) for deployment settings.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `POSTGRES_USER`, `POSTGRES_DB`, `POSTGRES_PASSWORD` | Postgres user, database and password |
| `PGPASSWORD` | Backend database password, matching `POSTGRES_PASSWORD` |
| `LLMPROXY_DATABASE_URL` | Required Postgres connection URL |
| `LLMPROXY_CREDENTIALS_KEY` | Required vendor credential encryption key (at least 32 bytes) |
| `LLMPROXY_LISTEN_ADDR`, `LLMPROXY_WEB_ADDR`, `LLMPROXY_METRICS_ADDR` | Gateway, web API and metrics bind addresses. Set the web address to `off` to disable the web API |
| `LLMPROXY_PUBLIC_API_URL` | Client-facing gateway URL, required when the web API is enabled |
| `LLMPROXY_RUNTIME_DIR`, `LLMPROXY_AUTH_DIR` | CLIProxyAPI working directory and vendor sign-in scratch directory |
| `LLMPROXY_LOCAL_LOGIN`, `LLMPROXY_COOKIE_SECURE` | Enable password sign-in and secure cookies (both default to `true`) |
| `LLMPROXY_BOOTSTRAP_ADMIN_EMAIL` | Initial admin email |
| `LLMPROXY_PASSWORD_HASH_CONCURRENCY`, `LLMPROXY_LOG_FORMAT` | Password hashing concurrency and log format (`text` or `json`) |
| `LLMPROXY_OIDC_ISSUER` | OIDC issuer URL. Setting it enables OIDC |
| `LLMPROXY_OIDC_CLIENT_ID`, `LLMPROXY_OIDC_CLIENT_SECRET`, `LLMPROXY_OIDC_REDIRECT_URL`, `LLMPROXY_SESSION_KEY` | Required with OIDC. Use `/api/auth/oidc/callback` for the callback path and at least 32 bytes for the session key |
| `LLMPROXY_OIDC_REQUIRED_GROUP`, `LLMPROXY_OIDC_ALLOW_SIGNUP` | Required group and automatic account creation |
| `LLMPROXY_OIDC_DEFAULT_POLICY`, `LLMPROXY_OIDC_GROUP_POLICY`, `LLMPROXY_OIDC_GROUPS_CLAIM`, `LLMPROXY_OIDC_DISPLAY_NAME` | Default and group access rules, groups claim and sign-in button label |
| `LLMPROXY_MODEL_CATALOG_UPDATES` | Automatic model catalog updates (`on` or `off`) |
| `LLMPROXY_PRICES_CATALOG_URL`, `LLMPROXY_PRICES_CATALOG_INTERVAL` | Price catalog URL (`off` for manual prices) and refresh interval (default `6h`) |
| `BACKEND_ORIGIN`, `REAL_IP_FROM` | [Frontend container settings](https://github.com/elleqt/llm-proxy-frontend#environment-variables) |
| `MANAGEMENT_PASSWORD` | Keep unset for the backend to start |

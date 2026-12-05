# llm-proxy

Self-hosted gateway for sharing Claude and ChatGPT subscriptions and OpenAI-compatible APIs through personal API keys, with per-user model access and spend limits.

## Docker Compose

```yaml
services:
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: llmproxy
      POSTGRES_PASSWORD: change-me-db-password
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "llmproxy"]
      interval: 5s
      timeout: 3s
      retries: 10
  backend:
    image: yoonaowo/llm-proxy-backend:0.8.11
    environment:
      LLMPROXY_DATABASE_URL: postgres://llmproxy@postgres:5432/llmproxy?sslmode=disable
      PGPASSWORD: change-me-db-password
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

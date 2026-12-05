# Production deployment

Use the [full Compose file](../docker-compose.yml). Choose a web hostname for browsers and an API hostname for LLM clients. Terminate TLS at your reverse proxy.

| Public address | Route to |
| --- | --- |
| `https://llm.example.com` | Frontend nginx, host port 8081 in Compose |
| `https://llm-api.example.com` | LLM gateway, host port 8080 in Compose |

If the reverse proxy runs on the Docker host, bind the published ports to loopback, for example `127.0.0.1:8081:8080` for the frontend and `127.0.0.1:8080:8080` for the gateway. If the proxy is on a Docker network, route to the services on that network and publish only the proxy as appropriate. Disable response buffering on the gateway proxy route and allow enough time for streaming responses. Set request size and header timeouts at the edge.

- Set `LLMPROXY_PUBLIC_API_URL` to the public API origin and `LLMPROXY_COOKIE_SECURE=true` when the browser uses HTTPS.
- Keep the backend web listener private to frontend nginx. The backend uses the web request's `X-Real-IP` for rate limits and audit. Configure frontend `REAL_IP_FROM` with only the proxies authorized to set `X-Forwarded-For`.
- Keep PostgreSQL and metrics private. In the full Compose stack attach your scraper to the project's `metrics` network and use `http://backend-metrics:9090/metrics`. The minimal stack leaves metrics on backend loopback.
- If you use OIDC, register the callback on the **web** hostname. See [OIDC setup](oidc.md).

## Database and credentials

Use a unique database password and set the matching `PGPASSWORD` for the backend. PostgreSQL only reads the initialization password when its data directory is empty. To change it on an existing installation, change the role password in PostgreSQL first and update both Compose values before restarting.

Back up PostgreSQL and keep the deployment settings and `LLMPROXY_CREDENTIALS_KEY` in a separate secret store. The database holds vendor OAuth credentials and compatible API keys and headers encrypted with that key. Restore the original key alongside a database backup before starting the backend. A different key with existing encrypted rows can prevent the gateway from starting. If the original key is lost, the credentials cannot be recovered. Restore a backup with a matching key or arrange to remove the unreadable vendor accounts and add them again.

The following command creates a portable database dump with the standard PostgreSQL service and account names.

```sh
docker compose exec -T postgres pg_dump -U llmproxy -d llmproxy -Fc > llmproxy.dump
```

Keep the dump private and verify restoration against a separate database before relying on it. It contains user records, usage and audit data.

## Build from source

Clone both repositories side by side as `backend/` and `frontend/`. Run the following command from `backend/`.

```sh
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

The [build override](../docker-compose.build.yml) resolves the frontend from `../frontend`, uses local image names, and works with either base Compose file. Reuse the same `-f` arguments for maintenance commands. For published images and upgrades, see [releases and upgrades](upgrades.md).

Implementation references are the [network bindings](../docker-compose.yml), [boot sequence](../internal/boot/boot.go) and [credential sealer](../internal/domain/credentials/sealer.go).

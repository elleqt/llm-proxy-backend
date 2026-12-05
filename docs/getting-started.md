# Getting started

Use Docker with Compose v2. The stack runs PostgreSQL, the gateway and the web interface. The published images support amd64 and arm64.

1. Copy [`docker-compose.minimal.yml`](../docker-compose.minimal.yml) to `docker-compose.yml` in your deployment directory. Use the [full Compose file](../docker-compose.yml) for separate web, database and metrics networks.
2. Before starting, replace both database password placeholders with the same random value (for example, generate it with `openssl rand -hex 24`). Generate a separate `LLMPROXY_CREDENTIALS_KEY` with `openssl rand -hex 32`.
3. Run `docker compose up -d`. Use `docker compose ps` to check the services and `docker compose logs backend` for startup errors.
4. Open <http://localhost:8081>. The backend logs the initial password for the address in `LLMPROXY_BOOTSTRAP_ADMIN_EMAIL`. Sign in and change that password. See [account recovery](accounts.md#recover-a-local-account) if the password is unavailable.
5. In **Admin → Providers**, [add a subscription or OpenAI-compatible provider](providers.md). In **Admin → Users**, open your own account and grant it model access, for example `claude:*` if you added Claude. New administrators start with an empty model policy.
6. In the **Cabinet**, issue a key and copy it while the dialog is open. Set `LLMPROXY_API_KEY` to that key in your shell and run the command below. See [client setup](clients.md) for other clients.

```sh
curl http://localhost:8080/v1/models -H "Authorization: Bearer ${LLMPROXY_API_KEY}"
```

An empty list calls for checking provider availability, the key owner's access rules and, when spend limits apply, the model's pricing. See [spend limits](spend-limits.md).

The local example uses plain HTTP. For a shared deployment, see [TLS, proxies and backups](deployment.md).

Implementation references are the [minimal Compose file](../docker-compose.minimal.yml) and [bootstrap service](../internal/app/bootstrap.go).

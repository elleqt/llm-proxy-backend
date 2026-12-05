# Images and upgrades

Use the same exact release tag for [the backend image](https://hub.docker.com/r/yoonaowo/llm-proxy-backend/tags) and [the frontend image](https://hub.docker.com/r/yoonaowo/llm-proxy-frontend/tags). Both publish amd64 and arm64 builds. Release tags are `X.Y.Z`, with moving `X.Y`, `latest` and major tags from 1.0 onward. Builds from `main` use `edge` and `sha-<short-commit>`.

1. Review the [release notes](https://github.com/elleqt/llm-proxy-backend/releases) for all releases you are crossing and [back up PostgreSQL](deployment.md#database-and-credentials). Keep the existing credentials key.
2. Update both image tags in your Compose file.
3. Run `docker compose pull && docker compose up -d`. Check `docker compose ps` and `docker compose logs backend` for migration or startup failures. Smoke-test sign-in and a model call with an existing key.

Migrations run on startup. Reverting image tags leaves the migrated database in place. Plan database restoration as part of rollback when the older version cannot read the new schema.

## Compatibility notes

- **Pre-0.2.0 credentials volume.** The current schema expects older installations to have imported vendor credential files into PostgreSQL. Upgrade a pre-0.2.0 deployment through 0.2.0 first, start it with a credentials key and confirm the import before upgrading again. Keep the old volume until the imported credentials and backups are verified. See the [migration guard](../internal/infra/postgres/migrations/0005_drop_credentials_import_marker.sql).
- **Gateway YAML.** The settings editor accepts the legacy layout described in [gateway settings](gateway-settings.md). Remove obsolete keys such as `codex.identity-confuse` and operator-owned keys such as `request-log`, `save-cooldown-status` and `error-logs-max-files` from persisted settings before upgrading across releases that removed them. The backend validates persisted YAML during startup.
- **Reasoning effort.** Review [compatible provider reasoning levels](providers.md#reasoning-levels) if a client starts receiving HTTP 400 for an explicit unsupported effort after an SDK upgrade. The embedded SDK version is pinned in [`go.mod`](../go.mod).

Build and tag details are in [CI](../.github/workflows/ci.yml) and [RELEASING.md](../RELEASING.md).

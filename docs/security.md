# Security and data handling

## Credentials and sessions

Key secrets are exposed once on issuance. The database stores a display prefix and a SHA-256 hash of each `sk-` secret. Revocation and account blocking are checked on subsequent requests. Password hashes use Argon2id. Browser sessions are server-side and use an HttpOnly, SameSite=Lax cookie with Secure enabled by default.

Password sign-in has both per-client rate limiting and per-email throttling. Five failed password attempts in the current window lock that email for 15 minutes. A successful password sign-in clears the attempt count. OIDC has its own sign-in flow and is independent of the password lockout.

Vendor OAuth credentials, compatible API keys and saved custom headers are encrypted in PostgreSQL with AES-256-GCM. The encryption key is derived from `LLMPROXY_CREDENTIALS_KEY` and each encrypted record is bound to the account ID. Protect both the database backup and the key. See [backup and recovery](deployment.md#database-and-credentials).

## Request boundaries and logging

The web API and Prometheus listener belong on private networks. The LLM gateway denies unclassified routes and checks the owner and requested model before proxying. It also caps request sizes and limits the share of the in-flight body budget an account can consume. The upstream management API is disabled, and a non-blank `MANAGEMENT_PASSWORD` prevents startup.

The usage ledger records request attribution, token counts, timing and status rather than prompt or response bodies. The audit log records administrative and authentication events. Upstream debug and request logs are disabled by the gateway. Restrict access to process output because the initial bootstrap password is written there once. Vendor sign-in can briefly use a temporary credential handoff file before sealing the credentials in the database.

See the [token implementation](../internal/domain/credentials/token.go), [credential sealer](../internal/domain/credentials/sealer.go), [sign-in throttle](../internal/app/auth/throttle.go), [boot configuration](../internal/boot/boot.go), [cookie settings](../internal/iface/http/auth.go) and [route enforcement](../internal/infra/gateway/policy_gate.go). Use the [security policy](../SECURITY.md) for private vulnerability reports.

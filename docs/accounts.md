# Accounts, API keys and model access

## First administrator

Set `LLMPROXY_BOOTSTRAP_ADMIN_EMAIL` in Compose. While there is no administrator, startup creates the local administrator and writes a temporary password to the backend's output. A blocked administrator still counts. An existing regular account with that email is never promoted automatically. The application default for the email is empty, while the shipped Compose examples set `admin@example.com`.

```sh
docker compose logs backend | grep -A1 'account:'
```

The bootstrap password has no time limit. Temporary passwords issued later by an administrator or the recovery command last 72 hours. Temporary-password sessions require a password change before opening the cabinet. A normal web session lasts 12 hours from sign-in.

## People and service accounts

Use **Admin → Users** to create a person with a temporary local password or an [OIDC invitation](oidc.md). A service account is for automation and has no web sign-in. Issue and revoke its keys from its admin page. An administrator can create or promote other administrators, and cannot block or demote themselves.

The key secret is shown once when issued and stored as a hash. Each account can hold up to 50 non-revoked keys. A key uses its owner's current model policy and spend limits. Revocation affects the individual key, while blocking the account prevents use of all its keys and ends its sessions. Review recent requests and audit entries on the account page.

## Model policies

In the user editor, enter allow rules in the form `<provider>:<model-glob>`. An empty list grants no access, including for administrators.

| Rule | Grants |
| --- | --- |
| `chatgpt:*` | All currently available models under the ChatGPT policy name |
| `claude:claude-sonnet-*` | Claude models whose IDs begin with `claude-sonnet-` |
| `local:llama3:70b` | One literal model ID under a provider named `local` |
| `*:example-model` | The named model on all providers |

Matching is case-insensitive. `*` matches any sequence and `?` one character. Globs match the full model ID, including any prefix, and can match slashes and colons. A shared alias requires access on every provider serving it. Review the model preview before saving. For federation-managed accounts, group rules come from [OIDC](oidc.md).

## Recover a local account

```sh
docker compose exec backend gateway reset-password admin@example.com
```

The command prints a 72-hour password once. It ends the user's sessions, clears their local login lockout and leaves API keys active. Recovery requires a migrated database. Use `gateway reset-password --unblock admin@example.com` only for a blocked administrator when no other administrator is active. For a regular blocked account, an administrator must unblock it in the UI. Re-enable local sign-in before trying the new password if your deployment uses OIDC only.

See the implementations for [bootstrap](../internal/app/bootstrap.go), [recovery](../internal/app/recovery/recovery.go), [tokens](../internal/app/tokens/tokens.go), [policy matching](../internal/domain/access/policy.go) and [sessions](../internal/app/auth/auth.go).

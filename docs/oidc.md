# OpenID Connect sign-in

Register a confidential client with your identity provider, using the authorization code flow. The backend requests `openid email profile` and uses PKCE. The redirect URI must point to the frontend's public address, for example `https://llm.example.com/api/auth/oidc/callback`. For the local Compose stack use `http://localhost:8081/api/auth/oidc/callback`.

Add the following settings to the backend service and recreate it with `docker compose up -d`.

```yaml
LLMPROXY_OIDC_ISSUER: https://idp.example.com/realms/example
LLMPROXY_OIDC_CLIENT_ID: llm-proxy
LLMPROXY_OIDC_CLIENT_SECRET: <client secret>
LLMPROXY_OIDC_REDIRECT_URL: https://llm.example.com/api/auth/oidc/callback
LLMPROXY_SESSION_KEY: <output of openssl rand -base64 48>
```

The session key must be at least 32 bytes and protects the browser's OIDC challenge cookie. Use HTTPS with secure cookies for a shared deployment. The sign-in button uses the optional `LLMPROXY_OIDC_DISPLAY_NAME`.

## Onboarding and model policies

- **Invitations.** Create an invited account or renew an invitation in **Admin → Users**. The invitation expires after 72 hours. The provider must report a verified matching email to redeem it. The resulting identity is linked by issuer and subject. A matching email alone does not link an existing account.
- **Automatic sign-up.** Set `LLMPROXY_OIDC_ALLOW_SIGNUP=true` to let a new identity create a regular user account. Existing account emails cannot be claimed through automatic sign-up. Use `LLMPROXY_OIDC_DEFAULT_POLICY` for starting model rules when group mapping is absent.
- **Required group.** Set `LLMPROXY_OIDC_REQUIRED_GROUP` to require an exact group name. Have the identity provider include a string array in the ID token under `groups`, or set `LLMPROXY_OIDC_GROUPS_CLAIM` to the appropriate claim name.
- **Group mapping.** Set `LLMPROXY_OIDC_GROUP_POLICY` to entries like `/llm-users=chatgpt:*;/llm-admins=claude:*,chatgpt:*`. Model access is the union of matching rules, updated at each federated sign-in. A user with no mapped groups receives an empty model policy. Group mapping leaves the application's administrator role under local administration.

Group changes take effect at the next sign-in. Block an account in the admin panel when immediate revocation is needed. After verifying federated administrator access, you can set `LLMPROXY_LOCAL_LOGIN=false` for OIDC-only sign-in. Set it back to `true` and recreate the backend if you need local recovery.

See the [environment reference](configuration.md#oidc), [identity provider adapter](../internal/infra/oidc/provider.go) and [sign-in service](../internal/app/auth/oidc.go).

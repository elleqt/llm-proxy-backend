# Account routing and failover

For accounts serving the same model, the **Usage role** control in **Admin → Providers** sets their preference. CLIProxyAPI selects among available accounts. It uses higher priorities first for new sessions and applies the configured routing strategy among accounts of equal priority.

| Role | Priority |
| --- | ---: |
| Preferred | 1 |
| Normal | 0 |
| Reserve | -1 |

Use **Custom priority** in the account editor for a signed 32-bit priority outside these presets. The assignment is persisted per account and changes apply live. A disabled or cooling-down account is subject to upstream availability rules.

**Sticky sessions** in **Admin → Settings** is enabled if the document omits `routing.session-affinity`. Existing sessions can keep their available account when priorities change. If an account becomes unavailable, failover can move the session. Set the switch off or set `routing.session-affinity: false` to disable this behavior.

## Example: OpenCode Go with an official API fallback

1. Create a [compatible provider](providers.md#openai-compatible-providers) with the vendor's **Go subscription** OpenAI-compatible endpoint and its key. Set it to **Preferred**. In advanced headers, add `x-opencode-session` with value `$CPA-SESSION-ID` when required by the vendor.
2. Create a second provider for the official DeepSeek API, with its own base URL and key. Set it to **Reserve**.
3. Add the corresponding model IDs from each vendor and give them the same client-facing alias. Keep their pricing and access rules under their respective provider names.
4. Use a user with access to that alias on both providers. Check request activity for the provider that actually responded. An HTTP success alone does not establish that the call was billed under the subscription.

## Outbound proxies

An account can inherit the gateway's outbound proxy, force a direct connection, or supply a proxy of its own. The proxy setting in the vendor account governs outbound vendor connections. The gateway-level `proxy-url` is managed in [gateway settings](gateway-settings.md). Discovery follows its requested proxy override, the saved provider proxy, then the global proxy.

Implementation references are [priority persistence](../internal/infra/gateway/priority.go), [proxy selection](../internal/infra/gateway/proxy.go), and [settings defaults](../internal/app/settings/settings.go).

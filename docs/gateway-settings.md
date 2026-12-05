# Gateway settings

Open **Admin → Settings** to edit the running gateway settings. Fields mode exposes the outbound proxy URL, request retry count and maximum retry interval in seconds. YAML mode edits the persisted CLIProxyAPI document. Check a change to preview the server-validated diff, then apply it. Successful updates affect the running gateway and are loaded again on startup.

Use CLIProxyAPI's legacy layout accepted by the gateway. The settings editor validates known fields, rejects unsupported keys and redacts secrets from the preview diff. This example sets two retries and enables sticky sessions.

```yaml
request-retry: 2
max-retry-interval: 15
routing:
  session-affinity: true
```

Listeners, TLS, management access, API keys, provider credentials and model catalogue sources are owned by the deployment or separate workflows. Configure listeners via [environment variables](configuration.md), credentials in [Providers](providers.md), and permissions and keys under [Accounts](accounts.md). The settings editor rejects gateway-owned keys. See the [parser and owned-field list](../internal/app/settings/settings.go) before copying examples from upstream documentation.

## Immediate settings

- **Sticky sessions** writes `routing.session-affinity` and saves independently of the Fields/YAML editor. Explicit `false` survives restart. See [account routing](routing.md).
- **Show costs to users** controls whether the browser API includes money amounts for users. Administrators retain access to costs. See [pricing](usage-and-pricing.md).
- **Mask unknown upstream errors** defaults to on. It replaces unclassified upstream 5xx diagnostics with a generic message, preserving status and retry metadata. Recognized failures, successful responses and active streams keep their behavior. The preference is saved separately from YAML. Disable it for controlled debugging when upstream details are needed.

See [configuration storage and validation](../internal/app/settings/settings.go), [display preferences](../internal/app/display/display.go) and [upstream error handling](../internal/infra/gateway/upstream_errors.go).

# Provider accounts

Open **Admin → Providers → Add provider**. The account list shows status, usage role and any quota windows reported by the vendor. Disabling an account keeps its credentials for re-enabling later. Removing it deletes the stored credentials and requires onboarding it again.

## Claude and ChatGPT subscriptions

1. Select the vendor and generate a sign-in link.
2. Open it in your browser and authenticate with the vendor account you intend to share.
3. Copy the full final callback URL from the address bar and paste it into the wizard. A failed page load at the vendor's localhost callback is expected because the gateway does not run a callback listener in your browser's environment.
4. Finish the sign-in within five minutes. Treat the link and callback as secrets.

The policy names are `claude` and `chatgpt`. You can add multiple accounts per vendor. Use [routing roles](routing.md) to choose which accounts receive traffic first. The backend encrypts vendor OAuth credentials in PostgreSQL.

## OpenAI-compatible providers

Use the **OpenAI-compatible** form for a hosted API, gateway or local service that speaks the OpenAI API.

- Set a unique provider name for model access rules and a base URL such as `https://api.example.com/v1`. Built-in provider names are reserved. The name is fixed after creation.
- Add the vendor's API key in the dedicated field when required. An edit that leaves the saved key unchanged retains it. Changing the base URL requires an explicit replacement or removal of saved credentials.
- **Discover models** performs `GET <base URL>/models` with the selected proxy and credentials, and previews potential conflicts. Select models and save, or enter model IDs manually. A saved model list stays in effect until edited.
- Use an alias to change the model ID clients see, or a prefix to namespace the provider as `prefix/model`. Shared aliases need [access on every provider](accounts.md#model-policies).
- Advanced custom headers are stored encrypted. The editor shows names only. Keep the saved header map, replace it in full, or clear it. A base URL change requires an explicit decision about stored headers as well as the API key. Use the dedicated key field for authorization.

Discovery can reach private endpoints but rejects link-local destinations and cross-host redirects. For headers that depend on the caller's conversation, use manual model entry if discovery cannot authenticate. Header values can use upstream expansion such as `$CPA-SESSION-ID` for conversation identity. See the [discovery code](../internal/infra/gateway/compat.go) and [header handling](../internal/infra/gateway/compat_headers.go).

### Reasoning levels

**Reasoning levels** declares the model's capabilities to CLIProxyAPI. The client selects the actual effort with `reasoning_effort`. Use a custom list only for levels the vendor accepts. Without a custom list the gateway supplies defaults that include `max`. Discovery returns model IDs and conflicts, so it leaves capabilities for the administrator to configure.

An explicit unsupported effort in an OpenAI-compatible request can produce HTTP 400 before reaching the vendor. Different protocols follow the SDK's translation rules. Declaring a level does not configure a vendor-side feature or give the SDK a numeric budget for a new level.

See [vendor sign-in](../internal/infra/gateway/login/login.go), the [compatible-provider service](../internal/app/providers/compat.go), the [credential store](../internal/infra/gateway/credential_store.go) and the [embedded SDK version](../go.mod).

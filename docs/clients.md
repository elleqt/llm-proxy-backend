# Connecting clients

Use a key issued in the **Cabinet** and the public gateway origin shown on **Connect**. The application derives that origin from `LLMPROXY_PUBLIC_API_URL`. The examples below assume you have already set `LLMPROXY_API_KEY` to your own key.

| Client or protocol | Base address | Authentication |
| --- | --- | --- |
| OpenAI-compatible SDK | `https://llm-api.example.com/v1` | Use the llm-proxy key as the SDK API key |
| Claude Code | `https://llm-api.example.com` | Set `ANTHROPIC_AUTH_TOKEN` to the key and `ANTHROPIC_BASE_URL` to the gateway origin |
| omp with Anthropic or Codex | The gateway origin for Anthropic, and `https://llm-api.example.com/backend-api` for Codex | Use the `providers` snippet from **Connect** |
| HTTP Codex backend | `https://llm-api.example.com/backend-api` | Use the key for `POST /codex/responses` under that base |

```sh
curl https://llm-api.example.com/v1/models \
  -H "Authorization: Bearer ${LLMPROXY_API_KEY}"
```

Use a model ID from that response when calling `/v1/chat/completions`, `/v1/responses`, or the route your client expects. The [route table](../internal/infra/gateway/routes.go) lists additional supported model routes. Upstream capabilities still depend on the serving provider, model and protocol. The gateway refuses WebSocket relays, realtime sessions, `/v1/decisions` and the upstream management API.

| Symptom | Check |
| --- | --- |
| `401` | The request is using an active llm-proxy key whose owner can access the gateway. |
| `403` | The owner has access to the named model on all serving providers. If a spend limit applies, each provider also needs a price for it. |
| `404` | The requested path and method are in the gateway's route table. The frontend and the LLM gateway use different addresses. |
| `429` | Check whether the response is an exhausted [spend window](spend-limits.md) or an upstream failure. For an llm-proxy spend limit, wait until the window resets. |

See [model policies](accounts.md#model-policies), [rule enforcement](../internal/infra/gateway/policy_gate.go) and the [frontend's snippet generator](https://github.com/elleqt/llm-proxy-frontend/blob/main/src/pages/connect/snippets.ts).

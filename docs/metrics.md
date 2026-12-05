# Prometheus metrics

Scrape `GET /metrics` on the dedicated listener. It defaults to `127.0.0.1:9090` and has no authentication. In the full Compose stack use `backend-metrics:9090` from the `metrics` network. See [production deployment](deployment.md).

| Metric or family | What it measures |
| --- | --- |
| `llmproxy_requests_total`, `llmproxy_tokens_total` | Proxied request and token counts by user, model and provider. |
| `llmproxy_request_duration_seconds`, `llmproxy_ttft_seconds` | Request latency and time to first streamed token. |
| `llmproxy_policy_denied_total`, `llmproxy_auth_failures_total` | Gateway refusals by reason. |
| `llmproxy_cost_usd_total`, `llmproxy_cost_unpriced_tokens_total` | Estimated USD cost and tokens excluded from the estimate. |
| `llmproxy_cache_savings_usd_total`, `llmproxy_cache_write_premium_usd_total` | Cache-read savings and cache-write premium. |
| `llmproxy_vendor_quota_used_ratio`, `llmproxy_vendor_quota_reset_timestamp_seconds`, `llmproxy_vendor_quota_observed_timestamp_seconds` | Vendor-reported quota usage, reset and observation times by provider account and window. |
| `llmproxy_account_disabled`, `llmproxy_account_failures_total` | Disabled accounts and attributed upstream failures. |
| `llmproxy_price_catalog_checked_timestamp_seconds`, `llmproxy_price_catalog_check_failures_total` | Price catalogue freshness and failed refreshes. |
| `llmproxy_build_info` | Running build version via its `version` label. |

The following PromQL expressions show monthly estimated cost, p95 request latency and recently unpriced tokens for limited accounts.

```promql
sum by (user) (increase(llmproxy_cost_usd_total[30d]))
```

```promql
histogram_quantile(0.95, sum by (le, model) (rate(llmproxy_request_duration_seconds_bucket[5m])))
```

```promql
sum by (provider, model) (increase(llmproxy_spend_limit_unpriced_tokens_total[1h]))
```

Vendor quotas reflect signals from upstream requests and may be absent or stale. Check the observation timestamp before interpreting a quota gauge. See [metric definitions and labels](../internal/infra/metrics/metrics.go) and [usage and price accounting](usage-and-pricing.md).

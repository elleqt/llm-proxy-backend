# Usage, prices and audit

The usage ledger records requests and tokens attributed to the actual user, key, model and provider. The cabinet shows usage across 24-hour, 7-day and 30-day views. Administrators can review recent request activity for an individual account.

## Estimated costs

The gateway prices each completed usage record using the rates in force when it processes the record. Rates are USD per million tokens, keyed by provider and model. Reasoning tokens use the output rate. Cache reads and writes have separate rates. A zero cache-write rate uses the input rate. Unclassified tokens and tokens with no available price are tracked as unpriced and excluded from the dollar total.

Estimated cost represents the listed value of the work. Compare it with the vendor's billing data if you need actual charges. Net cache savings are the discount on reads minus any premium for cache writes, and can be negative.

## Manage model prices

The gateway periodically fetches a [configured catalogue](configuration.md#catalogues). **Admin → Settings → Prices** shows the effective price list, source and catalogue status. Add a manual price for a missing provider/model pair or to override a catalogue rate. Removing a manual override falls back to the catalogue entry if one exists. A failed refresh keeps previous prices in force.

Use the gateway's registered model ID, including any public alias or prefix. If the same ID routes to several providers, check the price for each. Existing usage records retain the costs already recorded. [Spend-limited accounts](spend-limits.md) cannot use models with a missing price on a serving provider.

**Show costs to users** in **Admin → Settings** enables dollar totals and breakdowns in the cabinet. When disabled, the browser API omits costs for ordinary users while still returning token counts and spend-limit percentages.

## Audit

The admin account page shows recent activity and audit events for that account. Administrative changes such as account updates, key actions, provider edits and limit resets create audit entries with the actor, action, target and metadata. Key secrets and vendor credentials are kept out of audit details.

See the [price service](../internal/app/prices/prices.go), [cost calculation](../internal/app/usage_cost.go), [usage sink](../internal/infra/gateway/usage/sink.go) and [audit repository](../internal/infra/postgres/audit/audit.go).

# Per-account spend limits

Spend limits cap the estimated USD cost of gateway requests for a user or service account. They use the [usage ledger's prices](usage-and-pricing.md), independently of any quota on the vendor subscription.

1. In **Admin → Settings → Default spend limits**, set the windows that accounts inherit. An empty set leaves accounts without a default limit.
2. On the account's page in **Admin → Users**, choose **Default** to inherit them, or **Custom** to replace the entire set for that account. Save an empty custom set to exempt that account.
3. Use **Reset** on one window or **Reset all** on the account page when needed. Reset closes the selected windows and keeps usage history. The next admitted request starts a fresh window.

Each account can have up to ten windows of distinct lengths, in whole minutes from one minute to 365 days. Each amount must be above zero and at most $1,000,000. For example, with $10 per two hours and $30 per day, spending $10 in the short window blocks new requests even if the daily window still has room.

## Enforcement

A window begins on an admitted request if it has expired or never opened. The gateway checks recorded spend before routing. It charges estimated cost after usage arrives, so concurrent calls or a request that crosses the threshold can overshoot the configured amount. Exhausted windows produce HTTP `429` with `Retry-After` and `X-Should-Retry: false`. If multiple windows are exhausted, the response points to the one that resets last.

For accounts under a limit, a model must have a price on every serving provider. Otherwise the gateway hides it from the model listing and refuses requests with `403`. The cabinet shows each window's usage percentage and reset time. Dollar amounts are shown there only when the administrator enables cost visibility.

Implementation references are the [window rules](../internal/domain/limits/limits.go), [spend service](../internal/app/spendlimits/spendlimits.go) and [enforcement gate](../internal/infra/gateway/policy_gate.go).

---
name: creditferry
description: Integrate CreditFerry into an application's backend for prepaid credits, usage allowances, monthly resets on annual plans, top-ups, spending caps, charge refunds, and Stripe, Apple or Google Play fulfillment. Use when the developer requests CreditFerry or is modifying an existing CreditFerry integration.
---

# CreditFerry

Start from the project's authentication, checkout and job execution paths. Identify what one unit buys, who owns the wallet (user or team), and which operation has a stable ID across retries. Preserve the app's existing checkout and authorization rules.

## First working integration

1. Keep the workspace key in server secrets. Use an `all` key in a dedicated test workspace or split `billing` for creation, grants and refunds from `usage` for charges and caps. Either can read. Never put a key in client code, a public environment variable, a prompt or a log.
2. Resolve the owner from a verified session and check team membership. Persist the returned `wallet_id` against the owner. Reuse a stable wallet creation key such as `wallet:{user_id}` and a separate `welcome:{user_id}` key for a one-time welcome grant. External references do not enforce uniqueness.
3. For fixed-price work, compute the price on the server and charge with `allow_overdraft=false` before starting. Store a job ID, its charge ID and completion state. Retry the same write with identical inputs. A replayed receipt does not authorize a second job. On confirmed failure, refund the original charge once.
4. Read the live balance and ledger. Test 10 welcome credits, one 2-credit charge, replay of that charge, and a full usage refund. Expected balances are 10, 8, 8, 10. Race two distinct jobs for the final two credits. Only one can start.
5. For real purchases, configure a Connection and Product mapping in the [Console](https://creditferry.dev/console). Keep those operations in the Console. CreditFerry processes provider events. Your app checks purchase status and refreshes the wallet. A checkout redirect alone never authorizes a grant.

## Choose the relevant reference

Installed skills can read these files relative to this directory. When reading the hosted skill, resolve relative links against https://creditferry.dev/SKILL.md.

- [Wallet setup and API reference](references/wallets.md) for Python, TypeScript, or raw HTTP.
- [Charging and AI usage](references/usage-charging.md) for fixed-price jobs, streaming, retries, caps and refunds.
- [Stripe](references/stripe.md) for Checkout, product mappings, subscription metadata and monthly resets.
- [Apple](references/apple.md) for StoreKit bindings and purchase verification.
- [Google Play](references/google-play.md) for obfuscated account IDs, base plans and fulfillment.

## Failure handling

- Check HTTP status and the response envelope `{code, message, data}`. Success has code 0. Code 1102 means insufficient wallet credits. Code 1303 means workspace API access is paused for an organization quota issue. Both can use HTTP 402. Only 1102 calls for a customer top-up.
- Keep integer amounts in CreditFerry's supported range. Scale fractions into whole units with an explicit rounding rule. In JavaScript, stay within the safe integer range or use the SDK's supported large-integer handling.
- A timeout has an unknown outcome. Reuse the original idempotency key and payload. A conflict (1103) requires investigating the mismatch. Keep a durable record for retries after a restart.
- Poll purchase status with a bounded timeout. Stop on failure, refund, dispute or expiry. For an unmapped paid purchase, correct the mapping and retry the grant in Console. Never ask the buyer to pay twice. For future service periods, wait for the first eligible grant.
- Confirm which paths ran against test credentials and which require operator setup. Use simulated payments until the developer explicitly authorizes a live checkout.

## Runnable examples

- **Next.js App Router + Stripe Checkout (TypeScript):** https://github.com/creditferry/examples/tree/main/nextjs-stripe
- **FastAPI + Stripe Checkout (Python):** https://github.com/creditferry/examples/tree/main/fastapi-stripe
- **Node.js + TypeScript + Stripe Checkout:** https://github.com/creditferry/examples/tree/main/node-typescript-stripe
- **Full API Reference:** https://creditferry.dev/api
- **Interactive Docs:** https://creditferry.dev/docs

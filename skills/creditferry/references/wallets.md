# Wallets and API calls

## Install the SDK and create a wallet

### Python (3.12+, async `httpx` + Pydantic v2)
```bash
pip install creditferry
```

### TypeScript / Node.js (Node 20+, Bun, Deno — zero runtime dependencies)
```bash
npm install https://github.com/creditferry/sdks/releases/download/typescript-v0.1.0/creditferry-0.1.0.tgz
```

### Create a wallet
Store `wallet_id` alongside your existing user/customer record. Using a deterministic `idempotency_key` (`wallet:{user_id}`) makes lazy wallet creation safe under concurrent requests.

**Python:**
```python
from os import environ
from creditferry import CreditFerry

sdk = CreditFerry(
    api_key=environ["CREDITFERRY_API_KEY"],
    base_url=environ.get("CREDITFERRY_BASE_URL", "https://creditferry.dev"),
)

wallet = await sdk.wallets.create(
    idempotency_key=f"wallet:{user_id}",
    external_ref=user_id,
)
wallet_id = wallet.wallet_id  # Persist on your user record
```

**TypeScript:**
```ts
import { CreditFerry } from "creditferry";

const sdk = new CreditFerry({
  apiKey: process.env.CREDITFERRY_API_KEY!,
  baseUrl: process.env.CREDITFERRY_BASE_URL ?? "https://creditferry.dev",
});

const wallet = await sdk.wallets.create({
  idempotencyKey: `wallet:${userId}`,
  externalRef: userId,
});
const walletId = wallet.walletId; // Persist on your user record
```

## Public HTTP API

All responses use `{ "code": 0, "message": "ok", "data": ... }`. Send `Authorization: Bearer <key>` on every call and `Idempotency-Key` on write `POST` routes.

| Method | Path | Scope | Purpose |
| --- | --- | --- | --- |
| `POST` | `/v1/wallets` | `billing` | Create wallet (optional `external_ref`, `metadata`, `apple_connection_id`) |
| `GET` | `/v1/wallets/{wallet_id}/balance` | `read` | Live `available`, `debt`, `net_available`, `below_threshold` |
| `GET` | `/v1/wallets/{wallet_id}/ledger` | `read` | Cursor-paginated append-only ledger (`limit`, `cursor`, `entry_type`, `external_ref`) |
| `POST` | `/v1/wallets/{wallet_id}/grants` | `billing` | Direct credit grant (`amount`, optional `expires_at`, `reject_if_in_debt`) |
| `POST` | `/v1/wallets/{wallet_id}/charges` | `usage` | Usage charge (`amount`, `allow_overdraft`, `stop_threshold`, `cap_id`) |
| `POST` | `/v1/wallets/{wallet_id}/charges/{charge_id}/refund` | `billing` | Full refund of a usage charge |
| `POST` | `/v1/wallets/{wallet_id}/grants/{grant_id}/revoke` | `billing` | Revoke a direct grant |
| `POST` | `/v1/wallets/{wallet_id}/caps` | `usage` | Create session spending cap (`cap_limit`) |
| `GET` | `/v1/wallets/{wallet_id}/caps/{cap_id}` | `read` | Read cap spend & `cap_reached` |
| `POST` | `/v1/wallets/{wallet_id}/caps/{cap_id}/extend` | `usage` | Increase `cap_limit` by `additional_limit` |
| `PUT` | `/v1/wallets/{wallet_id}/apple-bindings/{connection_id}` | `billing` | Get/create Apple `app_account_token` UUID |
| `PUT` | `/v1/wallets/{wallet_id}/google-play-bindings/{connection_id}` | `billing` | Get/create Google Play `obfuscated_account_id` UUID |
| `PUT` | `/v1/wallets/{wallet_id}/purchase-funding/{connection_id}` | `billing` | Set per-purchase credit override (`purchase_reference`, `amount`) |
| `GET` | `/v1/wallets/{wallet_id}/purchases/stripe/{connection_id}/{payment_id}` | `read` | Check Stripe `pi_...` or `in_...` fulfillment |
| `GET` | `/v1/wallets/{wallet_id}/purchases/apple/{connection_id}/{transaction_id}` | `read` | Check Apple transaction fulfillment |
| `POST` | `/v1/wallets/{wallet_id}/purchases/google-play/{connection_id}` | `read` | Check Google Play fulfillment (`purchase_token` and/or `order_id`; no idempotency key) |

**Common Error Codes:** `401/1000` (invalid API key), `403/1001` (insufficient key scope), `402/1102` (insufficient credits with `allow_overdraft=False`), `402/1303` (org quota paused past 14-day grace), `404/1100` (resource not found), `409/1103` (idempotency key conflict).

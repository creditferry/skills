# Stripe with CreditFerry

## Stripe webhook setup
When helping a developer wire up a Stripe connection, **never send `STRIPE_SECRET_KEY` to CreditFerry**. Only Stripe's webhook signing secret (`whsec_...`) is pasted into CreditFerry Console.

After the operator authorizes Stripe setup, use Stripe Workbench Shell or the Stripe CLI to create a destination with these **12 snapshot events** in one command — Stripe immediately returns the `secret` (`whsec_...`) to paste into **Console → Connections → Activate**:

```bash
# Omit --live for Sandbox / Test mode; add --live for Live mode
stripe webhook_endpoints create \
  -d "url=<CREDITFERRY_STRIPE_WEBHOOK_URL>" \
  -d "enabled_events[]=checkout.session.completed" \
  -d "enabled_events[]=checkout.session.async_payment_succeeded" \
  -d "enabled_events[]=invoice.payment_succeeded" \
  -d "enabled_events[]=invoice.payment_failed" \
  -d "enabled_events[]=invoice_payment.paid" \
  -d "enabled_events[]=customer.subscription.deleted" \
  -d "enabled_events[]=refund.created" \
  -d "enabled_events[]=refund.updated" \
  -d "enabled_events[]=refund.failed" \
  -d "enabled_events[]=charge.refunded" \
  -d "enabled_events[]=charge.dispute.funds_withdrawn" \
  -d "enabled_events[]=charge.dispute.funds_reinstated"
```

Events by category:
- **One-time top-ups:** `checkout.session.completed`, `checkout.session.async_payment_succeeded`
- **Subscriptions:** `invoice.payment_succeeded`, `invoice.payment_failed`, `invoice_payment.paid`, `customer.subscription.deleted`
- **Refunds & disputes:** `refund.created`, `refund.updated`, `refund.failed`, `charge.refunded`, `charge.dispute.funds_withdrawn`, `charge.dispute.funds_reinstated`

## Stripe Checkout
Never share your Stripe secret key with CreditFerry. Build metadata locally with `checkout_metadata` and attach it to your Stripe Checkout Session:
- **One-time top-up (explicit credits):** pass `amount=100` (no Product mapping needed).
- **One-time top-up (mapped Price):** pass `price_id="price_..."` matching your Console Product mapping.
- **Subscriptions:** pass the wallet metadata in `subscription_data.metadata` (omit `amount` to use the mapped Price and its grant interval).
- **Org-shared Stripe connection:** also pass `workspace_id`.

```python
# Python
metadata = sdk.stripe.checkout_metadata(
    wallet_id,
    amount=100,  # Or price_id=stripe_price_id
    connection_id=environ["STRIPE_CONNECTION_ID"],
)
# Pass `metadata` to stripe_client.v1.checkout.sessions.create({"metadata": metadata, ...})

# Confirm fulfillment when user returns (poll while status == "pending"; stop on a terminal status):
purchase = await sdk.purchases.get_status(
    wallet_id,
    connection_id=environ["STRIPE_CONNECTION_ID"],
    payment_id=session.payment_intent,  # or invoice_id ("in_...") for subscriptions
)
```

```ts
// TypeScript
const metadata = sdk.stripe.checkoutMetadata(walletId, {
  amount: 100, // Or priceId: stripePriceId
  connectionId: process.env.STRIPE_CONNECTION_ID!,
});

const purchase = await sdk.purchases.getStatus(walletId, {
  connectionId: process.env.STRIPE_CONNECTION_ID!,
  paymentId: paymentIntentId,
});
```

## Annual plan with a monthly allowance

Map the annual Price in the wallet's workspace. Set the amount to the **monthly** allowance, for example 100, and choose the monthly grant cadence. Put `creditferry_wallet_id` and `creditferry_connection_id` on `subscription_data.metadata`. Include `creditferry_workspace_id` for shared connections. An explicit `creditferry_amount` bypasses the Price mapping. Each monthly bucket expires at its next boundary. The default once-per-period mapping grants the configured amount once for the paid term.

An immediate deletion stops future grants. Turning off renewal lets the paid term finish. Eligible full refunds revoke affected grants and stop future installments. Spent value can create debt after other live credits are used. Keep permanent top-ups in separate one-time grants. Never use a grant revocation as a monthly reset.

Test duplicate invoice delivery, an early invoice, a refund before the purchase, and checkout returning before fulfillment. For an invoice that is still pending, show a bounded processing state. Inspect the purchase ID on the server when retrying.

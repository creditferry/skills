# Usage charging

## Fixed-price jobs

In a trusted backend, derive the wallet and job from the signed-in account. Protect the job itself with a unique business ID and a durable atomic claim. CreditFerry deduplicates the debit, while the application owns job execution and result recovery.

```ts
const receipt = await sdk.wallets.charge(walletId, {
  amount: 2,
  allowOverdraft: false,
  idempotencyKey: `image:${jobId}`,
  externalRef: jobId,
})
// Store receipt.chargeId. Run a job only after successfully claiming it.
```

```python
receipt = await sdk.wallets.charge(
    wallet_id, amount=2, allow_overdraft=False,
    idempotency_key=f"image:{job_id}", external_ref=job_id,
)
# For a confirmed job failure, after checking ownership and fulfillment:
await sdk.wallets.refund_charge(
    wallet_id, receipt.charge_id, idempotency_key=f"refund:{receipt.charge_id}"
)
```

Record pending refunds durably and retry with the original key. A usage refund restores eligible amounts to the original buckets. Expired amounts stay expired. A payment-provider cash refund follows a separate flow and can revoke purchase grants. Avoid issuing a second manual reversal for the same event.

## Model calls, streaming and voice

- For a priced generation or report, use a fixed charge as above. For token pricing, use the model provider's reported input, cached, and output counts and the app's versioned price table. Count cached tokens only once. Persist the counts, rate version and final rounded amount with the job. CreditFerry accepts the resulting integer charge.
- For long-running work, choose a billable interval, such as 10 seconds of voice. Persist each interval ID and charge once per interval. Record actual usage before deciding whether to start more work. Decide how to handle a final interval or in-flight cost.
- A cap records cumulative spend. A charge can cross the threshold. Serialize work per session if strict coordination is needed. After a replay, re-read the wallet and cap before starting another interval.

**Streaming / multi-step session with spending cap:**
```python
cap = await sdk.caps.create(
    wallet_id, cap_limit=25, idempotency_key=f"cap:{session_id}", external_ref=session_id
)
charge = await sdk.wallets.charge(
    wallet_id,
    amount=5, allow_overdraft=False,
    cap_id=cap.cap_id,
    idempotency_key=f"session:{session_id}:tick:{tick}",
    external_ref=session_id,
)
should_stop = charge.below_threshold or (charge.cap is not None and charge.cap.cap_reached)
```

On a 25-unit cap with five 5-unit charges, the worker should stop before interval six. If a final charge would exceed a hard budget, decide whether to start that step before executing it. A cap does not reserve funds.

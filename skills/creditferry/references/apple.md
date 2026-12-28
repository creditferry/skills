# Apple App Store

Configure an Apple connection for the correct bundle ID and environment in the Console. Set its webhook URL for App Store Server Notifications V2. Map each product ID to a credit amount. For a mapped annual subscription with monthly grants, choose monthly and enter credits per month. API-supplied amounts bypass mapped cadence.

#### Apple App Store (StoreKit 2)
```python
binding = await sdk.apple.bind_wallet(wallet_id, connection_id=apple_connection_id)
# Send str(binding.app_account_token) to iOS -> Product.PurchaseOption.appAccountToken(uuid)
# Check fulfillment before calling Transaction.finish():
purchase = await sdk.purchases.get_status(
    wallet_id, connection_id=apple_connection_id, transaction_id=transaction_id
)
```

Tie the binding to the signed-in user's wallet. Verify that the transaction belongs to this app and environment. Retry status checks for a pending transaction with backoff and retain unfinished work across restarts. StoreKit delivery and a retried notification must refer to the same purchase. Test a renewed subscription with no new account token and a full refund followed by a reversal.

[Apple setup](https://creditferry.dev/docs?provider=apple#payment-providers)

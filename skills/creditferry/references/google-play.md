# Google Play

Create a Google Play connection for the package and mode in Console. Configure the generated push endpoint with authenticated Pub/Sub delivery and the Play Developer API permissions in the [provider guide](https://creditferry.dev/docs?provider=google-play#payment-providers). Map the product and subscription base plan. Choose monthly for expiring monthly grants on an annual plan.

#### Google Play (Play Billing)
```python
binding = await sdk.google_play.bind_wallet(wallet_id, connection_id=google_play_connection_id)
# Send str(binding.obfuscated_account_id) to Android -> setObfuscatedAccountId(uuid)
purchase = await sdk.purchases.get_status(
    wallet_id, connection_id=google_play_connection_id, purchase_token=purchase_token
)
```

Only show the balance for the authenticated wallet. A purchase token may span multiple renewals. Use the exact order ID when checking one paid period. Keep payment tokens out of logs. Test an unacknowledged purchase, a redelivery, renewal on the same token, and a full void of one order. Check that the other order remains intact.

# CreditFerry agent skill

Add prepaid wallets, monthly allowances and credit packs to an existing app. The skill covers Stripe, Apple App Store, Google Play and backend usage charging.

## Install

From your application directory, run

```bash
npx skills add creditferry/skills --skill creditferry
```

To inspect the available skill first, run `npx skills add creditferry/skills --list`. For a local copy, replace `creditferry/skills` with the path to the extracted repository. You can also give your agent the [integration instructions](skills/creditferry/SKILL.md) directly.

## Try it

> Add CreditFerry to my app. Give each signed-in user 10 welcome credits once. Charge 2 per image, refund confirmed failures, and test duplicate requests and insufficient funds. Keep the key on the server.

Use a test workspace. Store keys in your backend's secret manager. The [references](skills/creditferry/references) cover API contracts, provider setup, and example code. See the [SDKs](https://github.com/creditferry/sdks) and [runnable examples](https://github.com/creditferry/examples).

---
name: stripe-product-setup
description: Bulk-create Stripe Products + Prices from a YAML spec. Idempotent (skips existing). Reads STRIPE_SECRET_KEY from env. Outputs a price_ids.yaml mapping display_name -> price_id.
---

# /stripe-product-setup

When the user invokes `/stripe-product-setup`, ask for the path to their
catalog YAML if they didn't pass it as an arg. Then:

## Spec file format

```yaml
products:
  - display_name: "coldmail Starter"
    description: "Cold-email API — 1k emails/mo"
    amount_cents: 9900
    interval: month   # or null for one-time
  - display_name: "coldmail Pro"
    description: "Cold-email API — 10k emails/mo + 24h SLA"
    amount_cents: 49900
    interval: month
```

## Steps to execute

1. Read $STRIPE_SECRET_KEY (must start with `sk_live_` or `sk_test_`).
   Refuse if not set.
2. Load the YAML spec; iterate each product entry.
3. For each product:
   - Check `existing` (a sibling `price_ids.yaml`) to skip if already set.
   - POST `/v1/products` with `name=display_name, description=...`.
   - POST `/v1/prices` with `product=<id>, unit_amount=<cents>, currency=usd`,
     plus `recurring[interval]=<interval>` if recurring.
   - Append to `price_ids.yaml`.
4. Print a table of results with the new `price_id` per row.
5. If any errors, surface the Stripe error message verbatim with the
   product that failed.

## Constraints

- NEVER print the Stripe key.
- NEVER call `--delete` on existing products without explicit user
  confirmation.
- For sk_live_ keys, prompt the user once: "this will create real Stripe
  products in live mode. Confirm with y/n."

## Tools needed

- Read (for the YAML spec + existing price_ids.yaml)
- Write (for the updated price_ids.yaml)
- Bash (for `curl` to api.stripe.com OR pipe through Python urllib)

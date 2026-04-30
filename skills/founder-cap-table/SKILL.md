---
name: founder-cap-table
description: Compute pre/post-money cap tables, dilution, and anti-dilution adjustments from a clean YAML input. Useful before signing term sheets or modeling option-pool refresh.
---

# /founder-cap-table

When invoked, expect or ask for a YAML input like:

```yaml
shareholders:
  - name: founders
    shares: 8000000
  - name: option_pool
    shares: 1000000
  - name: seed_investors
    shares: 1000000

new_round:
  raise: 5000000
  pre_money: 25000000
  option_pool_target_pct: 15  # post-money
```

## Steps

1. Compute pre-round totals:
   - Total shares outstanding = sum(shareholders.shares)
   - Pre-money price per share = pre_money / total_shares

2. Compute post-money:
   - New investor shares = raise / pre_money_pps
   - Compute post-money valuation = pre_money + raise
   - Total shares post = pre_total + new_investor_shares + option_pool_top_up
   - option_pool_top_up = (option_pool_target_pct/100 * post_total) - existing_pool

3. Output a cap table with columns:
   - Stakeholder, Shares, % pre-round, % post-round
   - Show the dilution per existing stakeholder

4. Add a footnote with key sensitivities:
   - Each $1M of additional raise dilutes founders by X%
   - Each 1% added to option pool dilutes founders by Y%

## Constraints

- This is a math tool, not legal advice. Always disclaim.
- Round percentages to 2 decimal places.
- Surface the iteration logic so the user can verify.

## Tools needed

- Read (the input YAML)
- No external API calls

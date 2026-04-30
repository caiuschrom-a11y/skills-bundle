# skills-bundle — Claude Code Skills marketplace bundle

A curated bundle of 5 Claude Code Skills that automate concrete jobs we
got tired of doing by hand. Sold as a Lifetime bundle — you get all
current + future skills as we ship them, no subscription.

## What's in the bundle

| Skill | What it does |
|---|---|
| `/stripe-product-setup` | Bulk-create Stripe Products + Prices from a YAML spec. Idempotent. Saves 10-20 min per product launch. |
| `/mcp-bootstrap` | Scaffold a new MCP server with tool/resource/prompt templates. Includes pyproject + entry point. |
| `/founder-cap-table` | Compute pre/post-money cap-tables, dilution, anti-dilution adjustments from a clean YAML input. |
| `/llm-prompt-cache-budget` | Audit a prompt to estimate Claude API cost with/without cache_control. Output ASCII chart. |
| `/og-image-pack` | Generate OG image variants (Twitter/LinkedIn/HN/PH sizes) from a Next.js project's product list. |

## Pricing

| Tier | Price | What's included |
|---|---|---|
| Lifetime | $79 one-time | All current skills + future additions |
| Team | $199 one-time | Lifetime × 5 seats |

## How Claude Code Skills work

Each skill is a directory with:
- `SKILL.md` — instructions Claude reads when the skill is invoked
- Optional helper scripts (`*.py`, `*.ts`)
- Optional templates / data files

You install by:
1. Copy the `<skill>/` dir into `~/.claude/skills/` (or your project's `.claude/skills/`)
2. Restart Claude Code
3. Type `/<skill-name>` in any session to invoke

This bundle gives you all 5 in one drop.

## Distribution

- Sell direct on openclaw.dev
- Submit to claude.com plugins marketplace (when public)
- GitHub repo as docs hub (free preview, paid skills)

## Order

https://openclaw-revenue.vercel.app/products/skills-bundle

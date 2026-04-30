---
name: llm-prompt-cache-budget
description: Audit a Claude prompt to estimate API cost with and without prompt-caching. Reads pricing from a small built-in table; counts tokens via tiktoken. Outputs an ASCII cost comparison so the user can decide whether to add cache_control breakpoints.
---

# /llm-prompt-cache-budget

When invoked, ask the user for either:
1. The path to a Python file or Markdown doc containing the prompt strings
2. Or the prompt content pasted directly

Then:

## Per-prompt analysis

For each prompt:

1. Count tokens (use `tiktoken` `cl100k_base` as a Claude approximation —
   note the disclaimer that exact Claude tokenization differs slightly).
2. Categorize: `system`, `user`, `assistant` if the structure is visible;
   otherwise treat as one block.
3. Look up Claude pricing (built-in table; current as of skill ship date —
   point user to https://anthropic.com/pricing for live pricing if numbers
   look stale).

## Built-in pricing table (per million tokens)

```yaml
# Update from anthropic.com/pricing periodically
claude-haiku-4-5:
  input: 1.00
  output: 5.00
  cache_write: 1.25     # 1.25x input
  cache_read: 0.10      # 10% of input
claude-sonnet-4-6:
  input: 3.00
  output: 15.00
  cache_write: 3.75
  cache_read: 0.30
claude-opus-4-7:
  input: 15.00
  output: 75.00
  cache_write: 18.75
  cache_read: 1.50
```

## Output format (ASCII chart)

```
Prompt: "<first 60 chars>..."
Tokens: 4,200 system + 350 user (input) | est 800 output

Without cache (per call):
  haiku-4-5:  $0.0042 in + $0.0040 out = $0.0082/call → $8.20 / 1k calls
  sonnet-4-6: $0.0126 in + $0.0120 out = $0.0246/call → $24.60 / 1k calls

With cache_control on system (after first warm-up call):
  haiku-4-5:  $0.00042 in + $0.0040 out = $0.0044/call → $4.40 / 1k calls (-46%)
  sonnet-4-6: $0.00126 in + $0.0120 out = $0.0133/call → $13.30 / 1k calls (-46%)

Break-even: cache pays back after 1 call (cache_write is 1.25x; first
call recovers it within the same 5-min window).

Recommendation: ADD cache_control on the 4,200-token system block.
```

## Constraints

- DON'T modify the user's source code; just analyze it.
- IF the prompt is shorter than 1,024 tokens, note that prompt-caching
  doesn't help (Anthropic's minimum cache size is 1,024 tokens for Haiku,
  2,048 for Sonnet/Opus — values may have changed; check live pricing).
- IF the prompt is highly variable per-call (e.g. user-specific data),
  recommend WHERE to split the prompt (static system → cache_control,
  dynamic user → no cache).

## Tools needed

- Read (for the prompt source files)
- Bash (only to invoke `python -c "import tiktoken; ..."` for token count)

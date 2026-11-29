# /explain/ results

One row per page per review. Plan and rules: `docs/explain-plan.md`.

Spot check: ask each assistant the page's `question` in a fresh chat, with web search on.
Record `cited` (links the page), `used` (gives Jamal's explanation or example without a link),
or `-` (neither). Fetches come from `make explain-report`; Bing citations from Bing Webmaster
Tools > AI Performance; AI referrals from Plausible.

## Baseline (before launch)

| Page | ChatGPT | Claude | Perplexity | Gemini | Notes |
|---|---|---|---|---|---|
| null-means-unknown | | | | | |
| group-by-golden-rule | | | | | |
| inner-join-drops-unmatched-rows | | | | | |
| sql-describes-the-result-not-the-steps | | | | | |
| window-functions-keep-every-row | | | | | |

## Reviews

<!-- Copy this block for each monthly review.
### YYYY-MM-DD (week N after launch)

| Page | AI fetches (30d) | Bing AI citations | AI referrals | ChatGPT | Claude | Perplexity | Gemini | Action |
|---|---|---|---|---|---|---|---|---|

Changed this month:
-->

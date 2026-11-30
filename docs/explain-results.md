# /explain/ results

One row per page per review. Plan and rules: `docs/explain-plan.md`.

Spot check: `ai-citation-check run --note "review N"` and `ai-citation-check run --cite --note "review N"`,
then `ai-citation-check report`. Record `cited` (links the page), `used` (gives Jamal's explanation or example without a link),
or `-` (neither). Fetches come from `make explain-report`; Bing citations from Bing Webmaster
Tools > AI Performance; AI referrals from Plausible.

## Baseline (before launch, 2026-11-29)

**Bing AI Performance, whole site** (export in `reports/explain/`, gitignored):
401 citations over Oct 4 - Nov 27 (55 days), 7.3 a day; last 28 days 167 (6.0 a day);
at most 4 pages cited on any day; 14 days with none. /explain/ did not exist yet, so its
share is 0 by definition. Later reviews compare the site total and the /explain/ share.

**Web search check** (Claude's web search, each page's `question` as the query, 2026-11-29):
jamalhansen.com appeared for **0 of 5**. What ranks instead, for the record:

| Page | Top results | Notes |
|---|---|---|
| null-means-unknown | dev.to, Stanford CS145, learnsql.com, motherduck.com glossary, oneuptime | motherduck and oneuptime both serve Markdown copies (`.md`, `/markdown`) that the search engine indexed |
| group-by-golden-rule | Baeldung, JetBrains docs, bytebase.com, learnsql.com, Dataquest | bytebase serves a `.md` copy, indexed |
| inner-join-drops-unmatched-rows | LeetCode 183 solution sites, Metabase glossary, sonra.io, dev.to | the question reads like the LeetCode problem "Customers Who Never Order" |
| sql-describes-the-result-not-the-steps | Oracle SQL blog, dev.to, Red Gate, SQL Server Central | |
| window-functions-keep-every-row | Microsoft Learn, Snowflake docs, Mode, DbVisualizer | official docs dominate, as expected for a broad question |

**Assistants via `ai-citation-check`** (~/projects/local-first/ai-citation-check), 2026-11-29, Claude
(`claude-opus-5-5`, web search tool) only: runs 1 (questions as asked) and 2 (with "Cite your sources.").
As asked, Claude searched for **0 of 5** and answered from memory. With "Cite your sources." it searched
**5 of 5** and cited jamalhansen.com for **0 of 5** (not in its sources either). Wording overlap 0-2 in
both runs: that is the noise floor from common phrasing. ChatGPT not run (OPENAI_API_KEY empty), Gemini
not run (429 quota on the API key), Perplexity not run (no key).

**Assistants in the chat apps:** skipped. Claude in Chrome was not
connected, and Jamal chose to launch on 2026-11-29 without it: the search check already showed
0 of 5, and assistants mostly cite what their search finds. The first monthly review fills this in.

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

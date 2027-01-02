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

### Access logs, 2026-11-16 to 2026-11-29 (first pull, 2026-11-30)

14 days, 56,921 requests. The pages went live on the last day, so this is the site-wide picture
before any crawler could have found /explain/.

| AI agent (whole site) | Kind | Requests |
|---|---|---|
| Meta-ExternalAgent | training | 2,417 |
| Bytespider | training | 574 |
| Amazonbot | training | 294 |
| PerplexityBot | ai-search | 293 |
| OpenAI GPTBot | training | 219 |
| Anthropic ClaudeBot | training | 199 |
| OpenAI OAI-SearchBot | ai-search | 78 |
| DuckAssistBot | ai-search | 60 |
| Anthropic Claude-User | user-fetch | 15 |
| OpenAI ChatGPT-User | user-fetch | 14 |

/explain/: 0 requests (not yet live). /llms.txt: 3, none from a known AI agent.
AI-referred visits: 1 (gemini.google.com to /blog/road-to-agentic-notes/).

### ai-citation-check baseline 2 (2026-11-30, runs 3 and 4)

Claude, ChatGPT and Gemini; Perplexity skipped (its Agent API needs paid credits).
Plain questions (run 3): ChatGPT searched on 2 of 5, Claude and Gemini on none; no jamalhansen.com
source anywhere. With "Cite your sources." (run 4) all three searched on all 5. jamalhansen.com
appeared once per assistant at most, always the source post, never an /explain/ page:

- sql-describes-the-result-not-the-steps: Gemini cited /blog/sql-thinks-in-sets-not-loops/
  (overlap 1); Claude found the same post in its search results but did not cite it.

## Reviews

<!-- Copy this block for each monthly review.
### YYYY-MM-DD (week N after launch)

| Page | AI fetches (30d) | Bing AI citations | AI referrals | ChatGPT | Claude | Perplexity | Gemini | Action |
|---|---|---|---|---|---|---|---|---|

Changed this month:
-->

### 2027-01-01 (week 5 after launch)

AI fetches cover 2026-11-29 to 2026-12-31 (33 days). "Training" means crawlers that collect training
data. No page was fetched by an assistant answering a user, or by an AI search crawler.

| Page | AI fetches (33d) | Bing AI citations | AI referrals | ChatGPT | Claude | Perplexity | Gemini | Action |
|---|---|---|---|---|---|---|---|---|
| null-means-unknown | 25 training | not exported | 0 | no data | - | no data | - | none yet |
| group-by-golden-rule | 24 training | not exported | 0 | no data | - | no data | - | none yet |
| inner-join-drops-unmatched-rows | 23 training | not exported | 0 | no data | - | no data | - | none yet |
| sql-describes-the-result-not-the-steps | 22 training | not exported | 0 | no data | - | no data | - (cited the source post) | none yet |
| window-functions-keep-every-row | 25 training | not exported | 0 | no data | - | no data | - | none yet |

- **Assistants** (runs 5 and 6). Plain questions: Claude and Gemini searched on 0 of 5. With "Cite your
  sources." both searched on 5 of 5. Gemini cited /blog/sql-thinks-in-sets-not-loops/ for the
  sql-describes question, the same as baseline 2; Claude cited nothing from the site. Overlap 0-2, the
  noise floor. ChatGPT failed (API key expired); Perplexity failed (needs paid credits).
- **Access logs.** The Markdown copies (`index.md`) got 2 training fetches each. Site-wide, user-triggered
  AI fetches do happen, mostly to /blog/six-months-of-an-llm-maintained-wiki/, so assistants reach the
  site but not these pages.
- **AI referrals.** Logs show 3 AI-referred visits site-wide, none to /explain/.
- **Google** (Search Console, Nov 15 - Dec 26). All five pages appear, 0 clicks. Impressions and average
  position: group-by 94 at 9.9, inner-join 52 at 7.9, null 22 at 9.2, window-functions 6 at 5.7,
  sql-describes 1 at 2.0.
- **Bing AI Performance**: no export since 2026-11-29, so /explain/ citations are unknown.

Gate status: no condition met on the data available; Bing and ChatGPT are unmeasured.
The 30-day rule does not apply (every page was fetched). The 60-day rewrite rule starts 2027-01-28.

Changed this month: nothing.

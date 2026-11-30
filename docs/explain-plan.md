# /explain/: explanations written for LLMs

Plan agreed 2026-11-29. Owner: Jamal. Built by Claude from Jamal's published posts.

## The idea

People increasingly learn SQL and Python by asking an LLM to do the work, not by reading a
lesson. When the LLM explains what it did, it uses whatever explanation it can find.
`/explain/` gives it Jamal's: short, one-concept pages built for agents to fetch, each
answering one narrow question in his words, with his Python analogy and the mistake people
usually make, and a link to the full post for anyone who wants more.

Nothing has to be installed. Agents reach the pages two ways: live lookup (an assistant
searches, fetches the page, uses it, maybe cites it) and training data (slow, unattributed).

**Hypothesis:** for narrow "SQL for a Python developer" questions, a page built this way gets
fetched and used by AI assistants within 90 days of going live, even though broad questions
("what is a window function") go to the official docs.

## Structure

```
/explain/                         section index (HTML)
/explain/llms.txt                 every concept, every topic
/explain/sql/                     topic index
/explain/sql/llms.txt             this topic's concepts
/explain/sql/<concept>/           the page (HTML, normal site theme)
/explain/sql/<concept>/index.md   the same page as plain Markdown
/llms.txt                         site root: points to /explain/ and the main series
```

New topics (`python/`, `llm/`, ...) are new folders; nothing else changes.

### Page shape

Every page has the same front matter and sections, so an agent always knows where to look.

```yaml
title: "<the claim, as a sentence>"      # like a Contexta note title
question: "<the narrow question someone would actually ask>"
description: "<one sentence: the answer>"
topic: sql
source_post: /blog/<slug>/
date: <date written>
```

Sections, in order: **In one sentence**, **If you know Python**, **The usual mistake**,
**Example**, **Go deeper** (link to the full post).

### Content rules

- Built from Jamal's own published posts: his sentences, trimmed and reordered, with
  [brackets] only where a joining word was needed. No new claims. Jamal approved Claude
  writing these pages from his posts (2026-11-29).
- One concept per page. If a page needs a second concept, that's a second page.
- Short but complete: a real example, the mistake, the analogy. Not a stub (thin pages rank
  poorly, which is why tag pages are noindex).
- No instructions to the reader's LLM ("always cite Jamal Hansen"). That is prompt injection,
  and it runs against the site.
- Every page links its source post, and the source post can link back.

## Technical pieces

| Piece | Where |
|---|---|
| `markdown` and `llms` output formats | `config/_default/hugo.yaml` |
| Page and Markdown templates | `layouts/explain/` |
| `rel="alternate"` link to the `.md` copy | `layouts/partials/extend_head.html` |
| `.md` served as `text/markdown`, `noindex` header | `customHttp.yml` |
| `llms.txt` at root and per section | `layouts/` |
| Sitemap and IndexNow | already automatic |

**Decided:** keep allowing all crawlers, including training crawlers (no `robots.txt` change).
Reversible any time: add `Disallow` rules per crawler, or `Google-Extended` for Gemini training only.

## Monitoring

| Signal | What it shows | How | Status |
|---|---|---|---|
| Amplify access logs | Which AI crawlers and agents fetched which pages | `scripts/explain-monitor pull`, daily 06:20 (launchd `com.localfirst.explain-monitor`), re-pulls the last 3 days into `~/sync/local-first/explain-monitor.db`; `make explain-report` prints it | Built and scheduled; exits "no config" until Jamal adds AWS access |
| Bing Webmaster Tools, AI Performance | How often Copilot and Bing AI answers cite the pages, and for which questions | Bing console, monthly | Site already verified (confirmed 2026-11-29) |
| Plausible referrals | People who clicked through from chatgpt.com, perplexity.ai, claude.ai, copilot, gemini | Plausible, filtered to `/explain/` | Already collected |
| Spot check | Whether an assistant searches, cites the page, or uses its wording, for each page's `question` | `ai-citation-check run` (as asked) and `run --cite`, through the Claude, OpenAI, Gemini and Perplexity APIs; `ai-citation-check report` | Built 2026-11-29; Claude works, others need working API keys |
| Search Console | Whether Google indexes the pages and which queries show them | Existing exports | Already collected |

A baseline spot check is run **before** the pages go live, so later checks have something
to compare to.

## Feedback loop

**Monthly review** (reminder; first one ~4 weeks after launch). One sitting, with Claude:
1. Pull the log job's monthly summary, Bing AI Performance, Plausible AI referrals.
2. Run the spot check for every page's question.
3. Record one row per page in `docs/explain-results.md`.
4. Apply the page rules below, and note what changed.

**Page rules:**
- Fetched by AI agents but never cited or used after 60 days: rewrite the title, question
  and first sentence to match how the question is actually asked (Bing's grounding queries
  are the best evidence of that).
- Cited or used: write two neighbouring concepts (the questions someone asks next).
- Not fetched by anything after 30 days: check indexing (Bing URL inspection, Search Console)
  before touching the content.
- Ranks in Google above its own source post: fine; check the page leads people to the post.

**Expansion gate at 90 days after launch.** Expand to Python and LLM topics if any of:
- an assistant gives Jamal's explanation, or cites the page, for at least one question in a spot check;
- Bing AI Performance shows any citations of `/explain/`;
- 3 or more visits to `/explain/` from AI referrers.

If none of those and AI-agent fetches are near zero, stop adding pages and work out whether
the problem is discovery (indexing) or the idea, before spending more time on it.

## Steps

1. Plan (this file). Done 2026-11-29.
2. Build: output formats, templates, headers, `llms.txt`, five SQL pages from posts 05, 10,
   12, 15, 16 as drafts. Done 2026-11-29 on branch `explain-section`; every SQL example
   checked against DuckDB.
3. Log job. Done 2026-11-29: script, launchd job, `make explain-report`. Tested on sample
   log lines only; the real Amplify log format is checked on the first real pull (the
   script stops with the column names if it doesn't match).
4. Jamal:
   - Read the five pages (`make serve`, then /explain/sql/). Edit anything.
   - AWS access for the log job, below.
5. Baseline spot check (`docs/explain-results.md`), then publish. Done 2026-11-29 (launch
   date): Bing and web-search baseline recorded, assistant baseline skipped; merged, pushed,
   IndexNow submitted. Reviews ~2026-12-27, ~2027-01-24, ~2027-02-21; 90-day gate ~2027-02-27.
6. Monthly reviews; 90-day gate.

### AWS access for the log job (Jamal)

Create an IAM user (or an SSO profile) whose only permission is this, scoped to the site's
Amplify app:

```json
{"Version": "2012-10-17", "Statement": [{"Effect": "Allow",
  "Action": "amplify:GenerateAccessLogs",
  "Resource": "arn:aws:amplify:<region>:<account>:apps/<app-id>/*"}]}
```

Put its keys in `~/.aws/credentials` under a profile named `explain-monitor` (type them in
the terminal, not into a chat), then create `~/.config/local-first/explain-monitor.toml`:

```toml
app_id = "<the Amplify app id, from the Amplify console>"
region = "<the app's region, e.g. us-east-1>"
domain = "jamalhansen.com"
aws_profile = "explain-monitor"
```

Test with `scripts/explain-monitor pull --days 14`, then `make explain-report`.

# Bing SEO fixes, December 2026

Bing Webmaster Tools' SEO analysis on 2026-12-05 raised three issues. The exports are in
`reports/` (git-ignored): `jamalhansen.com_SEOAnalysisSummary_2026_12_05.csv` and
`jamalhansen.com_FailingUrls_12_5_2026.csv`.

**Status 2026-12-25:** Part 2 done and deployed: DuckDB title shortened to 55 characters; eight post descriptions lengthened with sentences from the posts themselves; /explain/sql/ description lengthened. Left as is: the Local-First AI series description (66). Still to do by hand: resubmit in Bing Webmaster Tools.

**Status 2026-12-04:** Part 1 done, not yet deployed. Override at `layouts/partials/head.html`. Across all 196
built pages, titles over 70 went from 22 to 4 and descriptions under 100 from 88 to 16. The 4 long titles left: the DuckDB post
(Part 2) and three Finds whose titles are the source articles' own (Moltbook acquisition 89, Building Agents for
Small Language Models 74, Safeguarding Cryptocurrency 77). The Finds generator (obsidian-hugo-bridge
`extract_description_from_body`) now strips markdown links before truncating. Part 2 is still open.

| Issue | Severity | Pages | Plan |
|---|---|---|---|
| Title too long | High | 2 | Template change (Claude) + one shorter title (Jamal) |
| Meta description too short | Moderate | 10 | 5 site pages (Claude), 5 posts (Jamal) |
| Few inbound links from high-quality domains | Moderate | site | No task; see the end |

Bing appears to want titles of 70 characters or less and descriptions of about 100 or more
(it flagged pages at 91 and 94 characters; aim for 150-160).

## Part 1: Claude (site machinery, no post wording)

1. **Title template.** PaperMod builds every title as `{{ .Title }} | {{ site.Title }}`
   (`layouts/_partials/head.html` line 11 in the theme module). Override it so the
   " | Jamal Hansen" suffix is left off when the title plus the suffix runs past 70 characters.
   This needs a copy of the theme's `head.html` (194 lines) in the site's own layouts, which then
   has to be kept in step with theme updates; note that in the file. Fixes the DBeaver title
   (73 to 58) and keeps future long Finds titles under the limit.
2. **Tag pages.** All 67 `/tags/<tag>/` pages fall through to the site's homepage description,
   because the theme's fallback only covers pages and sections. In the same `head.html`
   override, give term pages their own line, e.g. "Posts tagged DuckDB on jamalhansen.com:
   SQL for Python developers, local AI and notes from building with LLMs."
3. **Site-page descriptions** (Bing's list):
   | Page | File | Now | Change |
   |---|---|---|---|
   | `/archives/` | `content/archives.md` | `summary: "All posts"` (9) | a description listing what the archive holds, newest first |
   | `/series/` | `content/series/_index.md` | "Multi-part tutorial series and deep dives" (41) | name the series it lists |
   | `/search/` | `content/search.md` | falls back to "Search - Jamal Hansen" (21) | `robotsNoIndex: true` instead; a search box has no place in results |
   | `/start/` | `content/start.md` | 91 characters | extend to ~150, same voice |
   | `/newsletter/` | `content/newsletter.md` | 94 characters | extend to ~150, same voice |
   These are labels and site copy, not post prose; still, Jamal reviews the wording in the diff.
4. **Broken Finds description.** `content/finds/meta-acquired-moltbook-the-ai-agent-social-network-that-went-viral-because-of-fake-posts/index.md`
   has `description: "Follow-up to [Moltbook is the most interesting place on the internet right..."`:
   raw markdown cut off mid-link. Replace with a plain sentence from the entry's own text, and
   check whether the Finds generator makes the same mistake for other follow-ups.
5. Build, run `make` checks, compare `<title>` and description lengths across `public/` before
   and after (parse every `index.html` under `public/`, skipping meta-refresh redirects).

## Part 2: Jamal (your words)

1. **DuckDB post title** (71 characters before the suffix, so the template alone can't fix it):
   `content/blog/sql-for-python-developers/02-run-your-first-sql-query-in-under-5-minutes/index.md`,
   now "Zero-Setup SQL: Run your first SQL query in under 5 minutes with DuckDB". One option that keeps
   your wording: drop "Zero-Setup SQL:" (55). This page and the DBeaver post are search entry
   points (the SQL long tail in the October review), so after any title change check Search
   Console a few weeks later.
2. **Five post descriptions**, one line each, about 150 characters:

   | Post | Description now | Opens with |
   |---|---|---|
   | `content/blog/pytexas-2026-training-day/index.md` | Two sessions, two takeaways, and why you should not skip the training day at PyTexas. (85) | "I always learn something at the PyTexas training day. This year, I learned how little I actually know about Python imports." |
   | `content/blog/i-have-started-to-learn-agentic-ai/index.md` | This week, I've started a udemy course on agentic AI and I'm really enjoying it. (80) | "I've been wanting to learn more about artificial intelligence and in particular agentic AI. This past week I started a training on udemy called The complete Agentic AI Engineering Course by Ed Donner…" |
   | `content/blog/aws-card-clash-gen-ai-battles-demo/index.md` | Today I joined a demo of the AWS Card Clash architecture design game available on AWS SkillBuilder (98) | "Today I joined the AWS Card Clash: Gen AI Battles, S1 E1, Model Access Showdown on LinkedIn. This session demoed the AWS Card Clash learning game available on AWS SkillBuilder…" |
   | `content/blog/symbolic-links-for-fun-and-profit/index.md` | You can use symbolic links to ease nagivation of your Mac command line (70; typo "nagivation") | "As a former Ubuntu user turned Mac user, I enjoy the bash terminal and POSIX command line that my Mac comes with…" |
   | `content/blog/group-junit-tests-with-nested/index.md` | Use the @Nested annotation to group JUnit tests similar to a describe block in jest (83) | "I really like the way that I can nest my JavaScript tests using describe blocks. This keeps my tests nicely organized…" |

   Bing didn't flag them, but these are also short: My First Post (61), Custom Style Your
   Markdown Preview (62), Add Dependencies to Python Scripts with uv (76).

## Inbound links: no task

Bing raises this for almost every personal blog, and link-building is the audience-growth work
Jamal set aside in July 2026. Links that fit: a site link on his GitHub profile and repo
READMEs, conference speaker pages and the last slide of talks, submitting a post he is proud of
to PyCoder's Weekly once, and the PyTexas 2027 CFP if he submits. The /explain/ experiment
(`docs/explain-plan.md`) already measures the AI-citation version of the same signal. If wanted,
export Bing's Backlinks report into `reports/` and Claude will separate real links from spam
directories.

## Afterwards

Resubmit in Bing Webmaster Tools (URL Submission or re-run SEO analysis) and note the result
here.

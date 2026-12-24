# Site fix proposals, December 2026

Proposals only, written 2026-12-24. No post was changed. Wording is for Jamal to accept, change
or drop. Edits go in the vault note, then `make publish`.

## A. DBeaver sample database post

- Live: `/blog/explore-the-sample-dbeaver-database/`
- Vault: `~/vaults/BrainSync/blog/posts/2026/01/explore-the-sample-dbeaver-database/explore-the-sample-dbeaver-database.md`
  (body matches the live copy; only frontmatter differs)

### The search data

Page position by window (Search Console, the zips in `reports/`):

| Window | Page impressions | Clicks | Position |
|---|---|---|---|
| Oct 11-23 | 674 | 5 | 13.5 |
| 7 days to about Oct 30 | 398 | 5 | 17.1 |
| Oct 30 - Nov 7 | 529 | 4 | 21.7 |
| Nov 8-14 | 494 | 1 | 22.9 |
| Oct 10 - Nov 26 (from the 11-27 write-up) | 2,987 | 17 | 17.6 |

The query tables below add up those four exports: 68 DBeaver queries, 1,032 impressions,
3 clicks. Position is weighted by impressions. Caveats: the windows overlap slightly (the first
two), the export is site-wide by query (not filtered to this page), Search Console hides rare
queries, and Nov 15-26 has no query export here (the 11-27 write-up only quotes a sample:
`dbeaver sample database` 81 impressions at 6.2, `dbeaver sqlite` 95 at 28.5).

### Proposed headings

Keep the `{#...}` anchor on any renamed heading. Search Console shows the current anchors with
their own impressions at position 4-6, and the ID keeps those links working. Check in
`make preview` that the ID renders as an anchor and not as text.

| Current heading | Proposed heading | Queries it serves (impressions, position) |
|---|---|---|
| What is the DBeaver sample database? | Keep as is | `dbeaver sample database` (57, 6.8), already working |
| How to create and connect to the sample database | How to create the DBeaver sample database (SQLite) | `dbeaver sample database` (57, 6.8), `dbeaver sample database tutorial` (5, 4.8), `sqlite dbeaver` (28, 25.7) |
| Installing the SQLite drivers | How to install the SQLite driver in DBeaver | `dbeaver sqlite` (70, 27.5), `dbeaver for sqlite` (27, 30.7), `dbeaver sqlite driver` (18, 21.5) |
| What tables are in the sample database? | Keep as is | `dbeaver sample database` |
| Exploring table structure | How to view table columns, data and ER diagrams in DBeaver | No strong query (`dbeaver schema`, 2). Optional |
| First queries to run | How to run a SQL query in DBeaver (with examples) | `dbeaver query` (37, 17.8), `dbeaver sql query` (35, 21.5), `dbeaver sql query example` (32, 19.2), `how to query in dbeaver` (30, 16.7), `dbeaver how to run query` (26, 27.0) |
| Next steps | Keep as is | none |

One gap to close before using the last one: the section says how to open a SQL editor (`F3`) but
not how to execute a query. A heading that says "run" needs that one sentence (the key or button),
checked in your copy of DBeaver.

### Proposed title and description

| | Current | Proposed |
|---|---|---|
| Title | DBeaver Sample Database: What's Inside and How to Query It (58) | DBeaver Sample Database (SQLite): Create It and Run Your First Query (68) |
| Description | DBeaver ships a sample database with employees, customers and orders. Here's what's inside and the first queries to run on it. | Create DBeaver's SQLite sample database, install the driver, look through the Chinook tables and run your first SQL queries, with examples to copy. (147) |

The title keeps "DBeaver Sample Database" first because that query already sits near position 7.
At 68 characters the template drops the " | Jamal Hansen" suffix. The same "run a query" gap
applies to it.

### What the post answers, and what it does not

Expect modest gains: the queries the post can honestly serve are a minority of the impressions.

| Group | Totals | Post answers it? |
|---|---|---|
| Sample database and examples | 4 queries, 82 impressions, 3 clicks, position 7.0 | Yes |
| SQLite and drivers | 5 queries, 144 impressions, 0 clicks, position 26.9 | Partly: the driver for the sample database, not connecting your own SQLite file |
| Writing and running queries | 13 queries, 223 impressions, 0 clicks, position 22.9 | Partly: editor and example queries, not how to execute |
| Query history | 10 queries, 234 impressions, 0 clicks, position 36.2 | **No** |
| Query manager and query log | 3 queries, 41 impressions, 0 clicks, position 58.1 | **No** |
| Finding and filtering tables | 3 queries, 81 impressions, 0 clicks, position 41.6 | **No** (only expanding the Tables node) |
| Snippets and templates | 3 queries, 71 impressions, 0 clicks, position 26.0 | **No** |
| Mock data | 1 queries, 24 impressions, 0 clicks, position 19.1 | **No** |
| Fetch all rows | 1 queries, 23 impressions, 0 clicks, position 39.4 | **No** |
| Data compare, cross-database queries | 2 queries, 34 impressions, 0 clicks, position 38.2 | **No** |
| Explain plan, profiler | 3 queries, 13 impressions, 0 clicks, position 27.5 | **No** |
| Creating databases, tables, schema | 9 queries, 29 impressions, 0 clicks, position 26.4 | **No** (sample database only) |
| General how-to, join, install | 11 queries, 33 impressions, 0 clicks, position 38.9 | Mostly no. `dbeaver community brew` is answered by `/blog/i-installed-dbeaver-today/` |

No heading above is proposed for a "No" row. Query history (with the query manager) is the
largest unanswered group and the obvious candidate if you ever want a second DBeaver post; its
positions are poor enough that a section added here may not be enough.

#### Sample database and examples

| Query | Impressions | Clicks | Position |
|---|---|---|---|
| dbeaver sample database | 57 | 3 | 6.8 |
| dbeaver examples | 19 | 0 | 7.8 |
| dbeaver sample database tutorial | 5 | 0 | 4.8 |
| dbeaver sample database (sqlite) | 1 | 0 | 8.0 |

#### SQLite and drivers

| Query | Impressions | Clicks | Position |
|---|---|---|---|
| dbeaver sqlite | 70 | 0 | 27.5 |
| sqlite dbeaver | 28 | 0 | 25.7 |
| dbeaver for sqlite | 27 | 0 | 30.7 |
| dbeaver sqlite driver | 18 | 0 | 21.5 |
| dbeaver sqllite | 1 | 0 | 7.0 |

#### Writing and running queries

| Query | Impressions | Clicks | Position |
|---|---|---|---|
| dbeaver query | 37 | 0 | 17.8 |
| dbeaver sql query | 35 | 0 | 21.5 |
| dbeaver sql query example | 32 | 0 | 19.2 |
| how to query in dbeaver | 30 | 0 | 16.7 |
| dbeaver how to run query | 26 | 0 | 27.0 |
| dbeaver new query | 19 | 0 | 25.9 |
| how to run sql query in dbeaver | 13 | 0 | 35.5 |
| dbeaver write sql query | 12 | 0 | 37.0 |
| dbeaver run query | 9 | 0 | 42.8 |
| how to run query in dbeaver | 5 | 0 | 8.8 |
| dbeaver run sql query | 2 | 0 | 8.5 |
| how to run a query in dbeaver | 2 | 0 | 9.5 |
| how to use dbeaver to query | 1 | 0 | 9.0 |

#### Not answered by the post

| Query | Impressions | Clicks | Position |
|---|---|---|---|
| dbeaver query history | 34 | 0 | 34.3 |
| query history dbeaver | 33 | 0 | 31.2 |
| dbeaver snippets | 33 | 0 | 22.4 |
| dbeaver search for table | 31 | 0 | 23.2 |
| dbeaver history query | 30 | 0 | 29.4 |
| dbeaver history | 29 | 0 | 37.7 |
| dbeaver filter tables | 29 | 0 | 49.7 |
| dbeaver history of queries | 28 | 0 | 34.8 |
| dbeaver sql history | 24 | 0 | 35.2 |
| dbeaver generate mock data | 24 | 0 | 19.1 |
| dbeaver fetch all rows | 23 | 0 | 39.4 |
| dbeaver show sql history | 22 | 0 | 43.5 |
| dbeaver filter | 21 | 0 | 57.5 |
| dbeaver sql templates | 21 | 0 | 30.4 |
| dbeaver templates | 17 | 0 | 27.6 |
| dbeaver data compare | 17 | 0 | 38.3 |
| dbeaver cross database query | 17 | 0 | 38.2 |
| dbeaver query manager | 16 | 0 | 60.2 |
| dbeaver see history of queries | 15 | 0 | 35.9 |
| dbeaver show query history | 14 | 0 | 47.9 |
| dbeaver create local database | 14 | 0 | 16.6 |
| query manager dbeaver | 13 | 0 | 50.8 |
| dbeaver query log | 12 | 0 | 63.0 |
| dbeaver explain | 11 | 0 | 24.8 |
| using dbeaver | 7 | 0 | 22.4 |
| dbeaver guide | 6 | 0 | 69.0 |
| how to use dbeaver | 6 | 0 | 61.2 |
| dbeaver query history from previous session | 5 | 0 | 64.4 |
| how to create database in dbeaver | 4 | 0 | 40.2 |
| dbeaver setup | 4 | 0 | 45.2 |
| dolphindb dbeaver example | 4 | 0 | 9.2 |
| create database in dbeaver | 2 | 0 | 38.0 |
| how to create a table in dbeaver | 2 | 0 | 32.5 |
| dbeaver create table | 2 | 0 | 31.5 |
| dbeaver schema | 2 | 0 | 45.5 |
| dbeaver query plan | 1 | 0 | 55.0 |
| dbeaver profiler | 1 | 0 | 30.0 |
| dbeaver create database | 1 | 0 | 46.0 |
| how to create table in dbeaver using sql query | 1 | 0 | 8.0 |
| dbeaver duplicate database | 1 | 0 | 22.0 |
| dbeaver tutorial | 1 | 0 | 49.0 |
| dbeaver join | 1 | 0 | 28.0 |
| dbeaver join tables | 1 | 0 | 28.0 |
| dbeaver community brew | 1 | 0 | 9.0 |
| dbeaver | 1 | 0 | 3.0 |
| dbeaveer | 1 | 0 | 10.0 |

## B. "Six months later" box on road-to-agentic-notes

- Live: `/blog/road-to-agentic-notes/`
- Vault: `~/vaults/BrainSync/blog/posts/2026/04/road-to-agentic-notes/road-to-agentic-notes.md`

There is already a one-line pointer at the top (added 2026-11-08) and the same link at the very
bottom. So this is a replacement of that line, not a new element:

> `> [Six Months of an LLM-Maintained Wiki](/blog/six-months-of-an-llm-maintained-wiki/): what I learned running my own for six months`

Put the box in the same place: first thing in the body, above "Karpathy's LLM knowledge base
method works by...", so it comes before the tweet embed. A Markdown blockquote is enough.

```markdown
> **Six months later**
>
> [Sentence 1: yours]
> [Sentence 2: yours]
> [Sentence 3: yours]
>
> - [Six Months of an LLM-Maintained Wiki](/blog/six-months-of-an-llm-maintained-wiki/)
> - [Contradictions Are a Feature](/blog/contradictions-are-a-feature/)
> - [Is My Vault Part of My Mind?](/blog/is-my-vault-part-of-my-mind/)
```

`draft check` stops a publish on bracketed placeholders, so it cannot ship half-written.

### Posts it could link

| Title | URL | Date | Series | Covers (from its description) |
|---|---|---|---|---|
| Six Months of an LLM-Maintained Wiki | `/blog/six-months-of-an-llm-maintained-wiki/` | 2026-11-01 | Notes and Knowledge | What compounded, what didn't, 614 notes archived |
| Contradictions Are a Feature | `/blog/contradictions-are-a-feature/` | 2026-11-28 | Notes and Knowledge | The wiki files disagreements instead of overwriting notes |
| Is My Vault Part of My Mind? | `/blog/is-my-vault-part-of-my-mind/` | 2026-12-24 | Old Ideas About New Machines | A 1998 test for notebooks, tried on his notes |
| I Got Tired of Explaining Myself (optional) | `/blog/i-got-tired-of-explaining-myself/` | 2026-11-11 | How I Work With AI | Writing context down once instead of prompting better |

Three links are suggested. The fourth is about working with AI more than about the note method.

### Facts you could use

- The post is dated 2026-04-05; six months on is early October, and the six-months post ran 2026-11-01.
- It is the site's top entry page: 79 entries, Oct 10 - Nov 26.
- Same window: 81 visitors, average scroll 54%, 57 seconds on page, 91% bounce.
- Search, same window: 3,547 impressions, 53 clicks, position 10.5.
- The scroll figure mixes the weeks before and after the top link was added (2026-11-08), so it
  does not tell us whether that link works.

## C. Overlap with docs/seo-fixes-2026-12.md

- **DBeaver title: overlaps.** Part 1 (the template change, commit 401be12, 2026-12-04) already
  dropped the site suffix from this page's title. The Search Console figures above all predate
  it. The doc also says to check Search Console a few weeks after any title change, so do one
  change and note the date. The new title above stays under 70.
- **DBeaver headings and description: no overlap.** The post is not in Part 2's description list.
  The title refresh was also raised in `ops/2026-11-27-site-strategy-recommendations.md`.
- **road-to-agentic-notes: no overlap.** It is not in that doc.

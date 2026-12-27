# The /corrections/ page

A list of what was wrong on the site, what it says now, and when it changed.

| File | What it holds |
|---|---|
| `data/corrections.yaml` | the entries |
| `content/corrections.md` | title, intro, draft flag |
| `layouts/_default/corrections.html` | how the page is drawn |

## Add an entry

Replace `entries: []` with a list, and add to it from then on:

```yaml
entries:
  - date: 2027-01-15            # the day the page was corrected
    page: /blog/post-slug/      # site-relative; a #heading anchor is fine
    was: "The old claim, short."
    now: "The corrected claim."
    source: https://example.com # optional
    note: "Anything else."      # optional
```

`date`, `page`, `was` and `now` are required, and the build fails if one is missing. For something
no longer on the site, give a `title` in place of `page`; the entry then has no link. `was`, `now`
and `note` take inline Markdown. Order in the file does not matter: the page shows newest first,
grouped by year, and links each entry under the corrected page's title.

The entry only records the correction. Fix the post itself in its vault note and republish it
with `make publish`.

## Publish the page

It is a Hugo draft, so the live build leaves it out. `make serve` shows it locally.

1. In `content/corrections.md`, replace the placeholder line with your intro. Optionally add a
   `description:` line for search results.
2. Set `draft: false`.
3. Commit and push.

## Add it to navigation

It is not in any menu. To add it to the header, put this in `config/_default/menus.yaml` under
`main` (only after publishing, or the link is a 404):

```yaml
  - identifier: corrections
    name: Corrections
    url: /corrections/
    weight: 6
```

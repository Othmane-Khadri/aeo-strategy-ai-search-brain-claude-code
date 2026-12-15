---
name: site-realignment
description: Use when someone says "check the site realignment", "can AI read our site", "check robots.txt and llms.txt", "schema check", "fix our meta titles for AI", or "AI describes us wrong". Checks positioning, crawler access, llms.txt, schema and titles, with evidence on every line, and writes the fixes as tasks or a draft pull request.
---

# Site realignment (part 8)

Read `8-site-realignment/README.md` and the repo `CLAUDE.md` first. Copy `8-site-realignment/realignment-checklist.md` to `work/<slug>/` if missing. Never push, merge or deploy.

## Steps

1. **The sentence.** Ask the user for the one sentence AI should say about the company (who for, what, why different). None yet: draft two options from the home page and the branded answers in `work/<slug>/answer-log.csv`, and ask them to pick.
2. **Crawler access.** WebFetch `/robots.txt`, `/llms.txt` and the sitemap. Check each AI crawler listed in the checklist is allowed or blocked on purpose. Quote the exact lines.
3. **Raw HTML.** Read the home page, pricing page and 3 to 5 key pages with `curl -sL <url>` (a read-only GET). WebFetch is not enough here: it returns a converted copy without the `<head>`, so titles, meta descriptions, noindex, canonical tags and JSON-LD are lost, and some sites answer it with a markdown version. Check the main text and the answer to each page's question are in the raw HTML. No shell: WebFetch the text and mark the head checks not checked. With the repo (`mcp__github__*` or local), find where each page is built.
4. **Index.** With `mcp__gsc__*`, inspect the key URLs for indexing. Not connected: mark not checked.
5. **Schema.** Extract every JSON-LD block from the raw HTML of step 3. Check the types in the checklist and that each matches the visible page.
6. **Titles and facts.** Compare each key page's `<title>` and meta description from the raw HTML with the buyer words from `work/<slug>/demand-sources.csv`. Compare name, category and prices across the site and the wrong facts from part 4.
7. **Fixes.** One fix per fail, ranked by the questions it serves. With repo access and the user's yes, write them as a draft branch for a person to review. Otherwise as a task list.

## End state

- [ ] Every checklist line is pass, fail with evidence, or not checked with a reason.
- [ ] The positioning sentence chosen by the user.
- [ ] Every fail has one fix, ranked.
- [ ] The pass, fail and not checked counts you report are counted from the written checklist.

## Finish with

The 3 fixes to ship first and why, and the decision for the user: who ships them and when.

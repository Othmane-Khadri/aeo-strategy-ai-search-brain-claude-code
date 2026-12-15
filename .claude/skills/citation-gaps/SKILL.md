---
name: citation-gaps
description: Use when someone says "find the citation gaps", "why do we lose this question", "where do competitors show up instead of us", "which pages does AI cite", or "what should we fix first in AI search". Gives each lost question one cause with evidence and one next step, and lists the cited pages worth getting onto.
---

# Citation gaps (part 4)

Read `4-citations/README.md` and the repo `CLAUDE.md` first. Needs `work/<slug>/answer-log.csv`. Missing: stop and point to `ai-engine-read`.

## Steps

1. **Won and lost.** From the answer log, mark each kept question won, lost or mixed, counted over its answers. Record `answers_read` and `winner`. Copy `4-citations/citation-gaps.csv` to `work/<slug>/` if missing.
2. **Cited pages.** For each lost question, rank the URLs cited by how many answers cite them. Tag each: own-site, competitor-site, list, review-site, forum, video, news, docs.
3. **Read the top pages.** WebFetch the 2 or 3 most cited pages per lost question. Note what they answer that the company's pages do not.
4. **Check the company's side.** Find the company's best page for the question (site search or `mcp__gsc__*` queries). Then check, in this order: robots.txt and raw HTML (can AI read it), whether a page exists, whether it answers as directly as the cited pages.
5. **One cause.** Pick exactly one: cannot-read, no-page, weaker-page, other-sites-decide. Write the line that proves it in `evidence`.
6. **One next step.** One action and the part that does it: 6 (asset), 7 (forum), 8 (site) or outreach to a cited page.
7. **Pages to get onto.** List third-party pages cited across several lost questions that name competitors and not the company. Pull their backlinks (`mcp__ahrefs__*`, `mcp__seranking__*` or `mcp__dataforseo__*`) when connected.

## End state

- [ ] Every lost question has one cause, its evidence and one next step.
- [ ] The most cited third-party pages listed, with whether the company appears.
- [ ] Wrong facts from part 3 traced to a source page, or "source not found".

## Finish with

The 3 lost questions with the clearest path to a win, each with its cause and next step, and the decision for the user: which one goes into this week's `weekly-decision`.

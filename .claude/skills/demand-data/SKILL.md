---
name: demand-data
description: Use when someone says "pull the demand data", "what do our buyers search", "which keywords do competitors pay for", "back the questions with data", or "what does Search Console show". Gathers search, paid, sales-call and forum signals and links each one to a buyer question.
---

# Demand data (part 2)

Read `2-demand-data/README.md` and the repo `CLAUDE.md` first. Copy `2-demand-data/demand-sources.csv` to `work/<slug>/demand-sources.csv` if it is not there.

## Steps

1. **Search Console.** With `mcp__gsc__*`, pull queries for the last 3 months (12 if available): query, impressions, clicks, position. Keep queries that read like a buyer question or a buying topic. Not connected: look for an export in `work/<slug>/exports/`, else note "Search Console not connected" and go on.
2. **Topics and volume.** For each topic in the question sheet (or the user's seed list), pull volume and difficulty with one tool: `mcp__ahrefs__*`, `mcp__seranking__*` or `mcp__dataforseo__*`. Record the tool and date.
3. **Paid by competitors.** Ask for the main competitors' domains. Pull the keywords they buy ads on (SE Ranking or DataForSEO). For the ones that fit the company, check today's Google results (DataForSEO SERP, or ask the user to search) and keep only those where the competitor's ad shows now, with the date.
4. **Buyer words.** Ask the user for call notes, transcripts or support tickets, or a folder with them. Quote buyer sentences word for word. None given: say the list will be weaker without them.
5. **Forums and the web.** WebSearch the main topics plus "forum", "recommend", "alternative", "vs". Read the top threads with WebFetch and log the questions people ask, in their words, with the URL.
6. **Link.** For every row, set `question_id` when it backs a question in `work/<slug>/question-sheet.csv`. Rows that back none: list them as new candidate questions.

## End state

- [ ] Every row has a source, a date and a `where` you can open.
- [ ] Paid keywords kept only with a live ad check and its date.
- [ ] Each kept question in part 1 has at least one row, or is listed as unbacked.
- [ ] Missing sources named, with the connector that would fill them.

## Finish with

Three lines: the strongest topics by evidence, the questions with no backing (to cut in `buyer-questions`), and the new candidate questions to add.

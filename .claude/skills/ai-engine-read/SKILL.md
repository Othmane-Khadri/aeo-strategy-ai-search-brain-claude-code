---
name: ai-engine-read
description: Use when someone says "read the AI answers", "what does ChatGPT say about us", "are we named in AI answers", "AI visibility for {company}", "run the baseline", or "how do we show up in Perplexity, Claude and AI Overviews". Reads each buyer question on each engine, logs who is named and which pages are cited, and reports the unbranded headline.
---

# AI engine read (part 3)

Read `3-ai-engines/README.md` and the repo `CLAUDE.md` first. Needs `work/<slug>/question-sheet.csv` with kept questions. Missing: stop and point to `buyer-questions`.

## Steps

1. **Pick the source.** If an AI visibility tracker is connected (for example `mcp__peec__*`), list its projects and ask which one is this company. Else, if DataForSEO's AI answer endpoints are available on `mcp__dataforseo__*`, use those. Else ask the user to paste answers into `work/<slug>/answer-log.csv` (copy the template from `3-ai-engines/`), and continue from step 4 with what is there.
2. **Check the questions match.** Compare the tracker's questions with the kept questions. List the ones missing on either side. Do not add or remove questions in the tracker without the user's yes: it can cost credits.
3. **Pull the answers.** For each question and engine, pull the answers in the window the user picks (default: last 7 days): date, brands named in order, cited URLs. Write one row per answer to `work/<slug>/answer-log.csv`.
4. **Count.** Per engine: on unbranded questions, the share of questions where the company is named, and the number of answers behind it. Mark any question with under 5 answers on an engine as directional. Per question: who is named first most often.
5. **Branded, apart.** On branded questions, summarise what AI says about the company and list every statement that contradicts the live site (WebFetch the page to check).
6. **Sources.** For each question, mark `ai_cites_sources` in the question sheet: yes if any answer cited a URL, else no.

## End state

- [ ] Every answer row dated, with brands in order and cited URLs.
- [ ] One headline per engine on unbranded questions, with the answer count.
- [ ] Branded findings and wrong facts listed apart, each checked against the live site.
- [ ] Questions with no cited sources flagged to cut.

## Finish with

The headline per engine, the 3 questions lost most clearly and to whom, and the decision: which questions to cut, and whether to run `citation-gaps` (part 4) now.

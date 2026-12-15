---
name: buyer-questions
description: Use when someone says "draft the buyer questions", "which questions should we track in AI search", "build our question list", "AEO questions for {company}", or "cut the question list". Drafts 40 to 60 buyer questions in four types, then keeps only the ones with evidence that buyers ask them.
---

# Buyer questions (part 1)

Read `1-buyer-questions/README.md` and the repo `CLAUDE.md` first. Ask for the company name and site if not given. Use a lowercase slug for `work/<slug>/`.

## Steps

1. **Read the company.** WebFetch the home page, pricing page and one product page. Write down in 3 lines: what it sells, to whom, and the 2 to 5 competitors it names or that buyers compare it to. Ask the user to confirm the competitors.
2. **Copy the template.** If `work/<slug>/question-sheet.csv` does not exist, copy `1-buyer-questions/question-sheet.csv` there.
3. **Draft candidates.** Write 60 to 80 candidates across the four types (branded, comparison, solution-aware, problem-aware), each with a buyer and a funnel stage. Branded: only "what is {company}" and one "{company} vs {competitor}" per main competitor. Write them as a buyer would type them.
4. **Look for evidence.** If `work/<slug>/demand-sources.csv` exists, match each candidate to its rows. If not, run what you can now: Search Console queries (`mcp__gsc__*`), keyword data (`mcp__ahrefs__*` or `mcp__seranking__*` or `mcp__dataforseo__*`), and WebSearch for forum threads asking the same thing. Fill `evidence_source` and `evidence_detail`. No connector and no file: say so and suggest running `demand-data` first.
5. **Cut.** Set `kept` to no, with `why_cut`, for every candidate with no evidence, every duplicate, and every question off what the company sells. Leave `ai_cites_sources` as not-checked: part 3 fills it.
6. **Show the list.** Print the kept questions grouped by type, with the count per type and the evidence count behind each.

## End state

- [ ] `work/<slug>/question-sheet.csv` holds 40 to 60 kept questions, four types present.
- [ ] Every kept question has an evidence source and a detail.
- [ ] Branded questions limited to "what is" and "vs".
- [ ] Every cut has a reason.

## Finish with

The decision for the user, in one to three lines: which questions they should read again with someone who sells the product, and whether the list is ready for `ai-engine-read` (part 3) or needs `demand-data` (part 2) first.

# 1. Buyer questions

**The question this part answers:** which questions actually bring money to a business through AI search?

## Why it matters

Everything after this part is measured on this list. Track the wrong questions and you can "win" AI search without a single new customer. Most lists fail the same way: they are full of questions nobody types, or questions where AI gives an answer from its own memory and cites nothing, so there is no page to earn.

## Inputs

- The company's site: what it sells, to whom, against whom.
- The demand data from part 2 (`work/<slug>/demand-sources.csv`), once it exists.
- Two to five main competitors, named.

## Output

`work/<slug>/question-sheet.csv`: 40 to 60 questions, copied from [`question-sheet.csv`](question-sheet.csv). Each one has a type, a buyer, a funnel stage and the evidence that buyers really ask it.

## The four types

| Type | What it looks like | Why you track it |
|---|---|---|
| Branded | "what is {company}", "{company} pricing" | What AI says about you. Shown apart, never in the headline |
| Comparison | "{company} vs {competitor}", "{competitor} alternatives" | The buyer is choosing. AI often decides here |
| Solution-aware | "best {category} for {buyer}", "{category} tools for {use case}" | The buyer knows the category and wants a shortlist |
| Problem-aware | "how do I {job} without {pain}" | The buyer has the problem and not yet the category. The widest door |

## Principles

- **Keep a question only if buyers type it and AI cites sources on it.** Buyers type it: it shows up in Search Console, a keyword tool, a sales call or a forum thread, in the buyer's own words. AI cites sources: when you ask it, the answer links to pages. No sources means no page to earn.
- **Few branded questions.** One "what is {company}" and one "{company} vs {competitor}" per main competitor is enough. Every other question names no brand. That is the number your work can move.
- **Write the question the way the buyer would type it,** not the way your marketing team would phrase it.
- **One buyer per question.** If two buyers ask it differently, that is two questions.

## Columns of the sheet

| Column | Fill with |
|---|---|
| `id` | q01, q02... never reused |
| `question` | the buyer's words |
| `type` | branded, comparison, solution-aware or problem-aware |
| `buyer` | the role or situation of the person asking |
| `funnel_stage` | problem, shortlist, choice |
| `branded` | yes or no (names your company) |
| `evidence_source` | search-console, keyword-tool, sales-call, forum, support, other |
| `evidence_detail` | the query, the call date, the thread URL |
| `ai_cites_sources` | yes, no or not-checked (filled after the first read in part 3) |
| `kept` | yes or no |
| `why_cut` | one line when kept is no |

## Done when

- [ ] 40 to 60 kept questions, all four types present.
- [ ] Every kept question has an evidence source and a detail you can open.
- [ ] Branded questions are only the "what is" and the "vs" ones.
- [ ] Every question checked once in part 3 for sources, and the ones with none are cut.
- [ ] Someone who sells the product read the list and said "yes, buyers ask that".

## The decision it feeds

Which questions you will track every day in part 3, and so what "winning" means for the next months.

## Before and after

- **Before:** nothing. Start here, or with part 2 if you already have the data at hand.
- **After:** [2. Demand data](../2-demand-data/) backs each question with evidence. [3. AI engines](../3-ai-engines/) reads them every day.

**Run it:** open Claude Code in this repo and say "draft the buyer questions for {company}". Skill: [`buyer-questions`](../.claude/skills/buyer-questions/SKILL.md).

# 6. Asset ideas

**The question this part answers:** what should you publish so AI has a reason to cite you instead of someone else?

## Why it matters

AI engines cite pages that hold something the others do not: a number, a tool, a clear comparison, proof. A tenth article that says what nine others already say gives them no reason to pick yours. This part turns each lost question into ideas for pages that earn the citation.

## Inputs

- The lost questions and their causes from part 4, mainly "no page" and "weaker page".
- The pages AI cites on those questions: what they hold, what they miss.
- What only your company has: product data, customer results, expert people, internal know-how.

## Output

`work/<slug>/asset-ideas.csv`, copied from [`asset-ideas.csv`](asset-ideas.csv). Ideas tied to questions, marked, with a produce or skip decision.

## The 6 families

| Family | Examples | Earns citations because |
|---|---|---|
| Data | an index, a benchmark, a yearly report, a price tracker | AI quotes numbers it cannot find elsewhere |
| Tools | a calculator, a checker, a template, a generator | People link to things they use, and AI follows the links |
| Proof | case studies, before and after, teardown of real work | Answers to "does it work for X" need evidence |
| Reference | glossaries, specs, standards, how-to guides, docs | AI uses clear definitions and steps as building blocks |
| Community | answers, threads, expert roundups, user stories | AI reads what real people say about a category |
| Media | videos, podcasts, webinars with transcripts | Engines cite videos, and transcripts make them readable |

Three formats come back on almost every account:

- **Comparison pages:** you against one competitor, alternatives to a competitor, the best tools for your buyer. Honest: say who should pick the competitor. AI cites balanced pages, not ads.
- **Data pages:** one public page built on data nobody else shows, every number sourced.
- **Weekly articles:** one per lost question that needs a page, each adding something the cited pages lack.

## Principles

- **Every idea names the question it should win.** No question, no idea.
- **Say what it adds.** One line: what this page holds that the pages AI cites today do not.
- **Only you can make it.** The best ideas use data, people or proof your competitors cannot copy.
- **Mark ideas, then decide by hand.** The sheet has simple 1 to 3 marks. Weigh them your way. A person decides produce or skip.

## Columns of the sheet

| Column | Fill with |
|---|---|
| `idea_id` | a01, a02... |
| `question_ids` | the part 1 ids it serves, separated by `;` |
| `family` | data, tools, proof, reference, community, media |
| `format` | comparison page, data page, article, calculator, video... |
| `title` | a working title in the buyer's words |
| `adds` | what it holds that the cited pages do not |
| `only_us` | 1 to 3: how hard it is for a competitor to copy |
| `demand` | 1 to 3: how much the questions it serves are asked (part 2) |
| `fit` | 1 to 3: how close to what you sell |
| `effort` | 1 to 3: 1 is quick, 3 is a project |
| `decision` | produce, skip, later |
| `why` | one line, mainly when a high-marked idea is skipped |

## Done when

- [ ] Every lost question with cause "no page" or "weaker page" has at least one idea.
- [ ] Every idea has its question, family, the "adds" line and the four marks.
- [ ] Every idea has a decision, and every skipped idea with high marks has a reason.
- [ ] The produce list fits what your team can ship, by week.

## The decision it feeds

What gets written or built next, and in which order.

## Before and after

- **Before:** [4. Citations](../4-citations/) and [5. Weekly decisions](../5-weekly-decisions/).
- **After:** the page ships on your site; [8. Site realignment](../8-site-realignment/) makes sure AI can read it, and [3. AI engines](../3-ai-engines/) shows whether it gets cited.

**Run it:** "find asset ideas for {company}". Skill: [`asset-ideas`](../.claude/skills/asset-ideas/SKILL.md).

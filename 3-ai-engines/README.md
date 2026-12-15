# 3. AI engines

**The question this part answers:** on each buyer question, what does each AI engine answer today, who does it name, and which pages does it cite?

## Why it matters

This is the scoreboard. Without it you are guessing which questions you win, and you cannot tell later whether a change worked. AI answers move from one run to the next, so one screenshot proves nothing. A daily read on every question, on every engine, does.

## Inputs

- The kept questions from part 1 (`work/<slug>/question-sheet.csv`).
- An AI visibility tracker (Peec or similar) that asks the questions on a schedule, or a way to read answers yourself.
- The engines: ChatGPT, Perplexity, Claude, Google AI Overviews. Add others your buyers use.

## Output

`work/<slug>/answer-log.csv`, copied from [`answer-log.csv`](answer-log.csv). One row per answer: the date, the engine, who was named and in what order, and every page cited.

## Principles

- **Every question, every day.** A tracker does this for you. By hand, pick a fixed day and the same wording each time.
- **About 6 reads per engine before you trust a claim.** Then write it with its count: "named first in 4 of 6 answers". Under 5 reads, it is "directional".
- **The headline counts unbranded questions only.** The share of unbranded questions where AI names you. Branded questions are reported apart, as what AI says about you.
- **Same wording, same country, same language, every time.** Change one and you are measuring something else.
- **Log the cited pages, not only the mentions.** Being named and being cited are different things, and the cited pages are where part 4 starts.
- **Engines disagree.** Report each engine on its own before any total.

## Columns of the log

| Column | Fill with |
|---|---|
| `date` | YYYY-MM-DD of the answer |
| `question_id` | from part 1 |
| `engine` | chatgpt, perplexity, claude, google-aio, other |
| `read` | 1, 2, 3... the read number for that question, engine and day |
| `company_named` | yes or no |
| `company_position` | 1 for first named, 2 for second... blank if not named |
| `first_named` | the brand named first |
| `others_named` | every other brand, separated by `;` |
| `cited_urls` | every cited URL, separated by `;` |
| `own_page_cited` | yes or no |
| `notes` | wrong facts AI said about you, odd answers |

## Done when

- [ ] Every kept question read on every engine you track, with about 6 reads each for the first baseline.
- [ ] Every row dated, every cited URL logged.
- [ ] One line per engine: share of unbranded questions where you are named, with the number of answers behind it.
- [ ] Branded answers summarised apart: what AI says about you, and anything it gets wrong.
- [ ] Questions with no cited sources marked in part 1 and cut.

## The decision it feeds

Which questions are won, which are lost and to whom. Part 4 picks up every lost one.

## Before and after

- **Before:** [1. Buyer questions](../1-buyer-questions/) and [2. Demand data](../2-demand-data/).
- **After:** [4. Citations](../4-citations/) explains each lost question.

**Run it:** "read the AI answers for {company}". Skill: [`ai-engine-read`](../.claude/skills/ai-engine-read/SKILL.md).

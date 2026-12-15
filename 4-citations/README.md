# 4. Citations

**The question this part answers:** which questions do you win, where do competitors show up instead, and why is each lost question lost?

## Why it matters

AI engines build their answers from pages they trust. When a competitor is named and you are not, there is almost always a page behind it: a comparison, a list, a review site, a forum thread, the competitor's own guide. Find those pages and you know what to fix. Skip this step and every lost question gets the same answer ("write more content"), which rarely moves anything.

## Inputs

- The answer log from part 3 (`work/<slug>/answer-log.csv`), with cited URLs.
- Backlink data on the cited pages (Ahrefs, SE Ranking or DataForSEO).
- The live cited pages, read with WebFetch.

## Output

`work/<slug>/citation-gaps.csv`, copied from [`citation-gaps.csv`](citation-gaps.csv). One row per lost question: who wins it, the pages AI cites, the one cause and the one next step. Plus the list of cited third-party pages worth getting onto.

## Principles

- **A lost question gets one cause and one next step.** The causes that cover most cases:
  - *AI cannot read your page:* blocked in robots.txt, rendered only in JavaScript, not indexed.
  - *No page answers it:* you have nothing on this question.
  - *Your page is weaker:* you have a page, the cited ones answer better, more directly or with proof you lack.
  - *Other sites decide it:* the answer is built from lists, reviews or threads you are not on.
- **Win and loss are counted over answers, not one read.** "Competitor first in 5 of 6" is a loss; "you first in 1 of 6" is not a win.
- **The pages AI already cites are the shortest path.** Being added to a page AI quotes often beats publishing a new one. Look at who links to those pages too: backlinks on the cited pages are part of why they are cited.
- **Note what AI gets wrong about you.** A wrong price or an old feature in an answer has a source page. Find it.

## Columns of the sheet

| Column | Fill with |
|---|---|
| `question_id` | from part 1 |
| `question` | the words |
| `result` | won, lost, mixed |
| `answers_read` | how many answers the result is based on |
| `winner` | the brand named first most often |
| `top_cited_urls` | the pages cited most often, separated by `;` |
| `cited_page_type` | own-site, competitor-site, list, review-site, forum, video, news, docs |
| `cause` | cannot-read, no-page, weaker-page, other-sites-decide |
| `evidence` | the line that shows the cause (a robots rule, a missing URL, the cited page's answer) |
| `next_step` | one action, one owner |
| `part` | which part does it: 6 (asset), 7 (forum), 8 (site), or outreach to a cited page |

## Done when

- [ ] Every lost question has exactly one cause with its evidence and one next step.
- [ ] The third-party pages AI cites most often are listed, with whether you appear on them.
- [ ] Backlinks pulled for the top cited pages.
- [ ] Every wrong fact AI says about you is traced to a page, or marked "source not found".

## The decision it feeds

What to change first, in part 5, and which part of the system does it: a new asset (6), a forum angle (7), a site fix (8), or a request to a page AI already cites.

## Before and after

- **Before:** [3. AI engines](../3-ai-engines/).
- **After:** [5. Weekly decisions](../5-weekly-decisions/) picks one change per lost question.

**Run it:** "find the citation gaps for {company}". Skill: [`citation-gaps`](../.claude/skills/citation-gaps/SKILL.md).

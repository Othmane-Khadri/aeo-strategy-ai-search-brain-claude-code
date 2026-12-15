# 2. Demand data

**The question this part answers:** what do buyers really type and say before they buy, and what are competitors already paying to be found for?

## Why it matters

A question list written from a desk is a guess. Demand data turns it into evidence: real queries, real words from calls, real threads. It also tells you which topics make money, because a competitor that keeps paying for a keyword month after month is paying because it converts.

## Inputs

| Source | What you take from it |
|---|---|
| Search Console | The queries the site already shows up for, with impressions and clicks. What you already earn |
| Ahrefs, SE Ranking or DataForSEO | Volume and difficulty for each topic, who ranks, the keywords competitors buy ads on |
| A live Google search | Whether the competitor's ad is still running today |
| Sales calls and support tickets | The buyer's exact words, objections and the alternatives they named |
| Competitors' sites | Their pricing, comparison and "alternatives" pages: the questions they think matter |
| Forums and online communities | Complaints, comparisons and "what do you use for..." threads, in the buyer's words |
| Web research | Review sites, analyst lists, news that changes what buyers ask |

## Output

`work/<slug>/demand-sources.csv`, copied from [`demand-sources.csv`](demand-sources.csv). One row per signal, each linked to a question id from part 1 when it backs one.

## Principles

- **Search Console first.** It is the only source that shows what your own site already earns.
- **Paid keywords are a money signal, but check them live.** Keyword tools list ads that may have stopped weeks ago. Keep a paid keyword only when the competitor's ad shows on Google today, and note the date you checked.
- **Quote buyers word for word.** A paraphrased call note loses the exact phrase people type into AI.
- **Date every pull.** Volumes, rankings and ads change.
- **Signals that back no question are leads, not noise.** Add them to part 1 as candidate questions.

## Columns of the sheet

| Column | Fill with |
|---|---|
| `source` | search-console, ahrefs, se-ranking, dataforseo, google-live, sales-call, support, competitor-site, forum, web |
| `date_pulled` | YYYY-MM-DD |
| `query_or_quote` | the query, or the buyer's sentence word for word |
| `metric` | impressions, clicks, monthly volume, ad seen yes/no, thread replies |
| `value` | the number, as the tool gave it |
| `where` | URL, call date, ticket id |
| `question_id` | the part 1 id it backs, or blank |
| `signal` | organic-demand, paid-competitor, buyer-words, competitor-claim |
| `notes` | anything a person should read |

## Done when

- [ ] Search Console pulled for the last 3 to 12 months, or noted as not connected.
- [ ] Volume and difficulty for every candidate topic, from one tool, with the date.
- [ ] Every paid keyword you keep has a live ad check with a date.
- [ ] At least a handful of buyer quotes from calls or support, word for word.
- [ ] Every kept question in part 1 has at least one row here.

## The decision it feeds

Which candidate questions stay on the list in part 1, and which topics are worth money in part 6.

## Before and after

- **Before:** [1. Buyer questions](../1-buyer-questions/) drafts the candidates.
- **After:** back to part 1 to cut questions with no evidence, then [3. AI engines](../3-ai-engines/).

**Run it:** "pull the demand data for {company}". Skill: [`demand-data`](../.claude/skills/demand-data/SKILL.md).

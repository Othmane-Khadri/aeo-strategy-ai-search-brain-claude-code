---
name: weekly-decision
description: Use when someone says "run the weekly decision", "did last week's change work", "what do we change this week", "weekly AEO review", or "Friday review". Reads every change under test against untouched questions, then picks at most one new change per lost question.
---

# Weekly decision (part 5)

Read `5-weekly-decisions/README.md` and the repo `CLAUDE.md` first. Needs `work/<slug>/citation-gaps.csv` and a fresh answer log. If `work/<slug>/decision-log.md` is missing, copy the template and treat this as week one.

## Steps

1. **Refresh the read.** Ask whether the answer log is current. If not, run `ai-engine-read` for the last 7 days first.
2. **Read last week's changes.** For each change under test in the log: named count before and after, in answers, with both windows' dates. Do the same for questions nobody touched (the control).
3. **Verdict.** worked, did not, or too early. "Worked" only when the changed question moved more than the control. Too few answers on either side: too early.
4. **Money check.** With `mcp__posthog__*` or `mcp__analytics__*`, pull visits and signups whose source is an AI engine (chatgpt.com, perplexity.ai, claude.ai, gemini.google.com and similar referrers), this week against last. Not connected: write it.
5. **Pick new changes.** From `citation-gaps.csv`, for lost questions not under test, take the next step already written there. At most one per question. Ask the user for the owner and date of each.
6. **Write the entry.** Add the dated block at the top of `work/<slug>/decision-log.md`.

## End state

- [ ] Every change under test has before, after, control and a verdict.
- [ ] No new change on a question still under test.
- [ ] Every new change has its question, cause, part, owner and date.
- [ ] AI traffic line filled, or marked not connected.

## Finish with

The decision, in one to three lines: what ships this week, what is stopped, and what waits for more answers.

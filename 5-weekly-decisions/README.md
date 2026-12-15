# 5. Weekly decisions

**The question this part answers:** did last week's change work, and what do you change next week to win AI answers?

## Why it matters

AI search rewards the teams that change one thing, measure it and keep going. Teams that change ten things at once cannot tell what worked, so they repeat what feels busy. One page a week, one decision per line, read against last week, keeps the loop honest.

## Inputs

- The citation gaps from part 4.
- Last week's decision log (`work/<slug>/decision-log.md`).
- This week's answers from part 3.
- Traffic and signups from AI engines (PostHog or GA4), when connected.

## Output

A new dated entry at the top of `work/<slug>/decision-log.md`, copied from [`decision-log.md`](decision-log.md).

## Principles

- **One change per question at a time.** Then leave it alone until you can read the result.
- **Compare against questions you did not touch.** If every question moved, the engine changed, not your work.
- **Read results in counts of answers,** before and after, with the dates of both windows.
- **Every line ends in an action with an owner,** or it is cut.
- **Money beats mentions.** When analytics are connected, check whether visits and signups from AI engines moved, not only the share of answers.
- **Say "too early" when it is too early.** A change from three days ago has no result yet.

## Done when

- [ ] Every change still under test has a line: before, after, the control, and a verdict (worked, did not, too early).
- [ ] At most one new change per lost question, none on a question still under test.
- [ ] Every new change names the question, the cause from part 4, the owner and the date.
- [ ] One line on AI traffic and signups, or "analytics not connected".

## The decision it feeds

What ships this week, from parts 6, 7 and 8.

## Before and after

- **Before:** [4. Citations](../4-citations/).
- **After:** the change goes to [6. Asset ideas](../6-asset-ideas/), [7. Forum angles](../7-forum-angles/) or [8. Site realignment](../8-site-realignment/). Next week, back here.

**Run it:** "run the weekly decision for {company}". Skill: [`weekly-decision`](../.claude/skills/weekly-decision/SKILL.md).

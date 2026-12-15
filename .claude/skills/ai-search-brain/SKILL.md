---
name: ai-search-brain
description: Use when someone says "start the AI search brain", "start the AI search brain for {company}", "set up our AEO strategy", "run the AI search brain", "what's next for {company}", "where are we on {company}", "check my connectors", or opens this repo for the first time and asks where to begin. The entry point. It sets up the company once, checks which tools are connected, runs the eight parts in order with the user, and keeps the rhythm (AI answers read every day, one decision every week).
---

# AI search brain (start here)

Read the repo `CLAUDE.md` first. This skill does no part's work itself: it sets up, routes and remembers. Each part's skill does the work.

## Steps

1. **The company, once.** Use a lowercase slug for `work/<slug>/`. If `work/<slug>/company.md` exists, read it and go to step 2. Else ask in one message: the company name and site, what it sells and to whom, 2 to 5 competitors, and the country and language its buyers search in. Write the answers to `work/<slug>/company.md`. Every part reads this file instead of asking again.
2. **Check what is connected.** For each job in the `CLAUDE.md` tool map, look for tools named `mcp__<server>__*` or `mcp__claude_ai_<Vendor>__*` (search for them by name if your tools load on demand). Match by job, not only by name: a server with another name that does the same job counts. Where one exists, make one free, read-only call to prove it answers (list the Search Console properties, the tracker's projects, the GitHub repo). A call that could cost credits is skipped and marked "found, not tested". Write `work/<slug>/connectors.md`: one row per job with connected, found not tested, error or missing, and the route each part will take, first choice or fallback. Check again when the file is older than 7 days or the user says they connected something.
3. **Where are we.** Read `work/<slug>/state.md`. If it is missing, create it with the plan below and every part marked not started.
4. **Run the next part.** Take the next part in the plan, say which tools it will use from `connectors.md`, and run its skill. When the part ends on a decision, stop and ask for it. Write the date, the output file and the decision in `state.md`. Never run two parts without the user's go in between.
5. **Keep the rhythm.** Once the first week is done, offer to schedule the two runs that repeat: the AI answer read (part 3) every day, and the weekly decision (part 5) on a fixed day. Use whatever scheduler the user has, for example Claude Code's `/schedule`, or a cron job that runs `claude -p "read the AI answers for {company}"` in this folder. Set nothing up without the user's yes.

## The plan

| When | Parts |
|---|---|
| First week | 1 buyer questions, 2 demand data, 1 again to cut, 3 AI engines, 4 citations, 8 site realignment |
| Every day | 3: one read of every question on every engine. Claims wait for about 6 reads |
| Every week | 5 weekly decision, then 6 asset ideas or 7 forum angles for the questions it picks |

## End state

- [ ] `company.md`, `connectors.md` and `state.md` exist in `work/<slug>/`.
- [ ] Every part run so far is in `state.md`, with its date, output file and decision.
- [ ] The user knows which tools are connected, which route each part takes, and the one connector that would help most.

## Finish with

What is connected and the route each part will take, the part that just ran and its decision, and the next part with the phrase that runs it.

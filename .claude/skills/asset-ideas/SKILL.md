---
name: asset-ideas
description: Use when someone says "find asset ideas", "what should we publish to get cited by AI", "content ideas for lost questions", "comparison page ideas", "data page ideas", or "lead magnet ideas for AI search". Turns lost questions into ideas across six families, each saying what it adds over the pages AI cites today.
---

# Asset ideas (part 6)

Read `6-asset-ideas/README.md` and the repo `CLAUDE.md` first. Needs `work/<slug>/citation-gaps.csv`. Copy `6-asset-ideas/asset-ideas.csv` to `work/<slug>/` if missing.

## Steps

1. **Pick the questions.** Take lost questions whose cause is no-page or weaker-page, plus any the user names.
2. **Read what is cited.** For each, WebFetch the top cited pages (from the gaps sheet). List what they hold: data, tool, proof, definitions, opinions. List what none of them hold.
3. **Ask what only the company has.** Product data, customer results, people with expertise, a free tool it could build. Ask the user once, in one message, and wait.
4. **Draft ideas.** For each question, 2 or 3 ideas across the six families (data, tools, proof, reference, community, media). Always consider a comparison page when a competitor wins, and a data page when the cited pages quote numbers. Each idea: title in the buyer's words and one "adds" line.
5. **Check it is new.** WebSearch each title. If a page already offers the same thing, rewrite the "adds" line or drop the idea.
6. **Mark.** Fill only_us, demand (from `work/<slug>/demand-sources.csv`), fit and effort, 1 to 3. Leave `decision` blank.

## End state

- [ ] Every chosen lost question has at least one idea.
- [ ] Every idea has its questions, family, format, title, "adds" line and four marks.
- [ ] No idea that already exists elsewhere in the same form.

## Finish with

The 5 ideas with the strongest marks, side by side, and the decision for the user: mark each produce, skip or later, and name who builds the first one.

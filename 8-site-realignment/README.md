# 8. Site realignment

**The question this part answers:** can AI read your site, and does it describe you the way you want to be described?

## Why it matters

Two quiet problems undo everything else. First, AI crawlers are blocked, or the page only exists after JavaScript runs, so the engines never read it. Second, the site says five different things about what you do, so AI repeats an old or vague version of you. Fixing both is often the cheapest win in the whole system.

## Inputs

- The live site: robots.txt, llms.txt, sitemap, the key pages.
- The site's code, when you have it (GitHub or a local repo).
- What AI says about you on branded questions (part 3), and what it gets wrong (part 4).
- The one sentence you want AI to say about you: who it is for, what it does, why it is different.

## Output

`work/<slug>/realignment-checklist.md`, copied from [`realignment-checklist.md`](realignment-checklist.md), with each item passed or failed and the evidence. Fixes are written as a list or a draft pull request. A person ships them.

## Principles

- **Positioning first, then the technical fixes.** Write the sentence you want AI to repeat, get the founder to sign it, then make every page, title and schema say the same.
- **Check as a crawler, not as a browser.** Fetch the raw HTML. If the answer is missing without JavaScript, many AI crawlers miss it too.
- **Allow the AI crawlers you want to be read by,** on purpose, in robots.txt. Blocking them by accident is common.
- **The same facts everywhere.** Name, category, description and prices match across your site, your listings and your profiles. AI notices when they disagree.
- **Never delete a page that has traffic, links or AI citations.** Redirect it.
- **Evidence on every fix.** A fetched line, a Search Console number, an AI answer. No guess.

## Done when

- [ ] Every item in the checklist is pass, fail with evidence, or not checked with the reason.
- [ ] The positioning sentence is written and signed by someone who can sign it.
- [ ] Every fail has one fix, written as a task or in a draft pull request.
- [ ] Nothing shipped without a person reading it.

## The decision it feeds

Which fixes ship first, ranked by the questions they serve.

## Before and after

- **Before:** [3. AI engines](../3-ai-engines/) shows what AI says about you, [4. Citations](../4-citations/) flags "cannot read" causes.
- **After:** [3. AI engines](../3-ai-engines/) shows whether AI now describes you right. Then [5. Weekly decisions](../5-weekly-decisions/) again.

**Run it:** "check the site realignment for {company}". Skill: [`site-realignment`](../.claude/skills/site-realignment/SKILL.md).

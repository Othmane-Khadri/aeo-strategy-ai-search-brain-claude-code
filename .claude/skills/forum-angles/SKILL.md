---
name: forum-angles
description: Use when someone says "find forum angles", "which communities does AI cite", "thread ideas for our questions", "community posts for AI search", or "what should we post in online communities". Finds the communities AI cites on each question and drafts 2 or 3 angles per question for a person to write.
---

# Forum angles (part 7)

Read `7-forum-angles/README.md` and the repo `CLAUDE.md` first. Needs `work/<slug>/answer-log.csv`. Copy `7-forum-angles/angle-sheet.csv` to `work/<slug>/` if missing. This skill drafts angles. It never posts.

## Steps

1. **Find the cited communities.** From the answer log, list cited URLs that are forum or community threads, grouped by community and by question. Questions with none: skip them and say so.
2. **Read the cited threads.** WebFetch the most cited thread per question. Note the title pattern, the length, the tone, and what the top replies say.
3. **Read the rules.** Find each community's rules page and note what is allowed: self-promotion, links, disclosure, post types.
4. **Find fresh threads.** WebSearch each question with the community's name, limited to the last few days. List threads that look like the cited ones, where a reply would help.
5. **Draft angles.** 2 or 3 per question: a first-hand story, a comparison, a how-to. Each with the community, the cited thread as proof, the format (new post or reply), one angle line and an opening line in the buyer's words. No pitch, no link, no brand voice.
6. **Self-check.** For each angle: would a regular of this community upvote it? Does it follow every rule noted in step 3? Rewrite or drop.

## End state

- [ ] Every question with cited community threads has 2 or 3 angles.
- [ ] Every angle names its community and a cited thread.
- [ ] Rules checked and dated per community.
- [ ] No pitch and no link in any angle.

## Finish with

The angles grouped by community, and the decision for the user: keep or kill each one, and who writes the kept ones this week.

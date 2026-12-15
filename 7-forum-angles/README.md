# 7. Forum angles

**The question this part answers:** on which questions do online communities shape the AI answer, and what would a real member write there?

## Why it matters

On many buyer questions, AI engines quote forum threads and community answers as much as company pages. Buyers trust people who have used the product, and so do the engines. Showing up there, in a useful way, can win a question no page on your site will.

## Inputs

- The question sheet (part 1) and the answer log (part 3).
- The community threads AI cites on each question, from the cited URLs in part 3.
- The rules of each community.
- Your company's real stories: what users struggled with, what they switched from, what worked.

## Output

`work/<slug>/angle-sheet.csv`, copied from [`angle-sheet.csv`](angle-sheet.csv). Two or three angles per question, each tied to a community AI already cites.

## Principles

- **Only in the communities AI already cites on that question.** A great post in a community the engines never read does not move the answer.
- **Two or three angles per question,** not one: a first-hand story, a comparison, a how-to. Different angles get cited on different engines.
- **Reply before you post.** A helpful answer in a fresh thread that looks like the cited ones carries less risk than a new post.
- **Written like someone who has been there.** No pitch, no link, no brand voice. If a regular member would not upvote it, it does not go.
- **Read the rules first.** Every community has its own. Break one and the post, and maybe the account, is gone.
- **Every angle traces back to its buyer question.** That is how you know later whether it worked.
- **Be honest about who you are** when the community asks for it. Follow each community's disclosure rules.

## Columns of the sheet

| Column | Fill with |
|---|---|
| `angle_id` | f01, f02... |
| `question_id` | from part 1 |
| `community` | the community's name |
| `cited_thread` | a thread AI cites on this question, as proof the community counts |
| `format` | new post, reply to a fresh thread, reply to the cited thread |
| `angle` | one line: the story or point of view |
| `title_or_opening` | the first line, in the buyer's words |
| `rules_checked` | yes or no, with the date |
| `decision` | keep, kill |
| `live_url` | once posted |

## Done when

- [ ] Every question where AI cites community threads has 2 or 3 angles.
- [ ] Every angle names a community AI cites on that question, with the thread as proof.
- [ ] Rules checked for every community.
- [ ] No angle contains a pitch or a link.
- [ ] A person kept or killed each angle.

## The decision it feeds

Which threads and replies get written this week, and in which community.

## Before and after

- **Before:** [3. AI engines](../3-ai-engines/) shows which communities are cited, [4. Citations](../4-citations/) shows where "other sites decide it".
- **After:** writing and posting stay with a person. [3. AI engines](../3-ai-engines/) shows whether the thread gets cited.

**Run it:** "find forum angles for {company}". Skill: [`forum-angles`](../.claude/skills/forum-angles/SKILL.md).

# Rules for every skill in this repo

This repo is a system for getting one company named in AI answers (ChatGPT, Perplexity, Claude, Google AI Overviews) on the questions its buyers ask. Eight parts, one folder each, one starter skill each. Every skill reads the README of its folder before it starts.

## Where the work goes

- Templates live in the numbered folders. Never edit them.
- Each run copies the template it needs into `work/<company-slug>/` and fills the copy. `work/` is in `.gitignore`, so your data never ships if you fork this repo.
- Each part reads the output of the part before it from `work/<company-slug>/`. If that file is missing, stop and say which skill makes it.
- `ai-search-brain` (start here) writes three files every part reads: `company.md` (the company, asked once), `connectors.md` (which tools are connected and the route each part takes) and `state.md` (which parts are done, with their decisions). If `company.md` exists, never ask for the company again.

## Tool map

Server names below match `connectors/.mcp.json.example`. Rename them there and here together. A tool connected through claude.ai instead shows up as `mcp__claude_ai_<Vendor>__*`: same job, use it the same way.

| Job | First choice | Fallback |
|---|---|---|
| What people already search to find the site | Search Console (`mcp__gsc__*`) | A Performance export (CSV) dropped in `work/<slug>/exports/` |
| Keyword volume, difficulty, who ranks | Ahrefs (`mcp__ahrefs__*`) or SE Ranking (`mcp__seranking__*`) | DataForSEO (`mcp__dataforseo__*`), or a CSV export from any SEO tool |
| Keywords competitors pay for, checked live today | SE Ranking or DataForSEO, then a live Google search | Search the keyword on Google yourself and note who shows an ad |
| What each AI engine answers, and which pages it cites | An AI visibility tracker such as Peec (`mcp__peec__*`) | DataForSEO's AI answer endpoints if your plan has them, or answers pasted by hand into the answer log |
| Pages, forums, reviews, competitors' sites | Claude Code's built-in WebSearch and WebFetch | Paste the page text |
| Visits, signups, what came from AI | PostHog (`mcp__posthog__*`) or GA4 (`mcp__analytics__*`) | An analytics export |
| The site's code (robots.txt, llms.txt, schema, titles) | GitHub (`mcp__github__*`) or the local repo | `curl -sL` on the live pages. WebFetch drops the `<head>` (titles, meta tags, JSON-LD) |

Some large forums refuse Claude Code's web tools. A WebSearch that names one of them in `allowed_domains` fails with "domains are not accessible to our user agent". Put the forum's name in the query text instead, never in the domain filter, and when a thread will not open, ask the user to paste its text.

Setup for each one: `connectors/README.md`.

## Rules

1. **Every number comes from this run.** It comes from a tool call or a file read in the same session, and the output says which. Never a number from memory, never an estimate presented as data.
2. **Date every AI answer.** Answers change from one run to the next. An undated answer is not evidence.
3. **Read a question several times before you believe it.** Ask each question about 6 times per engine before you write a claim, and write the claim with its count: "named first in 4 of 6 answers". Under 5 reads, label the claim "directional".
4. **Unbranded questions are the headline.** A question that names the company scores high only because the name is in it. Show branded questions apart, as "what AI says about you".
5. **A lost question gets one cause and one next step.** Not a list of ten ideas.
6. **One change per question at a time.** Leave it alone until you can read the result, or nobody can tell what worked.
7. **Read-only by default.** No skill publishes, posts, merges, sends or spends on its own. They write drafts and files. A person ships.
8. **Forums and online communities:** only the ones AI already cites on the question, no pitch, no link in the post, written like someone who has been there.
9. **Missing data stops the run.** Say what is missing and which connector or file would give it. Never fill the gap with a guess.
10. **End on a decision.** Every run ends with what the person should decide or do next, in one to three lines.
11. **Use what is connected.** Read `work/<slug>/connectors.md` before you pick a route. Take the first choice in the tool map that is connected, else its fallback. Say in the output which route you used, and name the one connector that would make the part better.

## Skills

| Part | Skill | Reads | Writes |
|---|---|---|---|
| Start | `ai-search-brain` | the user's answers, the connected tools, `state.md` | `work/<slug>/company.md`, `connectors.md`, `state.md` |
| 1 | `buyer-questions` | the company's site, then the demand file from part 2 | `work/<slug>/question-sheet.csv` |
| 2 | `demand-data` | Search Console, Ahrefs or SE Ranking, sales notes, forums | `work/<slug>/demand-sources.csv` |
| 3 | `ai-engine-read` | the question sheet, the tracker | `work/<slug>/answer-log.csv` |
| 4 | `citation-gaps` | the answer log | `work/<slug>/citation-gaps.csv` |
| 5 | `weekly-decision` | the gaps, last week's log | `work/<slug>/decision-log.md` |
| 6 | `asset-ideas` | the gaps, the cited pages | `work/<slug>/asset-ideas.csv` |
| 7 | `forum-angles` | the question sheet, the answer log | `work/<slug>/angle-sheet.csv` |
| 8 | `site-realignment` | the live site, the answer log | `work/<slug>/realignment-checklist.md` |

Parts 1 and 2 loop once: `buyer-questions` drafts the list, `demand-data` puts evidence next to each question, then `buyer-questions` cuts every question with none.

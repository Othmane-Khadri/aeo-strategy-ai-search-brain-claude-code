<p align="center">
  <img src="assets/banner.svg" alt="AEO strategy: the AI search brain, an open-source AEO playbook in eight parts for Claude Code, from buyer questions to site realignment" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-8%20starter%20skills-3A2620?style=flat-square" alt="Claude Code: 8 starter skills">
  <img src="https://img.shields.io/badge/MCP-Search%20Console%20%C2%B7%20Ahrefs%20%C2%B7%20DataForSEO%20%C2%B7%20Peec-3A2620?style=flat-square" alt="MCP connectors: Search Console, Ahrefs, DataForSEO, Peec">
  <img src="https://img.shields.io/badge/license-MIT-D9A85E?style=flat-square" alt="MIT license">
</p>

# AEO strategy: the AI search brain we run, open-sourced

**An answer engine optimization strategy in eight parts, with a template and a starter Claude Code skill for each, to get your company named by ChatGPT, Perplexity, Claude and Google AI Overviews. Works with Search Console, Ahrefs, DataForSEO, SE Ranking, an AI visibility tracker such as Peec, PostHog or GA4, and GitHub.**

Buyers now ask AI which tool to pick, and AI answers with a shortlist. Most companies do not know which questions they lose, to whom, or why, so they publish more content and hope.

This is the structure we use to win a category in AI answers, as an AEO framework you can run yourself: find the questions that bring money, read every engine every day, explain each lost question, change one thing a week, and build the pages, forum answers and site fixes that earn the citation.

<p align="center">
  <img src="assets/how-it-works.svg" alt="How the AEO strategy works: buyer questions and demand data feed daily AI engine reads, citation gaps explain each lost question, a weekly decision picks one change, and asset ideas, forum angles and site realignment ship it" width="100%">
</p>

## The eight parts

| Part | Folder | The question it answers | Starter skill |
|---|---|---|---|
| 1 | [`1-buyer-questions/`](1-buyer-questions/) | Which questions actually bring money to a business through AI search? | `buyer-questions` |
| 2 | [`2-demand-data/`](2-demand-data/) | What do buyers really type and say, and what do competitors pay to be found for? | `demand-data` |
| 3 | [`3-ai-engines/`](3-ai-engines/) | What does each engine answer today, who does it name, which pages does it cite? | `ai-engine-read` |
| 4 | [`4-citations/`](4-citations/) | Which questions are lost, to whom, and why each one is lost? | `citation-gaps` |
| 5 | [`5-weekly-decisions/`](5-weekly-decisions/) | Did last week's change work, and what changes next week? | `weekly-decision` |
| 6 | [`6-asset-ideas/`](6-asset-ideas/) | What should you publish so AI has a reason to cite you? | `asset-ideas` |
| 7 | [`7-forum-angles/`](7-forum-angles/) | Where do online communities shape the answer, and what would a real member write? | `forum-angles` |
| 8 | [`8-site-realignment/`](8-site-realignment/) | Can AI read your site, and does it describe you right? | `site-realignment` |

Each folder holds a README (why it matters, inputs, output, principles, a "done when" checklist, how it connects to the next part) and one blank template you fill. Together they work as an AEO checklist for one company, from the first question list to the weekly loop.

## Start

```bash
git clone https://github.com/Othmane-Khadri/aeo-strategy-ai-search-brain-claude-code.git
cd aeo-strategy-ai-search-brain-claude-code
cp connectors/.mcp.json.example .mcp.json   # keep only the tools you have
claude
```

Then, in Claude Code: `/mcp` to sign in to each tool, and say **"start the AI search brain for {your company}"**. It asks about your company once, checks which of your tools are connected and picks the route for each part from them, then runs the eight parts in order with you, stopping at each decision. After the first week it offers to schedule the daily AI answer read and the weekly decision. Each part also runs on its own by its phrase. Full setup: [SETUP.md](SETUP.md).

Your filled sheets go to `work/<company>/`, which is in `.gitignore`.

## Not on these tools?

Every part has a fallback: a CSV export, a pasted answer, a manual Google search. [ADAPTING.md](ADAPTING.md) lists what each skill needs and has a prompt that remaps the skills to your own tools.

## What it will never do

- Publish, post, merge, send or spend on its own. Skills write drafts and files. A person ships.
- Post in a forum or online community. It drafts angles. A person writes and posts.
- Make up a number. Every figure comes from a tool call or a file in the same run, or the run stops and says what is missing.
- Trust one AI answer. Claims are written with their count, and thin samples are labelled directional.

## Layout

```
1-buyer-questions/   40-60 real questions per company; branded, comparison, solution-aware, problem-aware; kept only if buyers type it and AI cites sources on it
2-demand-data/       Search Console, Ahrefs, sales calls; competitors, forums, web research
3-ai-engines/        ChatGPT, Perplexity, Claude, AI Overviews; every question, every day
4-citations/         questions won and where competitors show up instead; why each lost question is lost; backlinks on the pages AI already cites
5-weekly-decisions/  did last week's change work; what to change next week to win AI answers
6-asset-ideas/       6 families: data, tools, proof, reference, community, media; comparison pages, data pages, weekly articles
7-forum-angles/      2-3 angles per question; only in the communities AI already cites
8-site-realignment/  llms.txt, robots.txt, schema, meta titles; positioning rewritten so AI describes you right
connectors/          Google Search Console MCP, Ahrefs, DataForSEO, an AI visibility tracker (e.g. Peec), SE Ranking + live Google ads, PostHog or GA4, GitHub
.claude/skills/      ai-search-brain (start here) and the eight starter skills
CLAUDE.md            rules every skill follows (AEO best practices, written as rules)
```

## What is not here

This is the structure, not the engine. [WHATS-NOT-HERE.md](WHATS-NOT-HERE.md) says plainly what the full system we run for companies adds on top.

## Status

Last checked on 15 Dec 2026: every skill read step by step against its folder, connector setups checked against each vendor's docs. MCP servers change often. If a step fails, open an issue or follow the vendor link in [connectors/README.md](connectors/README.md).

## License

[MIT](LICENSE). Use it, fork it, adapt it to your company.

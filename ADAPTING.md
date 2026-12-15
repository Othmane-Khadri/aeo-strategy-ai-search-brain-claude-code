# Adapting it to your tools

The skills name the tools we use, but none of the eight parts depends on one vendor. What matters is the capability. If your tool has it, the skill works.

## What each part needs

### Search and demand

| Capability | Used by | Today | Fallback |
|---|---|---|---|
| Queries your site shows up for, with impressions and clicks | `demand-data`, `buyer-questions`, `citation-gaps` | Search Console | Performance export, CSV |
| Keyword volume and difficulty | `demand-data`, `asset-ideas` | Ahrefs, SE Ranking, DataForSEO | Any SEO tool's export |
| Keywords a competitor buys ads on | `demand-data` | SE Ranking, DataForSEO | Search the keyword yourself, note the ads |
| Live Google results for a keyword | `demand-data` | DataForSEO | Search it yourself, with the date |
| Backlinks to a page | `citation-gaps` | Ahrefs, SE Ranking, DataForSEO | Skip, and say so in the sheet |

### AI answers

| Capability | Used by | Today | Fallback |
|---|---|---|---|
| Each question asked on each engine, on a schedule | `ai-engine-read` | An AI visibility tracker such as Peec | Ask each engine yourself and paste the answers |
| Per answer: date, engine, brands named in order, cited URLs | `ai-engine-read`, `citation-gaps`, `forum-angles` | Same | The answer log template has these columns |

### Site and results

| Capability | Used by | Today | Fallback |
|---|---|---|---|
| Visits and signups by referrer | `weekly-decision` | PostHog, GA4 | Analytics export |
| Read the site's code | `site-realignment` | GitHub | `curl -sL` the live pages (WebFetch drops titles, meta tags and JSON-LD) |
| Index status of a URL | `site-realignment` | Search Console | Mark "not checked" |

Common alternatives people use in these slots include Semrush, Similarweb, Moz, Plausible, Matomo, GitLab and other AI visibility trackers. Check what each one exposes before you remap: a tool can have the data in its app and not in its API or MCP server.

## The one thing you cannot drop

**Per answer, the date, the brands named in order and the cited URLs.** Parts 3, 4, 5 and 7 are built on them. A tracker that only gives a "visibility score" without the answers behind it cannot explain why a question is lost. If yours does that, log answers by hand for the questions that matter most.

## Remap the skills to your tools

Open Claude Code in the repo and paste:

```
Read CLAUDE.md, connectors/README.md and every .claude/skills/*/SKILL.md.
My tools are: {list your tools, and whether each has an MCP server connected}.
1. Run /mcp and list the tools each connected server exposes.
2. For each capability in ADAPTING.md, tell me which of my tools covers it, or that none does.
3. Update the tool map in CLAUDE.md and the tool names in each SKILL.md to my servers. Keep the fallbacks.
4. For each skill, make one read-only call per tool it uses, on my own data, and show me what came back.
Do not write, post or send anything in any of my tools.
```

## Check a new tool before you trust it

- **Paging.** When a list has many rows, does it return all of them? Compare rows received with the total the tool announces.
- **Silent fields.** Some fields only come back when you ask for them by name.
- **Lookup vs list.** Looking up one record can return less than listing many.
- **Dates.** Day or timestamp, and which time zone. The weekly comparison depends on it.
- **Answers vs scores.** Can you get the answer text and its cited URLs, or only a score?
- **Country and language.** Which ones the tool reads answers in, and whether you can set them.

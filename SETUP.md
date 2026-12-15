# Setup

About ten minutes if you already have accounts on the tools.

## 1. Get the repo and Claude Code

```bash
git clone https://github.com/Othmane-Khadri/aeo-strategy-ai-search-brain-claude-code.git
cd aeo-strategy-ai-search-brain-claude-code
```

Install Claude Code if you do not have it: [code.claude.com/docs](https://code.claude.com/docs/en/overview). MCP in Claude Code: [code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp).

## 2. Connect your tools

You need none of them to start: every skill has a fallback. The more you connect, the less you paste. Two ways, pick one per tool.

**claude.ai connectors.** In claude.ai, Settings → Connectors, add the tools that are listed there. Claude Code sees them when you are signed in with the same account.

**This repo's `.mcp.json`.**

```bash
cp connectors/.mcp.json.example .mcp.json
```

Delete the servers you do not use. Set the environment variables the remaining ones need in your shell (names only are in the file, never values). Then:

```bash
claude
/mcp
```

Pick each server and choose Authenticate. Step-by-step per tool, and what each one is used for: [connectors/README.md](connectors/README.md).

## 3. Run the parts

Say the phrase in Claude Code. The skill loads on its own.

Start with the first line. It sets up the company, checks your tools and runs the parts below in order with you. Each part also runs on its own.

| Part | Say | Skill |
|---|---|---|
| Start | "start the AI search brain for {company}" | `ai-search-brain` |
| 1 | "draft the buyer questions for {company}" | `buyer-questions` |
| 2 | "pull the demand data for {company}" | `demand-data` |
| 3 | "read the AI answers for {company}" | `ai-engine-read` |
| 4 | "find the citation gaps for {company}" | `citation-gaps` |
| 5 | "run the weekly decision for {company}" | `weekly-decision` |
| 6 | "find asset ideas for {company}" | `asset-ideas` |
| 7 | "find forum angles for {company}" | `forum-angles` |
| 8 | "check the site realignment for {company}" | `site-realignment` |

A good first week: 1, 2, back to 1 to cut, 3, 4, 8. Then 5 every week, with 6 and 7 as the gaps call for them.

**Keep it running.** Part 3 reads every question every day and part 5 decides once a week. `ai-search-brain` offers to schedule both after the first week, with Claude Code's `/schedule` or a cron job such as `claude -p "read the AI answers for {company}"` run from this folder. "What's next for {company}" picks up where you left off.

**Connected a new tool?** Say "check my connectors for {company}". The routes in `work/<company>/connectors.md` update, and every part uses the new tool from then on.

**If a phrase does not load the skill,** call it by name: `/buyer-questions`, `/demand-data`, and so on. Or say "use the buyer-questions skill".

## 4. Where your data goes

Each skill copies the blank template from its folder into `work/<company>/` and fills the copy. `work/`, `.mcp.json` and `.env` files are in `.gitignore`, so a fork never ships your data or keys.

## Troubleshooting

| What you see | What to do |
|---|---|
| A server shows as failed in `/mcp` | Run `claude mcp list`. For a local server, run its command by hand (for example `npx -y mcp-server-gsc`) to see the error. Check the environment variables are set in the shell you started `claude` from |
| Ahrefs answers "not found" | The URL ends in `/mcp/mcp`, not `/mcp` |
| Search Console returns no properties | Add the service account's email as a user on the property in Search Console |
| GA4 returns a permissions error | Turn on the Analytics Admin and Data APIs in the Google Cloud project, and give the credentials access to the property |
| DataForSEO rejects the login | Use the API login and password from the DataForSEO dashboard, not your website password |
| A skill stops with "missing file" | It needs the output of an earlier part. It names the skill to run first |
| A skill stops with "not connected" | Connect that tool, or use the fallback it names (an export, a paste) |
| A web search fails with "domains are not accessible to our user agent" | Some large forums refuse Claude Code's web tools. Search with the forum's name in the query instead of a domain filter, and paste a thread's text when it will not open |
| The tracker and the question sheet disagree | `ai-engine-read` lists the differences. Fix them in the tracker yourself: adding questions there can cost credits |

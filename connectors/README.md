# Connectors

The skills read your data through MCP servers you connect to Claude Code. You do not need all of them. Each one below says which part uses it and what to do without it.

Checked against each vendor's docs on 15 Dec 2026. MCP setups change often: if a step fails, follow the vendor link in the table.

## What each tool is for

| Tool | Used in parts | For | Without it |
|---|---|---|---|
| Google Search Console | 1, 2, 4, 8 | The queries your site already shows up for, indexing of key pages | A Performance export (CSV) in `work/<slug>/exports/` |
| Ahrefs | 2, 4 | Keyword volume and difficulty, who ranks, backlinks on cited pages | SE Ranking or DataForSEO, or any SEO tool's CSV export |
| DataForSEO | 2, 3, 4 | Keyword data, live Google results (who shows an ad today), AI answer endpoints on some plans | Ahrefs or SE Ranking, and a manual Google search for ads |
| An AI visibility tracker (for example Peec) | 3, 4, 7 | Every question asked on every engine on a schedule, with brands named and pages cited | Ask the engines yourself and paste answers into the answer log |
| SE Ranking + live Google ads | 2 | The keywords competitors buy ads on, then a live check that the ad still runs | DataForSEO for both, or search the keyword yourself and note the ads |
| PostHog or GA4 | 5 | Visits and signups that came from AI engines | An analytics export, or write "not connected" in the weekly log |
| GitHub | 8 | Reading the site's code, and draft fixes for a person to review | `curl -sL` on the live pages, and fixes as a task list |

The skills also use Claude Code's built-in WebSearch and WebFetch. Nothing to set up.

## Two ways to connect

**A. In claude.ai.** Settings → Connectors. Some of these tools have a connector there. Once added, Claude Code sees it when you are signed in with the same account.

**B. In this repo, with `.mcp.json`.** Copy the sample, keep only the servers you use, then sign in:

```bash
cp connectors/.mcp.json.example .mcp.json
claude          # start Claude Code in the repo
/mcp            # pick a server, then Authenticate
```

`.mcp.json` is in `.gitignore`. Values like `${DATAFORSEO_USERNAME}` are read from your shell environment, so the file itself holds no keys. Set them in your shell profile, never in a file you commit.

You can also add a server from the command line. `--scope project` writes it into `.mcp.json`:

```bash
# a remote server
claude mcp add --transport http --scope project <name> <url>
# a local server
claude mcp add --transport stdio --scope project --env KEY=value <name> -- <command> <args>
```

## Each tool

### Google Search Console

No official Google server at the time of writing. Two community servers are widely used:

- [`mcp-server-gsc`](https://github.com/ahonn/mcp-server-gsc) (in the sample): `npx -y mcp-server-gsc`, with `GOOGLE_APPLICATION_CREDENTIALS` pointing to a service account key file. Add the service account's email as a user on your Search Console property.
- [`mcp-gsc`](https://github.com/AminForou/mcp-gsc): `uvx mcp-search-console`, with OAuth or a service account.

### Ahrefs

Official remote server ([docs](https://docs.ahrefs.com/mcp/docs/claude-code)):

```bash
claude mcp add --transport http ahrefs https://api.ahrefs.com/mcp/mcp
```

Then `/mcp` → ahrefs → Authenticate. Needs a paid Ahrefs plan. The path is `/mcp/mcp`, not `/mcp`.

### SE Ranking

Official remote server ([docs](https://seranking.com/api/integrations/mcp/)):

```bash
claude mcp add --transport http seranking https://api.seranking.com/mcp
```

Then `/mcp` → Authenticate, or pass your API key as a header if you prefer. What data you get depends on your subscription.

### DataForSEO

Official server ([docs](https://dataforseo.com/seo-mcp-server)). Local, in the sample:

```bash
claude mcp add --transport stdio --scope project \
  --env DATAFORSEO_USERNAME=... --env DATAFORSEO_PASSWORD=... \
  dataforseo -- npx -y dataforseo-mcp-server
```

Use your API login from the DataForSEO dashboard (not your website password). Needs Node 18 or newer. A remote version exists too: see their docs.

### An AI visibility tracker (Peec as the example)

Peec has an official remote server ([docs](https://docs.peec.ai/mcp/setup)):

```bash
claude mcp add --transport http peec https://api.peec.ai/mcp
```

Then `/mcp` → Authenticate. Other trackers work if they expose, per answer: the date, the engine, the brands named in order and the cited URLs. Those four fields are what parts 3 and 4 need. Without a tracker, ask each engine yourself and paste answers into `work/<slug>/answer-log.csv`.

### PostHog

Official remote server ([docs](https://posthog.com/docs/model-context-protocol/claude-code)):

```bash
claude mcp add --transport http posthog https://mcp.posthog.com/mcp
```

Then sign in in the browser. One address for US and EU projects.

### GA4

Official Google Analytics server ([repo](https://github.com/googleanalytics/google-analytics-mcp)), local, read-only by default:

```bash
claude mcp add --transport stdio --scope project \
  --env GOOGLE_APPLICATION_CREDENTIALS=/path/to/credentials.json \
  --env GOOGLE_CLOUD_PROJECT=your-project-id \
  analytics -- pipx run analytics-mcp
```

Turn on the Google Analytics Admin and Data APIs in that Google Cloud project first, and give the credentials read access to the property.

### GitHub

Official remote server ([docs](https://github.com/github/github-mcp-server/blob/main/docs/installation-guides/install-claude.md)):

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer $GITHUB_PAT"
```

Use a fine-grained personal access token with read access to the site's repo. The skills never push or merge.

## Check it works

In Claude Code, run `/mcp`. Each server you added should show as connected. Then ask: "list the tools from the gsc server" (or any server name). If a server fails, see [SETUP.md](../SETUP.md#troubleshooting).

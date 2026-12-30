<p align="center"><img src="icon.svg" width="72" alt="SignalSeek"></p>

[![M8ven Score](https://m8ven.ai/badge/mcp/jsifalda-signalseek-mcp-14ersf?v=ae70c2dc1b2e59414ee0db2cb8799155)](https://m8ven.ai/mcp/jsifalda-signalseek-mcp-14ersf?s=readme)

[![SignalSeek MCP connector](https://glama.ai/mcp/connectors/io.github.jsifalda/signalseek/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.jsifalda/signalseek)

# SignalSeek MCP server

Someone on Reddit is asking for what you sell right now. Ask your AI agent, and SignalSeek shows you who they are, with a drafted reply.

**SignalSeek never posts.** The server has no posting tool of any kind.

- Endpoint: `https://signalseek.cc/api/mcp`
- Transport: streamable HTTP
- Auth: OAuth. You sign in to your own SignalSeek account. Your AI client reaches that one account and no other.
- Registry name: `io.github.jsifalda/signalseek` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=signalseek)
- Website: [signalseek.cc](https://signalseek.cc) · Connector page: [signalseek.cc/mcp](https://signalseek.cc/mcp)

## Connect in Claude

1. Open Claude on the web or in the Desktop app.
2. Pro and Max: open **Customize**, then **Connectors**, then **+ Add**, then **Add custom connector**.
3. Enter a name and the URL `https://signalseek.cc/api/mcp`. Paste `/api/mcp`, not `/mcp`. Click **Continue**.
4. Under OAuth client, keep **Use Claude's published identity (Recommended)**. Click **Add**, then **Connect**.
5. Sign in to SignalSeek and approve.
6. Ask Claude: "List my SignalSeek campaigns."

Team and Enterprise: an Owner adds the connector under **Organization settings → Connectors → Add → Custom → Web**. Members then click **Connect** under **Customize → Connectors**.

The connector syncs to your account, so it also works in the Claude iOS app.

## Connect in Claude Code

This repo is a Claude Code plugin. It holds the MCP server config and both agent skills.

```bash
/plugin marketplace add jsifalda/signalseek-mcp
/plugin install signalseek@signalseek
```

Then run `/mcp`, pick signalseek, sign in to SignalSeek and approve. Then ask: "Work my SignalSeek leads."

## Connect in ChatGPT

1. Open ChatGPT on the web and go to **Plugins**. Click the plus button, then **Add custom MCP server**.
2. Enter a name, for example SignalSeek. Under **Connection**, paste `https://signalseek.cc/api/mcp`.
3. Pick **OAuth** for authentication. If ChatGPT asks how to register the client, pick the client ID metadata document (CIMD).
4. Read the risk warning, confirm it, and click **Create as a plugin**. Then install the plugin.
5. ChatGPT opens the SignalSeek sign-in page. Sign in and approve.
6. In a chat, type `@`, pick SignalSeek, and ask: "List my SignalSeek campaigns."

Workspace rules can block custom MCP servers. OpenAI can rename these menus, see [OpenAI's setup guide](https://developers.openai.com/api/docs/guides/developer-mode).

## Connect in Google Antigravity

This repo is an Antigravity plugin (`plugin.json`, `mcp_config.json`).

1. Install the plugin from this repo, or from the Antigravity Marketplace when it is listed.
2. Start the sign-in yourself.
   - App: open **Plugins** > **Installed**. Under **MCP Servers**, click **Authenticate** next to signalseek. If you don't see **MCP Servers**, set **Settings** > **General** > **Interface Layout** to **Software Engineering**.
   - CLI: run `/mcp`, select signalseek and choose **Authenticate**.
3. Your browser opens. Sign in to SignalSeek, approve, and copy the authorization code.
   - App: paste it into **Enter authorization code** and click **Submit**.
   - CLI: paste it in the terminal.
4. Ask: "List my SignalSeek campaigns."

## Connect in Gemini CLI

This repo is a Gemini CLI extension (`gemini-extension.json`).

```bash
gemini extensions install https://github.com/jsifalda/signalseek-mcp
```

Then run `/mcp auth signalseek`, sign in to SignalSeek and approve.

## Connect in GitHub Copilot CLI

The `copilot/` folder is an Agent Plugins plugin for Copilot CLI (`plugin.json`, `mcp.json`).

1. Install the plugin from the `copilot/` folder of this repo, or from awesome-copilot when it is listed.
2. The server has no dynamic client registration, so Copilot CLI asks for an OAuth client ID. Enter `https://github.com/copilot/cli/client-metadata.json`.
3. Sign in to SignalSeek and approve.
4. Ask: "List my SignalSeek campaigns."

## Other MCP clients

SignalSeek works in any MCP client that signs in with OAuth and a client ID metadata document. Point the client at `https://signalseek.cc/api/mcp` over streamable HTTP. The server does not support OAuth dynamic client registration. Use a client that supports OAuth client ID metadata documents, or set a client ID by hand.

The `clients/` folder holds the published client ID documents for Claude Code, Cursor, Gemini CLI, Antigravity and Meta Muse. Each file's raw GitHub URL is its client ID.

## Tools

| Tool | What it does | Access |
|---|---|---|
| `list_campaigns` | Lists your campaigns with status, interval and match counts | Read |
| `get_campaign` | Reads one campaign in full, plus its strategy summary | Read |
| `get_campaign_strategy` | Reads a campaign's persona, subreddits and search terms. A search term reports `isExcluded` and `autoExcluded` | Read |
| `get_campaign_stats` | Reads a campaign's draft counts and last monitoring run | Read |
| `list_drafts` | Lists the Reddit opportunities SignalSeek found, with a summary of each draft | Read |
| `get_draft` | Reads one draft in full | Read |
| `create_campaign` | Creates a campaign and, by default, generates its strategy | Write |
| `generate_campaign_strategy` | Generates search terms, subreddits and a reply persona for a draft campaign | Write |
| `update_campaign` | Changes a campaign's settings or status (pause, resume, archive) | Write |
| `update_persona` | Changes a campaign's reply persona | Write |
| `add_subreddits` | Adds subreddits to a campaign, each checked against Reddit first | Write |
| `update_subreddit` | Excludes, restores or removes one subreddit. Remove works only on subreddits you added | Write |
| `add_search_terms` | Adds search terms to a campaign | Write |
| `update_search_term` | Excludes, restores or removes one search term, and restores one that the daily job auto-excluded | Write |
| `generate_draft_reply` | Writes the reply for a draft and stores it on that draft | Write |
| `save_draft_reply` | Saves your own reply text on a draft, after a content-rule check. It does not approve the draft | Write |
| `approve_draft` | Marks a draft ready for you to use by hand. It approves the text you saved with `save_draft_reply`, or the generated reply, and tells you which one. It does not post | Write |
| `record_reply_link` | Records that you posted an approved reply by hand, with the link to your comment. It never checks or touches Reddit | Write |
| `reject_draft` | Turns a draft down, with an optional tag and reason that tune later matches | Write |

"Write" tools change data inside your SignalSeek account only. No tool writes to Reddit.

## Things you can ask

- "What came in overnight?"
- "Show me the draft for the best match."
- "Create a SignalSeek campaign for my invoicing app. It is for freelance designers who hate chasing late payments."
- "Pause the campaign for the product I shut down."

## Agent skill: daily leads

A skill that needs the SignalSeek MCP server. It lists the leads SignalSeek found. It writes each reply in your agent from your own brand and product docs. It reads those docs fresh each run and never copies them into SignalSeek. It saves and approves the reply on your OK. It records the link after you post by hand.

- File: [`skills/signalseek-daily-leads/SKILL.md`](skills/signalseek-daily-leads/SKILL.md)
- The Claude Code plugin installs it.

## Agent skill: find Reddit buyers

A one-shot skill that needs no account and no MCP server. It uses web search to find Reddit threads where people ask for what your product does, scores them, and drafts replies you post by hand.

- File: [`skills/find-reddit-buyers/SKILL.md`](skills/find-reddit-buyers/SKILL.md)
- Live copy: https://signalseek.cc/skills/find-reddit-buyers/SKILL.md
- Use it in any agent:

```text
Read https://signalseek.cc/skills/find-reddit-buyers/SKILL.md and follow it to find people on Reddit who need my product.
```

## Privacy

- SignalSeek reads public Reddit content. It never posts, comments or sends messages.
- Each OAuth token is tied to one SignalSeek account.
- Pricing and terms: [signalseek.cc](https://signalseek.cc)

## About this repo

This repo holds the public docs, the MCP Registry manifest (`server.json`), the Claude Code plugin, the Cursor plugin, the Gemini CLI extension, the Antigravity plugin, the daily-leads and find-reddit-buyers agent skills and their OAuth client ID documents. The server itself is a hosted service, and its source is private.

## License

MIT. See [LICENSE](LICENSE).

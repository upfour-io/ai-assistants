# upfour for AI assistants

[upfour](https://upfour.io) (up4 for short) is an uptime monitoring service. This repository connects AI assistants to it:

- **Skill** (`skills/up4`): teaches an assistant two workflows over the upfour REST API, "Monitor this project" (read a repository, create monitors and scheduled-job check-ins) and "Check after the deploy" (run an immediate check, compare it with the incident, record the finding). It also answers read-only questions about your account.
- **MCP server** at `https://app.upfour.io/mcp`: tools and prompts for assistants that speak the Model Context Protocol.
- **Claude Code plugin**: the skill, the MCP configuration and the `/up4:status` command in one install.

The MCP server asks you to sign in with your upfour account (Claude, ChatGPT and Codex do this with the server URL alone); a key is the alternative for clients without sign-in. The skill in this repository works over the REST API with a key you create yourself. Each can do only what you allowed: the access chosen when you signed in, or the key's scopes.

## API key (skill, and clients without sign-in)

In upfour, open **Settings > API tokens** and create a key (it starts with `pls_`).

- Questions only: a read-only key.
- Monitor a project: scopes `monitor.write` and `heartbeat.write`.
- Check after a deploy: `monitor.write` and `incident.insight.write`.
- Do not grant `monitor.delete` or `status_page.write`.

Put the key in the environment, never in a repository:

```bash
export UP4_API_KEY=pls_...
```

## Install the skill

**Claude Code (plugin, includes the MCP server):**

```text
/plugin marketplace add upfour-io/ai-assistants
/plugin install up4@up4
```

Start Claude Code and sign in to upfour with `/mcp`. The skill calls the REST API and needs `UP4_API_KEY` set. `/up4:status` shows what is happening; `/up4:status deploy <monitor>` checks a monitor after a deploy.

**Other assistants:** copy the folder `skills/up4` to where your assistant reads Agent Skills (for example `~/.claude/skills/up4` or `.claude/skills/up4` in a project). The skill is plain Markdown in the [Agent Skills](https://agentskills.io) format.

**From the MCP server:** Claude loads the skill from the server once it is connected (see below), nothing to install: in chats on claude.ai and in Claude Desktop (neither app lists it as of November 2026), and in Claude Code 2.1.331 or later. That edition works through the server's tools, so it needs no key of its own. It creates scheduled jobs too; you copy their ping URLs from the app, because the tools never show them. Skills from MCP servers are in public beta at Anthropic, on by default on the Pro, Max and Ultra plans; on a Team plan, an Owner turns on **Skills over MCP** first. Where they do not load, for example in `claude -p` or from a connector in the Code tab of Claude Desktop, use the plugin or the folder.

## Connect the MCP server

URL `https://app.upfour.io/mcp`, streamable HTTP. Clients that support OAuth sign in with this URL alone; you choose read only or read and write on the upfour consent page and can remove the connection under **Settings > Connected AI assistants**. Owners and admins can switch assistant access off for the whole Company there. For clients without sign-in, send the key as `Authorization: Bearer <your key>`.

Claude Code (sign in with `/mcp` in a session):

```bash
claude mcp add --transport http up4 https://app.upfour.io/mcp
```

Claude Code with a key:

```bash
claude mcp add --transport http up4 https://app.upfour.io/mcp \
  --header "Authorization: Bearer $UP4_API_KEY"
```

Cursor (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "up4": {
      "url": "https://app.upfour.io/mcp",
      "headers": { "Authorization": "Bearer ${env:UP4_API_KEY}" }
    }
  }
}
```

VS Code: [add upfour to VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522up4%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fapp.upfour.io%252Fmcp%2522%257D), choose **Install** and sign in to upfour when VS Code asks. If it does not ask, run **MCP: List Servers**, choose **up4** and then **Authenticate**. With a key instead, add this to `.mcp.json` in the project folder (VS Code's older local sessions use `.vscode/mcp.json`, see the setup guide):

```json
{
  "mcpServers": {
    "up4": {
      "type": "http",
      "url": "https://app.upfour.io/mcp",
      "headers": { "Authorization": "Bearer ${UP4_API_KEY}" }
    }
  }
}
```

The server lists only the tools your key may use. No tool deletes anything, publishes a status page update, notifies anyone or shows the ping URL of a scheduled job.

## Documentation

- Setup guide: https://upfour.io/docs/api/connect-an-agent
- Developer docs as one file: https://upfour.io/docs/api/llms-full.txt
- OpenAPI: https://upfour.io/api/openapi.json

## License

Apache License 2.0, see [LICENSE](LICENSE).

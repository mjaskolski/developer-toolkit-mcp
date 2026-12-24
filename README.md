# AI Developer Toolkit MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mjaskolski-developer-toolkit-mcp-bec8420f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mjaskolski-developer-toolkit-mcp-bec8420f)

The documentation, as a tool your agent can call.

Your agent already guesses at Cursor flags, Claude Code hooks and Codex config. Point it here instead and it reads the guide — mid-prompt, without you leaving the editor. A public, **read-only** MCP endpoint over 140+ free, open guides per language on agentic software engineering, in EN and PL, from [developertoolkit.ai](https://developertoolkit.ai/en/). No account, no API key.

## Connect

A remote HTTP server — nothing to install, nothing to keep running.

```bash
claude mcp add --transport http dtk https://developertoolkit.ai/mcp
```

Cursor (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "dtk": {
      "type": "http",
      "url": "https://developertoolkit.ai/mcp"
    }
  }
}
```

Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.dtk]
url = "https://developertoolkit.ai/mcp"
```

Any MCP client that speaks Streamable HTTP works — including ChatGPT connectors, where you paste the endpoint URL directly.

## Tools

| Tool | In | Out |
|---|---|---|
| `search` | `{ query }` | `{ results: [{ id, title, url, snippet, lang }] }` — ranked across both languages; a Polish query returns Polish articles. |
| `fetch` | `{ id }` | `{ id, title, text, url, metadata }` — the complete article as markdown, not an extract. |

Corpus: every guide on [developertoolkit.ai](https://developertoolkit.ai/en/) — [Cursor vs Claude Code vs Codex comparisons](https://developertoolkit.ai/en/compare/cursor-vs-claude-code/), [the 6-level autonomy ladder](https://developertoolkit.ai/en/ladder/), hooks, MCP, testing, CI, deployment, and local repository audits with [`@wondelai/harness-audit`](https://developertoolkit.ai/en/harness-audit/) — rebuilt on each deploy. Both tools are read-only.

Discovery: [server card](https://developertoolkit.ai/mcp/server-card) · [AI catalog](https://developertoolkit.ai/.well-known/ai-catalog.json) · [Agent Skills index](https://developertoolkit.ai/.well-known/agent-skills/index.json)

Info: [developertoolkit.ai/en/mcp/](https://developertoolkit.ai/en/mcp/) · [Polish edition](https://developertoolkit.ai/pl/) · Contact: contact@wondel.ai · [Wondel.ai](https://wondel.ai) — AI product studio in Warsaw, Poland.

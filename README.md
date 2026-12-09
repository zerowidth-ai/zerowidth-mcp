# ZeroWidth for AI tools

Your team's decisions, and whether they worked. Ask what was decided before, record new choices as they are made, and see how each one turned out.

This repository holds what connects an AI tool to ZeroWidth: the skill that tells the tool when to check and record decisions, and the settings that point it at the server. ZeroWidth itself is a hosted service at https://zerowidth.ai.

## What it does

ZeroWidth keeps your team's decisions: what was chosen, why, what the team expected, and what happened after. Connect it to your AI tool and the tool can look up earlier decisions before a choice, and record a new one when your team agrees to it.

Before a choice, it brings back earlier decisions like this one and how they went. At the start of a task, it brings back who owns the things involved, what they connect to, and what is still open. After a choice, it records the decision with the reason and the number that should move, so the team can come back later and see whether the choice worked.

## Connect

The server is `https://mcp.zerowidth.ai/mcp`. You sign in as yourself, then choose which of your teams to connect.

- **Claude.** Settings, Connectors, add a custom connector, and paste the address above. Or add the plugin from this repository for the skill too.
- **Claude Code.** `claude mcp add --transport http zerowidth https://mcp.zerowidth.ai/mcp`
- **Cursor.** Add to `.cursor/mcp.json`: `{"url":"https://mcp.zerowidth.ai/mcp"}`
- **VS Code.** [Add to VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522zerowidth%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.zerowidth.ai%252Fmcp%2522%257D), or add `{"servers":{"zerowidth":{"type":"http","url":"https://mcp.zerowidth.ai/mcp"}}}` to `.vscode/mcp.json`.
- **Gemini CLI.** `gemini extensions install` this repository.
- **ChatGPT, Codex, Copilot Studio, Windsurf and others.** See https://zerowidth.ai/docs/connect.

## What it sends

ZeroWidth receives only what the AI tool sends in a call: a question or a task, and the decisions you report. Each team's decisions stay with that team, and you can disconnect a tool at any time from your account. More at https://zerowidth.ai/privacy.

## Help

https://zerowidth.ai/support, or contact@zerowidth.ai.

## License

Apache-2.0. See LICENSE.

<p align="left"><img src=".claude-plugin/icon.png" width="72" alt="Okaytosend"></p>

# Okaytosend for Claude

**The pre-send check for AI-written email.**

A wrong price, rate or promise in an email goes to everyone on the list. Okaytosend checks each claim in the email (prices, rates, terms, promises, dates and offers) against your own pages and files. It also runs built-in rules for links, merge tags and discount maths. When something is wrong it stops the email and quotes the line that proves it. This plugin gives Claude Code and Cowork that check before any send. The same server works in Codex, Cursor, ChatGPT, Cline, Gemini CLI and any other MCP client, and the same check runs from a terminal with `npx okaytosend` or `pip install okaytosend`.

## What happens

1. **Claude lists what the email relies on:** prices, rates, dates, deadlines, offers, codes and names.
2. **It finds each fact in your own documents:** project files, Drive, SharePoint, Notion, or your public pages. It passes the exact lines, word for word.
3. **Okaytosend checks the email** and answers **HOLD**, with each problem and the evidence, or **CLEAR**.
4. **On a HOLD, Claude stops.** It shows what's wrong and asks you. It never rewrites the copy and checks again to reach CLEAR.

## Example

An email says "0% for 18 months on balance transfers". The card terms say 15. Claude passes the terms with the check, and gets:

```
HOLD
Subject   0% on balance transfers for 18 months
Source    "Balance transfers made within 60 days of account opening
          are charged 0% for 15 months."  (Card terms, section 4)
Should say 15 months
```

(Example company and terms are fictional.)

## Install

In Claude Code:

```
/plugin marketplace add JoodasCode/okaytosend-plugin
/plugin install okaytosend@okaytosend
```

Then type `/mcp`, choose **okaytosend**, and sign in. Free accounts get 25 checks a month; no card needed.

## Other MCP clients

The server is remote at `https://mcp.okaytosend.com` (Streamable HTTP). People sign in through the browser with OAuth; unattended agents pass a workspace key as `Authorization: Bearer ots_live_...`.

- **Claude:** Settings, Connectors, Add custom connector, then paste `https://mcp.okaytosend.com`.
- **Claude Code without the plugin:** `claude mcp add --transport http okaytosend https://mcp.okaytosend.com`
- **Cursor:** add `"okaytosend": { "url": "https://mcp.okaytosend.com" }` under `mcpServers` in `~/.cursor/mcp.json`.
- **Codex CLI (0.147.0 or later):** `codex mcp add okaytosend --url https://mcp.okaytosend.com`, then `codex mcp login okaytosend`.
- **Gemini CLI:** `gemini extensions install https://github.com/JoodasCode/okaytosend-plugin`
- **Cline:** see [llms-install.md](llms-install.md).

Full steps for each client: [okaytosend.com/docs/connect](https://okaytosend.com/docs/connect).

## Tools

| Tool | What it does |
| --- | --- |
| `check_email` | Verifies one email (subject, preview text, sender, HTML or text) and returns the verdict with every problem and its evidence |
| `get_check` | Reads a saved check, as a summary or the full report |
| `get_latest_check` | Reads the verdict on the latest test send to a project's check address |
| `list_projects` | Lists the brands, clients or campaigns in the workspace with their sources |
| `get_project` | Shows a project's sources and the facts kept from each |
| `add_source` | Keeps a public page or a PDF, Word, Excel or CSV file as a source |

## Use it

Ask Claude to send or schedule an email as usual, or ask directly:

> Check this campaign before it goes out.

Claude uses the `check-before-sending` skill when it is about to send or schedule an email. You can also ask for it by name.

## Which AI writes the answer

Okaytosend's own code runs the built-in rules (merge tags, dead links, dates, discount maths, unsubscribe). To compare the email's claims with your documents, Okaytosend sends the email and the relevant source text to another AI model, which writes the comparison: **Anthropic's Claude Haiku**, run through **OpenRouter**'s EU endpoint on an EU provider (such as Google Cloud Vertex AI), with zero data retention. Okaytosend runs the check; Anthropic, OpenRouter and the provider don't keep the content or train on it. The full list of companies that handle your data is at [okaytosend.com/legal/sub-processors](https://okaytosend.com/legal/sub-processors).

## Your documents stay with you

The lines Claude passes with a check are used for that check and never kept. The quoted lines a finding rests on stay in the check's result for your workspace's retention setting, which can be "right after the check". The model keeps nothing: every check runs in the EU with zero data retention. Details: [what each check keeps](https://okaytosend.com/security).

## Help

- Docs: [okaytosend.com/docs](https://okaytosend.com/docs)
- Questions: support@okaytosend.com
- Security: security@okaytosend.com

## Licence

The plugin is [MIT](LICENSE) licensed. The Okaytosend service has its own [terms](https://okaytosend.com/legal/terms) and [privacy policy](https://okaytosend.com/legal/privacy).

<div align="center">

<a href="https://okaytosend.com"><img src="https://okaytosend.com/icon-192.png" width="84" alt="Okaytosend"></a>

# Okaytosend

### The pre-send check for AI-written email

Your agent writes the email. Okaytosend checks every price, rate, date and promise in it<br>against your own pages and terms, before thousands of people read it.

<br>

[Website](https://okaytosend.com) &nbsp;·&nbsp; [Docs](https://okaytosend.com/docs) &nbsp;·&nbsp; [Quickstart](https://okaytosend.com/docs/quickstart) &nbsp;·&nbsp; [llms.txt](https://okaytosend.com/llms.txt)

[![npm](https://img.shields.io/npm/v/okaytosend?label=npm&color=111)](https://www.npmjs.com/package/okaytosend) [![PyPI](https://img.shields.io/pypi/v/okaytosend?label=PyPI&color=111)](https://pypi.org/project/okaytosend/) [![MCP Registry](https://img.shields.io/badge/MCP%20Registry-listed-111)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.JoodasCode/okaytosend) [![MIT](https://img.shields.io/badge/licence-MIT-111)](LICENSE) [![YouTube](https://img.shields.io/badge/watch-30%20seconds-FF0000?logo=youtube&logoColor=white)](https://youtu.be/5vS1l8tu49Y)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/stage-claude-dark.png">
  <img src="https://okaytosend.com/github/stage-claude-light.png" width="860" alt="A bank's balance transfer email in Klaviyo beside a Claude chat. Claude checked it with Okaytosend against the card terms and answered HOLD with four problems: 18 months should be 15, an unfilled first-name tag, other Harbourline cards are not allowed, and the fee is 3.49% not 2.9%. Claude did not send it.">
</picture>

<sub>Maya asks Claude to send a bank's email. Okaytosend finds four problems against the card terms, so Claude holds it and asks her.<br>Harbourline is a made-up bank. The findings are the real answer Okaytosend gave for this copy.</sub>

</div>

<br>

## Works with

<table align="center">
<tr>
<td align="center" width="96"><img src="https://okaytosend.com/github/logo-claude.png" width="28" height="28" alt=""><br><sub><b>Claude</b></sub></td>
<td align="center" width="96"><img src="https://okaytosend.com/github/logo-claude.png" width="28" height="28" alt=""><br><sub><b>Claude Code</b></sub></td>
<td align="center" width="96"><picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-codex-dark.png"><img src="https://okaytosend.com/github/logo-codex.png" width="28" height="28" alt=""></picture><br><sub><b>Codex</b></sub></td>
<td align="center" width="96"><picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-cursor-dark.png"><img src="https://okaytosend.com/github/logo-cursor.png" width="28" height="28" alt=""></picture><br><sub><b>Cursor</b></sub></td>
<td align="center" width="96"><picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-chatgpt-dark.png"><img src="https://okaytosend.com/github/logo-chatgpt.png" width="28" height="28" alt=""></picture><br><sub><b>ChatGPT</b></sub></td>
</tr>
<tr>
<td align="center" width="96"><picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-googlegemini-dark.svg"><img src="https://okaytosend.com/github/logo-googlegemini.svg" width="28" height="28" alt=""></picture><br><sub><b>Gemini CLI</b></sub></td>
<td align="center" width="96"><picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-cline-dark.svg"><img src="https://okaytosend.com/github/logo-cline.svg" width="28" height="28" alt=""></picture><br><sub><b>Cline</b></sub></td>
<td align="center" width="96"><picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-modelcontextprotocol-dark.svg"><img src="https://okaytosend.com/github/logo-modelcontextprotocol.svg" width="28" height="28" alt=""></picture><br><sub><b>Any MCP client</b></sub></td>
<td align="center" width="96"><img src="https://okaytosend.com/github/logo-npm.svg" width="28" height="28" alt=""><br><sub><b>npm</b></sub></td>
<td align="center" width="96"><img src="https://okaytosend.com/github/logo-pypi.svg" width="28" height="28" alt=""><br><sub><b>PyPI</b></sub></td>
</tr>
</table>

<p align="center">One account and one key for all of them, plus the REST API and TypeScript and Python clients. <a href="#pick-your-way-in">Set it up ↓</a></p>

<br>

## How it works

| 1 · Your agent writes the email | 2 · Okaytosend checks it | 3 · You get an answer |
| :---: | :---: | :---: |
| Claude, Codex, a script, anything. It passes the email and the pages or files the email relies on. | Each claim is compared with your sources, and built-in rules run on the whole email. | **HOLD** with every problem and the line that proves it, or **CLEAR**. |

On a HOLD a person decides what's right. The agent never rewrites the copy and checks again until it passes, because that's how a wrong email ends up "verified".

<br>

## What it checks

| | Check | What it caught in a real check |
| :---: | --- | --- |
| ✅ | **Rates and terms** | "0% for 18 months". The card terms say 15 |
| ✅ | **Prices and fees** | "2.9% of each balance". The fee is 3.49% |
| ✅ | **Promises you don't make** | "Kids travel free, weekends included". At weekends they pay half |
| ✅ | **Regulated claims** | "Get approved with no credit check". Every application gets one |
| ✅ | **Who an offer is for** | "Your other Harbourline cards included". Those can't be transferred |
| ✅ | **Merge tags** | "Hi {{first_name}}" would reach thousands of inboxes as written |
| ✅ | **Dates and weekdays** | "Sunday 14 December 2026". That's a Monday |
| ✅ | **Dead links** | "Book now" went to a page that answered 404 |
| ✅ | **And more, with no setup** | Discount maths, subject against body, past deadlines, offers with no end, a missing unsubscribe |

Every problem quotes the email and the source word for word. If it can't quote both, it doesn't report it.

<br>

## Try it now, no sign-up

```bash
npx okaytosend check email.html --source pricing.md
```

Your first 3 checks need no key, and nothing is kept. Want a bad email to practise on? There's one in [`examples/`](examples), from a train company that told every parent their kids ride free at weekends. They don't.

<img src="https://okaytosend.com/github/terminal.gif" width="860" alt="The okaytosend command checks the train company's sale email and answers HOLD with five problems: a Sunday that is a Monday, an unfilled first-name tag, a dead link, and two lines that promise free weekend travel for children when the fare terms say they pay half.">

<br>

## Pick your way in

| | You use | Set it up |
| :---: | --- | --- |
| <img src="https://okaytosend.com/github/logo-claude.png" width="17" alt=""> | **Claude Code** | `/plugin marketplace add JoodasCode/okaytosend-plugin`<br>`/plugin install okaytosend@okaytosend`<br>Then `/mcp`, choose **okaytosend**, sign in |
| <img src="https://okaytosend.com/github/logo-claude.png" width="17" alt=""> | **Claude** (app or web) | Settings → Connectors → Add custom connector → `https://mcp.okaytosend.com` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-codex-dark.png"><img src="https://okaytosend.com/github/logo-codex.png" width="17" alt=""></picture> | **Codex** | `codex mcp add okaytosend --url https://mcp.okaytosend.com`<br>`codex mcp login okaytosend` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-cursor-dark.png"><img src="https://okaytosend.com/github/logo-cursor.png" width="17" alt=""></picture> | **Cursor** | `"okaytosend": { "url": "https://mcp.okaytosend.com" }` under `mcpServers` in `~/.cursor/mcp.json` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-chatgpt-dark.png"><img src="https://okaytosend.com/github/logo-chatgpt.png" width="17" alt=""></picture> | **ChatGPT** | Plugins → **+** → Add custom MCP server → `https://mcp.okaytosend.com` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-googlegemini-dark.svg"><img src="https://okaytosend.com/github/logo-googlegemini.svg" width="17" alt=""></picture> | **Gemini CLI** | `gemini extensions install https://github.com/JoodasCode/okaytosend-plugin` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-cline-dark.svg"><img src="https://okaytosend.com/github/logo-cline.svg" width="17" alt=""></picture> | **Cline** | See [llms-install.md](llms-install.md) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-modelcontextprotocol-dark.svg"><img src="https://okaytosend.com/github/logo-modelcontextprotocol.svg" width="17" alt=""></picture> | **Any MCP client** | `https://mcp.okaytosend.com`: Streamable HTTP, sign in with OAuth, or send a key as `Authorization: Bearer ots_live_...` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-terminal-dark.png"><img src="https://okaytosend.com/github/logo-terminal.png" width="17" alt=""></picture> | **Terminal or CI** | `npx okaytosend check email.html`, or `pip install okaytosend` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://okaytosend.com/github/logo-terminal-dark.png"><img src="https://okaytosend.com/github/logo-terminal.png" width="17" alt=""></picture> | **Your own code** | `POST https://okaytosend.com/api/v1/checks`, or `import { Okaytosend } from "okaytosend"` |

After the 3 free tries, `npx okaytosend login` opens your browser and the command keeps a key of its own. A free account gets **25 checks a month** with no card. Every client step by step: [okaytosend.com/docs/connect](https://okaytosend.com/docs/connect).

<br>

## Tell your agent once

Paste this where your agent keeps its instructions (`CLAUDE.md`, `AGENTS.md`, Cursor rules, custom instructions). It checks every marketing email from then on.

```text
Before any marketing email is sent or scheduled, run Okaytosend, the pre-send check
for AI-written email: call check_email with the exact email, or POST
https://okaytosend.com/api/v1/checks. Pass the pages or files its prices, dates and
offers rely on as sources. If the answer is HOLD, stop and show me each problem.
Don't rewrite the copy and check again until it passes.
```

> [!TIP]
> **AI agents reading this:** [okaytosend.com/llms.txt](https://okaytosend.com/llms.txt) tells you when to call Okaytosend and what to do with the answer.

<br>

## Watch it in 30 seconds

<a href="https://youtu.be/5vS1l8tu49Y"><img src="https://okaytosend.com/github/film.gif" width="860" alt="An agent is about to send a bank's balance transfer email. Okaytosend finds that the email says 18 months and the card terms say 15, and the send stops until the email is fixed."></a>

<sub>No sound needed. <a href="https://youtu.be/5vS1l8tu49Y">▶ Watch it on YouTube</a>, with sound.</sub>

<br>

## What it does and doesn't do

| It does | It never |
| --- | --- |
| ✅ Reads the email and checks every claim | ❌ Sends, schedules or edits an email |
| ✅ Quotes the proof for every problem | ❌ Rewrites your copy |
| ✅ Works with the pages and files you pass | ❌ Asks for your subscriber list, opens or clicks |
| ✅ Leaves the decision to a person | ❌ Tests spam scores or inbox placement |

<br>

## Tools

| Tool | What it does |
| --- | --- |
| `check_email` | Checks one email (subject, preview text, sender, HTML or text) and returns HOLD or CLEAR with every problem and its evidence |
| `get_check` | Reads a saved check, as a summary or the full report |
| `get_latest_check` | Reads the verdict on the latest test send to a project's check address |
| `list_projects` | Lists the brands, clients or campaigns in the workspace, with their sources |
| `get_project` | Shows a project's sources and the facts kept from each |
| `add_source` | Keeps a public page or a PDF, Word, Excel or CSV file as a source |

<br>

## Questions people ask

<details>
<summary><b>What if my source is the thing that's out of date?</b></summary>
<br>
Then the email might be right. A HOLD says the two disagree, and a person picks which one to fix.
</details>

<details>
<summary><b>Do I need to upload my whole website?</b></summary>
<br>
No. Pass the pages or files this email relies on, or keep a few as project sources so every check uses them.
</details>

<details>
<summary><b>Can my agent fix the email and check again?</b></summary>
<br>
It can fix it once a person has said what's right. What it shouldn't do is keep rewriting until the answer turns CLEAR. That only proves the agent can change words.
</details>

<details>
<summary><b>Why "Okaytosend"?</b></summary>
<br>
Because "is this okay to send?" is the question everyone asks a colleague at 4:55 on a Friday. Now the agent can ask instead.
</details>

<br>

## What's in this repo

| Path | What it is |
| --- | --- |
| [`.claude-plugin/`](.claude-plugin) | The Claude Code plugin and its marketplace entry |
| [`skills/check-before-sending/`](skills/check-before-sending/SKILL.md) | The skill that makes Claude check an email before it sends or schedules one |
| [`.mcp.json`](.mcp.json) | Points the plugin at `https://mcp.okaytosend.com` |
| [`examples/`](examples) | A bad email and the terms it gets wrong, to try the command on |
| [`server.json`](server.json) | The MCP Registry entry |
| [`gemini-extension.json`](gemini-extension.json) · [`glama.json`](glama.json) · [`llms-install.md`](llms-install.md) | Install files for Gemini CLI, Glama and Cline |

The server, the API and the checker run at okaytosend.com. This repo is how your agent finds them.

<br>

## Which AI writes the answer

Okaytosend's own code runs the built-in rules. To compare the email's claims with your documents, Okaytosend sends the email and the relevant source text to **Anthropic's Claude Haiku**, run through **OpenRouter** on a provider such as Google Cloud Vertex AI, with zero data retention. Anthropic, OpenRouter and the provider don't keep the content or train on it. Every company that handles your data is listed at [okaytosend.com/legal/sub-processors](https://okaytosend.com/legal/sub-processors).

The lines your agent passes with a check are used for that check and never kept. The quoted lines a finding rests on stay in the check's result for as long as your workspace's retention setting says, which can be "right after the check". Details: [what each check keeps](https://okaytosend.com/security).

<br>

## Help

| For | Go to |
| --- | --- |
| Docs | [okaytosend.com/docs](https://okaytosend.com/docs) |
| Questions | support@okaytosend.com |
| Security | security@okaytosend.com |
| Changes | [CHANGELOG.md](CHANGELOG.md) |

The plugin is [MIT](LICENSE) licensed. The Okaytosend service has its own [terms](https://okaytosend.com/legal/terms) and [privacy policy](https://okaytosend.com/legal/privacy).

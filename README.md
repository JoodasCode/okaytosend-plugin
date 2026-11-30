<p align="left"><img src=".claude-plugin/icon.png" width="72" alt="Okaytosend"></p>

# Okaytosend for Claude

**The check your agent runs before it sends a marketing email.**

A wrong price, date or rate in an email goes to everyone on the list. This plugin gives Claude Code and Cowork one job before any send: check the exact email against your own documents and a set of built-in marketing rules, and stop if something is wrong.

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
/plugin marketplace add JoodasCode/okaytosend-claude
/plugin install okaytosend@okaytosend
```

Then type `/mcp`, choose **okaytosend**, and sign in. Free accounts get 25 checks a month; no card needed.

## Use it

Ask Claude to send or schedule an email as usual, or ask directly:

> Check this campaign before it goes out.

Claude uses the `check-before-sending` skill when it is about to send or schedule an email. You can also ask for it by name.

## Your documents stay with you

The lines Claude passes with a check are used for that check and never kept. The quoted lines a finding rests on stay in the check's result for your workspace's retention setting, which can be "right after the check". The model keeps nothing: every check runs in the EU with zero data retention. Details: [what each check keeps](https://okaytosend.com/security).

## Help

- Docs: [okaytosend.com/docs](https://okaytosend.com/docs)
- Questions: support@okaytosend.com
- Security: security@okaytosend.com

## Licence

The plugin is [MIT](LICENSE) licensed. The Okaytosend service has its own [terms](https://okaytosend.com/legal/terms) and [privacy policy](https://okaytosend.com/legal/privacy).

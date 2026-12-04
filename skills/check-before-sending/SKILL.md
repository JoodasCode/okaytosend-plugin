---
name: check-before-sending
description: The pre-send check for AI-written email. Use when writing, drafting or editing a marketing, launch, sale, newsletter or customer email that states prices, rates, dates, deadlines, offers, codes or plan names; before any send or schedule through Gmail, Outlook, Klaviyo, Mailchimp, HubSpot, Braze, Customer.io, Resend, Loops or another email tool; and whenever the user asks to check, proof or review an email. Okaytosend compares the email with the company's own documents and answers HOLD or CLEAR with evidence.
---

# Check before sending

Okaytosend compares an email with built-in marketing rules and with the company's own facts, and answers **HOLD** (with each problem, the evidence and what's right) or **CLEAR**. This skill makes sure the check sees the facts the email depends on, taken from documents you can already reach. Okaytosend keeps none of them.

## When

- Before you send or schedule an email to customers or prospects, whatever the tool.
- When the user asks you to check, review or proof an email.
- Not needed for a personal reply that states no price, date, offer, code or claim.

## 1. Find what the email relies on

List every statement a customer could hold the company to:
- prices, rates, fees and discounts;
- dates, deadlines and days of the week;
- offer terms and eligibility;
- plan and product names, codes, and numbers like "2 million customers".

## 2. Bring the facts from the company's own documents

For each statement, find the document that settles it, in what you can already reach:
- files in this project or conversation;
- connected Drive, SharePoint, Notion or Confluence;
- attachments;
- the company's own public pages.

Prefer the authoritative document (the rate sheet, the terms, the pricing page) over drafts, chats or older copies.

Pass up to 8 of them as `sources` on the check, each with a `title` and one of:
- `text`: the relevant section copied word for word, with its conditions, dates and footnotes. Don't summarise or paraphrase.
- `url`: a public page.
- `file`: the document itself.

Rules:
- **Never pass the email, or a draft of it, as a source.** Checked against itself, it always comes back CLEAR.
- If no document covers a statement, say so; don't make up a source. The check will report it as not checked.
- The project's own sources (added with `add_source`) apply by themselves; you don't need to pass them again.
- Sources passed with a check are used for that check only, and Okaytosend keeps none of them.

## 3. Check the exact email

Call `check_email` with the email exactly as it will go out:
- `subject`, `preheader`, `from_name`;
- `html` (or `text`);
- `sources` from step 2;
- `project` when the workspace has more than one;
- `source: { platform, external_id }` when the email lives in an email tool, for example Klaviyo and its campaign or template ID.

```json
{
  "project": "Cards",
  "subject": "0% on balance transfers for 15 months",
  "preheader": "Move your balance and pay less while you clear it.",
  "from_name": "Harbourline",
  "html": "<p>Get 0% for 15 months on balance transfers made in your first 60 days…</p>",
  "sources": [
    { "title": "Card terms, section 4: balance transfers", "text": "4.2 Balance transfers made within 60 days of account opening are charged 0% for 15 months. A fee of 3% applies to each transfer…" }
  ],
  "source": { "platform": "klaviyo", "external_id": "01JDV4QX8M" }
}
```

## 4. Act on the answer

- **CLEAR:** tell the user, then continue only if they already asked you to send. Report a draft as "CLEAR · draft", never just "CLEAR".
- **HOLD:** do not send or schedule. Show each finding: the email's words, the source's words, and the right value. Ask the user what to do.
  - Never change the copy yourself and check again to reach CLEAR.
  - If the user tells you the fix, make exactly that change, then check again with `revises` set to the HOLD's check ID.
- **Your sources disagree:** ask the user which document is right, and suggest they update the other one.
- **The check couldn't finish:** treat it as not checked, never as CLEAR. Try once more, or tell the user.

Never drop a source to get a different answer, and never describe a HOLD as approved.

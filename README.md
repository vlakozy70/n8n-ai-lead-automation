# AI lead intake automation for n8n

![Workflow and results](docs/cover.png)

Two n8n workflows for a small service business (salon, clinic, studio, agency):

1. **AI lead intake.** A website form sends a lead to an n8n webhook. AI reads the message and works out the client's **language (PL / EN / UA / RU)**, the **service**, **urgency** and **budget**, and writes a short reply in the client's language. The lead is scored 0–100 and saved to an n8n data table, and the website gets an instant answer. **Hot leads** go to the owner on **Telegram** within seconds, and the client gets an **auto-reply e-mail** in their own language.
2. **Morning digest.** Every day at 08:00 the owner gets one Telegram message: how many leads came in the last 24 hours, which services and languages, and the top 5 leads by score.

## How it works

```mermaid
flowchart LR
  A[Website form] --> B[Webhook] --> C[Business settings] --> D[Validate & clean]
  D -- invalid --> E[Reply 400 + errors]
  D -- valid --> F{AI mode}
  F -- live --> G[Claude API] --> H[Read JSON]
  F -- demo --> I[Rule-based AI]
  G -- error --> I
  H --> J[Score & build record]
  I --> J
  J --> K[Save to data table] --> L[Reply 200 to website]
  L --> M{Hot lead?} -- yes --> N[Telegram alert to owner]
  L --> O{Has e-mail?} -- yes --> P[Auto-reply e-mail to client]
```

* **Two AI modes.** `live` uses the Claude API. `demo` uses built-in rules and needs no API key. If the Claude call fails, the rules take over automatically, so no lead is lost.
* **Input checks.** Required fields, e-mail format, length limits and a hidden honeypot field against bots.
* **Safe output.** Telegram messages are HTML-escaped, so names like `<script>` or `*_` cannot break the message.
* **Fast answer.** The website gets its answer before the Telegram alert and e-mail are sent.

## Setup (about 10 minutes)

1. **Import** `workflows/01-ai-lead-intake.json` and `workflows/02-morning-lead-digest.json` (n8n → *Import from file*).
2. **Create a data table** named `leads` with these columns (all *string* except `score`, which is *number*):
   `name, language, service, urgency, score, summary, phone, email, budget, source, message, reply, status, aiSource, receivedAt, leadId`
3. **Edit "Business settings"**: business name, list of services, `aiMode` (`live` or `demo`), Claude model, owner's Telegram chat ID, sender e-mail. In the digest workflow, set the chat ID in **Digest settings**.
4. **Credentials**
   * *Anthropic API key*: Header Auth with name `x-api-key` and your key as the value (only needed for `live` mode)
   * *Telegram bot*: bot token from @BotFather
   * *SMTP*: your mailbox (any provider)
5. **Publish** both workflows. Send the form to `POST https://YOUR-N8N/webhook/lead`:

```json
{ "name": "Anna Kowalska", "email": "anna@example.com", "phone": "+48 600 100 200",
  "message": "Potrzebuję strony z rezerwacją online, pilne. Budżet 3000 zł.",
  "source": "website", "website": "" }
```

Answer: `{"ok": true, "id": "L-…", "message": "Dziękujemy! Odpowiemy wkrótce."}`. The message comes back in the client's language.

## Tested

The workflows were tested end to end on n8n 2.50.9 with a mock Telegram and Claude server and a local SMTP server. The tests covered:

* leads in 4 languages: hot, warm and cold, phone-only and e-mail-only
* the Telegram alert goes out only for hot leads, and the e-mail goes out only when there is an address
* invalid input (no contact, bad e-mail, honeypot) gets a 400 with errors, and nothing is sent
* `live` mode sends the right request to Claude (model, headers, prompt) and uses its reply
* when Claude is down, the rule-based fallback still processes the lead
* every lead is saved to the data table

All checks passed. The screenshot comes from the same run in demo mode.

## Files

```
workflows/01-ai-lead-intake.json      main workflow
workflows/02-morning-lead-digest.json daily Telegram summary
docs/cover.png                       overview image
```

Built by [Vladyslav Kozyriev](https://kozyriev.pl), Gdańsk: websites, AI assistants and automations for small businesses.

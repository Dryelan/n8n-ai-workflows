# n8n AI Automation Workflows

Four production-style **n8n** workflows that put LLMs to work on real business processes: customer support, sales leads, a shared inbox and daily research. Each one is a ready-to-import JSON file. All four were tested on **n8n 2.x** and pass n8n's publish validation.

| # | Workflow | Trigger | Integrations | Saves |
|---|---|---|---|---|
| 01 | [AI support bot (RAG knowledge base)](#01-ai-support-bot-rag) | Webhook / chat widget | RAG API, Slack | Instant, cited answers 24/7; humans only see what the docs don't cover |
| 02 | [AI lead qualification](#02-ai-lead-qualification) | Form webhook | OpenAI, Google Sheets, Slack, Gmail | Sales reacts to hot leads in minutes, not days |
| 03 | [AI email triage + draft replies](#03-ai-email-triage) | New Gmail email | OpenAI, Gmail, Slack, Google Sheets | Inbox sorted automatically, replies pre-written |
| 04 | [Daily AI news briefing](#04-daily-ai-news-briefing) | Schedule (weekdays 8:00) | RSS, OpenAI, Slack | A curated team briefing without anyone reading feeds by hand |

---

### 01 AI support bot (RAG)

![RAG support bot](docs/01-rag-support-bot.png)

A website chat widget, Typeform or helpdesk posts `{"question", "email"}` to the webhook. The workflow asks the companion **[rag-doc-qa](https://github.com/Dryelan/rag-doc-qa)** API, which answers **only from your company documents, with citations**:

- **Answer found:** returns it immediately with its sources
- **Not covered by the docs:** returns a polite fallback and **alerts the support team on Slack** with the question, so gaps in the docs get noticed

Verified end to end locally:

```bash
$ curl -X POST localhost:5678/webhook/support-bot \
    -d '{"question":"How do I reset my password?","email":"jane@acme.test"}' -H 'Content-Type: application/json'
{"status":"answered",
 "answer":"- To reset your password, click \"Forgot password\" on the login page and follow the link sent to your email. [1]\n- Reset links expire after 30 minutes. [1]",
 "sources":["product_faq.md"]}

$ curl ... -d '{"question":"Do you offer an on-premise version?"}'
{"status":"escalated","answer":"Thanks for your question! I couldn't find this in our docs, so I've passed it to our team. ..."}
```

### 02 AI lead qualification

![Lead qualification](docs/02-ai-lead-qualification.png)

1. A form submission hits the webhook; fields are normalised
2. GPT scores the lead **0–100**, assigns a hot/warm/cold tier, summarises the need, flags red flags (free email domain, vague request, student…) and writes a personalised first reply
3. Every lead is appended to a **Google Sheets CRM**
4. **Hot leads (≥ 70):** instant Slack ping to `#sales` with the summary and budget
5. **Others:** the AI reply is saved as a **Gmail draft** for a human to review and send

### 03 AI email triage

![Email triage](docs/03-ai-email-triage.png)

For every unread email in a shared inbox, the workflow does the following:

- Classifies **category** (support / sales / billing / spam / other), **urgency** and **sentiment**, and writes a 25-word summary
- **Spam:** marked as read
- **Urgent** (outages, payment failures, legal threats, angry customers): Slack alert
- **All real mail:** an AI-written reply saved as a **draft in the same Gmail thread**, so a human approves it in one click
- Everything is logged to Google Sheets for weekly reporting

### 04 Daily AI news briefing

![News digest](docs/04-daily-ai-news-digest.png)

Every weekday at 8:00 it reads several RSS feeds, keeps the last 24 hours and removes duplicates. The AI picks the 6 most important stories, merges coverage of the same story and explains *why each one matters*, then posts the digest to Slack. Change the **Feed list** node to follow any industry.

---

## Design choices

- **Plain HTTP Request nodes for the LLM** (OpenAI Chat Completions with `response_format: json_object`). The prompts are visible and easy to tweak, it works with any OpenAI-compatible provider (Azure, DeepSeek, OpenRouter, local Ollama) by changing the URL, and it doesn't break when n8n's AI node versions change.
- **Structured JSON output plus a defensive parse step:** if the model ever returns malformed JSON, the workflow falls back to safe defaults instead of crashing.
- **Retries on AI and API calls** (`retryOnFail`, 2–3 tries) to absorb rate limits and timeouts.
- **Human-in-the-loop by default:** AI writes drafts, people send them. Nothing customer-facing goes out unreviewed except grounded RAG answers.
- **Sticky notes on every canvas** so a client's team can understand and maintain the workflow without me.

## Setup

```bash
docker compose up -d          # n8n on http://localhost:5678 (+ RAG API on :8000)
```

1. In n8n: **Workflows → Import from File** and pick a file from `workflows/`
2. Open each node marked with a warning and attach your credentials: **OpenAI** (used by the HTTP Request node via *Predefined credential → OpenAI*), **Slack**, **Gmail** and **Google Sheets** (OAuth2)
3. Pick your Google Sheet and Slack channel, set `rag_api_url` in workflow 01's **Settings** node (`http://rag-api:8000` with docker-compose)
4. Click **Publish**

Google Sheets columns used: *Leads*: `Date, Name, Email, Company, Score, Tier, Need, Red flags, Source` · *Inbox log*: `Date, From, Subject, Category, Urgency, Summary`.

## Adapting to other stacks

| Swap | For |
|---|---|
| Google Sheets | HubSpot, Pipedrive, Airtable, Notion, Postgres |
| Slack | Microsoft Teams, Discord, Telegram, email |
| Gmail | Outlook / Microsoft 365, IMAP, Zendesk, Freshdesk, Intercom |
| OpenAI | Anthropic Claude, Azure OpenAI, Gemini, DeepSeek, local Ollama |

The same logic can be rebuilt in **Make.com** or **Zapier** if that's what your team already uses.

## License

MIT

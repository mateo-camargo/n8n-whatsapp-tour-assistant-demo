# n8n WhatsApp Tour Assistant (demo)

A **hospitality AI assistant** built in [n8n](https://n8n.io): answers tour/booking questions on WhatsApp
and email, pulling live availability from a Notion database and logging every conversation for follow-up.
This is a **sanitized demo template** (mock credentials, no real data, no real business names) of a
hospitality-automation pattern.

> Public demo — the real system runs private on self-hosted infra. No secrets, no real data in this repo.

## What it does
- **Two intake channels** — WhatsApp (webhook) and Gmail (watcher) — both feed the same AI responder.
- **Tour lookup** — reads available tours/options from a Notion database.
- **AI-generated reply** — an LLM (GPT) drafts a natural-language answer using the tour data as context.
- **Reply delivery** — sends the answer back to the customer (WhatsApp/HTTP).
- **History log** — writes the question + answer to a Notion "history" database for review/QA.

## Architecture
```
WhatsApp Webhook ─┐
                  ├─▶ Get Tours (Notion) ─▶ AI Generate Reply (GPT) ─▶ Send Reply ─▶ Log to Notion
Gmail Watcher ─────┘
```
6 nodes: 2 triggers → Notion read → LLM → reply → Notion write.

## Stack
n8n · OpenAI (GPT) · Notion · WhatsApp (HTTP API) · Gmail

> The LLM step is OpenAI-compatible, so any provider can plug in. My production bots run GLM-5.3-flash through Ollama Cloud.

## Run it
1. Import `workflow.json` into your n8n.
2. Set your own credentials in n8n's Credentials manager (this template ships none).
3. Create two Notion databases: one for tour/availability data, one for the response history log. Point
   the `databaseId` fields at your own database IDs.
4. Connect your WhatsApp send channel (WhatsApp Cloud API, Evolution API, Twilio, etc. — swap the HTTP
   Request node for your provider) and a Gmail account for the email channel.
5. Activate. Message the bot on WhatsApp or email a question about tour availability.

## Notes
- Built as a reusable pattern from real hospitality-client automation work; all business names, database
  IDs, and channel identifiers in this repo are placeholders.
- Swap the AI model, the Notion schema, or the outbound channel without changing the overall flow.

## License
MIT — use it, fork it, build on it.

— **Mateo Camargo** · AI Automation Engineer · [LinkedIn](https://linkedin.com/in/mateo-camargo) · [site](https://mateo-camargo.com)

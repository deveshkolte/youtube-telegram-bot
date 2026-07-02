# YouTube to Telegram Summarizer Bot

An n8n workflow that receives a YouTube link via Telegram, fetches the video transcript, summarizes it using a free LLM, and sends the summary back — all automated.

## How It Works

1. **Telegram Trigger** — User sends a YouTube link to the bot
2. **Extract Video ID** — JavaScript regex extracts the video ID from the URL
3. **Fetch Transcript** — Supadata API retrieves the video transcript
4. **Process Transcript** — Truncates transcript to 8000 characters (LLM context limit)
5. **IF Node (Check Status)** — Routes success to summarization, failure to error message
6. **Basic LLM Chain** — OpenRouter (Minimax primary, Gemma 3 4B fallback) generates a concise summary
7. **Send Summary / Send Error** — Telegram bot delivers the result

## Architecture Flow

```
Telegram ──> n8n Webhook ──> Extract Video ID ──> Supadata API ──> Truncate (8k chars)
                                                      │
                                                      ▼
                                               IF Check Status
                                              ┌────┴────┐
                                              ▼         ▼
                                        OpenRouter    Send Error
                                      LLM Summary        │
                                           │              │
                                           ▼              │
                                     Send Summary ◄──────┘
                                           │
                                           ▼
                                       Telegram
```

## Stack

- **n8n** — Workflow automation (self-hosted)
- **Telegram Bot API** — User interface
- **Supadata API** — YouTube transcript fetching
- **OpenRouter** — Free LLM inference (Minimax / Gemma 3 4B)
- **ngrok** — Tunnel for local webhook development

## Prerequisites

- [n8n](https://n8n.io/) installed locally
- [ngrok](https://ngrok.com/) account & binary
- Telegram bot token (from [@BotFather](https://t.me/BotFather))
- Supadata API key
- OpenRouter API key

## Local Setup

1. **Clone the repo and import the workflow** into n8n.

2. **Start ngrok** to expose your local n8n instance:

   ```bash
   ngrok http 5678
   ```

3. **Export the ngrok URL** and start n8n:

   ```bash
   export WEBHOOK_URL=https://your-ngrok-subdomain.ngrok.io/
   n8n start
   ```

4. **Configure credentials in n8n:**
   - **Telegram API** — Bot token from BotFather
   - **Supadata API** — Header Auth (`x-api-key` as header key)
   - **OpenRouter** — API key

5. **Set the Telegram webhook** to your n8n webhook URL (Telegram Trigger node handles this automatically in n8n).

6. **Send a YouTube link** to your bot — the summary arrives in seconds.

## Status

✅ Working locally  
⬜ Production deployment — pending

## Author

**Devesh Kolte**  
[github.com/deveshkolte](https://github.com/deveshkolte)

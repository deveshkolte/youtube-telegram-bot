<div align="center">

# YouTube → Telegram Summarizer

**An n8n workflow: send a YouTube link to a Telegram bot, get back a 3–4 sentence summary of the video's transcript.**

[![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)](workflow.json)
[![Telegram](https://img.shields.io/badge/Telegram-bot-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots)
[![Nodes](https://img.shields.io/badge/nodes-9-lightgrey)](workflow.json)
[![Tests](https://img.shields.io/badge/tests-none-lightgrey)](#limitations)

</div>

This repository contains a single n8n workflow export (`workflow.json`). It is a small personal automation, not a hosted bot — you import it into your own n8n instance and connect your own Telegram, Supadata, and OpenRouter credentials.

## How it works

```text
Telegram message (YouTube URL)
        │
        ▼
Telegram Trigger ──► Extract Video ID (regex) ──► Fetch Transcript (Supadata API, 30s timeout)
        │                                              │
        │                                              ▼
        │                                    Process Transcript (find text or error, cap at 8,000 chars)
        │                                              │
        │                                              ▼
        │                                       IF status == "ok" ──┬── yes ──► Basic LLM Chain
        │                                                           │              (OpenRouter: minimax/minimax-m2.5)
        │                                                           │                    │
        │                                                           │                    ▼
        │                                                           │              Send Summary (Telegram)
        │                                                           └── no ───► Send Error (Telegram)
        ▼
   back to the same chat
```

### Nodes (9)

| Node | Type | Role |
| --- | --- | --- |
| `Telegram Trigger1` | Telegram Trigger | Listens for incoming `message` updates. |
| `Extract Video ID1` | Code | Parses `youtube.com/watch?v=`, `youtu.be/`, or `youtube.com/embed/` links into an 11-character video ID; captures `chat.id`. |
| `Fetch Transcript` | HTTP Request | `GET https://api.supadata.ai/v1/youtube/transcript?videoId=…&text=true` with generic Header Auth (`x-api-key`), `neverError` enabled so HTTP errors reach the next node as data. |
| `Process Transcript` | Code | Uses `content` as the transcript, truncates to 8,000 characters, or builds an `error` status with the API's message. |
| `Check Status1` | IF | Routes on `status === "ok"`. |
| `Basic LLM Chain` | LLM Chain | Prompt asks for a 3–4 sentence English summary of the main topics, avoiding specific prices, numbers, model names, or people's names unless confident. |
| `OpenRouter Chat Model` | OpenRouter Chat Model | Model set to `minimax/minimax-m2.5` (change it in the node to use another OpenRouter model). |
| `Send Summary1` | Telegram | Sends the generated text back to the chat. |
| `Send Error1` | Telegram | Sends `Error: <reason>` when the transcript fetch fails. |

## Prerequisites

- A running n8n instance (self-hosted; built and used on a local instance).
- [ngrok](https://ngrok.com/) (or another public HTTPS tunnel) so Telegram can reach the local n8n webhook. Skip this if n8n is already reachable on a public HTTPS URL.
- A Telegram bot token from [@BotFather](https://t.me/BotFather).
- A [Supadata](https://supadata.ai/) API key (for transcript fetching).
- An [OpenRouter](https://openrouter.ai/) API key.

## Setup

1. **Import the workflow.** In n8n, open **Workflows → Import from File** and select `workflow.json`.

2. **Expose n8n publicly.** For local development:

   ```bash
   ngrok http 5678
   ```

   Start n8n with the public URL so n8n registers the Telegram webhook with it:

   ```bash
   export WEBHOOK_URL=https://<your-ngrok-subdomain>.ngrok-free.app/
   n8n start
   ```

3. **Reconnect credentials.** The workflow JSON references four credential entries by name/ID, with no secrets inside:
   - Telegram credentials used by `Telegram Trigger1` (`Telegram account 3`) and by `Send Summary1` / `Send Error1` (`Telegram account`). These point at two different credential records — create one Telegram API credential with your bot token and select it on **all three** Telegram nodes.
   - **Header Auth** for `Fetch Transcript` (`Header Auth account`): header name `x-api-key`, value = your Supadata API key.
   - **OpenRouter** for `OpenRouter Chat Model` (`OpenRouter account`): your OpenRouter API key.

4. **Choose a model** in `OpenRouter Chat Model` if you do not want `minimax/minimax-m2.5`.

5. **Activate the workflow** (the exported workflow has `active: false`).

6. **Message your bot** with a YouTube link. The summary or an error reply should arrive in the same chat.

## Privacy and data flow

- Your Telegram `chat.id` is used only to reply. The workflow has no database node, but n8n's own execution history may retain message text, transcripts, and summaries according to your n8n settings — configure execution-data pruning if that matters to you.
- The YouTube video ID is sent to Supadata, and the first 8,000 characters of the fetched transcript are sent to OpenRouter for summarization.
- No API keys are committed in `workflow.json`; credentials live in n8n's credential store.

## Limitations

- **No fallback model.** The workflow uses one OpenRouter model (`minimax/minimax-m2.5`); if it is unavailable or rate-limited, the run fails instead of retrying with another model.
- **Only the first 8,000 characters of the transcript are summarized.** Longer videos are silently cut off; later parts are not represented. Shorts and short talks are fine.
- **Transcript API dependency.** Videos without captions, private/age-restricted videos, or Supadata API failures produce the error reply rather than a summary.
- **Non-YouTube messages aren't filtered.** The regex returns `videoId: null` for other text, which is then sent to Supadata as an empty ID and normally comes back as an error reply (the `No YouTube URL found in message` reason from the extraction node is not used downstream).
- **Summary depth is shallow by design.** The prompt asks for 3–4 sentences of general topics and explicitly avoids specifics, so it is not a detailed breakdown.
- **Local/dev setup only.** No hosted deployment, tests, or CI are in this repo; one n8n export file and this README.

## License

No license file is included. Add one if you intend others to reuse the workflow.

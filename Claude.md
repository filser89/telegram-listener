# Telegram Listener

Standalone TypeScript script that connects to Telegram as a userbot (MTProto via gramjs), listens to messages in configured groups, and forwards filtered messages to a webhook endpoint (n8n).

## Tech
- Runtime: Node.js + TypeScript
- Telegram client: `telegram` (gramjs)
- No web framework, no API — this is a long-running process, not a server
- No database — filtering and forwarding only

## Two Modes

### Live mode (default)
- Connects to Telegram, listens to new messages in configured groups
- Applies keyword filter
- Forwards matching messages to webhook

### Backfill mode
- Fetches message history from configured groups going back up to 2 years
- Applies keyword filter locally before forwarding (critical — do NOT send all messages to webhook)
- Respects Telegram rate limits, handles FloodWaitError with exponential backoff
- Can be re-run safely with updated keywords (Telegram keeps history, we don't need to archive)
- Should support resuming (track last processed message ID per group so it doesn't re-process on restart)

## Keyword Filtering
- Keywords are in Russian
- Loaded from a config file (JSON or YAML) at startup — must be changeable without code changes or redeployment
- Keywords match service advertisements ("делаю маникюр", "доставка еды") and business reviews ("рекомендую мастера")
- Case-insensitive matching
- A message passes the filter if it contains at least one keyword

## Webhook Payload
For each matching message, POST to webhook URL with:
- group_id
- message_id
- sender_id
- sender_username (if available)
- text
- timestamp
- has_media (boolean)
- reply_to_message_id (if it's a reply)
- mode ("live" or "backfill")

## Config (env vars)
- TELEGRAM_API_ID — from my.telegram.org
- TELEGRAM_API_HASH — from my.telegram.org
- TELEGRAM_PHONE — phone number for the account
- WEBHOOK_URL — where to POST messages
- GROUP_IDS — comma-separated list of group/channel IDs to monitor
- MODE — "live" or "backfill" (default: live)
- BACKFILL_DAYS — how many days back to fetch (default: 730)

## Config (file)
- keywords.json — array of Russian keyword strings, loaded at startup

## Constraints
- Must handle disconnections and auto-reconnect (live mode)
- Must respect Telegram rate limits (FloodWaitError — wait and retry)
- Must not crash on malformed messages — log and skip
- Session file goes in ./session/
- Logs to stdout, structured (JSON)
- Skip media-only messages (no text = skip)
- Multi-message merging: NOT in scope — each message is independent

## What This Does NOT Do
- No AI extraction — that's n8n's job
- No database — Telegram is the archive
- No business logic beyond "filter and forward"
- No image/voice/video processing
- No group discovery — groups are manually configured

## Local Development
- Runs on developer's machine first
- Will be deployed to GCP/AWS/Heroku later (not in scope now)

## Account Safety
- Use a dedicated Telegram account (not main) for production
- Testing with main account is OK for small volumes only
- Add human-like delays between API calls
- Don't join too many groups too fast

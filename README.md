# Telegram Bot: Safe Bulk Deletion via Pyrogram

A minimal, single-file Pyrogram bot that safely deletes messages from channels/groups without scanning chat history. It uses a private “forward-to-delete” flow and targeted cleanup utilities, with robust logging, batching, FloodWait handling, and optional pacing (e.g., 10 seconds after every 100 deletions).

## Features
- Private forward flow: forward the latest post from the target channel in DM; the bot detects the source chat and best‑effort deletes IDs 1..forwarded_id.
- Bot-safe only: no history iteration; uses numeric ID ranges and per-user deletion where supported.
- Resilient deletion: batch deletes with FloodWait handling and per‑ID fallback when batches contain forbidden items.
- Optional pacing: configurable cooldown after every N successful deletions to reduce rate-limit pressure.
- Minimal commands: /start, /help, /delall (forward in PM), /deluser, /cleanrecent N.
- Clear logs: structured terminal logging and environment-driven configuration.

## Commands
- /start — Basic info and readiness.
- /help — Usage, environment variables, and notes.
- /delall (private) — Prompts to forward the latest post from the target channel/discussion group; then best‑effort deletes IDs 1..forwarded_msg_id.
- /deluser <reply/@user/id> — Supergroup only; delete all messages by that user (bot must be admin).
- /cleanrecent <N> — Best‑effort deletion over a numeric ID window up to the current message (e.g., last 500 IDs).

## Environment Variables
- API_ID, API_HASH, BOT_TOKEN — Required.
- OWNER_ID — Optional; restricts commands to a specific user ID in private.
- BATCH_SIZE — Deletion batch size (<= 100 recommended).
- LOG_LEVEL — Logging level (INFO/DEBUG/etc).
- PAUSE_AFTER — Optional; trigger a cooldown after this many successful deletions (e.g., 100).
- PAUSE_SECONDS — Optional; cooldown length in seconds (e.g., 10).

## How It Works
- The bot never fetches full chat history. Instead, it:
  - Extracts the source chat and top message ID from a forwarded post in private.
  - Deletes by numeric ID ranges (1..top_id) in batches, skipping missing or inaccessible IDs automatically.
  - Handles FloodWait by sleeping exactly as instructed and can also apply fixed pacing after every N deletions.
  - Falls back to per‑ID deletes when a batch includes messages that are not deletable, ensuring progress continues.

## Permissions
- Promote the bot as admin with “Delete messages” in the target channel/supergroup before running deletion.
- /deluser works only in supergroups.
- Some system or older messages may be non-deletable; the bot skips them and proceeds.

## Installation
1. Install dependencies:

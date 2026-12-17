# Daily Companion with Muse

A calmer day, planned with Muse. Morning briefing, capture during the day,
evening check-in — so you don't have to hold your life in your head.

Status: **0.1.0 draft scaffold**.
Derived from `yilinqiao/daily-companion-with-chatgpt` (behavioral contracts
carried over; setup, storage and workflows rewritten for Muse).

## How it works

Four surfaces, one job each:

- **Chat** — capture anything (voice, text, links) and make decisions.
  You never file anything; Muse routes it.
- **Space** — your personal dashboard: today at a glance, weather,
  timeline, what needs attention, your daily digest and flavour.
  Read-only status, never a second inbox.
- **Daily md** — one file per day. Morning creates it, evening edits the
  same file. This is the archive.
- **Notion (optional)** — your ownership copy if you want one, synced
  from the daily md. Not required: Muse workspace storage is the default.

## Start

1. In Muse, open a **new side chat** and name it `daily companion`.
   This becomes your one persistent Daily Companion chat: morning and
   evening runs deliver there, and you drop captures there any time.
2. Copy the setup prompt in `SETUP_PROMPT.md` into that side chat.
Muse reads `System/setup.md` from this repo and walks you through setup
one question at a time, with sensible defaults: set morning/evening
times, choose digest topics and space modules, and optionally connect
Gmail / Google Calendar (each approved separately). Notion is optional
and off by default. Nothing is created without your yes.

## Principles

- The Action Ledger is authoritative; a daily note is never proof of done.
- Scheduled runs never change the Ledger, Gmail or Calendar.
- Inferred changes need your approval. Provisional ≠ confirmed.
- Silence is a feature: a quiet day gets a two-line briefing.
- Drop and hold are first-class outcomes in the weekly review; held
  items wait on the waiting radar instead of nagging.

# Setup (Muse)

First confirm the user is in a dedicated side chat (suggest naming it
`daily companion`); if they pasted the prompt into their main chat,
ask them to open a new side chat and paste it there, so Daily
Companion has one persistent home separate from everyday chat.
One question at a time. Each creation step needs the user's explicit yes.
Reduced-source paths are normal, not failures.

## Phase 1 — Rhythm and defaults
Confirm name, timezone and location from what Muse already knows
(one confirmation, not a questionnaire). Ask morning briefing time and
evening check-in time; offer defaults. One persistent Daily Companion
chat receives both runs and all captures.

## Phase 2 — Sources (all optional)
Ask which to connect: Gmail, Google Calendar. For each: check the
connector, share the connect link if needed, verify with a read before
moving on. Reduced-source setup is normal. Record choices in
`profile.md`.

## Phase 3 — Storage
Default: daily md in Muse workspace (`Daily/YYYY-MM-DD.md`), machine
state in `Daily/.state/*.json`, Ledger in the workspace with a space
board view. Notion sync is optional and off by default; offer it only
as an ownership copy (one page per day, same page edited morning →
evening) or when migrating an existing Notion Ledger.

## Phase 4 — Space
Build the personal space from `docs/SPACE_SPEC.md`. Ask: modules on/off and
order, digest topics (1–3), flavour categories, background/theme.

## Phase 5 — Schedules
Ask weekly review day. Create the morning/evening/weekly crons only
after approval; deliver to the Daily Companion chat.

## Phase 6 — Verification (must all pass before "done")
- [ ] Space opens and shows today's date + weather
- [ ] Morning/evening crons exist with the agreed times
- [ ] First daily md created from `templates/daily.md` and read back
- [ ] If Notion sync on: test page created, edited, read back
- [ ] Source status lists what is connected and what is not

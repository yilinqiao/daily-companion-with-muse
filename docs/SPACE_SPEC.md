# Space spec (modules, all configurable on/off + order)

Data contract: each morning/evening run writes the daily md (human archive)
and a structured JSON snapshot; the space renders JSON only, never parses md.

- Header: date, greeting, weather tied to today's plans, location
- What Matters Today: ≤3, tap for evidence/source
- Today timeline: calendar events, tap for detail, conflicts/prep hints
- Decision queue: prioritised by deadline/impact, no hard cap;
  deadline-today items always all visible, rest grouped with a count
  (approve/change/skip happens in chat; space links back)
- Needs Attention: Ledger Action / Upcoming, by deadline
- Waiting radar: everything being waited on (people, deliveries,
  held decisions), waiting-age flagged, revisit dates shown;
  follow-up drafts prepared, sent only after approval in chat
- Quick capture: one entry box that saves text/links to the same
  capture inbox as chat
- Daily archive: browse the Daily folder by date, open any day's md,
  download/export single days or the whole folder
- Email that matters: needs-decision/reply only, not unread count
- Daily Digest: user's 1–3 topics, each item says why it matters to them,
  save/skip feedback tunes it
- Daily Flavour: exactly one non-weather item
- Evening check-in card: today's md status and check-in entry
  (Notion link only if sync is enabled)
- This Week / Memory lane: weekly recap, carry-forward age, on-this-day
- Surprise card: when an Extra lands
- Source status footer: what was checked, what's missing, last refresh
- Settings (gear button): profile panel to view/update name, location,
  timezone, morning/evening times, weekly review day, source toggles
  (Gmail/Calendar), digest topics, module on/off + order, flavour
  categories, and the Notion backup toggle (default off). Settings save
  in the space; changes that affect schedules or connections hand back
  to the Daily Companion chat for Muse to execute with confirmation —
  the space never claims a cron changed or Notion connected by itself.

## Home screen principle
The space is storage and look-up, not a dashboard to re-read: the user
already sees the briefing in chat each morning. Home screen = wallpaper,
clock, greeting, and a few icon entries with badges; every module's full
content lives behind its icon in a bottom sheet. Nothing expanded on the
home screen.

## Appearance
Setup offers UI styles, changeable anytime in gear settings:
fresh & cute (default, watercolour wallpaper + cream glass icons),
classical elegant, cartoon, retro Windows. Wallpaper rotates weekly
by default within the chosen style, with a manual "next wallpaper"
option. Appearance never changes content, data or schedules.

## Icon consolidation
One entry per job, no duplicates: Schedule, To-do (badge = total;
sheet sections Decisions / Needs Attention / Waiting), Digest,
Weather, Archive, plus dock Capture / Evening / Settings. There is
no separate Briefing icon (the briefing is read in chat; re-reading
the original lives in Archive, today first) and no Email icon
(actionable mail goes to To-do, awaited replies to Waiting, digest
mail to Digest; the original stays in the day's md). Archive is a
window onto the workspace Daily folder, not a second copy.

## Custom entries
Gear settings can add user entries (learning, health reminders, a
daily small challenge, life, work prep). Each becomes a home-screen
icon with its own sheet, renameable and removable, reminder frequency
capped and quiet by default. Outside the phone-width container the
background is plain neutral grey, never a blurred wallpaper extension.

Style choice is visual: demo preview cards showing wallpaper, icons
and type per style, each with a one-line description. Default
wallpapers are generic scenes (garden, harbour, architecture,
illustrated landscape), never a fixed mascot character. Users can
upload their own photo as wallpaper and switch back anytime.

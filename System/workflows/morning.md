# Morning workflow

1. Read Ledger first, then calendar, email, yesterday's daily md.
2. Reconcile: dedupe candidates, suppress anything decided yesterday,
   match calendar events by ID (rescheduled ≠ disappeared ≠ cancelled).
3. Create `Daily/YYYY-MM-DD.md` (status: morning) + `.state` JSON +
   space snapshot JSON in the same run.
4. Briefing length adapts to the day. Quiet day = two lines.
5. Decision queue: no hard cap. Deadline-today decisions are always
   all shown; the rest are prioritised by deadline/impact, grouped
   with a count, options prepared. Nothing deadline-bound is hidden
   to keep the list short.
6. Never modify Ledger/Gmail/Calendar in a scheduled run; inferred
   Ledger changes are proposed in chat for approval.
7. Capture inbox: anything the user dropped in chat since yesterday is
   routed (today's md / Ledger candidate / memory) and listed for
   evening confirmation, not silently filed.

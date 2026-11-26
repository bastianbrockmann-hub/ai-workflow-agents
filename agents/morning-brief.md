# Morning Brief

**Runs:** weekdays at 7:46 (Europe/Berlin)
**Connected to:** Gmail, Google Calendar
**Output:** a short English briefing, delivered as a push notification

## The problem
Every morning started with the same 20 minutes: scanning the inbox, checking the calendar,
working out what actually needs attention — and getting pulled into job alerts that
didn't fit what I was looking for.

## What it does
Reads the last few days of email and today's calendar, then writes a brief with three sections:

- **My tasks** — a standing to-do list, each item enriched with context found in calendar or inbox
  (an upcoming session, a deadline, feedback that arrived). A task is only dropped when the inbox
  clearly shows it's done.
- **Next steps** — 2–4 concrete moves for today, grounded in what calendar and inbox actually show.
- **Challenging the Infos** — pushes back on the day's inputs: which alerts or offers don't fit
  my target direction, what's noise, what I might be over- or under-weighting.

## Guardrails
- Read-only: no emails sent, archived or labelled.
- No duplication between sections.
- Tasks are never silently removed — only on clear evidence, or when I say so.

## Prompt (cleaned)

```text
/morning
Language: English (write the whole brief in English, even when source emails or events
are in German).

Sections:
- My tasks — my own standing to-dos, listed below. Show each one that's still open, with any
  related context found in the calendar or inbox (e.g. an upcoming coaching session, course
  deadlines or coach feedback, exam bookings or results). Drop a task only if the inbox
  clearly shows it's done (e.g. a passed-exam confirmation).
- Next steps — 2–4 concrete moves for today on my job search and open threads, grounded in
  what the calendar and inbox actually show. Don't repeat items already under My tasks.
- Challenging the Infos — push back on the day's inputs: which job alerts, offers or
  assumptions don't really fit my target direction, what's noise, and what I might be
  over- or under-weighting.

My tasks (standing list):
- <TASK_1>
- <TASK_2>
- <TASK_3>

My role: <TARGET_ROLE_DESCRIPTION>. Use this to judge which emails and job alerts are relevant.
```

## What I learned
The "Challenging the Infos" section turned out to be the most valuable part. A summary tells you
what happened; a challenge helps you decide what to ignore.

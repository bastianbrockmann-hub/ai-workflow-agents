# AI & Change News

**Runs:** daily at 7:59 (Europe/Berlin)
**Connected to:** web search
**Output:** a two-minute news digest, delivered as a push notification

## The problem
AI adoption and change management move fast, and the useful news is scattered across
consultancy reports, trade press and German-language sources. Searching for it daily takes
time, and most of what comes up is recycled listicles.

## What it does
Runs several distinct searches in English and German for items published in the last 24 hours
— AI adoption in organisations, AI transformation programmes, AI's impact on change management
and agile practice, and studies from consultancies and major companies. It then writes:

- a one-sentence headline takeaway of the day
- 3–7 items, each with source, date and 1–2 sentences on what's new and why it matters
  for someone working in change management or AI enablement
- a list of source links

## Guardrails
- Only items from the last ~24 hours; older items and duplicates are skipped.
- Low-quality SEO and listicle content is filtered out.
- Paraphrases instead of quoting.
- If nothing genuinely new turned up, it says so in one line.

## Prompt (cleaned)

```text
Daily news watch: AI in change management.

Search the web for news, articles, reports and notable mentions published in the last
24 hours about AI and change management — including AI adoption/AI enablement in
organizations, AI transformation programs, AI's impact on change management and Agile
practices, and relevant studies or announcements from consultancies (e.g. McKinsey, BCG,
Prosci, Gartner) and major companies. Include English and German-language sources
(DACH region is of particular interest). Run several distinct searches (e.g.
"AI change management", "AI adoption organizations", "AI transformation workforce",
"KI Change Management", "KI Einführung Unternehmen"), going deeper where results look thin.

Only include items actually published in the last ~24 hours; skip anything older,
duplicates, and low-quality SEO/listicle content. If nothing genuinely new turned up,
say so in one line.

Deliver the result in English, formatted as:
- A one-sentence headline takeaway of the day
- 3–7 items, each: bold title, source and date, 1–2 sentences in your own words on what's
  new and why it matters for someone working in change management / AI enablement
- A "Sources:" list of links at the end
Keep it concise (readable in under 2 minutes). Paraphrase; don't quote at length.
```

## What I learned
The "why it matters for me" line is what turns a news feed into something I actually read.
Without a clear reader in the prompt, summaries stay generic.

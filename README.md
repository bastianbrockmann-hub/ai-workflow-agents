# AI Workflow Agents

Three AI agents I run every day to take over repetitive knowledge work.
Each one is a scheduled Claude task connected to my own tools (Gmail, Google Calendar,
Google Drive/Sheets, web search). No code — just a well-designed prompt, the right
connections, and clear guardrails.

I built them while moving from TV production into AI enablement. They are my
small, real-world test of what I help teams do: find the repetitive part of a
workflow, hand it to AI, and keep humans in control of what matters.

| Agent | Runs | What it replaces |
|---|---|---|
| [Morning Brief](agents/morning-brief.md) | Weekdays, 7:46 | Scanning inbox and calendar, deciding what matters today |
| [Application Tracker](agents/application-tracker.md) | Daily, 18:41 | Manually logging job applications, filing documents, chasing status |
| [AI & Change News](agents/ai-change-news.md) | Daily, 7:59 | Searching for relevant news on AI adoption and change management |

## Design principles

**1. Read before write.** Agents read email, but never send, reply, archive or delete.
Anything that leaves my hands stays my decision.

**2. Never invent data.** If a salary, contact or link isn't in the source, the field stays empty.
A blank cell is better than a confident wrong one.

**3. Don't overwrite humans.** The tracker only fills empty cells and never downgrades a status.
If I edited something, the agent leaves it alone.

**4. Challenge, don't just summarise.** The Morning Brief has a section that pushes back on
the day's inputs: which job alerts don't fit, what's noise, what I might be over-weighting.

**5. Short output.** Every result is readable in under two minutes. If nothing new happened,
the agent says so in one line.

## What I learned

- **Prompts are process design.** Writing a good agent prompt is the same work as mapping
  a workflow: inputs, steps, decisions, outputs, exceptions.
- **Guardrails create trust.** I only started relying on the tracker once it was clear
  what it would *never* do.
- **Start with your own pain.** The best first use case is something you do every day
  and slightly dread.

## Setup

Each agent is a scheduled task in Claude with access to the relevant connectors.
The prompts in `agents/` are cleaned versions — personal IDs, folder names and
contacts are replaced by placeholders like `<SHEET_ID>`.

---
Bastian Brockmann · [LinkedIn](https://www.linkedin.com/in/bastianbrockmann)

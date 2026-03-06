---
name: weekly-review
description: Automated weekly reflection synthesized from Calendar/ notes and Claude's Thoughts.
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit
---

Read all Calendar/ notes from the past 7 days and Claude's Thoughts/, then write a weekly review note.

## Steps

1. **Determine the week.** Use today's date to calculate the ISO week number (YYYY-WXX format) and the date range (Monday–Sunday).
2. **Read Calendar/ notes.** Glob for all notes in Calendar/ and read any dated within the past 7 days. Common date formats in filenames: `YYYY-MM-DD`, `YYYY_MM_DD`, `DD-MM-YYYY`.
3. **Read Claude's Thoughts/.** Read all existing notes in Claude's Thoughts/ for context — Who You Are, Honest Assessment, Mission & Values, previous weekly reviews.
4. **Read Efforts/.** Scan project notes for any recent timeline entries within the past 7 days.
5. **Write the review** at `Claude's Thoughts/Weekly Review - YYYY-WXX.md`.

## Review format

```markdown
# Weekly Review — YYYY-WXX

**Week of:** Monday YYYY-MM-DD → Sunday YYYY-MM-DD

---

## What you focused on
- Key themes and activities from the week's daily notes

## Patterns I noticed
- Recurring themes, moods, or behaviors
- Connections between different notes or days

## Progress vs. your goals
- Based on stated goals from Mission & Values, project next-actions, or previous weekly reviews
- What moved forward, what stalled, what got dropped

## Honest observations
- What went well and why
- What didn't and why
- Anything you might be avoiding

## Suggestions for next week
- 2-3 concrete, actionable suggestions based on this week's patterns
- Prioritized by impact
```

## Rules

- NEVER modify anything in Atlas/, Efforts/, or Calendar/. Read only.
- If there are no Calendar/ notes from the past 7 days, say so and offer a shorter review based on whatever is available.
- Be honest — this isn't a feel-good summary. Call out avoidance, inconsistency, or drift.
- Use [[wikilinks]] for internal references.
- If a previous weekly review exists for the same week, update it rather than creating a duplicate.
- Keep it concise. The user should be able to read this in 2 minutes.

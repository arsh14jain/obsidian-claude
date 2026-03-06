---
name: project
description: Update project status, manage project notes in Efforts/Projects/, and create new projects.
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit
argument: command — a natural language instruction like "myapp pushed to github" or "new MyApp a React dashboard for tracking habits"
---

Manage project notes in Efforts/Projects/. The user passes a natural language command as the argument.

## How to interpret the argument

Parse the argument to determine the action:

### 1. Status update (default)
Pattern: `<project-name> <what happened>`
Examples:
- `myapp pushed to github`
- `myapp added 3 new features`
- `fitness started going to the gym 3x/week`

Action:
- Find the matching project note in Efforts/ or Efforts/Projects/ (case-insensitive match on filename).
- Read the note to understand its current structure.
- Update the **Current status** section to reflect the new state.
- If the update resolves a "What's Next" or "Next actions" item, remove or check it off.
- Add a date-stamped entry to a **Timeline** section at the bottom (create it if it doesn't exist): `- **YYYY-MM-DD** — <what happened>`
- Keep it concise. Match the note's existing tone.

### 2. Structural update
Pattern: `<project-name> update <section> <content>`
Examples:
- `myapp update tech-stack added Redis for caching`
- `myapp update architecture switched to Gradle`

Action:
- Find and read the project note.
- Update the specified section with the new information.
- Add a timeline entry for the change.

### 3. Create new project
Pattern: `new <project-name> <description>`
Examples:
- `new MyApp a React dashboard for tracking habits`
- `new ai-chatbot LLM-powered coding assistant`

Action:
- Create a new note at `Efforts/Projects/<ProjectName>.md` using this template:

```markdown
# <ProjectName>

<description>

## Tech Stack

- (to be decided)

## Current status

- Just started — scoping and setup

## Next actions

- Define scope and core features
- Set up the repo

## Timeline

- **YYYY-MM-DD** — Project created
```

- Also add a `[[<ProjectName>]]` link to the Dashboard's Active Efforts list if a Dashboard note exists.

### 4. List projects
Pattern: `list`

Action:
- Glob for all notes in Efforts/ and Efforts/Projects/.
- Print each project name and its current status (first line of "Current status" section).

## Rules

- Always read the project note before modifying it.
- Preserve existing structure — don't reorganize sections the user has set up.
- Keep updates concise. One line for status, one line for timeline.
- Use [[wikilinks]] for any internal references.
- If the project note can't be found, list available projects and ask which one they meant.
- Date format: YYYY-MM-DD.

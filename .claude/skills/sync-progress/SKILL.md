---
name: sync-progress
description: Sync external project progress into the vault from a JSON file.
user-invocable: true
allowed-tools: Read, Glob, Write, Edit
argument: path — path to a progress.json file, optionally followed by the project name
---

Read an external JSON progress file and sync it into a progress-tracking note in the vault.

## Usage

```
/sync-progress /path/to/progress.json
/sync-progress /path/to/progress.json MyProject
```

If a project name is provided, the note will be created/updated at `Efforts/Projects/<ProjectName> Progress.md`. If not provided, infer the project name from the JSON file's parent directory name.

## Expected JSON format

The JSON file should be an object where keys are item identifiers and values contain status information:

```json
{
  "item-1": {
    "status": "SOLVED",
    "revisit": false
  },
  "item-2": {
    "status": "IN_PROGRESS",
    "revisit": true,
    "revisitTags": ["needs-review", "tricky"]
  }
}
```

## Steps

1. **Read** the JSON file at the provided path.
2. **Read** the existing progress note if it exists.
3. **Rebuild the progress note:**
   - For each item in the JSON, map the status: `"SOLVED"` → `Solved`, `"IN_PROGRESS"` → `In progress`, missing/other → `Not started`.
   - Show the `revisit` flag: `true` → `Yes`, otherwise `—`.
   - If an item has `revisitTags`, list them in parentheses after "Yes".
   - Set **Last synced** to today's date.
4. **Write** the updated note.

## Output format

```markdown
# <ProjectName> Progress

Tracking progress for [[<ProjectName>]]. Synced from `progress.json`.

**Last synced:** YYYY-MM-DD

| Item | Status | Revisit |
|------|--------|---------|
| ... | ... | ... |
```

## Rules

- Only modify the progress note. Do not touch any other file.
- If the JSON file doesn't exist or is empty, say so and don't modify the note.
- Keep it concise — this is a reference table, not prose.

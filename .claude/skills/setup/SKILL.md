---
name: setup
description: First-run onboarding — introduces the workflow and starts profiling you.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, AskUserQuestion, Skill
---

Welcome a new user to their obsidian-claude vault. This is the first-run experience.

## Steps

### 1. Welcome & Introduction

Print a warm welcome message explaining what this vault is:

```
Welcome to your obsidian-claude vault — a space where you think out loud and
Claude thinks alongside you.

Here's how it works:

YOUR SPACE (Atlas/, Calendar/, Efforts/)
  You write freely here. Raw thoughts, daily notes, project tracking.
  Claude will never edit your notes without asking.

CLAUDE'S SPACE (Claude's Thoughts/)
  Claude reads your notes and maintains its own: a profile of who you are,
  honest assessments, tailored ideas, and weekly reviews.
  You can read these anytime.

The more you write, the sharper Claude's feedback gets.
```

### 2. Ask the basics

Use AskUserQuestion to ask:
- What's your name?
- What do you want to use this vault for? (Options: "Personal growth & reflection", "Career development & job search", "Project tracking & building", "All of the above")

### 3. Initialize Claude's Thoughts

Update `Claude's Thoughts/Who You Are.md` with the user's name and stated purpose. Set "Last updated" to today's date.

### 4. Explain available skills

Print a summary of available skills:

```
Here are the skills you can use:

  /think          — Claude re-reads the vault and updates its thoughts
  /ask-me         — Claude asks questions to understand you better
  /project        — Manage projects with natural language
  /weekly-review  — Get a weekly synthesis of your notes
  /sync-progress  — Sync external project data into the vault

Start with /ask-me — it'll ask a few questions so Claude can start
building a picture of who you are.
```

### 5. Kick off /ask-me

After explaining the skills, automatically invoke the `/ask-me` skill to start the profiling process.

## Rules

- Keep the tone warm but not cheesy. Direct, clear, welcoming.
- Don't overwhelm — this is a first impression.
- Make sure Who You Are.md is properly initialized before running /ask-me.

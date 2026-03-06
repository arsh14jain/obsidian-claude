# obsidian-claude

An Obsidian vault where Claude Code lives alongside you as a thinking partner. Not a chatbot — a second brain that reads everything you write, gives honest feedback, tracks your projects, and evolves its understanding of you over time. Your data stays local. Claude's thoughts stay in the vault.

[![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-blueviolet)](https://claude.ai/code)

## The Two-Space Workflow

The core idea: you and Claude each have your own space in the vault.

```
┌─────────────────────────────────────────────────┐
│                 Obsidian Vault                   │
│                                                  │
│  ┌──────────────────┐  ┌──────────────────────┐  │
│  │   YOUR SPACE     │  │   CLAUDE'S SPACE     │  │
│  │                  │  │                       │  │
│  │  Atlas/          │  │  Claude's Thoughts/   │  │
│  │  - raw thoughts  │  │  - Who You Are        │  │
│  │  - ideas         │  │  - Honest Assessment  │  │
│  │  - reflections   │  │  - Ideas for You      │  │
│  │  - links         │  │  - Mission & Values   │  │
│  │                  │  │  - Weekly Reviews     │  │
│  │  Calendar/       │  │                       │  │
│  │  - daily notes   │  │  Claude reads your    │  │
│  │  - weekly notes  │  │  space, thinks about  │  │
│  │                  │  │  it, and writes in    │  │
│  │  Efforts/        │  │  its own space.       │  │
│  │  - projects      │  │                       │  │
│  └──────────────────┘  └──────────────────────┘  │
│                                                  │
│  Claude NEVER edits your space without asking.    │
│  You can read Claude's space anytime.            │
└─────────────────────────────────────────────────┘
```

You write freely — dump thoughts, capture ideas, journal. Claude reads everything and maintains its own notes: a profile of who you are, an honest assessment of where you're at, ideas tailored to you, and a synthesis of your values. Two perspectives on the same life, side by side.

## The Feedback Loop

```
You dump raw thoughts → Claude reads the vault → Claude gives honest feedback
        ↑                                              │
        └──────── You adjust, write more ──────────────┘
```

This isn't a one-shot interaction. Over time, Claude builds a deeper understanding of who you are — your ambitions, your patterns, your blind spots. The feedback gets sharper. The ideas get more tailored. The assessments get more honest.

## Skills

Skills are slash commands you run in Claude Code. Each one does something specific.

| Skill | Usage | What it does |
|-------|-------|-------------|
| `/setup` | `/setup` | First-run onboarding — introduces the workflow and starts profiling you |
| `/ask-me` | `/ask-me` or `/ask-me career` | Asks thoughtful questions to understand you better. Answers feed into Claude's Thoughts |
| `/think` | `/think` | Re-reads the entire vault and updates all Claude's Thoughts notes with fresh insights |
| `/project` | `/project new MyApp a task tracker` | Natural language project management in Efforts/Projects/ |
| `/weekly-review` | `/weekly-review` | Synthesizes the past week from Calendar/ notes into a weekly review |
| `/sync-progress` | `/sync-progress path/to/data.json` | Syncs external project progress into the vault from a JSON file |

### Example workflow

```bash
# First time — get set up
/setup

# Write some thoughts in Atlas/, make some daily notes in Calendar/
# Then ask Claude to think about it all
/think

# Start a project
/project new side-project a distributed key-value store

# At the end of the week
/weekly-review

# Periodically, let Claude learn more about you
/ask-me
```

## Setup

### Prerequisites
- [Obsidian](https://obsidian.md/) (free)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (requires Anthropic API key or Claude subscription)

### Steps

1. **Clone the repo**
   ```bash
   git clone https://github.com/YOUR_USERNAME/obsidian-claude.git
   cd obsidian-claude
   ```

2. **Open in Obsidian**
   - Open Obsidian → "Open folder as vault" → select the cloned directory

3. **Run Claude Code**
   ```bash
   claude
   ```
   Claude will pick up `CLAUDE.md` automatically and understand the vault structure.

4. **Run the setup skill**
   ```
   /setup
   ```
   This walks you through the onboarding — tells you about the workflow, asks your name, and kicks off `/ask-me` to start building your profile.

5. **Start writing**
   - Create daily notes in `Calendar/`
   - Dump thoughts in `Atlas/`
   - Track projects in `Efforts/Projects/`
   - Run `/think` whenever you want Claude to read everything and update its thoughts

## Customization

### Add your own skills

Create a new directory in `.claude/skills/your-skill/` with a `SKILL.md` file:

```markdown
---
name: your-skill
description: What it does in one line.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob
argument: optional — describe expected arguments
---

Instructions for what the skill should do.
```

### Modify existing skills

All skills are plain Markdown files in `.claude/skills/`. Edit them to match your workflow. Some ideas:
- Change the question categories in `/ask-me`
- Add new sections to the `/think` output
- Customize the project template in `/project`

### Configure permissions

Edit `.claude/settings.local.json` to control what tools Claude can use automatically vs. what requires approval.

## Philosophy

**AI as thinking partner, not chatbot.** Claude doesn't just answer questions — it reads your notes, notices patterns, gives honest feedback, and maintains its own evolving understanding of you.

**Honest feedback over encouragement.** Claude's Thoughts aren't feel-good affirmations. They're honest assessments: what you're doing right, where you're stuck, what you're avoiding. The value is in hearing what a thoughtful observer would actually say.

**Your data stays local.** Everything lives in Markdown files on your machine. No cloud lock-in, no proprietary formats. You can read, edit, or delete anything Claude writes. The vault is yours.

**Two spaces, clear boundaries.** Claude never edits your notes without permission. You always know what's yours and what's Claude's. This separation creates trust — you can write freely knowing your space won't be modified.

## License

MIT

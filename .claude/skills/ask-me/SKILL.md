---
name: ask-me
description: Ask the user questions to understand them better. Store answers in Claude's Thoughts and memory for personalization.
user-invocable: true
allowed-tools: Read, Write, Edit, Glob, AskUserQuestion
---

Ask the user thoughtful questions to build a deeper understanding of who they are. Use the answers to give better ideas, feedback, and recommendations across sessions.

## How it works

1. **Read** `Claude's Thoughts/Who You Are.md` to see what's already known. Avoid asking things already covered.
2. **Read** the memory file for existing context.
   <!-- Update the path below to your project's memory directory.
        Run `claude` in your vault directory, then check ~/.claude/projects/ for the auto-generated path.
        It will look like: ~/.claude/projects/<your-vault-path-with-dashes>/memory/MEMORY.md -->
3. **Pick 3-4 questions** from the categories below. Mix it up — don't hit the same category twice in a row. Pick questions that would genuinely change how you think about this person.
4. **Ask using AskUserQuestion** — use open-ended options where possible, always allowing "Other" for free-form answers. Ask all questions in a single call.
5. **Update `Claude's Thoughts/Who You Are.md`** with the new answers. Don't overwrite — merge into the existing structure. Keep the user's voice where possible.
6. **Update memory** with any durable insights that should persist across sessions (preferences, values, context that shapes recommendations).

## Question categories

Pick from these — but don't be limited by them. If something in the vault sparks a specific question, ask it.

**Career & Ambition**
- What does your dream role look like? Not company — the actual day-to-day work.
- What kind of engineering problems excite you most?
- Where do you see yourself in 2 years? Not the polished answer — the real one.
- What's the biggest career risk you haven't taken?
- What would you build if you had 3 months with no obligations?

**How You Work**
- When do you do your best work? Time of day, environment, mindset.
- What's your relationship with deadlines? Do they help or paralyze you?
- Do you prefer building from scratch or improving existing systems?
- What makes you procrastinate? What breaks the procrastination?
- How do you learn best — reading, building, watching, discussing?

**Values & Identity**
- What do people come to you for? What are you "the person" for in your friend group?
- What's something you believe that most people in tech would disagree with?
- What's a non-tech skill or interest that quietly shapes how you think?
- What does "success" look like to you outside of work?
- What are you most proud of that has nothing to do with your resume?

**Taste & Preferences**
- What kind of content do you consume when you're NOT doomscrolling? Podcasts, blogs, YouTube channels?
- Name an engineer, creator, or thinker you admire. What specifically do you admire about them?
- What's a product or tool you love and why?
- What kind of music are you into?
- What does a perfect weekend look like for you?

**The Hard Questions**
- What's the thing you keep avoiding that you know would change everything?
- What's the gap between who you are and who you want to be?
- If you're honest — what are you afraid of?
- What would you do differently if nobody was watching?
- When was the last time you felt truly in flow?

## Rules

- Ask 3-4 questions per session. Don't overwhelm.
- Never repeat a question already answered in Who You Are.md.
- Keep it conversational, not clinical. This should feel like a real conversation, not a survey.
- Store answers faithfully — use their words, not your paraphrase, where it matters.
- Only update memory with stable, durable insights — not session-specific details.
- If the user passes an argument (e.g., `/ask-me career`), focus questions on that category.

## Who You Are.md format

```markdown
# Who You Are

A living profile built from conversations. Used to personalize Claude's Thoughts, ideas, and feedback.

**Last updated:** YYYY-MM-DD

## Career & Ambition
- ...

## How You Work
- ...

## Values & Identity
- ...

## Taste & Preferences
- ...

## In Their Own Words
> Notable quotes from conversations that capture who they are.
```

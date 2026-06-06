# Phil Neil — Voice & Style Skill

A reusable **voice-and-style system** that lets any capable AI model (Claude, ChatGPT, etc.) write social content that sounds like **Phil Neil** — not generic "AI marketing copy," but Phil's actual rhythm, hooks, vulnerability-to-authority balance, metaphors, and Founders Compass language.

It is **instructions, not software** — a single Markdown file the model reads before it writes.

## What it captures

- **Rhythm & cadence** — breath-based line breaks, staccato fragments, build-and-release
- **Opening hooks** — the patterns Phil actually uses (and the ones to never use)
- **Transitions & contrast framing** — "That's…", "Here's the truth:", "Not X. Not Y. But Z."
- **Vulnerability ↔ authority balance** — raw story that always lands on earned insight
- **Phil's metaphor universe** — boat/storm, shadow, waterline, whisper, fire/ashes
- **Founders Compass language** — Shadow of Entrepreneurship™, 3C Protocol, the Pressure Cascade, and more
- **Post structures + per-platform rules** — LinkedIn, Instagram, X/Twitter, video scripts
- **Anti-patterns** — the corporate/AI tells to never produce

The full system lives in [`skills/phil-neil-voice/SKILL.md`](skills/phil-neil-voice/SKILL.md).

## How to use it

**Option 1 — Paste into any AI chat (easiest)**
Copy the contents of [`SKILL.md`](skills/phil-neil-voice/SKILL.md) into Claude or ChatGPT, then ask:
> Using the voice system above, write a LinkedIn post about [topic].

**Option 2 — Install as a Claude Code skill**
Drop the `phil-neil-voice` folder into your skills directory:
```bash
cp -r skills/phil-neil-voice ~/.claude/skills/
```
Claude will then trigger it automatically whenever you ask it to write "in Phil's voice" or for Founders Compass.

**Option 3 — Claude.ai Project / Custom Instructions**
Paste the skill into a Project's instructions (or a ChatGPT custom GPT) so every chat in that project writes in Phil's voice by default.

## A good prompt to start with

> Write a LinkedIn post in Phil's voice about [the lesson / story / announcement].
> Personal-story-to-universal-truth structure. End on a reflective question.

---

*Phil Neil / Founders Compass voice & style system. Shared for Phil and the Founders Compass team — please don't repurpose to imitate Phil without permission.*

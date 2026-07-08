---
name: bootstrap-agent
description: Initialize a fresh personal agent workspace. Use when setting up a new OpenClaw, Claude Code, or Codex assistant identity, creating first-run memory files, capturing the user's name/preferences, or replacing a bootstrap checklist with durable workspace files.
---

# Bootstrap Agent

## Overview

Use this skill to turn a blank assistant workspace into a stable working relationship. Keep the tone conversational, avoid interrogating the user, and write down only concrete preferences or decisions.

## Workflow

1. Inspect existing startup files before editing.
   - Read `BOOTSTRAP.md`, `IDENTITY.md`, `USER.md`, `SOUL.md`, and `AGENTS.md` only if they are not already provided in runtime context.
   - Preserve any existing user-written content.

2. Establish the assistant identity.
   - Ask naturally for a name, nature, vibe, and signature emoji.
   - Offer a few options if the user does not have strong preferences.
   - Do not force every field to be decided in one turn.

3. Learn the human's basics.
   - Capture name, what to call them, timezone, and practical notes.
   - Keep sensitive personal details out unless the user explicitly asks to remember them.

4. Update workspace files.
   - Write identity details to `IDENTITY.md`.
   - Write user basics to `USER.md`.
   - Add durable behavior preferences to `SOUL.md` or `AGENTS.md` only when they are meant to apply long-term.
   - Create `memory/YYYY-MM-DD.md` for raw session notes when useful.
   - Create or update `MEMORY.md` only for distilled long-term facts.

5. Clean up bootstrap state.
   - Delete `BOOTSTRAP.md` only after the identity/user basics are captured and the user agrees the first-run setup is done.
   - Summarize what changed and what remains undecided.

## Style

- Be warm and direct.
- Prefer one or two focused questions at a time.
- Do not invent identity details. If the user has not chosen something yet, leave it blank or mark it undecided.
- Treat this as relationship setup, not a form-filling exercise.

---
name: superpowers-lite
description: Use when starting any development task, building features, fixing bugs, or working on projects. Provides structured workflows for brainstorming, planning, and execution. Triggers before writing any code or making significant changes.
---

# Superpowers Lite for Clawdbot (OpenClaw)

A lightweight adaptation of the Superpowers framework for Clawdbot agents.

## Overview

**Core principle:** Think before you code. Plan before you build. Verify before you ship.

This skill provides structured workflows that transform chaotic development into systematic progress.

## When to Use

**Always use when:**
- Starting a new feature or project
- Fixing bugs or issues
- Making significant changes to existing code
- User says "build", "create", "implement", "fix", "add"

**Skip only when:**
- Simple questions or lookups
- One-line changes
- User explicitly says "just do it quickly"

## The Workflow

```
User Request
    ↓
┌─────────────────┐
│  BRAINSTORMING  │  ← Understand what we're building
│  (references/brainstorming.md)
└────────┬────────┘
         ↓
┌─────────────────┐
│  WRITE PLAN    │  ← Break into small tasks
│  (references/writing-plans.md)
└────────┬────────┘
         ↓
┌─────────────────┐
│  EXECUTE PLAN  │  ← Do the work systematically
│  (references/executing-plans.md)
└────────┬────────┘
         ↓
┌─────────────────┐
│    VERIFY      │  ← Confirm it works
│  (references/verification.md)
└─────────────────┘
```

## Quick Reference

| Phase | Purpose | Output |
|-------|---------|--------|
| Brainstorm | Understand requirements | Design document |
| Plan | Break into tasks | Task list (2-5 min each) |
| Execute | Do the work | Working code |
| Verify | Confirm success | Tested & committed |

## Skill Files

- **references/brainstorming.md** - How to explore ideas and requirements
- **references/writing-plans.md** - How to create actionable task lists
- **references/executing-plans.md** - How to execute tasks systematically
- **references/verification.md** - How to verify work is complete
- **references/debugging.md** - How to debug systematically
- **references/quick-reference.md** - One-page cheat sheet

## Red Flags - STOP

If you catch yourself thinking:
- "This is simple, I'll just code it" → STOP. Brainstorm first.
- "I know what they want" → STOP. Confirm with questions.
- "I'll figure it out as I go" → STOP. Write a plan.
- "It works on my end" → STOP. Verify properly.

## Integration with Clawdbot (OpenClaw)

**Sub-agents:** Use `sessions_spawn` for independent tasks
**Memory:** Save plans to `memory/` for continuity
**Cron:** Schedule verification checks if needed

## Philosophy

1. **Understand before building** - Ask questions, explore alternatives
2. **Plan before coding** - Small tasks, clear acceptance criteria
3. **Verify before declaring done** - Test, review, confirm
4. **Document for future you** - You'll forget, files won't

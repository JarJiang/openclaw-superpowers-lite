# Superpowers Lite - Quick Reference Card

## The Workflow

```
REQUEST → BRAINSTORM → PLAN → EXECUTE → VERIFY → DONE
```

## Phase Summaries

### 🧠 Brainstorming
- Ask ONE question at a time
- Prefer multiple choice
- Propose 2-3 alternatives
- Present design in chunks
- Save to `docs/plans/`

### 📝 Writing Plans
- Tasks: 2-5 minutes each
- Include: files, steps, acceptance criteria
- Mark dependencies
- Save plan to `docs/plans/`

### ⚡ Executing Plans
- One task at a time
- Verify → Commit → Next
- Use sub-agents for parallel work
- Track progress in plan

### ✅ Verification
- Functional: Does it work?
- Technical: Is code solid?
- Integration: Works with everything?
- Documentation: Can others understand?

### 🔍 Debugging
1. REPRODUCE - Trigger reliably
2. ISOLATE - Smallest failing case
3. ROOT CAUSE - Why it happens
4. FIX & VERIFY - Test → Fix → Test

## Red Flags (STOP!)

| Thought | Action |
|---------|--------|
| "This is simple, I'll just code it" | Brainstorm first |
| "I know what they want" | Ask questions |
| "I'll figure it out as I go" | Write a plan |
| "It works on my end" | Verify properly |
| "I think it's fixed" | Test it |

## File Locations

```
docs/plans/YYYY-MM-DD-<topic>-design.md  # Designs
docs/plans/YYYY-MM-DD-<topic>-plan.md    # Plans
memory/YYYY-MM-DD.md                      # Daily notes
```

## Sub-Agent Usage

```python
sessions_spawn(
    task="Clear task description with acceptance criteria",
    label="descriptive-label"
)
```

## Commit Messages

```
Task N: Brief description of what was done
Fix: Description of bug fixed
Docs: Documentation update
```

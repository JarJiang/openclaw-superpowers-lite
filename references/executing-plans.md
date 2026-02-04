# Executing Plans

Work through tasks systematically, one at a time.

## Overview

**Execute with discipline:** One task, verify, commit, next task.

## The Execution Loop

```
┌─────────────────────────────┐
│  1. Pick next task          │
└──────────────┬──────────────┘
               ↓
┌─────────────────────────────┐
│  2. Implement task          │
└──────────────┬──────────────┘
               ↓
┌─────────────────────────────┐
│  3. Verify acceptance       │
│     criteria met            │
└──────────────┬──────────────┘
               ↓
        ┌──────┴──────┐
        │  All met?   │
        └──────┬──────┘
          No ↙   ↘ Yes
           ↓       ↓
      Fix issues   Commit
           ↓       ↓
        └──────────┘
               ↓
┌─────────────────────────────┐
│  4. Mark task complete      │
└──────────────┬──────────────┘
               ↓
         More tasks?
          Yes ↓ No
           ↓   ↓
        Loop  Done!
```

## Execution Rules

### Rule 1: One Task at a Time

Don't start Task 2 until Task 1 is complete and committed.

```
❌ Bad: "I'll do tasks 1-3 together since they're related"
✅ Good: Complete Task 1 → Commit → Task 2 → Commit → Task 3
```

### Rule 2: Verify Before Moving On

Check ALL acceptance criteria:

```markdown
**Acceptance Criteria:**
- [x] Function returns correct value
- [x] Error handling works
- [ ] Tests pass  ← NOT DONE, don't move on
```

### Rule 3: Commit After Each Task

Small, focused commits:

```bash
git add .
git commit -m "Task 1: Initialize project structure"
```

### Rule 4: Document Deviations

If you need to change the plan:

```markdown
**Task 3 Update:**
Original: Use SQLite
Changed to: Use JSON file
Reason: Simpler for this use case, user approved
```

## Using Sub-Agents (sessions_spawn)

For independent tasks, spawn sub-agents:

```python
# In Clawdbot, use sessions_spawn for parallel work
sessions_spawn(
    task="Implement Task 3: Add expense command. 
          Files: expense_tracker/commands.py
          Acceptance: CLI command works",
    label="task-3-expense-command"
)
```

**When to use sub-agents:**
- Tasks are independent (no shared state)
- Tasks are well-defined (clear acceptance criteria)
- You want parallel progress

**When NOT to use:**
- Tasks depend on each other
- Task requires back-and-forth discussion
- Task is exploratory

## Progress Tracking

Update the plan as you go:

```markdown
## Tasks

### ✅ Task 1: Initialize Project Structure
Completed: 2026-02-04 14:30
Commit: abc123

### ✅ Task 2: Create Database Schema
Completed: 2026-02-04 14:35
Commit: def456

### 🔄 Task 3: Add Expense Command (IN PROGRESS)

### ⏳ Task 4: Add List Command

### ⏳ Task 5: Add Export Feature
```

## Handling Blockers

If stuck on a task:

1. **Time-box:** Spend max 10 minutes trying
2. **Document:** Write down what you tried
3. **Ask:** Get help from user
4. **Skip (if possible):** Move to independent task, come back later

```markdown
### Task 3: BLOCKED
**Issue:** Can't figure out date parsing
**Tried:**
- datetime.strptime with various formats
- dateutil.parser
**Need:** User input on expected date format
```

## Quality Checks

Before marking task complete:

- [ ] Code runs without errors
- [ ] All acceptance criteria checked
- [ ] No obvious bugs
- [ ] Code is readable
- [ ] Committed to git

## Red Flags

- Skipping acceptance criteria verification
- Doing multiple tasks without committing
- Ignoring test failures
- Moving on with "I'll fix it later"
- Not documenting changes to plan

## After Execution

→ Proceed to **verification.md** for final checks

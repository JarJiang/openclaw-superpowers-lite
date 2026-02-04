# Writing Plans

Break work into small, actionable tasks that anyone could follow.

## Overview

**A good plan is a recipe:** Clear enough that an enthusiastic junior developer with no context could follow it.

## Task Size

**Target: 2-5 minutes per task**

Too big? Break it down.
Too small? Combine related steps.

```
❌ Bad: "Build the user authentication system"
   (Too vague, too big)

✅ Good:
   1. Create User model with email/password fields (3 min)
   2. Add password hashing utility function (2 min)
   3. Create /register endpoint (5 min)
   4. Create /login endpoint (5 min)
   5. Add JWT token generation (3 min)
   6. Write tests for registration (5 min)
   7. Write tests for login (5 min)
```

## Task Format

Each task should include:

```markdown
### Task N: [Clear Action Title]

**Goal:** What this task accomplishes

**Files:**
- path/to/file.py (create/modify)

**Steps:**
1. Specific step one
2. Specific step two

**Acceptance Criteria:**
- [ ] Criterion 1
- [ ] Criterion 2

**Estimated time:** X minutes
```

## Example Plan

```markdown
# Implementation Plan: Expense Tracker

## Overview
Build a simple CLI expense tracker with SQLite storage.

## Tasks

### Task 1: Initialize Project Structure
**Goal:** Set up the basic project files
**Files:**
- expense_tracker/ (create directory)
- expense_tracker/__init__.py (create)
- expense_tracker/main.py (create)
- requirements.txt (create)
**Steps:**
1. Create directory structure
2. Add empty __init__.py
3. Create main.py with argparse skeleton
4. Add sqlite3 to requirements.txt
**Acceptance Criteria:**
- [ ] Can run `python -m expense_tracker --help`
**Time:** 3 minutes

### Task 2: Create Database Schema
**Goal:** Set up SQLite database with expenses table
**Files:**
- expense_tracker/database.py (create)
**Steps:**
1. Create init_db() function
2. Create expenses table: id, amount, category, description, date
3. Add get_connection() helper
**Acceptance Criteria:**
- [ ] Database file created on first run
- [ ] Table has correct columns
**Time:** 5 minutes

### Task 3: Add Expense Command
**Goal:** Allow adding new expenses via CLI
**Files:**
- expense_tracker/main.py (modify)
- expense_tracker/commands.py (create)
**Steps:**
1. Add 'add' subcommand to argparse
2. Create add_expense() function
3. Insert into database
4. Print confirmation
**Acceptance Criteria:**
- [ ] `expense_tracker add 50 food "lunch"` works
- [ ] Expense appears in database
**Time:** 5 minutes

[Continue for remaining tasks...]
```

## Planning Principles

| Principle | Application |
|-----------|-------------|
| **Specific files** | List exact paths to create/modify |
| **Clear steps** | Number each action |
| **Testable criteria** | How to verify it's done |
| **Independent tasks** | Each task can be done alone |
| **Logical order** | Dependencies flow naturally |

## Task Dependencies

Mark dependencies explicitly:

```markdown
### Task 4: Add List Command
**Depends on:** Task 2 (database must exist)
```

## Handling Uncertainty

If something is unclear:
```markdown
### Task 5: Export Feature
**Note:** Format TBD - ask user preference (CSV vs JSON)
**Placeholder steps:**
1. Get user preference
2. Implement chosen format
```

## Plan Storage

Save plans to:
```
docs/plans/YYYY-MM-DD-<feature>-plan.md
```

Or for quick tasks:
```
memory/YYYY-MM-DD.md (append to daily notes)
```

## Red Flags

- Tasks longer than 10 minutes
- Vague descriptions ("make it work")
- Missing file paths
- No acceptance criteria
- Unclear dependencies

## After Planning

→ Proceed to **executing-plans.md** to start implementation

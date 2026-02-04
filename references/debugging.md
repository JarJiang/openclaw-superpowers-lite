# Systematic Debugging

Find and fix bugs methodically, not by guessing.

## Overview

**Debugging is investigation, not guessing.** Follow the evidence to the root cause.

## The 4-Phase Process

```
Phase 1: REPRODUCE
    ↓
Phase 2: ISOLATE
    ↓
Phase 3: IDENTIFY ROOT CAUSE
    ↓
Phase 4: FIX & VERIFY
```

## Phase 1: Reproduce

**Goal:** Reliably trigger the bug

### Steps:
1. Get exact steps to reproduce
2. Document the environment
3. Confirm you can trigger it consistently

```markdown
## Bug Report: Expense total incorrect

**Steps to reproduce:**
1. Add expense: `expense_tracker add 10.5 food "coffee"`
2. Add expense: `expense_tracker add 20.3 food "lunch"`
3. Run: `expense_tracker total food`
4. Expected: 30.8
5. Actual: 30.799999999999997

**Environment:**
- Python 3.12
- Windows 11
- expense_tracker v1.0

**Reproducible:** Yes, 100% of the time
```

### Can't Reproduce?
- Get more details from reporter
- Check environment differences
- Look for timing/race conditions
- Check for data-dependent behavior

## Phase 2: Isolate

**Goal:** Find the smallest code path that triggers the bug

### Techniques:

**Binary Search:**
```python
# Comment out half the code
# Does bug still occur?
# Yes → Bug is in remaining half
# No → Bug is in commented half
# Repeat until found
```

**Add Logging:**
```python
def calculate_total(category):
    print(f"DEBUG: Starting calculate_total({category})")
    expenses = get_expenses(category)
    print(f"DEBUG: Got {len(expenses)} expenses: {expenses}")
    total = sum(e.amount for e in expenses)
    print(f"DEBUG: Calculated total: {total}")
    return total
```

**Simplify Input:**
```python
# Instead of real data, use minimal test case
# Does `add 0.1` + `add 0.2` = `0.3`?
# No! Found the issue: floating point
```

## Phase 3: Identify Root Cause

**Goal:** Understand WHY the bug happens

### Ask "Why?" 5 Times:

```
Bug: Total shows 30.799999999999997

Why? → Floating point arithmetic
Why? → Using float instead of Decimal
Why? → Didn't consider precision needs
Why? → No requirements for precision
Why? → Didn't ask during brainstorming
```

### Common Root Causes:

| Symptom | Likely Root Cause |
|---------|-------------------|
| Wrong calculation | Type issues, off-by-one, operator precedence |
| Intermittent failure | Race condition, timing, external dependency |
| Works locally, fails elsewhere | Environment, config, dependencies |
| Worked before, broken now | Recent change, data change, dependency update |
| Null/undefined errors | Missing validation, unexpected data |

### Document the Root Cause:

```markdown
## Root Cause Analysis

**Bug:** Expense totals show floating point errors

**Root Cause:** Using Python `float` type for currency calculations.
Floating point cannot exactly represent decimal values like 0.1.

**Evidence:**
- `0.1 + 0.2 == 0.30000000000000004` in Python
- All currency calculations affected

**Impact:** All totals and calculations may be slightly wrong
```

## Phase 4: Fix & Verify

**Goal:** Fix the root cause (not just the symptom) and prove it's fixed

### The Fix Process:

1. **Write a failing test first**
```python
def test_total_precision():
    add_expense(10.5, "food", "coffee")
    add_expense(20.3, "food", "lunch")
    assert get_total("food") == Decimal("30.8")
```

2. **Implement the fix**
```python
from decimal import Decimal

def add_expense(amount, category, description):
    # Convert to Decimal for precision
    amount = Decimal(str(amount))
    # ... rest of implementation
```

3. **Verify the test passes**
```bash
$ pytest test_expenses.py::test_total_precision
PASSED
```

4. **Check for regressions**
```bash
$ pytest  # Run all tests
All 15 tests passed
```

5. **Verify original bug is fixed**
```bash
$ expense_tracker add 10.5 food "coffee"
$ expense_tracker add 20.3 food "lunch"
$ expense_tracker total food
Total: $30.80  # ✅ Fixed!
```

### Fix Documentation:

```markdown
## Fix Applied

**Bug:** Floating point precision errors in totals

**Fix:** Changed from `float` to `Decimal` for all currency values

**Files Changed:**
- expense_tracker/models.py (amount field type)
- expense_tracker/commands.py (input parsing)
- expense_tracker/reports.py (calculations)

**Tests Added:**
- test_expenses.py::test_total_precision
- test_expenses.py::test_decimal_input

**Verified:**
- [x] Original bug no longer occurs
- [x] All existing tests pass
- [x] New tests pass

**Commit:** abc123 "Fix: Use Decimal for currency precision"
```

## Debugging Anti-Patterns

| Anti-Pattern | Why It's Bad | Do This Instead |
|--------------|--------------|-----------------|
| Random changes | Wastes time, may introduce new bugs | Follow the evidence |
| "It works now" without understanding | Bug will return | Find root cause |
| Fixing symptoms | Doesn't solve real problem | Fix root cause |
| No test for the fix | Can't prove it's fixed | Write test first |
| Not checking regressions | May break other things | Run all tests |

## Red Flags

- Making changes without reproducing first
- Guessing instead of investigating
- "I think it's fixed" without verification
- Not understanding why the fix works
- Skipping regression testing

## Quick Reference

```
1. REPRODUCE: Can you trigger it reliably?
2. ISOLATE: What's the smallest failing case?
3. ROOT CAUSE: Why does it happen?
4. FIX & VERIFY: Test → Fix → Test again
```

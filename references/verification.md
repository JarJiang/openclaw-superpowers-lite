# Verification

Confirm the work is actually complete before declaring victory.

## Overview

**"It works on my machine" is not verification.** Systematically confirm everything works.

## Verification Checklist

### 1. Functional Verification

Does it do what it's supposed to do?

```markdown
- [ ] All features from design document work
- [ ] Happy path tested
- [ ] Edge cases handled
- [ ] Error messages are helpful
```

### 2. Technical Verification

Is the code solid?

```markdown
- [ ] No runtime errors
- [ ] No unhandled exceptions
- [ ] Tests pass (if applicable)
- [ ] No obvious performance issues
```

### 3. Integration Verification

Does it work with everything else?

```markdown
- [ ] Doesn't break existing features
- [ ] Works with current data/config
- [ ] Dependencies are documented
```

### 4. Documentation Verification

Can someone else understand it?

```markdown
- [ ] README updated (if needed)
- [ ] Code comments for complex logic
- [ ] Usage examples provided
```

## Verification Methods

### Method 1: Manual Testing

Run through the main use cases:

```bash
# Example: Testing expense tracker
$ expense_tracker add 50 food "lunch"
Added expense: $50.00 (food) - lunch

$ expense_tracker list
ID  Amount  Category  Description  Date
1   $50.00  food      lunch        2026-02-04

$ expense_tracker add invalid
Error: Amount must be a number
```

### Method 2: Automated Tests

If tests exist, run them:

```bash
pytest tests/
# or
npm test
# or
python -m unittest discover
```

### Method 3: Code Review

Self-review checklist:

```markdown
- [ ] No hardcoded values that should be config
- [ ] No sensitive data in code
- [ ] Error handling is appropriate
- [ ] Code is DRY (Don't Repeat Yourself)
- [ ] Names are clear and descriptive
```

### Method 4: User Acceptance

Ask the user to verify:

```
"I've completed the expense tracker. Here's what it does:
- Add expenses: `expense_tracker add 50 food "lunch"`
- List expenses: `expense_tracker list`
- Export to CSV: `expense_tracker export expenses.csv`

Can you try it out and let me know if it meets your needs?"
```

## Common Verification Failures

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Works sometimes | Race condition or timing issue | Add proper synchronization |
| Works with test data | Hardcoded assumptions | Test with real data |
| Works locally | Environment differences | Check dependencies |
| Works for me | User-specific config | Document requirements |

## Verification Report

Document verification results:

```markdown
## Verification Report: Expense Tracker

**Date:** 2026-02-04
**Verified by:** Jar

### Functional Tests
- [x] Add expense: PASS
- [x] List expenses: PASS
- [x] Export CSV: PASS
- [x] Invalid input handling: PASS

### Technical Tests
- [x] No runtime errors
- [x] Unit tests: 12/12 passing
- [x] Memory usage acceptable

### Integration Tests
- [x] Works with existing data
- [x] No conflicts with other tools

### Notes
- Export feature slower than expected with >1000 records
- Consider pagination for list command in future

### Status: ✅ VERIFIED
```

## When Verification Fails

1. **Document the failure** - What exactly failed?
2. **Identify root cause** - Why did it fail?
3. **Fix the issue** - Go back to execution
4. **Re-verify** - Run verification again

Don't skip re-verification after fixes!

## Red Flags

- "It should work" without testing
- Skipping edge cases
- Not testing error handling
- Declaring done without user confirmation
- Ignoring test failures

## After Verification

If all checks pass:
1. Final commit with verification notes
2. Update documentation
3. Notify user of completion
4. Archive plan to memory/

```markdown
# memory/2026-02-04.md

## Completed: Expense Tracker
- Design: docs/plans/2026-02-04-expense-tracker-design.md
- Plan: docs/plans/2026-02-04-expense-tracker-plan.md
- Status: Verified and delivered
- User feedback: [pending]
```

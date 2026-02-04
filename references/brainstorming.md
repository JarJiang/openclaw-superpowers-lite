# Brainstorming

Turn rough ideas into clear designs through collaborative dialogue.

## Overview

**Don't jump into code.** First understand what you're building and why.

## The Process

### 1. Understand Context

Before asking questions:
- Check existing files, docs, recent changes
- Understand the current state of the project
- Note any constraints or dependencies

### 2. Ask Questions (One at a Time)

**Rules:**
- ONE question per message
- Prefer multiple choice when possible
- Open-ended is fine for exploration
- Don't overwhelm with question lists

**Good questions:**
- "What problem are we solving?"
- "Who will use this?"
- "What does success look like?"
- "Are there any constraints I should know about?"

**Question types:**
```
Multiple choice (preferred):
"Should this be: (A) a CLI tool, (B) a web API, or (C) both?"

Open-ended (when exploring):
"What's the most important feature for the first version?"

Clarifying (when confused):
"When you say 'fast', do you mean response time or development speed?"
```

### 3. Explore Alternatives

Always propose 2-3 approaches:

```
I see three ways to approach this:

**Option A: Simple Script**
- Pros: Fast to build, easy to maintain
- Cons: Limited flexibility
- Best for: One-off tasks

**Option B: Full Application**
- Pros: Scalable, feature-rich
- Cons: More complex, longer to build
- Best for: Long-term use

**Option C: Hybrid**
- Pros: Start simple, grow later
- Cons: May need refactoring
- Best for: Uncertain requirements

I recommend Option C because [reason]. What do you think?
```

### 4. Present Design in Chunks

Once you understand the requirements:
- Present design in 200-300 word sections
- Ask "Does this look right?" after each section
- Be ready to revise based on feedback

**Sections to cover:**
1. Overview & Goals
2. Architecture / Structure
3. Key Components
4. Data Flow
5. Error Handling
6. Testing Approach

### 5. Document the Design

Save the validated design:
```
docs/plans/YYYY-MM-DD-<topic>-design.md
```

Or for smaller tasks:
```
memory/YYYY-MM-DD.md (append to daily notes)
```

## Key Principles

| Principle | Why |
|-----------|-----|
| One question at a time | Don't overwhelm |
| Multiple choice preferred | Easier to answer |
| Explore alternatives | Better decisions |
| Incremental validation | Catch misunderstandings early |
| YAGNI ruthlessly | Remove unnecessary features |

## Red Flags

- Jumping to code without understanding
- Assuming you know what they want
- Asking 5 questions at once
- Not exploring alternatives
- Skipping design documentation

## Example Flow

```
User: "I want to track my expenses"

You: "Great! Let me understand what you need.
First question: Is this for personal use only,
or will others use it too?"

User: "Just me"

You: "Got it. Next: Do you want to
(A) manually enter expenses,
(B) import from bank statements, or
(C) both?"

User: "A for now, maybe B later"

You: "Perfect. One more: What's most important -
(A) quick entry on mobile,
(B) detailed reports, or
(C) budget tracking?"

[Continue until clear, then present design]
```

## After Brainstorming

→ Proceed to **writing-plans.md** to create implementation tasks

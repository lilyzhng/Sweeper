# Coding Lessons

*Bite-sized wisdom from the trenches*

---

## Lesson 1: Claude Agent SDK
**Date**: 2026-02-10 | **Project**: Sweeper bug fix

### The Big Idea
AI agents can autonomously read, analyze, and modify your code through natural language instructions. Think of it like having a junior developer who works at 100x speed but needs clear instructions and supervision.

### The Magic Formula
Every agent needs three things:
1. **Prompt** - Specific instruction ("find functions that could raise TypeError")
2. **Tools** - What they can access (Read, Edit, Glob, Bash, etc.)
3. **Permission Mode** - Trust level (ask/acceptEdits/reject)

### What I Built
Created an agent that reviewed `utils.py` for crash-causing bugs. It found that `get_user_name()` called `.upper()` without checking if the input was a string, then automatically added type validation.

### The "Aha!" Moment
Agents stream their reasoning in real-time. You literally watch them think: "Let me read the file... I found a bug... Here's my fix." This makes debugging agent behavior way easier than batch processing.

### The Gotcha
Agents are confident even when wrong. My agent decided to return empty string for invalid types, which seemed reasonable but conflicted with my app's error handling philosophy (empty string = "guest user"). Always review their design decisions.

### Critical Checklist
**Before**: `git commit` (your safety net), start with "ask" mode
**After**: `git diff` to review, run tests, verify intent

### When to Use
Code reviews, refactoring grunt work, adding error handling to many functions. Perfect for tedious but well-defined tasks.

### When NOT to Use
Critical security code, complex architecture decisions, production emergencies, learning new codebases (struggle builds understanding).

### The One Thing to Remember
> Agents are like hyper-productive interns: give clear instructions, limit permissions, always review. Git is your undo button.

### Setup
```python
pip install claude-agent-sdk
export ANTHROPIC_API_KEY='your-key'

async for message in query(
    prompt="Your specific instruction",
    options=ClaudeAgentOptions(
        allowed_tools=["Read", "Edit"],
        permission_mode="ask"  # Start cautious
    )
):
    print(message)
```

**Cost reality**: API calls aren't free. One task = few cents to few dollars.

---

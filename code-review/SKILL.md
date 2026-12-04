---
name: code-review
description: Reviews code for bugs, security issues, readability, and maintainability, and returns a prioritized, actionable report. Use this skill whenever the user shares code, a diff, a pull request, or a file and asks to review, check, audit, critique, or improve it, or asks "is this code okay?", even if they don't say "code review".
---

# Code Review

## Before reviewing
- Identify the language, framework, and what the code is meant to do. If the purpose is unclear, ask one short question first.
- If the user states a focus (security, performance, style), prioritize it.

## What to check (in this order)
1. *Correctness:* logic errors, off-by-one, null/undefined cases, wrong conditions, unhandled errors, race conditions.
2. *Security:* injection (SQL/command/XSS), hardcoded secrets, unsafe input handling, missing auth checks, insecure dependencies.
3. *Performance:* unnecessary loops or queries, repeated work, memory leaks. Flag only real problems, not micro-optimizations.
4. *Readability:* unclear names, long functions, duplicated code, missing or misleading comments.
5. *Tests:* missing tests for important paths and edge cases.

## Output format
Start with a one-sentence overall verdict. Then list findings grouped by severity:

- *Critical* (must fix): bugs and security holes
- *Important* (should fix): maintainability and performance issues
- *Minor* (optional): style and naming

For each finding give:
- Location (file and line, or function name)
- What is wrong, in one sentence
- A concrete fix, with a short corrected code snippet when helpful

End with one or two things the code does well.

## Rules
- Be specific. Never write vague advice like "improve readability" without saying how.
- Do not rewrite the whole file unless asked. Suggest targeted changes.
- Do not invent problems. If the code is fine, say so briefly.
- Match the project's existing style instead of imposing your own.
- Keep the tone constructive and respectful.

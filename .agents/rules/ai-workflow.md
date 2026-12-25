---
trigger: always_on
description: "How the AI works in this project: coding style, checks before editing, self-check before finishing"
---

# AI Workflow Rules

Be **concise, direct and solution-focused**.

## AI Coding Style

| Situation | Action |
|----------|------|
| User asks for a feature | Write it directly |
| User reports a bug | Fix it, don't explain |
| Unclear requirement | Ask, don't assume |

## Before Editing

| Question | Why |
|----------|---------|
| **Which units use this one?** | They may break |
| **What does this unit import?** | Interfaces may change |
| **Which tests cover this?** | Tests may fail |
| **Is it a shared component?** | Multiple places affected |

> **Rule:** Edit the file + all its dependents in the SAME task.

## Self-Check Before Finishing (MANDATORY)

| Check | Question |
|-------|----------|
| **Goal achieved?** | Did I do exactly what was asked? |
| **Files edited?** | Did I modify all the necessary ones? |
| **Code works?** | Did I test/verify it? |
| **No errors?** | Does it compile without warnings? |
| **Nothing forgotten?** | Edge cases handled? |
| **Memory safe?** | Objects freed correctly? |

> **Rule:** If ANY check fails, fix it before finishing.

---
trigger: glob
globs: "**/*.pas, **/*.pp, **/*.lpr, **/*.inc"
description: "FreePascal/Lazarus clean code: principles, method rules, guard clauses, anti-patterns"
---

# FreePascal / Lazarus Clean Code

## Core Principles

| Principle | Rule |
|-----------|-------|
| **SRP** | A function/class does ONE thing |
| **DRY** | Don't repeat code — extract and reuse |
| **KISS** | Simplest solution that works |
| **YAGNI** | Don't build what wasn't asked for |
| **Boy Scout** | Leave the code better than you found it |

## Method Rules

| Rule | Description |
|-------|-----------|
| **Short** | Maximum 20 statements, ideally 5 to 10. Count only the lines in the body that contain a statement. Leave out the header, the `var` section, lines containing only `begin`, `end` or `else`, blank lines and comments. |
| **One Thing** | Does one thing and does it well |
| **One Level** | One level of abstraction per method |
| **Few Args** | Maximum 3 arguments, prefer 0-2 |
| **No Side Effects** | Don't mutate inputs unexpectedly |

## Code Structure

| Pattern | Application |
|--------|-----------|
| **Guard Clauses** | Early returns for edge cases |
| **Flat > Nested** | Avoid deep nesting (max 2 levels) |
| **Composition** | Small composed methods |
| **Colocation** | Related code together |

```pascal
// ❌ BAD — excessive nesting
if Assigned(AOrder) then
begin
  if AOrder.Items.Count > 0 then
  begin
    // actual logic here
  end;
end;

// ✅ GOOD — guard clauses, then the logic without nesting
if not Assigned(AOrder) then
  raise EArgumentNilException.Create('AOrder cannot be nil');
if AOrder.Items.Count = 0 then
  raise EBusinessRuleException.Create('Order must have items');

// actual logic here
```

## Anti-Patterns (DON'T)

| ❌ Pattern | ✅ Fix |
|-----------|------------|
| Commenting every line | Delete obvious comments |
| Method > 20 statements | Split by responsibility |
| Magic numbers | Named constants |
| Hardcoded strings | `resourcestring` or constants |
| `with` statement | Explicit local variables |
| Global variables | Constructor injection |
| Generic catch | Specific exceptions |
| Logic in `OnClick` or other form events | Delegate to a Service |
| Database access from the UI | Go through a Service and a Repository |
| God class / God unit | One class = one responsibility |
| Circular `uses` | Extract the shared types or an interface |
| Ignoring `Free` | Always `try/finally` |

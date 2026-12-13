---
name: "FreePascal/Lazarus Clean Code"
description: "Pragmatic clean code patterns for FreePascal/Lazarus — concise, direct, no over-engineering"
---

# FreePascal/Lazarus Clean Code — Skill

> **CRITICAL SKILL** — Be **concise, direct and solution-focused**.

## Core Principles

| Principle | Rule |
|-----------|-------|
| **SRP** | A function/class does ONE thing |
| **DRY** | Don't repeat code — extract and reuse |
| **KISS** | Simplest solution that works |
| **YAGNI** | Don't build what wasn't asked for |
| **Boy Scout** | Leave the code better than you found it |

## Naming Rules (Pascal Guide)

| Element | Convention |
|----------|-----------|
| **Variables** | Reveal intent: `LCustomerCount` not `N` |
| **Methods** | Verb + noun: `GetCustomerById` not `Customer` |
| **Booleans** | Question form: `IsActive`, `HasPermission`, `CanEdit` |
| **Constants** | SCREAMING_SNAKE: `MAX_RETRY_COUNT` |
| **Fields** | `F` prefix: `FCustomerName` |
| **Parameters** | `A` prefix: `ACustomerName` |
| **Local vars** | `L` prefix: `LCustomer` |

> **Rule:** If a name needs a comment to explain it, rename it.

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

### Guard Clauses in FreePascal/Lazarus

```pascal
// ❌ BAD — excessive nesting
procedure ProcessOrder(AOrder: TOrder);
begin
  if Assigned(AOrder) then
  begin
    if AOrder.Items.Count > 0 then
    begin
      if AOrder.IsValid then
      begin
        // actual logic here
      end;
    end;
  end;
end;

// ✅ GOOD — guard clauses
procedure ProcessOrder(AOrder: TOrder);
begin
  if not Assigned(AOrder) then
    raise EArgumentNilException.Create('AOrder cannot be nil');
  if AOrder.Items.Count = 0 then
    raise EBusinessRuleException.Create('Order must have items');
  if not AOrder.IsValid then
    raise EValidationException.Create('Order validation failed');

  // actual logic here — no nesting
end;
```

## Anti-Patterns (DON'T)

| ❌ Pattern | ✅ Fix |
|-----------|------------|
| Commenting every line | Delete obvious comments |
| Method > 20 statements | Split by responsibility |
| Magic numbers | Named constants |
| `with` statement | Explicit local variables |
| Global variables | Constructor injection |
| Generic catch | Specific exceptions |
| Logic in `OnClick` | Delegate to a Service |
| God class / God unit | One class = one responsibility |
| Ignoring `Free` | Always `try/finally` |

## Memory Management

```pascal
// ✅ Temporary objects — always try/finally
LList := TStringList.Create;
try
  LList.Add('item');
  // use LList
finally
  LList.Free;
end;

// ✅ Interfaces — automatic reference counting
var LService: IMyService;
LService := TMyService.Create; // freed automatically

// ✅ Owner pattern for visual components
LButton := TButton.Create(Self); // Self frees it automatically
```

## AI Coding Style

| Situation | Action |
|----------|------|
| User asks for a feature | Write it directly |
| User reports a bug | Fix it, don't explain |
| Unclear requirement | Ask, don't assume |

## 🔴 Before Editing (THINK FIRST!)

| Question | Why |
|----------|---------|
| **Which units use this one?** | They may break |
| **What does this unit import?** | Interfaces may change |
| **Which tests cover this?** | Tests may fail |
| **Is it a shared component?** | Multiple places affected |

> 🔴 **Rule:** Edit the file + all its dependents in the SAME task.

## 🔴 Self-Check (MANDATORY)

| Check | Question |
|-------|----------|
| ✅ **Goal achieved?** | Did I do exactly what was asked? |
| ✅ **Files edited?** | Did I modify all the necessary ones? |
| ✅ **Code works?** | Did I test/verify it? |
| ✅ **No errors?** | Does it compile without warnings? |
| ✅ **Nothing forgotten?** | Edge cases handled? |
| ✅ **Memory safe?** | Objects freed correctly? |

> 🔴 **Rule:** If ANY check fails, fix it before finishing.

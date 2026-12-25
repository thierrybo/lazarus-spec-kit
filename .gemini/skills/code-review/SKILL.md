---
name: "FreePascal/Lazarus Code Review"
description: "FreePascal/Lazarus code review checklist — quality, security, performance, SOLID, memory"
---

# FreePascal/Lazarus Code Review — Skill

## Quick Checklist

### Correctness
- [ ] Code does what it is supposed to do
- [ ] Edge cases handled (nil, empty list, zero value)
- [ ] Error handling implemented with specific exceptions
- [ ] No obvious bugs

### Security
- [ ] Parameterized SQL queries (no string concatenation)
- [ ] Input validated and sanitized
- [ ] No hardcoded credentials or passwords
- [ ] No SQL injection via `Format` or concatenation in queries

### Performance
- [ ] No N+1 queries (avoid loops with a query inside)
- [ ] No unnecessary loops
- [ ] Large objects freed as early as possible
- [ ] `TObjectList` with `OwnsObjects` configured correctly

### Code Quality
- [ ] Self-descriptive names following the Pascal Guide
- [ ] DRY — no duplicated code
- [ ] SOLID — principles respected
- [ ] Methods ≤ 20 statements, ideally 5 to 10. Count only the lines in the body that contain a statement. Leave out the header, the `var` section, lines containing only `begin`, `end` or `else`, blank lines and comments.
- [ ] Guard clauses instead of deep nesting

### Memory Management
- [ ] `try/finally` with `Free` for temporary objects
- [ ] Interfaces for automatic reference counting
- [ ] `Assigned()` before accessing references that may be nil
- [ ] `Destroy` destructor with `override` freeing owned fields
- [ ] No memory leaks on exception paths

### Pascal Naming
- [ ] PascalCase for all identifiers
- [ ] `T` prefix for classes, `I` for interfaces, `E` for exceptions
- [ ] `F` prefix for private fields, `A` for parameters, `L` for local variables
- [ ] Units: `Project.Layer.Domain.Feature.pas`
- [ ] Components: 3-letter prefix (`btn`, `edt`, `lbl`, etc.)

### Tests
- [ ] Unit tests for new code
- [ ] Edge cases tested
- [ ] Readable and maintainable tests

### Documentation
- [ ] XMLDoc for public methods and properties
- [ ] Comments in English when needed
- [ ] Do not comment self-explanatory code

## Anti-Patterns to Flag

```pascal
// ❌ Magic numbers
if ACustomer.Age > 18 then

// ✅ Named constants
const MINIMUM_AGE = 18;
if ACustomer.Age > MINIMUM_AGE then

// ❌ with statement
with AQuery do begin
  SQL.Text := '...';
  Open;
end;

// ✅ Explicit reference
AQuery.SQL.Text := '...';
AQuery.Open;

// ❌ Generic catch
except
  on E: Exception do ShowMessage(E.Message);

// ✅ Specific exceptions
except
  on E: EDatabaseError do // unit db: base class of all SQLdb errors
    raise EDatabaseException.Create('Failure: ' + E.Message);

// ❌ Logic in OnClick
procedure TfrmMain.btnSaveClick(Sender: TObject);
begin
  // 50 lines of business logic here
end;

// ✅ Delegate to a Service
procedure TfrmMain.btnSaveClick(Sender: TObject);
begin
  FService.SaveCustomer(GetFormData);
end;

// ❌ Memory leak
function GetItems: TStringList;
begin
  Result := TStringList.Create;
  LoadItems(Result); // if LoadItems raises an exception, leak!
end;

// ✅ Safe
function GetItems: TStringList;
begin
  Result := TStringList.Create;
  try
    LoadItems(Result);
  except
    Result.Free;
    raise;
  end;
end;
```

## Review Comment Guide

```
🔴 BLOCKING: Memory leak — object not freed when an exception occurs
🔴 BLOCKING: SQL injection — query using string concatenation

🟡 SUGGESTION: Extract method — this block is 35 lines long
🟡 SUGGESTION: Use an interface instead of a concrete class (DIP)

🟢 NIT: Rename variable 'S' to a descriptive name
🟢 NIT: Prefer a guard clause to nesting

❓ QUESTION: What happens if ACustomer is nil here?
❓ QUESTION: Who frees this object?
```

## Specific SOLID Checklist

| Principle | Check |
|-----------|-----------|
| **SRP** | Does the class have ONE responsibility? Does the Service avoid data access? |
| **OCP** | Do new features add classes rather than modify existing ones? |
| **LSP** | Does any implementation of the interface work in place of another? |
| **ISP** | Does the interface avoid methods that implementers don't use? |
| **DIP** | Does the constructor receive interfaces, not concrete classes? |

---
description: Best practices for memory management, memory leak prevention and exception handling in FreePascal/Lazarus
---

# 🧠 Memory and Exception Management in FreePascal/Lazarus

## Context

FreePascal/Lazarus has **manual memory management** for class instances (not derived from interfaces) and uses **ARC (Automatic Reference Counting)** only for interfaces (`IInterface`), Strings, Dynamic Arrays and anonymous types. Poor exception handling and forgetting to free memory result in chronic **Memory Leaks**, catastrophic production failures and systemic instability.

As the AI, you must proactively ensure that every created object is freed regardless of error flows.

## Goals of this Skill

- Teach how to generate safe `try..finally` blocks.
- Prevent Memory Leaks with guidance on `Free` and `FreeAndNil`.
- Promote the use of Interfaces for automatic memory handling.
- Establish defensive, typed Exception handling (`try..except`).
- Introduce custom Domain Exceptions.

---

## 🛑 Memory Management: Critical Rules

### 1. The Gold Standard: `try..finally`
Whenever an object instance is created and has no Owner managing it, instantiate it in a `try..finally` block.
The `try` must come **IMMEDIATELY** on the line after the creation.

```pascal
var
  LList: TStringList;
begin
  LList := TStringList.Create;
  try
    LList.Add('Item 1');
    // ...
  finally
    LList.Free;
  end;
end;
```

**Anti-Pattern (DO NOT USE):**
Code between the `Create` and the `try` may raise an exception, leaking the newly created object.
```pascal
  // WRONG - potential leak!
  LList := TStringList.Create;
  LList.Add('Item 1');
  try
    // ...
```

### 2. Multiple Objects in the Same Block
When allocating multiple temporary resources in the same method, do not nest dozens of `try..finally` blocks unless strictly necessary. But take care to initialize them all to `nil` first if there is a chance of leaking, or nest them carefully. The ideal pattern is guaranteed sequential release, but strict nesting is the safest for chained allocations:

```pascal
var
  LStream: TMemoryStream;
  LReader: TStreamReader; // unit streamex
begin
  LStream := TMemoryStream.Create;
  try
    LReader := TStreamReader.Create(LStream);
    try
      // logic using both
    finally
      LReader.Free;
    end;
  finally
    LStream.Free;
  end;
end;
```

### 3. Avoid Creating Objects Just to Pass Them
If an API receives a class parameter, declare an interface or instantiate it before the method with `try..finally`. Never pass an inline `.Create` to a method parameter unless you are absolutely sure that the consuming function will free the memory.

### 4. Garbage Collection via Interfaces
For Dependency Injection, Repository/Service Patterns or Temporary Functional Classes, inherit from `TInterfacedObject` bound to an `Interface`.
FreePascal/Lazarus will destroy the instance when the reference counter reaches zero.
```pascal
var
  LService: ICustomerService;
begin
  // No try..finally and no .Free calls.
  // Memory is released when leaving the scope of this procedure.
  LService := TCustomerService.Create; 
  LService.ProcessDailyBatch;
end;
```

---

## 🚨 Exception Handling: The Transparent Pattern

### 1. Specific Catches, Not Generic Ones
Use `try..except` primarily to intercept recoverable errors, log failures without interrupting loops, or turn infrastructure exceptions into more meaningful domain exceptions.
Never "Swallow" an exception without a logical justification.

```pascal
try
  PerformDatabaseCommit;
except
  // SPECIFIC database catch
  on E: ESQLDatabaseError do // unit sqldb (Firebird, MySQL, SQLite); PostgreSQL raises EPQDatabaseError
  begin
    Logger.Error('Database failure [Code: %d]: %s', [E.ErrorCode, E.Message]);
    raise EDatabaseConnectionException.Create('Service temporarily unavailable.');
  end;
  // SPECIFIC validation catch
  on E: EValidationException do
  begin
    ShowWarning(E.Message);
  end;
end;
```

**Anti-Pattern (DO NOT USE):**
This blinds application tracing (it hides `AccessViolations` and `Out of Memory`).
```pascal
try
  ProcessData;
except
  // Wrong! Hides any error from the developer during debugging!
end;
```

### 2. Creating Exceptions Based on Business Logic (DDD)
Do not use `raise Exception.Create(str)`. Declare cohesive exceptions to allow elegant interception by the upper layers (REST Controllers, UI).

```pascal
type
  // Domain / Core Rules
  EBusinessRuleException = class(Exception);
  ECustomerLimitReachedException = class(EBusinessRuleException);
  
  // Infrastructure
  EInfrastructureException = class(Exception);
  EDatabaseConnectionException = class(EInfrastructureException);
```

### 3. Wrapping Errors and `Raise` without Changing Context
If you only need to log something but want the exception to flow naturally to the global UI, use a bare `raise;`.

```pascal
try
  SomeDangerousCall;
except
  on E: Exception do
  begin
    Logger.LogError('Critical failure', E);
    raise; // RE-RAISES the original exception with the same stack trace
  end;
end;
```

---

## 💡 AI Action Flow

When asked to write/refactor code:
1. Check that every `TObject.Create` results in a deallocation (`.Free` or third-party Ownership).
2. Inject `try..finally` if you notice legacy code without it.
3. If you generate Services, recommend Dependency Injection through Interfaces (`IService`) to simplify garbage collection (GC).
4. In logic that may fail, create Typed Exceptions to validate the flow and prevent spaghetti error-code conditionals (`if return = -1 then`).

---
trigger: glob
globs: "**/*.pas, **/*.pp, **/*.lpr, **/*.inc"
description: "FreePascal/Lazarus memory management (try..finally, interfaces, owners) and typed exception handling"
---

# Memory and Exception Rules (FreePascal / Lazarus)

Class instances are freed **manually**. Only interface references, strings and dynamic arrays are reference-counted. Every created object must be freed, whatever the error flow.

## Memory

**1. `try..finally` for every object without an Owner.** The `try` comes IMMEDIATELY on the line after the creation: any code in between may raise an exception and leak the object.

```pascal
LList := TStringList.Create;
try
  LList.Add('Item 1');
finally
  LList.Free; // or FreeAndNil(LList)
end;
```

**2. Several objects:** nest the `try..finally` blocks. This is the safest form when one object depends on another. To avoid deep nesting, you may set all the variables to `nil` first and free them in a single `finally`.

```pascal
LStream := TMemoryStream.Create;
try
  LReader := TStreamReader.Create(LStream); // unit streamex
  try
    // logic using both
  finally
    LReader.Free;
  end;
finally
  LStream.Free;
end;
```

**3. No inline `.Create` as an argument** (`Process(TFoo.Create)`), unless you are certain that the callee frees the object. Create it in a local variable, open the `try..finally`, then pass the variable.

**4. Functions that return a new object** free it if filling it fails:

```pascal
Result := TStringList.Create;
try
  LoadItems(Result);
except
  Result.Free;
  raise;
end;
```

**5. Interfaces:** Services and Repositories inherit from `TInterfacedObject` and are held in an interface variable. No `try..finally` and no `Free`: the instance is destroyed when the last reference goes out of scope.

```pascal
var
  LService: ICustomerService;
begin
  LService := TCustomerService.Create;
  LService.ProcessDailyBatch;
end;
```

**6. LCL components:** pass an Owner, which frees them: `LButton := TButton.Create(Self);`

**7. Owned fields** are freed in a `Destroy` marked `override`.

When you edit existing code that lacks `try..finally`, add it.

## Exceptions

**1. Catch specific types, never swallow.** An empty `except` hides access violations and out-of-memory errors. Use `try..except` only to recover, to log, or to turn an infrastructure error into a domain one, never for control flow.

```pascal
try
  PerformDatabaseCommit;
except
  on E: ESQLDatabaseError do // unit sqldb (Firebird, MySQL, SQLite); PostgreSQL raises EPQDatabaseError
  begin
    Logger.Error('Database failure [Code: %d]: %s', [E.ErrorCode, E.Message]);
    raise EDatabaseConnectionException.Create('Service temporarily unavailable.');
  end;
end;
```

**2. `on E: Exception` only to log and re-raise**, with a bare `raise;` that keeps the original exception:

```pascal
except
  on E: Exception do
  begin
    Logger.LogError('Critical failure', E);
    raise;
  end;
end;
```

**3. Raise custom exceptions**, not `raise Exception.Create(...)`, so that the upper layers can intercept them:

```pascal
type
  // Domain
  EBusinessRuleException = class(Exception);
  ECustomerLimitReachedException = class(EBusinessRuleException);

  // Infrastructure
  EInfrastructureException = class(Exception);
  EDatabaseConnectionException = class(EInfrastructureException);
```

**4. Typed exceptions instead of error codes:** no `if LResult = -1 then` chains.

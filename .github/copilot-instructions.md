# GitHub Copilot — Instructions for FreePascal/Lazarus Projects

## Context

This is a **FreePascal/Lazarus (Object Pascal)** project that follows SOLID principles, clean code and the Object Pascal Style Guide. See `AGENTS.md` at the project root for the full conventions reference.

## General Guidelines

1. **Always generate code in Object Pascal** (FreePascal/Lazarus) unless another language is explicitly requested.
2. **Use PascalCase** for all identifiers. Reserved words in lowercase (e.g. `begin`, `end`, `class`).
3. **Respect the prefixes** of the Pascal convention: `T` (classes), `I` (interfaces), `E` (exceptions), `F` (private fields), `A` (parameters), `L` (local variables).
4. **Prefer interfaces** over concrete classes for dependencies, ensuring isolation.
5. **Use constructor injection** for dependency injection.
6. **Never put business logic in LCL form event handlers** (`OnClick`, `OnChange`, etc.). Delegate to services or controllers.
7. **FPC/Lazarus vs Delphi patterns:** Use `.lfm` (not `.dfm`), `specialize TFPGList<T>` (`fgl` unit), `FpJSON` (not `System.JSON`), `DefaultFormatSettings`, and make sure interfaces have a GUID without using `override` in their implementations.

## Code Style

### Indentation and Formatting
- Indentation: **2 spaces** (no tabs)
- `begin` on the **same line** as `if`, `for`, `while`, `with` for a single block
- Limit of **120 characters** per line
- `begin` on a **new line** for method implementations.

### Unit Sections
Order the unit sections as follows:
```pascal
unit Name;

interface

uses
  { RTL/LCL units },
  { Project units };

type
  { Enums and Records }
  { Interfaces }
  { Classes }

implementation

uses
  { Additional implementation-only units };

{ Implementations }

end.
```

### Variable Declaration
When declaring variables, group them at the start of the implementation block (standard FreePascal):
```pascal
var
  LCustomer: TCustomer;
  LCount: Integer;
begin
  LCustomer := TCustomer.Create('John');
  try
    // logic
  finally
    LCustomer.Free;
  end;
end;
```

## Error Handling

- Use **specific exceptions** (create exception classes per domain):
  ```pascal
  EBusinessRuleException = class(Exception);
  EEntityNotFoundException = class(Exception);
  ```
- **Guard clauses** at the start of the method instead of deep nesting (indentation).
- **Try/finally** for imperative memory management.
- **Try/except** only for real, focused error handling (e.g. `on E: EDatabaseError do`), never for control flow.

## Documentation

- Generate **PasDoc / XMLDoc** for public methods and properties of the Domain layer.
- Comments in **English**, for consistency across an international codebase.
- Do not comment the obvious.

## Design Patterns

When creating new features, follow the layered architecture:
- **Domain:** Entities, Value Objects, contract Interfaces.
- **Application:** Services, Use Cases, DTOs.
- **Infrastructure:** Repositories (SQLdb/Zeos), external APIs.
- **Presentation:** Native LCL or Web (IntraWeb) forms.

## What NOT to generate

- ❌ Do not use the `with` statement.
- ❌ Do not create global variables or global Units without thread protection.
- ❌ Do not use magic numbers — declare named constants (`const`).
- ❌ Do not use a generic catch (`except on E: Exception do ShowMessage`). Use typed handling.
- ❌ Do not mix direct database access (queries) with the UI.
- ❌ Do not skip `Free` on objects with a local lifetime (try..finally is mandatory).

## Frameworks and Tools

### Horse (REST)
- Controller: declares `class procedure RegisterRoutes`
- Common middleware: `THorse.Use(Jhonson)` for JSON serialization
- Routes: pluralized and in kebab-case (`/api/order-items`).
- Delegate the rules to Services.

### IntraWeb (Stateful Web)
- Never declare dynamic data in the global `var` of the AppForm unit. Use `UserSession`.
- Forms must inherit from `TIWAppForm` instead of `TForm` (pure LCL).
- Avoid blocking Classic LCL code, such as the standard `ShowMessage()`.
- When instantiating queries at runtime, isolate their scope to the thread bound to the request, to avoid collisions between concurrent sessions.

### ACBr Project (Commercial Automation)
- Isolate the fiscal logic in Service classes (e.g. `TNFeService`) so the LCL UI is not tied directly to the component's complex loops and callbacks.
- Remember to free instances created at runtime in the same local issuing thread.

### SQLdb / Zeos (Database)
- Prefer parameterized queries (never concatenate user input into SQL).
- Manage **explicit Transactions** (`Commit` / `Rollback`) in complex business operations.
- When using **Firebird**: Dialect 3, UTF8 charset.
- When using **PostgreSQL**: IDENTITY for keys and native JSONB for semi-structured data; native UPSERT supported.
- When using **MySQL / MariaDB**: `utf8mb4` charset and `InnoDB` engine. N+1 queries must be avoided.

---

## 🧵 Threads and Multi-Threading in Lazarus

- **Golden Rule:** NEVER blindly access visible LCL components outside the main thread.
- Use `TThread.Queue` (non-blocking) or `TThread.Synchronize` (blocking) in the background thread to interact with the Forms.
- Protect shared instances using primitives such as `TCriticalSection` (Enter in the Try / Leave mandatory in the Finally).
- Do not build polling based on excessive `Sleep()` inside the main thread (it completely freezes the Lazarus UI).

## 🛑 Native Memory Management

- In Object Pascal every freely instantiated `TObject` must be cleaned up. The `try` keyword must open right after the `Create`. 
- Passing newly created instances directly to procedures (`Process(TObjeto.Create)`) causes a silent memory leak. Instantiate into a local variable, open the try/finally, and pass the variable (`Process(VarLoc)`).
- Instances under ARC management (inherited from and accessed via `IInterface`) are exempt from manual cleanup (Free), making them excellent allies for Dependency Injection.

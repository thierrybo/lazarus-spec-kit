# GitHub Copilot — Instructions for FreePascal/Lazarus Projects

## Context

This is a **FreePascal/Lazarus (Object Pascal)** project that follows SOLID principles, clean code and the Object Pascal Style Guide. See `AGENTS.md` at the project root for the architecture and framework reference.

The detailed coding rules (conventions, clean code, memory and exceptions) are in `.github/instructions/*.instructions.md` and apply to Pascal files.

## General Guidelines

1. **Always generate code in Object Pascal** (FreePascal/Lazarus) unless another language is explicitly requested.
2. **Prefer interfaces** over concrete classes for dependencies, ensuring isolation.
3. **Use constructor injection** for dependency injection.
4. **Never put business logic in LCL form event handlers** (`OnClick`, `OnChange`, etc.). Delegate to services or controllers.

## Design Patterns

When creating new features, follow the layered architecture:
- **Domain:** Entities, Value Objects, contract Interfaces.
- **Application:** Services, Use Cases, DTOs.
- **Infrastructure:** Repositories (SQLdb/Zeos), external APIs.
- **Presentation:** Native LCL or Web (IntraWeb) forms.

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

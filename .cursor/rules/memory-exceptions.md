---
description: Best practices for memory management (try..finally), memory leaks and focused exception handling in FreePascal/Lazarus
globs: *.pas, *.dfm, *.LCL, *.lpi, *.lpr
---

# Memory and Exception Rules (FreePascal/Lazarus)

- **Always use `try..finally`** as soon as you instantiate an object (`.Create`), placing `.Free` or `FreeAndNil()` in the `finally`. The `try` must open IMMEDIATELY on the line following the creation.
- **DO NOT create multiple objects outside a safe block.** If they depend on each other, nest the `try..finally` blocks. Instantiated? `try` on the next line.
- **Prefer Interfaces (IInterface)** whenever you build injectable Service and Repository classes, to benefit from the compiler's Reference Counting management (ARC), reducing clutter and eliminating the risk of instantiating without `Free` calls.
- **DO NOT "Swallow" Exceptions:** When implementing `try..except` blocks, always specify the exact error type to handle (e.g. `on E: EDatabaseError do`, unit `db`). DO NOT use blind generic exceptions or brute suppression (`try ... except ... end`) unless explicitly required and with extensive documentation/justification.
- **DDD Exceptions:** For business-logic failures, raise custom Exceptions that inherit from `Exception` (e.g. `raise EBusinessRuleException.Create('Invalid age for this operation');`).
- **Safe Re-raising:** Use the bare `raise;` keyword when you want to pass the stack trace forward in an `except`. Pattern: handling in Infra, catch/intercept/log and bare `raise;`.

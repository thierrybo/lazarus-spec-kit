---
description: "IntraWeb development patterns in FreePascal/Lazarus — session control, threads, TIWAppForm, memory management"
globs: ["**/*.pas"]
alwaysApply: false
---

# IntraWeb Framework — Cursor Rules

Use these rules when developing or maintaining IntraWeb applications with FreePascal and Lazarus.

## Architecture and Session

- **User Session:** For sensitive data or user state, ALWAYS use the `UserSession` property. NEVER use isolated global variables in the form's unit. IntraWeb is stateful and multi-threaded; global variables cause sessions to overwrite each other.
- **TIWAppForm:** Every rendered visual form must inherit from `TIWAppForm`. Do not use `TForm` (LCL) in these cases.
- **Thread Safety:** Concurrent requests in IntraWeb run in separate threads. Access to database instances (such as TSQLConnection) must be protected or, ideally, use a DataModule instantiated once per session.

## Memory Management

- Always create IntraWeb forms at runtime using the standard constructor passing `WebApplication`: `TIWForm1.Create(WebApplication);`.
- IntraWeb uses native flow controls for cleanup. Do not call `.Free` manually on the base forms unless they are explicitly outside the managed dynamic lifecycle.

## Avoided Anti-Patterns

- ❌ `ShowModal` forms based on traditional LCL
- ❌ Use of global variables that are not protected or local to `UserSession`
- ❌ Creating IntraWeb controls (`TIWEdit`, `TIWLabel`) injected directly into the LCL unit (they don't mix).

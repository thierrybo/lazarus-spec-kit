# Product — FreePascal/Lazarus Spec-Kit

## Purpose

This spec-kit provides the rules, conventions and patterns for developing **FreePascal/Lazarus (Object Pascal)** applications with the help of AI assistants (Copilot, Cursor, Gemini). It ensures that all generated code follows:

- **Lazarus / FreePascal Pascal Guide** (Clear identifiers, T, I, F naming)
- **SOLID Principles**
- **Classic Clean Code** (Short blocks, descriptive methods with strict typing)
- **Layered Architecture** (Domain, Application, Infrastructure, Presentation via LCL/Intraweb)

## Target Audience

- FreePascal/Lazarus developers who use AI in Visual Studio Code, Cursor or an associated IDE.
- Professionals looking to refactor legacy code into modern Clean Code Object Pascal in FreePascal.
- Teams migrating from Delphi to Lazarus who want to establish strong guardrails (standardized skills).

## References

- `AGENTS.md` at the repository root compiles the macro architectural rules.
- The `ai-workflow`, `freepascal-conventions`, `clean-code` and `memory-exceptions` steering files hold the detailed coding rules.
- Contextual `*.md` files provide domain-isolated guidelines for the AI (Horse, SQLdb, IntraWeb).

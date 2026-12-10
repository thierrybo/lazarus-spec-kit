---
description: "FreePascal Lazarus conventions — naming, style, formatting"
globs: ["**/*.pas", "**/*.pp", "**/*.lpr", "**/*.lpk"]
alwaysApply: true
---

# FreePascal Lazarus Conventions — Cursor Rules

## Naming

- **PascalCase** for all identifiers
- Reserved words in **lowercase** (`begin`, `end`, `if`, `nil`, `string`)
- Prefixes: `T` (classes), `I` (interfaces), `E` (exceptions), `F` (private fields), `A` (parameters), `L` (local variables)
- Units: `Project.Layer.Domain.Feature.pas` (or `.pp`)
- Components: 3-letter prefix (`btn`, `edt`, `lbl`, `cmb`, `pnl`, `qry`, `ds`, `con`)

## Formatting

- Indentation: 2 spaces
- Limit: 120 characters per line
- `begin` on the same line for `if`/`for`/`while` blocks
- `begin` on a new line for method bodies

## Mandatory Unit Sections

```pascal
unit Name;
interface
uses { ... };
type { Enums → Interfaces → Classes }
implementation
uses { extra imports };
{ Implementation grouped by class }
end.
```

## Documentation

- PasDoc or XMLDoc for public methods and properties
- Comments in English, for consistency across an international codebase
- Do not comment self-explanatory code

## Memory Management

- `try/finally` with `Free` (or `FreeAndNil`) for temporary objects
- Corba or COM interfaces for reference counting (ARC) if enabled
- Local variables with the `L` prefix
- Owner pattern for visual components (LCL)

## Prohibitions (Watch Out for Delphi-isms)

- ❌ Delphi-isms: `.dfm` (use `.lfm`), `System.JSON` (use `FpJSON`), `GetLocaleFormatSettings` (use `DefaultFormatSettings`).
- ❌ Incorrect signatures: Do not use `override` when implementing interface methods.
- ❌ Typed lists without compatibility: Prefer `specialize TFPGList<T>` (`fgl` unit) over `TList<T>`.
- ❌ `with` statement
- ❌ Global variables
- ❌ Generic catch (`except on E: Exception`) without properly handling or re-raising
- ❌ Magic numbers — use constants
- ❌ Hardcoded strings — use `resourcestring` or constants
- ❌ Methods > 20 lines

---
description: "FreePascal/Lazarus (Object Pascal) development rules — Conventions, SOLID, Clean Code"
globs: ["**/*.pas", "**/*.pp", "**/*.lpr", "**/*.lpk", "**/*.lfm"]
alwaysApply: false
---

# Lazarus Rules — Antigravity / Gemini

See `AGENTS.md` at the project root for the full reference.

## Migration Skill Activation

When the request mentions a Delphi -> Lazarus migration, IntraWeb conversion, FireDAC -> Zeos,
DFM -> LFM, adjusting `System.*`/`VCL.*`, or the migration `RESUME` command:

- Activate the full skill: `.gemini/skills/delphi-lazarus-migration/SKILL.md`
- If the user asks for a lean version/quick checklist: `.gemini/skills/delphi-lazarus-migration-quick/SKILL.md`
- Respect the functional equivalence rule (no refactoring of business rules)

### Automatic Priority of the Quick Version

If the prompt contains terms such as `short`, `summary`, `quick`, `checklist`,
`short version` or `objective`, prioritize:

- `.gemini/skills/delphi-lazarus-migration-quick/SKILL.md`

If the user asks for full detail, switch back to:

- `.gemini/skills/delphi-lazarus-migration/SKILL.md`

## Conventions Summary

- **PascalCase** for identifiers, reserved words in lowercase
- Mandatory prefixes: `T` (classes), `I` (interfaces), `E` (exceptions), `F` (fields), `A` (parameters), `L` (local variables)
- Units: `ProjectName.Layer.Domain.Feature.pas`
- Components in forms: 3-letter prefix (`btn`, `edt`, `lbl`, `cmb`, etc.)

## SOLID Principles

1. **SRP** — One class = one responsibility. Separate Validator, Repository, Service
2. **OCP** — Extension via interfaces, not modification of existing classes
3. **LSP** — Subtypes substitutable for the base type
4. **ISP** — Small, cohesive interfaces (IReadable, IWritable separated)
5. **DIP** — Depend on interfaces, constructor injection for dependencies

## Clean Code

- Methods ≤ 20 lines (ideal: 5-10)
- Self-descriptive names (verbs for methods, nouns for properties)
- Guard clauses instead of deep nesting
- Named constants instead of magic numbers
- Focused try/except with specific exceptions
- Try/finally for memory management

## Lazarus vs Delphi Patterns (Avoid Delphi-isms)

- **UI:** Always `.lfm`, reject `.dfm`.
- **Interfaces:** Include a GUID (`['{GUID}']`) and avoid using `override` when implementing interface methods in the class.
- **Generics:** Prefer `specialize TFPGList<T>` (`fgl` unit).
- **Libraries:** Prefer `FpJSON` over `System.JSON`. Use `DefaultFormatSettings` (sysutils) instead of Windows-only options.

## Prohibitions

- ❌ `with` statement
- ❌ Global variables
- ❌ Business logic in form event handlers
- ❌ Generic catch (`except on E: Exception`)
- ❌ God classes / God units
- ❌ Hardcoded strings
- ❌ Ignoring `Free` on temporary objects

## Layered Architecture

```
Domain → Entities, Value Objects, Interfaces
Application → Services, Use Cases, DTOs
Infrastructure → Repositories (SQLdb/Zeos), APIs
Presentation → LCL Forms, ViewModels
```

Rule: `Presentation → Application → Domain ← Infrastructure`

## Frameworks

See the specific skills for each framework:

- **Horse:** `.gemini/skills/horse-framework/SKILL.md` — Minimalist REST APIs (Express-like)
- **Intraweb:** `.gemini/skills/intraweb-framework/SKILL.md` — Stateful web development (LCL for the Web)
- **ACBr:** `.gemini/skills/acbr-components/SKILL.md` — Fiscal/Commercial Automation Libraries
- **Firebird Database:** `.gemini/skills/firebird-database/SKILL.md` — Connection, PSQL, generators, transactions
- **PostgreSQL Database:** `.gemini/skills/postgresql-database/SKILL.md` — Connection, PL/pgSQL, UPSERT, JSONB, full-text search
- **MySQL Database:** `.gemini/skills/mysql-database/SKILL.md` — Connection, AUTO_INCREMENT, UPSERT, JSON, stored procedures
- **Threading:** `.gemini/skills/threading/SKILL.md` — TThread, Synchronize/Queue, thread-safety
- **TDD (FPCUnit):** `.gemini/skills/tdd-fpcunit/SKILL.md` — Test-Driven Development, Fakes, FPCUnit
- **Clean Code:** `.gemini/skills/clean-code/SKILL.md` — Pragmatic clean code patterns
- **Code Review:** `.gemini/skills/code-review/SKILL.md` — Code review checklist
- **Delphi -> Lazarus Migration:** `.gemini/skills/delphi-lazarus-migration/SKILL.md` — Migration with functional equivalence and checkpoints
- **Delphi -> Lazarus Migration (Quick):** `.gemini/skills/delphi-lazarus-migration-quick/SKILL.md` — Short checklist-based version

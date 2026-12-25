# FreePascal Lazarus AI Spec-Kit — AGENTS.md

> This file is automatically recognized by **Antigravity**, **Claude Code**, **GitHub Copilot**, **Cursor** and **Kiro**.
> It defines the universal rules for FreePascal and Lazarus development with AI.

## Language and Stack

- **Language:** Object Pascal (FreePascal / FPC)
- **Native IDE:** Lazarus
- **Frameworks:** LCL (Lazarus Component Library)
- **Database:** SQLdb, ZeosLib (SQLite, PostgreSQL, Firebird, MySQL, SQL Server)
- **Testing:** FPCUnit, DUnit
- **Build:** lazbuild / fpc
- **File extensions:** `.pas` / `.pp` (units), `.lfm` (forms), `.lpr` (project), `.lpk` (package), `.lpi` (project info)

## Coding Rules

The detailed coding rules are in the rules folder of each tool. Four rules exist, with the same content everywhere:

| Rule | Applies to | Content |
|------|-----------|---------|
| `ai-workflow` | every request | AI coding style, checks before editing, self-check |
| `freepascal-conventions` | `.pas`, `.pp`, `.lpr`, `.inc`, `.lfm` | FPC vs Delphi patterns, naming, formatting, documentation |
| `clean-code` | `.pas`, `.pp`, `.lpr`, `.inc` | Principles, method rules, guard clauses, anti-patterns |
| `memory-exceptions` | `.pas`, `.pp`, `.lpr`, `.inc` | `try..finally`, interfaces, typed exceptions |

| Tool | Location |
|------|----------|
| Claude Code | `.claude/rules/<rule>.md` |
| Cursor | `.cursor/rules/<rule>.mdc` |
| Antigravity | `.agents/rules/<rule>.md` |
| Kiro | `.kiro/steering/<rule>.md` |
| GitHub Copilot | `.github/instructions/<rule>.instructions.md` |

> If your tool does not load these files by itself, read the four files in `.agents/rules/` before writing Pascal code.

## ACBr Project (Commercial Automation)

| Component | Prefix | Example |
|-----------|---------|---------|
| TACBrNFe | `acbrNFe` | `acbrNFe1` or `acbrNfeEmissor` |
| TACBrCTe | `acbrCte` | `acbrCteMain` |
| TACBrBoleto | `acbrBoleto` | `acbrBoletoCob` |
| TACBrTEFD | `acbrTef` | `acbrTefVisa` |
| TACBrPosPrinter | `acbrPosPrinter`| `acbrPosPrinterCaixa` |
| TACBrSAT | `acbrSat` | `acbrSatFiscal` |
| TACBrCEP | `acbrCep` | `acbrCepBusca` |

**ACBr Note:** Avoid binding the UI (LCL) directly to the component's interactive events. Isolate the fiscal logic.

## REST Frameworks (Horse)

### Horse Framework

Horse is a minimalist REST framework fully compatible with FreePascal/Lazarus. Conventions:

- **Controller:** Class with `class procedure RegisterRoutes`
- **Handler:** `class procedure Name(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc); static;` (in FPC, Horse callbacks are plain procedures, so class methods must be `static`)
- **Middleware:** `procedure Name(AReq: THorseRequest; ARes: THorseResponse; ANext: TNextProc)`
- **Compiler mode:** Horse is written for `{$mode delphi}`; use `{$mode delphi}{$H+}` in the units that use Horse
- **Routes:** Kebab-case, plural — `/api/customers`, `/api/order-items`
- **JSON:** Use the `Jhonson` middleware for automatic serialization with FpJSON
- **CORS:** Use the `Horse.CORS` middleware
- **Structure:** Controllers separated from Services, Services separated from Repositories
- **Packages:** `boss install horse horse-jhonson horse-cors horse-jwt`

## Stateful Web Frameworks (IntraWeb)

### IntraWeb Framework

IntraWeb supports building Web applications with traditional design via the Object Inspector, focused on server-side stateful components.

- **User Session:** For session data, NEVER use variables in global units (var section). Always use the global `UserSession` object.
- **Web Forms:** Screens must derive from `TIWAppForm` instead of LCL classes (`TForm`).
- **Blind LCL Instantiation:** Do not mix standard LCL components (such as regular buttons, queries) directly in the UI without session encapsulation (threads collide requests). Always instantiate `TIW` components (such as `TIWEdit`, `TIWButton`).

## Firebird Database

Firebird is an excellent enterprise database for use with Lazarus. Recommended access via **SQLdb** or **ZeosLib**.

### Essential Firebird Rules

- **Dialect 3 ALWAYS** — Dialect 1 is InterBase legacy and causes ambiguity with `DATE`
- **CharacterSet UTF8** — mandatory for correct accent support in the LCL (Lazarus uses UTF-8 natively)
- **Parameterized queries** — never concatenate strings in SQL
- **Execution** — Use `ExecSQL` for INSERT/UPDATE/DELETE. For `RETURNING`, frameworks such as Zeos can map it internally, or via stored procedures.
- **Generators** for auto-increment with `BEFORE INSERT` triggers
- **Explicit transactions** for compound operations (SQLTransaction.Commit/Rollback)

### Firebird Anti-Patterns

- ❌ `SQLDialect := '1'` — ALWAYS use `'3'`
- ❌ Concatenating SQL — use parameters
- ❌ Ignoring `CharacterSet` — set `UTF8`
- ❌ Ignoring transactions — in SQLdb/Zeos everything runs inside a transaction. Manage the Commit.

> **Skills:** `.claude/skills/firebird-database/SKILL.md`, `.agents/skills/firebird-database/SKILL.md`
> **Rules:** `.cursor/rules/firebird-patterns.mdc`

## PostgreSQL Database

Access via **SQLdb** (`PostgreSQL` driver) or **ZeosLib** (`postgresql`).

### Essential PostgreSQL Rules

- **IDENTITY instead of SERIAL** — use `GENERATED ALWAYS AS IDENTITY` for new projects (PG 10+)
- **Native UPSERT** — `INSERT ... ON CONFLICT (col) DO UPDATE SET ...`
- **JSONB** — for semi-structured data, indexable with GIN
- **ENUM types** — `CREATE TYPE status AS ENUM ('active', 'inactive')`
- **PL/pgSQL** — Functions (`RETURNS TABLE` = Selectable), Procedures (`CALL`, PG 11+)
- **Explicit transactions** — Supports `SAVEPOINT` and strict commit management
- **Full-Text Search** — `tsvector` + `tsquery` with GIN index

### PostgreSQL Anti-Patterns

- ❌ Concatenating SQL — use parameters
- ❌ `SERIAL` in new projects — use `IDENTITY`
- ❌ `SELECT *` on large tables — select only the needed columns
- ❌ N+1 queries — use JOIN or subquery
- ❌ Storing JSON as TEXT — use `JSONB`

> **Skills:** `.claude/skills/postgresql-database/SKILL.md`, `.agents/skills/postgresql-database/SKILL.md`
> **Rules:** `.cursor/rules/postgresql-patterns.mdc`

## MySQL / MariaDB Database

Access via **SQLdb** (`MySQL` driver) or **ZeosLib** (`mysql` / `mariadb`).

### Essential MySQL Rules

- **`utf8mb4` ALWAYS** — `utf8` in MySQL only has 3 bytes. Use `utf8mb4`
- **AUTO_INCREMENT + LAST_INSERT_ID()** — To get the newly inserted ID
- **Native UPSERT** — `INSERT ... ON DUPLICATE KEY UPDATE`
- **Native JSON** — `JSON` type with `->>`/`JSON_EXTRACT` operators
- **InnoDB ALWAYS** — never MyISAM in new projects
- **Explicit transactions** — Dedicated Transaction component or AutoCommit setting in Zeos

### MySQL Anti-Patterns

- ❌ `utf8` as charset — use `utf8mb4`
- ❌ `MyISAM` in new tables — use `InnoDB`
- ❌ Concatenating SQL — use parameters
- ❌ `SELECT *` without `LIMIT` — paginate results
- ❌ N+1 queries — use JOIN or subquery

> **Skills:** `.claude/skills/mysql-database/SKILL.md`, `.agents/skills/mysql-database/SKILL.md`
> **Rules:** `.cursor/rules/mysql-patterns.mdc`

## Threads and Multi-Threading

Threads are essential to keep the UI responsive. FreePascal uses the `TThread` base class.

### Golden Rule

> **NEVER access LCL visual components directly from a secondary thread.**
> Use `TThread.Synchronize` (blocking) or `TThread.Queue` (non-blocking) to update the interface in Lazarus.

### Threading Approaches

| Approach | When to Use |
|-----------|-------------|
| `TThread` (inheritance) | Most flexible and traditional way in FPC |
| `TThread.Execute` | Code that must run outside the main thread |
| `SyncObjs` unit | For `TCriticalSection` and synchronization primitives |

### Thread-Safety

- **`TCriticalSection`** — Classic critical section (`Enter`/`Leave` ALWAYS in `finally`)
- **`InterlockedIncrement`** — Fast native atomic operations
- **`TThreadList`** — Thread-safe list with `LockList`/`UnlockList`

### Threading Anti-Patterns

- ❌ Accessing the LCL directly from a secondary thread
- ❌ `Sleep()` in the main thread (freezes the Lazarus UI)
- ❌ Accessing shared variables without a lock
- ❌ `TCriticalSection.Leave` outside of `finally`

> **Skills:** `.claude/skills/threading/SKILL.md`, `.agents/skills/threading/SKILL.md`
> **Rules:** `.cursor/rules/threading-patterns.mdc`

## SOLID Principles in FreePascal

### S — Single Responsibility Principle (SRP)

Each unit and each class must have **a single responsibility**:

```pascal
// ✅ GOOD — separate responsibilities
TCustomerValidator = class
  function Validate(ACustomer: TCustomer): Boolean;
end;

TCustomerRepository = class(TInterfacedObject, ICustomerRepository)
  function FindById(AId: Integer): TCustomer;
  procedure Save(ACustomer: TCustomer);
end;
```

### O — Open/Closed Principle (OCP)

Classes must be **open for extension**, closed for modification. Use inheritance and interfaces:

```pascal
type
  IReportExporter = interface
  ['{11111111-1111-1111-1111-111111111111}']
    procedure Export(AReport: TReport);
  end;

  TPdfExporter = class(TInterfacedObject, IReportExporter)
    procedure Export(AReport: TReport);
  end;
```

### L — Liskov Substitution Principle (LSP)

Subtypes must be substitutable for the base type without breaking behavior:

```pascal
// ✅ GOOD — any ICustomerRepository works
procedure TCustomerService.LoadCustomer(ARepo: ICustomerRepository);
begin
  // works with TSQLdbCustomerRepo, TMemoryCustomerRepo, TMockCustomerRepo
  FCustomer := ARepo.FindById(FCustomerId);
end;
```

### I — Interface Segregation Principle (ISP)

Small, cohesive interfaces:

```pascal
// ✅ GOOD — segregated interfaces
type
  IReadableRepository = interface
  ['{GUID-HERE}']
    function FindById(AId: Integer): TObject;
  end;

  IWritableRepository = interface
  ['{GUID-HERE}']
    procedure Save(AEntity: TObject);
    procedure Delete(AId: Integer);
  end;
```

### D — Dependency Inversion Principle (DIP)

Depend on **abstractions** (interfaces), not on concrete implementations:

```pascal
type
  TOrderService = class
  private
    FOrderRepo: IOrderRepository;
  public
    constructor Create(AOrderRepo: IOrderRepository);
  end;
```

## Recommended Design Patterns

| Pattern | Use in FreePascal |
|--------|-------------------|
| **Repository** | Abstracts data access via an interface (SQLdb, Zeos, etc.) |
| **Service** | Contains business logic orchestrating repositories and other services |
| **Factory** | Creates instances of complex objects or objects with dependencies |
| **Observer** | Use events or interfaces to decouple notifications |

## Layer Structure (Architecture)

```
src/
├── Domain/           ← Entities, Value Objects, Repository interfaces
├── Application/      ← Services, Use Cases, DTOs
├── Infrastructure/   ← Implementations (SQLdb, Zeos), external APIs
└── Presentation/     ← Forms (LCL), ViewModels
tests/
└── Unit/             ← Isolated FPCUnit projects
```

> **Dependency rule:** `Presentation → Application → Domain ← Infrastructure`
> The Domain **never** depends on other layers. `tests` depend on `Application` and `Domain` but inject mock/fake implementations of `Infrastructure`.

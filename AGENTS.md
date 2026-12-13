# FreePascal Lazarus AI Spec-Kit — AGENTS.md

> This file is automatically recognized by **Antigravity**, **GitHub Copilot**, **Cursor** and **Kiro**.
> It defines the universal rules for FreePascal and Lazarus development with AI.

## Language and Stack

- **Language:** Object Pascal (FreePascal / FPC)
- **Native IDE:** Lazarus
- **Frameworks:** LCL (Lazarus Component Library)
- **Database:** SQLdb, ZeosLib (SQLite, PostgreSQL, Firebird, MySQL, SQL Server)
- **Testing:** FPCUnit, DUnit
- **Build:** lazbuild / fpc
- **File extensions:** `.pas` / `.pp` (units), `.lfm` (forms), `.lpr` (project), `.lpk` (package), `.lpi` (project info)

## FreePascal / Lazarus Specific Patterns (vs Delphi)

Since the AI may be biased towards Delphi, always reinforce the following native FPC patterns:
- **Interfaces and Signatures:** Interfaces must declare a GUID (`['{GUID}']`) for correct ARC behavior or COM compatibility. When implementing the interface methods in the concrete class, **never** use the `override` directive (unless you are overriding a method inherited from the base class).
- **Generics:** Use `specialize TFPGList<T>` (from the `fgl` unit) as the standard for generic lists, avoiding Delphi's direct `TList<T>` syntax.
- **Native Libraries (JSON):** For JSON operations, use the native `FpJSON` library (`jsonparser`, `fpjson`). **Do not use** `System.JSON`, which is Delphi-only.
- **Regional Formatting:** Use `DefaultFormatSettings` (from the `sysutils` unit) instead of Windows functions such as `GetLocaleFormatSettings`.
- **UI Files:** Enforce the use of **`.lfm`** only. Never use or generate references to `.dfm`.

## Naming Conventions — Pascal Guide

### General Rule

Use **PascalCase** (InfixCaps) for all identifiers. Reserved words always in **lowercase** (`begin`, `end`, `if`, `then`, `else`, `nil`, `string`).

### Mandatory Prefixes

| Type | Prefix | Example |
|------|---------|---------|
| Class | `T` | `TCustomerRepository` |
| Interface | `I` | `ICustomerRepository` |
| Exception | `E` | `ECustomerNotFound` |
| Private field | `F` | `FCustomerName` |
| Parameter | `A` | `ACustomerName` |
| Enumerated type | `T` | `TOrderStatus` |
| Enum items | short prefix | `osNew`, `osPending`, `osClosed` |

### Unit Naming

```
ProjectName.Layer.Domain.Feature.pas
```

Examples:

- `MyApp.Domain.Customer.Entity.pas`
- `MyApp.Infra.Customer.Repository.pas`
- `MyApp.Application.Customer.Service.pas`
- `MyApp.Presentation.Customer.View.pas`

### Method Naming

- Action methods: use verbs — `Execute`, `CreateOrder`, `ValidateCustomer`
- Getters: `Get` prefix — `GetCustomerName`
- Setters: `Set` prefix — `SetCustomerName`
- Boolean functions: `Is`, `Has`, `Can` prefix — `IsValid`, `HasPermission`, `CanDelete`

### Unit Test Naming (TDD)

- Follow the generic behavioral pattern in FPCUnit or DUnit tests: `Action_Condition_ExpectedResult`
- Example: `ProcessOrder_WithoutStock_RaisesException`, `CalculateTotal_WithDiscount_ReturnsLowerValue`
- Create fakes in the test unit with the `TFake` prefix (e.g. `TFakeInventoryRepository`)

### Forms and DataModules Naming

- Type: `TfrmCustomerEdit`, `TdmDatabase`
- Variable: `frmCustomerEdit`, `dmDatabase`
- Unit: `MyApp.Presentation.Customer.Edit.pas`

### Components in Forms

Use a 3-letter prefix indicating the type (standard LCL):

| Component | Prefix | Example |
|-----------|---------|---------|
| TButton | `btn` | `btnSave` |
| TEdit | `edt` | `edtName` |
| TLabel | `lbl` | `lblName` |
| TComboBox | `cmb` | `cmbStatus` |
| TDBGrid | `dbg` | `dbgCustomers` |
| TPanel | `pnl` | `pnlTop` |
| TPageControl | `pgc` | `pgcMain` |
| TTabSheet | `tab` | `tabSearch` |
| TDataSource | `ds` | `dsCustomers` |
| TSQLQuery / TZQuery | `qry` | `qryCustomers` |
| SQLConnection / TZConnection | `con` | `conMain` |
| TMemo | `mmo` | `mmoObservation` |
| TCheckBox | `chk` | `chkActive` |
| TDateTimePicker | `dtp` | `dtpBirthDate` |
| TImage | `img` | `imgPhoto` |
| TListView | `lvw` | `lvwItems` |
| TTreeView | `tvw` | `tvwCategories` |
| TToolBar | `tlb` | `tlbMain` |
| TActionList | `act` | `actMain` |
| TPopupMenu | `pmn` | `pmnGrid` |
| TTimer | `tmr` | `tmrRefresh` |
| TStatusBar | `stb` | `stbMain` |

### ACBr Project (Commercial Automation)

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

> **Skills:** `.claude/skills/firebird-database/SKILL.md`, `.gemini/skills/firebird-database/SKILL.md`
> **Rules:** `.cursor/rules/firebird-patterns.md`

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

> **Skills:** `.claude/skills/postgresql-database/SKILL.md`, `.gemini/skills/postgresql-database/SKILL.md`
> **Rules:** `.cursor/rules/postgresql-patterns.md`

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

> **Skills:** `.claude/skills/mysql-database/SKILL.md`, `.gemini/skills/mysql-database/SKILL.md`
> **Rules:** `.cursor/rules/mysql-patterns.md`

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

> **Skills:** `.claude/skills/threading/SKILL.md`, `.gemini/skills/threading/SKILL.md`
> **Rules:** `.cursor/rules/threading-patterns.md`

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

## Clean Code — Essential Rules

### 1. Short Methods

- Maximum **20 statements** per method, ideally 5 to 10. Count only the lines in the body that contain a statement. Leave out the header, the `var` section, lines containing only `begin`, `end` or `else`, blank lines and comments.

### 2. Self-Descriptive Names

```pascal
// ❌ BAD
procedure Proc1(S: string; N: Integer);

// ✅ GOOD
procedure SendNotificationEmail(const ARecipientEmail: string; ATemplateId: Integer);
```

### 3. Avoid Magic Numbers

```pascal
const
  MINIMUM_AGE = 18;
if ACustomer.Age > MINIMUM_AGE then
```

### 4. Guard Clauses

```pascal
procedure ProcessOrder(AOrder: TOrder);
begin
  if not Assigned(AOrder) then
    raise Exception.Create('AOrder cannot be nil');
  
  // main logic without deep indentation
end;
```

### 5. Focused and Typed Try/Except

```pascal
try
  PerformCriticalAction;
except
  on E: EDatabaseError do
    raise Exception.Create('DB failure: ' + E.Message);
  on E: Exception do
  begin
    Logger.LogError('Generic error', E);
    raise; 
  end;
end;
```

## Recommended Design Patterns

| Pattern | Use in FreePascal |
|--------|-------------------|
| **Repository** | Abstracts data access via an interface (SQLdb, Zeos, etc.) |
| **Service** | Contains business logic orchestrating repositories and other services |
| **Factory** | Creates instances of complex objects or objects with dependencies |
| **Observer** | Use events or interfaces to decouple notifications |

## Anti-Patterns to Avoid

- ❌ **God class / God unit** 
- ❌ **Direct coupling to forms** — business logic in button `OnClick` handlers
- ❌ **Circular uses** 
- ❌ **Global variables** 
- ❌ **Hardcoded strings** — use `resourcestring`
- ❌ **`with` statement** — avoid `with` as it reduces readability and makes debugging harder

## Memory Management (Critical)

- **Guarded Blocks:** Whenever you instantiate a `TObject` directly, follow it with a `try..finally` if it is released within the same local scope.

```pascal
// ✅ The Gold Standard for local disposable objects in FPC
var LList: TStringList;
begin
  LList := TStringList.Create;
  try
    LList.Add('item');
  finally
    LList.Free; // Free and Nil can also be used if needed
  end;
end;

// ✅ Objects with an Owner - LCL Components
LComponent := TMyComponent.Create(Self); // Owner takes care of freeing

// ✅ Interfaces guarantee automatic ARC
var LService: IMyService;
begin
  LService := TMyService.Create; 
  LService.DoSomething;
  // Memory is cleaned up automatically
end;
```

## Documentation

- Use **PasDoc** or simplified **XMLDoc** for public methods:

```pascal
/// <summary>
///   Finds a customer by the given CPF.
/// </summary>
function FindByCpf(const ACpf: string): TCustomer;
```

- Comments in **English**, for consistency across an international codebase.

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

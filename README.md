# 🚀 FreePascal Lazarus AI Spec-Kit

<div align="center">

**An opinionated ecosystem of rules, *skills* and *steerings* to take FreePascal and Lazarus development to a state-of-the-art level with Artificial Intelligence.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Lazarus](https://img.shields.io/badge/Lazarus-Object%20Pascal-red?logo=lazarus)](https://www.lazarus-ide.org/)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Ready-blue?logo=github)](https://github.com/features/copilot)
[![Cursor](https://img.shields.io/badge/Cursor-Rules-purple)](https://cursor.sh)
[![Claude](https://img.shields.io/badge/Claude-Skills-black)](https://claude.ai)
[![Gemini](https://img.shields.io/badge/Gemini-Skills-orange?logo=google)](https://gemini.google.com)
[![Kiro](https://img.shields.io/badge/Kiro-Steering-teal)](https://kiro.dev)

</div>

## Sponsorship

**Delphi/Lazarus Components**
<www.inovefast.com.br>

Integrations with payment platforms and services (Asaas, MercadoPago, Cielo, PagSeguro, D4sign, Webstore, MelhorEnvio, Groq )

**i9DBTools**
<www.inovefast.com.br/i9dbTools/>
Manage MySQL, PostgreSQL, Firebird and SQLite in one place, with AI to generate and explain SQL in natural language, optimize queries and create Brazilian fake data in seconds.

## 📋 Table of Contents

- [What is this project?](#-what-is-this-project)
- [Why use it?](#-why-use-it)
- [Supported AI Tools](#-supported-ai-tools)
- [Ignore Policy (AI)](#-ignore-policy-ai)
- [Main Guidelines](#-main-guidelines-taught-to-the-ai)
- [Supported Frameworks](#️-supported-frameworks-and-libraries)
- [Kit Structure](#-kit-structure)
- [Quick Start](#-quick-start)
- [Code Examples](#-best-practice-examples)
- [Contributions](#-contributions)

---

## 💡 What is this project?

The **FreePascal Lazarus AI Spec-Kit** is not a code framework — it is a set of **behavioral guidelines** for your favorite AI. It "teaches" the assistant to write FreePascal code that is:

- ✅ **Clean** — no *god classes*, no business logic in `OnClick`
- ✅ **Safe** — zero *memory leaks* with explicit formatting in `try..finally` blocks and native ARC via Interfaces
- ✅ **Testable** — TDD with FPCUnit / DUnit, Fakes via interface, no real database in tests
- ✅ **Well-architected** — SOLID, DDD, Repository/Service Pattern and *clean architecture*

> Say goodbye to the AI that mixes database access with the presentation layer, forgets `try..finally` or ignores Dependency Injection.

---

## 🤔 Why use it?

| Without the Spec-Kit | With the Spec-Kit |
|---|---|
| AI generates code with logic in `OnClick` | AI isolates layers correctly |
| `TStringList.Create` without `try..finally` | Gold-standard memory pattern always applied |
| Tests coupled to the real database | Fakes via interface, fast and isolated tests |
| Inconsistent naming | `A`-params, `F`-fields, `T`-types, verbs in methods |
| `with` statement and global variables | Code smells proactively blocked |

---

## 🤖 Supported AI Tools

| Tool | Configuration File | How It Works |
|---|---|---|
| **GitHub Copilot** | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md` | General instructions, plus rules applied by file type |
| **Cursor** | `.cursor/rules/*.mdc` | Rules loaded by file type or by description |
| **Claude** | `.claude/rules/*.md`, `.claude/skills/*/SKILL.md` | Rules loaded by file type (Claude Code), plus modular skills, ready to package and upload to Claude |
| **Google Antigravity** | `.agents/rules/*.md`, `.agents/skills/*/SKILL.md` | Rules loaded by file type, plus modular skills per domain |
| **Kiro AI** | `.kiro/steering/*.md` | Stack and architecture constraints, plus rules loaded by file type |
| **Any AI** | `AGENTS.md` | Universal rules (project root) |

> **Convention adopted for skills:** skill-based providers use the same directory convention in the project: `.provider/skills/<skill-slug>/SKILL.md`. `.agents/skills/` holds the same skills as `.claude/skills/`. In Claude's case, each folder in `.claude/skills/` can be packaged individually for upload.

### Rule, skill or `AGENTS.md`?

| Content | Where | When it is loaded |
|---|---|---|
| Facts useful for every request (stack, architecture) | `AGENTS.md` | Always |
| Constraints on a type of file (naming, anti-patterns, memory) | Rule | When a matching file is read or edited |
| Domain guide or procedure (Firebird, Horse, refactoring, migration) | Skill | When the task needs it |

Four rules exist with the same content for each tool; only the header and the location change: `ai-workflow` (always loaded), `freepascal-conventions`, `clean-code` and `memory-exceptions` (loaded with Pascal files). **When you change one, change its five copies.**

---

## 🧹 Ignore Policy (AI)

The project applies an explicit context-reduction policy to improve the security, performance and accuracy of agent responses.

Scope currently excluded from the default AI context:

- `doc/`
- `examples/`

Configurations used in the repository:

- `.gitignore` (common base)
- `.cursorignore` and `.cursorindexingignore` (Cursor)
- `.geminiignore` (Gemini CLI)
- `.claude/settings.json` with `permissions.deny` (Claude Code)
- `.vscode/settings.json` with `files.exclude` and `search.exclude` (VS Code/Copilot Chat)

Full documentation and rationale:

- `doc/tutorial-usando-ia-com-spec-kit.md` (section: **1.1 Ignore Policy (Security and Performance)**)

---

## 🌟 Main Guidelines Taught to the AI

### 🧠 Zero-Leak Memory Management

The AI enforces the pattern: every `.Create` without an *Owner* requires `try..finally` on the **immediately** following line. It also teaches the use of **Interfaces** (ARC) for native *Garbage Collection* — no manual `Free`.

```pascal
// ✅ Gold Standard — ALWAYS generated by the AI with the Spec-Kit
var LList: TStringList;
begin
  LList := TStringList.Create;
  try
    LList.Add('item');
  finally
    LList.Free;
  end;
end;
```

### 🧪 TDD with FPCUnit

*Red-Green-Refactor* workflow with Fakes isolated by interface. No coupling to the database in tests.

```pascal
{ FPCUnit: tests are published methods of a TTestCase descendant.
  FPC 3.2 has no anonymous methods, so the code that must raise
  is a method of the test class, passed with @. }
procedure TOrderServiceTest.ProcessEmptyOrder;
begin
  FSut.Process(FEmptyOrder);
end;

procedure TOrderServiceTest.ProcessOrder_WithoutStock_RaisesException;
begin
  AssertException(EInvalidOrderException, @ProcessEmptyOrder);
end;
```

### 🏛️ SOLID and DDD

- **S** — One class, one responsibility. `TCustomerValidator` does not save to the database.
- **O** — Extension via interfaces, without modifying existing code.
- **L** — Inheritance only with a clear contract. Interfaces preferred.
- **I** — Small, specific interfaces. Avoid giant interfaces.
- **D** — Dependency injection in the constructor, never hardcoded concrete instances.

```pascal
// ✅ DIP in practice
constructor TOrderService.Create(
  ARepo: IOrderRepository;
  ANotifier: INotificationService);
begin
  inherited Create;
  FRepo := ARepo;
  FNotifier := ANotifier;
end;
```

### 📖 Clean Code — Pascal Guide

Consistent and mandatory naming conventions:

| Category | Convention | Example |
|---|---|---|
| Parameters | Prefix `A` | `ACustomerName` |
| Private fields | Prefix `F` | `FCustomerName` |
| Local variables | Prefix `L` | `LCustomer` |
| Classes | Prefix `T` | `TCustomerService` |
| Interfaces | Prefix `I` | `ICustomerRepository` |
| Exceptions | Prefix `E` | `ECustomerNotFound` |

---

## 🛠️ Supported Frameworks and Libraries

| Framework | Domain | Included Rules |
|---|---|---|
| **IntraWeb** | Stateful Web | TIWAppForm, UserSession isolation, Memory Management |
| **Horse** | Minimalist REST APIs | Controller/Service/Repository structure, middleware |
| **ACBr** | Commercial Automation (NFe, CF-e, Boleto) | Fiscal isolation, no crossing with UI (LCL) |
| **Firebird Database** | Enterprise Database | SQLdb connection (`TIBConnection`, ZeosLib as alternative), PSQL, generators, transactions, events |
| **PostgreSQL Database** | Modern Database | SQLdb connection (`TPQConnection`, ZeosLib as alternative), UPSERT, JSONB, Full-Text Search, PL/pgSQL, LISTEN/NOTIFY |
| **MySQL / MariaDB** | Popular Database | SQLdb connection (`TMySQL80Connection`, ZeosLib as alternative), AUTO_INCREMENT, UPSERT, JSON, FULLTEXT |
| **FPCUnit / DUnit** | Unit Testing | Red-Green-Refactor, Fakes via interface, `TTestCase` + `RegisterTest` |
| **Design Patterns GoF** | Design Patterns | Creational, Structural and Behavioral with interfaces and ARC |
| **Threading** | Multi-Threading | TThread, LCL Thread-safety |
| **Code Refactoring** | Code Smells and Techniques | Extract Method/Class, Guard Clauses, Strategy, Parameter Object |
| **Clean Code / Code Review** | Code Quality | Pascal Guide naming, short methods, review checklist (memory, security, SOLID) |
| **Delphi → Lazarus Migration** | Porting Delphi/IntraWeb Projects | DFM → LFM, FireDAC → Zeos, `System.*`/`VCL.*` units, checkpoints in `migration_log.md` (RESUME/STATUS/PAUSE) |
| **Spec-Driven Development** | Specification Templates (`.specify/`) | Constitution, feature spec (EARS), technical plan, task breakdown |

---

## 📂 Kit Structure

```
lazarus-spec-kit/
│
├── AGENTS.md                        # 🌐 Universal rules (Copilot, Claude, Gemini, Kiro)
├── README.md
│
├── .gitignore                       # Common ignore base, inherited by most AI tools
├── .cursorignore                    # Cursor: files fully blocked from the AI
├── .cursorindexingignore            # Cursor: files excluded from semantic indexing only
├── .geminiignore                    # Gemini CLI: files excluded from the context
│
├── .github/
│   ├── copilot-instructions.md      # 🤖 General instructions for GitHub Copilot
│   └── instructions/                # The 4 shared rules (*.instructions.md)
│
├── .vscode/
│   └── settings.json                # files.exclude / search.exclude for VS Code and Copilot Chat
│
├── .cursor/
│   └── rules/
│       ├── ai-workflow.mdc          # Shared rule: AI workflow and self-check
│       ├── clean-code.mdc           # Shared rule: clean code and anti-patterns
│       ├── freepascal-conventions.mdc # Shared rule: naming and conventions
│       ├── memory-exceptions.mdc    # Shared rule: memory and exceptions
│       ├── tdd-patterns.mdc         # TDD and FPCUnit
│       ├── solid-patterns.mdc       # SOLID and DDD
│       ├── design-patterns.mdc      # ✨ Design Patterns GoF (Creational, Structural, Behavioral)
│       ├── refactoring.mdc          # ✨ Code refactoring
│       ├── intraweb-patterns.mdc    # IntraWeb State and UI
│       ├── horse-patterns.mdc       # Horse REST Framework
│       ├── acbr-patterns.mdc        # Commercial Automation (ACBr)
│       ├── firebird-patterns.mdc    # ✨ Firebird Database
│       ├── postgresql-patterns.mdc  # ✨ PostgreSQL Database
│       ├── mysql-patterns.mdc       # ✨ MySQL/MariaDB
│       ├── threading-patterns.mdc   # ✨ Threading (TThread)
│       └── delphi-lazarus-migration-patterns.mdc # ✨ Delphi/IntraWeb → Lazarus migration
│
├── .claude/
│   ├── README.md                    # Claude rules, skills and packaging convention
│   ├── rules/                       # The 4 shared rules
│   ├── settings.json                # permissions.deny: files Claude Code must not read
│   └── skills/
│       ├── lazarus-patterns/        # Repository, Service, Factory
│       ├── design-patterns/         # ✨ Design Patterns GoF (23 patterns)
│       ├── refactoring/             # ✨ Refactoring (10 techniques)
│       ├── intraweb-framework/      # IntraWeb Stateful Web
│       ├── tdd-fpcunit/             # TDD with FPCUnit
│       ├── horse-framework/         # Horse REST API
│       ├── acbr-components/         # ACBr Components
│       ├── test-fpcunit/            # Unit tests with FPCUnit
│       ├── firebird-database/       # ✨ Firebird Database
│       ├── postgresql-database/     # ✨ PostgreSQL Database
│       ├── mysql-database/          # ✨ MySQL/MariaDB
│       ├── threading/               # ✨ Threading (TThread)
│       ├── code-review/             # Code review
│       ├── delphi-lazarus-migration/      # ✨ Delphi/IntraWeb → Lazarus migration (full)
│       └── delphi-lazarus-migration-quick/# ✨ Delphi → Lazarus migration (short checklist)
│
├── .agents/                         # Google Antigravity
│   ├── rules/                       # The 4 shared rules
│   └── skills/                      # Same 15 skills as .claude/skills/ (kept in sync)
│
├── .kiro/
│   └── steering/
│       ├── product.md               # Product vision
│       ├── tech.md                  # Technology stack
│       ├── structure.md             # Layered architecture
│       ├── frameworks.md            # Framework guides
│       └── ai-workflow.md, clean-code.md, freepascal-conventions.md, memory-exceptions.md  # The 4 shared rules
│
├── .specify/                        # ✨ Spec-driven development templates
│   ├── constitution.md              # Non-negotiable project principles
│   ├── spec-template.md             # Feature specification (user stories, EARS criteria)
│   ├── plan-template.md             # Technical plan (layers, components, migration)
│   └── tasks-template.md            # Task breakdown per layer
│
├── doc/                             # Tutorials (local only: excluded by .gitignore)
└── examples/                        # Example units (local only: excluded by .gitignore)
```

> **Note:** `doc/` and `examples/` are listed in `.gitignore` and in the AI ignore files (see [Ignore Policy](#-ignore-policy-ai)), so they are not part of the cloned repository.

---

## ⚡ Quick Start

### 1. Clone or download the kit

```bash
git clone https://github.com/delphicleancode/lazarus-spec-kit.git
```

### 2. Copy it to the root of your Lazarus project

```
Your-Project/
├── MyApp.lpi
├── MyApp.lpr
├── AGENTS.md               ← copy from the root
├── .github/                ← copy the folder (GitHub Copilot)
├── .vscode/                ← copy the folder (VS Code / Copilot Chat exclusions)
├── .cursor/                ← copy the folder (Cursor)
├── .claude/                ← copy the folder (Claude rules, skills and settings.json)
├── .agents/                ← copy the folder (Google Antigravity)
├── .kiro/                  ← copy the folder (Kiro)
├── .specify/               ← copy the folder (spec-driven templates, optional)
├── .gitignore              ← copy, or merge with yours
├── .cursorignore           ← copy (Cursor)
├── .cursorindexingignore   ← copy (Cursor)
└── .geminiignore           ← copy (Gemini CLI)
```

> **Already have some of these files?** Merge them instead of overwriting: append the kit's entries to your `.gitignore`, and add the `files.exclude` / `search.exclude` entries to your existing `.vscode/settings.json`. Copy only the folders of the AI tools you use.

### 3. The AI picks up the rules automatically

- **Cursor** — Reads `.cursor/rules/*.mdc` by file type or description (plain `.md` files are ignored there)
- **GitHub Copilot** — Reads `.github/copilot-instructions.md`, and `.github/instructions/*.instructions.md` for the matching files
- **Claude** — Uses the skills in `.claude/skills/`; each folder can be zipped for upload to Claude
- **Antigravity** — Reads `.agents/rules/*.md`; skills in `.agents/skills/` are activated on demand
- **Kiro** — Reads `.kiro/steering/*.md`; the shared Pascal rules load only with Pascal files
- **Claude Code** — Loads `.claude/rules/*.md` with the matching files, and applies `.claude/settings.json` (files it must not read)
- **VS Code / Copilot Chat** — `.vscode/settings.json` hides build output and binaries from the workspace context
- **Spec-driven work** — Copy the `.specify/*-template.md` files for each new feature and ask the AI to fill them in before coding, following `.specify/constitution.md`

> **No additional configuration required.** Open the project, use your preferred AI and see the difference.

---

## 💡 Best Practice Examples

### Layered Architecture

```
src/
├── Domain/         ← Entities, Value Objects, Repository Interfaces
├── Application/    ← Services, Use Cases, DTOs
├── Infrastructure/ ← SQLdb/Zeos Repositories, external APIs
└── Presentation/   ← LCL Forms, ViewModels
tests/
└── Unit/           ← FPCUnit projects with isolated Fakes
```

> **Dependency rule:** `Presentation → Application → Domain ← Infrastructure`
> The **Domain never** depends on other layers.

### Guard Clauses (no unnecessary nesting)

```pascal
procedure ProcessOrder(AOrder: TOrder);
begin
  if not Assigned(AOrder) then
    raise Exception.Create('AOrder cannot be nil');
  if AOrder.Items.Count = 0 then
    raise Exception.Create('Order must have at least one item');
  if not AOrder.IsValid then
    raise Exception.Create('Order validation failed');

  // actual logic here, without nesting
  FRepository.Save(AOrder);
  FNotifier.Send(AOrder.Customer.Email);
end;
```

### Test with a Fake via Interface

```pascal
type
  TFakeOrderRepository = class(TInterfacedObject, IOrderRepository)
  private
    FOrders: TObjectList;
  public
    constructor Create;
    destructor Destroy; override;
    procedure Save(AOrder: TOrder);
    function FindById(AId: Integer): TOrder;
  end;

  TOrderServiceTest = class(TTestCase)
  private
    FSut: TOrderService;
    FRepo: IOrderRepository;
  protected
    procedure SetUp; override;
    procedure TearDown; override;
  published
    procedure TestPlaceOrder_ValidOrder_SavesToRepository;
    procedure TestPlaceOrder_EmptyItems_RaisesException;
  end;
```

---

## 🤝 Contributions

Pull Requests are welcome! If your favorite Lazarus/FreePascal framework or library needs a guide for the AI, add:

1. **Cursor Rule** → `.cursor/rules/your-framework.mdc`, with a `description` and no `globs`
2. **Claude Skill** → `.claude/skills/your-framework/SKILL.md`
3. **Antigravity Skill** → `.agents/skills/your-framework/SKILL.md` (same content)
4. **Reference** → mention it in `AGENTS.md`

### How to contribute

```bash
# Fork and clone
git fork https://github.com/delphicleancode/lazarus-spec-kit
git clone https://github.com/YOUR-FORK/lazarus-spec-kit

# Create a descriptive branch
git checkout -b feat/add-zeos-patterns

# Commit and Pull Request
git commit -m "feat: add ZeosLib patterns"
git push origin feat/add-zeos-patterns
```

---

<div align="center">

Buy the author a coffee via pix: <pix@inovefast.com.br> ☕

Made with ❤️ for the **Lazarus/FreePascal** community.

*If this kit helped you, leave a ⭐ on the repository!*

</div>

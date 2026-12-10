# Technical Stack — FreePascal/Lazarus

## Language and Tools

- **Language:** Object Pascal
- **Compiler:** FreePascal (FPC 3.x)
- **Build System:** lazbuild (`.lpi` / `.lpr` files)
- **Native IDE:** Lazarus IDE (3.x or later)

## Main Libraries

| Component | Use |
|-----------|-----|
| **LCL** (Lazarus Component Library) | Native cross-platform desktop interfaces |
| **SQLdb / ZeosLib** | Fast, universal and native database access |
| **FPCUnit** | Official native unit testing framework |

## Supported Databases

- **Firebird** — Robust database with massive adoption in the FPC ecosystem.
- **PostgreSQL** — Focused on modern web microservices and JSONB.
- **MySQL / MariaDB** — Massive adoption for web instances with MySQL.
- **SQLite** — Portable local and embedded prototypes.

### Firebird — Critical Rules in Lazarus

- **Driver:** Fast native access through SQLdb.
- **Dialect 3 ALWAYS:** Mandatory `SQLDialect := 3` setting.
- **CharacterSet UTF8:** Lazarus uses UTF8 natively in the LCL; make sure the DB matches.
- **RETURNING:** Components require the specific framework's query instruction (Open).
- **Skills / Rules:** See `firebird-database` in skills.

### PostgreSQL and MySQL — Rules

- Use the OS-specific libraries at runtime. E.g. `libpq.dll`, `libmysql.dll`.
- PostgreSQL: prioritize Identity Columns; MySQL has no select via returning and requires manual insert ID calls through the framework.

### Strict FPC Patterns (Avoid Delphi-isms)

- **Interfaces and Signatures:** Interfaces must contain `['{GUID}']` for correct ARC. Interface methods implemented in the class must not contain `override`.
- **Generics:** Generic collections must use `specialize TFPGList<T>` (`fgl` unit).
- **Libraries:** Avoid Delphi's `System.*` libraries (e.g. use `FpJSON` instead of `System.JSON`).
- **Localization:** Use `DefaultFormatSettings` from `sysutils`.
- **UI:** Visual files exclusively `.lfm`, never `.dfm`.

### Threading & Multi-Threading — Critical Rules

- **Golden Rule:** UI form `(LCL)` access must NEVER happen from unsynchronized child threads.
- **TThread.Queue / TThread.Synchronize:** The official gold standard for thread communication with the UI.
- **Atomic Synchronization:** Any resource (string lists, global int variables) shared by threads must use Locks such as `TCriticalSection` (inside finally blocks).

## Code and Management Patterns

### FPC/Lazarus File Types

| Extension | Description |
|----------|-----------|
| `.pas` / `.pp` | Unit (source code) |
| `.lpr` | Lazarus Project file |
| `.lpi` | Lazarus Project Info (Build metadata/configuration) |
| `.lpk` | Lazarus Package info |
| `.lfm` | Visual form design layout for LCL interfaces |

### Local Variables and Block Scope

In the FreePascal / Lazarus compiler, the clean classic declaration in the method's *var* section is preferred, instantiating the variable right after the *begin*, with *try/finally* protection. Avoid scattered declarations.

### Testing and Quality (TDD)

- Standard use of the **FPCUnit** framework.
- Development must be isolated (Domain/App Services) through standardized dependency injection, without touching the LCL directly in the backend under test.
- Every Mock must be managed with Fake instances or interface-driven implementations (isolated `CORBA` or regular ARC) to prevent *memory leaks* after a test case fails in the FPC suite.

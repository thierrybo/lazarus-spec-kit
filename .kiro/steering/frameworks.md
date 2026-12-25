# Frameworks — FreePascal/Lazarus Spec-Kit

## Supported Frameworks

This spec-kit supports robust, well-established frameworks in the FreePascal and Lazarus ecosystem.

### Horse (Minimalist REST API)

- **When to use:** REST APIs, microservices, rapid prototyping
- **Style:** Minimalist, inspired by Express.js
- **Characteristics:** Middleware chain, low coupling, quick to set up
- **Installation:** `boss install horse`
- **Skills:** `.agents/skills/horse-framework/SKILL.md`
- **Rules:** `.cursor/rules/horse-patterns.mdc`

### ACBr Project (Commercial and Fiscal Automation)

- **When to use:** Issuing fiscal documents (NF-e, NFC-e, CT-e, SAT), TEF, Boletos and hardware access.
- **Architecture:** Do not group visual components directly in forms. Create Services/Adapters (`INFeService`) that isolate the `TACBrNFe` component.
- **Skills:** `.agents/skills/acbr-components/SKILL.md`
- **Rules:** `.cursor/rules/acbr-patterns.mdc`

### IntraWeb Framework

- **When to use:** Migrating desktop ERPs to the Web with a server-based stateful paradigm (Server-side rendered (AJAX/Postbacks)).
- **Caution:** Avoid using global variables (they leak state across sessions). Always keep transient state in `UserSession` instances.
- **Skills:** `.agents/skills/intraweb-framework/SKILL.md`
- **Rules:** `.cursor/rules/intraweb-patterns.mdc`

### Delphi -> Lazarus Migration

- **When to use:** Porting Delphi projects (especially IntraWeb) to Lazarus/FreePascal without changing business rules.
- **Triggers:** migrate Delphi to Lazarus, FireDAC -> Zeos, DFM -> LFM, adjusting `System.*`/`VCL.*`, `RESUME` command.
- **Full skill:** `.agents/skills/delphi-lazarus-migration/SKILL.md`
- **Short skill (checklist):** `.agents/skills/delphi-lazarus-migration-quick/SKILL.md`
- **Cursor rule:** `.cursor/rules/delphi-lazarus-migration-patterns.mdc`

### Firebird Database

- **When to use:** Main database of the FreePascal/Lazarus ecosystem, with PSQL and ACID transactions.
- **Access:** Via SQLdb/Zeos (`FB` driver).
- **Characteristics:** Generators/Sequences, Domains, Triggers.
- **Critical rules:** Dialect 3 ALWAYS, CharacterSet UTF8, handling via SQLdb.
- **Skills:** `.agents/skills/firebird-database/SKILL.md`
- **Rules:** `.cursor/rules/firebird-patterns.mdc`

### PostgreSQL Database

- **When to use:** Cloud-native projects or microservices that benefit from JSONB, Full-Text Search and CTEs.
- **Access:** Via SQLdb/Zeos (`PG` driver) — client library `libpq.dll`.
- **Characteristics:** IDENTITY, indexable JSONB.
- **Skills:** `.agents/skills/postgresql-database/SKILL.md`
- **Rules:** `.cursor/rules/postgresql-patterns.mdc`

### MySQL / MariaDB Database

- **Access:** Via SQLdb/Zeos (`MySQL` driver).
- **Characteristics:** AUTO_INCREMENT, `LAST_INSERT_ID()`, native JSON.
- **Practical rules:** `utf8mb4` ALWAYS (never `utf8`), `InnoDB` ALWAYS.
- **Skills:** `.agents/skills/mysql-database/SKILL.md`
- **Rules:** `.cursor/rules/mysql-patterns.mdc`

### Threading & Multi-Threading

- **When to use:** Long-running operations that block the LCL UI.
- **Approaches:** Direct derivation from `TThread` (overriding the `Execute` method).
- **Golden Rule:** NEVER access the LCL from an unsynchronized secondary thread → use `TThread.Synchronize` (blocking) or `TThread.Queue` (non-blocking).
- **Thread-Safety:** `TCriticalSection` (always Enter before, and Leave in the finally).
- **Skills:** `.agents/skills/threading/SKILL.md`
- **Rules:** `.cursor/rules/threading-patterns.mdc`

## Framework Decision

```
Do I need a Database?
├── Robust enterprise with PSQL, transactions → Firebird
├── Modern projects, web, microservices → PostgreSQL
└── Web hosting, LAMP stack → MySQL / MariaDB
```
```
Do I need a UI/Visual layer?
├── Native LCL Desktop → LCL
├── Fiscal Issuing / Terminals → ACBr
└── Native FreePascal Web SPA → IntraWeb
```

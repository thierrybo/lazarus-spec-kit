# Technical Plan: [Feature Name]

## Overview

<!-- Summary of how the feature will be implemented technically -->

## Architecture

### Layer Diagram

```
Presentation (LCL / Web Form)
    │
    ▼
Application (Service)
    │
    ▼
Domain (Entity + Interface)
    ▲
    │
Infrastructure (Repository SQLdb/Zeos)
```

### Operation Sequence

```
[Form] → calls → [Service.Create()] → validates → [Repository.Insert()] → [DB]
```

## Components to Create

### Domain Layer

| File | Type | Description |
|---------|------|-----------|
| `*.Domain.[X].Entity.pas` | Entity | Class with properties and domain validations |
| `*.Domain.[X].Repository.Intf.pas` | Interface | Abstract data access contract |

### Application Layer

| File | Type | Description |
|---------|------|-----------|
| `*.Application.[X].Service.Intf.pas` | Interface | Service contract |
| `*.Application.[X].Service.pas` | Service | Independent business logic with constructor injection |

### Infrastructure Layer

| File | Type | Description |
|---------|------|-----------|
| `*.Infra.[X].Repository.pas` | Repository | SQLdb / Zeos implementation of the abstract repository |
| `*.Infra.Factory.pas` | Factory | Factory method to build the service and pass in its dependency (repository) |

### Presentation Layer

| File | Type | Description |
|---------|------|-----------|
| `*.Presentation.[X].List.pas` | LCL Form | Native list/search screen |
| `*.Presentation.[X].Edit.pas` | LCL Form | Data create/edit screen |

## Dependencies between Components

```
[Edit Form] → IService → IRepository → TSQLConnection / TZConnection
```

## Database Migration

```sql
-- Migration: YYYY-MM-DD_create_[table]
CREATE TABLE [table] (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  -- fields
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME
);
```

## Risks and Considerations

- [Risk 1 and how to mitigate it]
- [Risk 2 and how to mitigate it]

## Compliance Checklist

- [ ] Follows SOLID (SRP, OCP, LSP, ISP, DIP)
- [ ] Clean code (methods ≤ 20 statements, descriptive names)
- [ ] Pascal conventions for FPC (T, I, E, F, A, L prefixes)
- [ ] Public API documentation
- [ ] Immediate try/finally for every allocated temporary object
- [ ] Guard clauses instead of deeply indented loops
- [ ] No `with`, no uncontrolled global visual declarations

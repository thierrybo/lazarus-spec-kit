---
description: "SOLID patterns and Design Patterns for FreePascal — Repository, Service, Factory, Strategy"
globs: ["**/*.pas"]
alwaysApply: false
---

# SOLID Patterns — Cursor Rules

Use these rules when creating new classes, services or repositories in FreePascal/Lazarus.

## SOLID Principles

### SRP — Single Responsibility
- One class = one responsibility
- Separate: `TCustomerValidator`, `TCustomerRepository`, `TCustomerService`
- Do not put business logic in forms

### OCP — Open/Closed
- Use interfaces for extension
- New features = new classes implementing an existing interface

### LSP — Liskov Substitution
- Any implementation of `ICustomerRepository` must work interchangeably

### ISP — Interface Segregation
- `IReadableRepository<T>` separate from `IWritableRepository<T>`
- Small, cohesive interfaces

### DIP — Dependency Inversion
- Always use **constructor injection**
- Dependencies via interfaces, never concrete classes

## Repository Creation Pattern

```pascal
// 1. Interface in the Domain
ICustomerRepository = interface
  ['{GUID}']
  function FindById(AId: Integer): TCustomer;
  procedure Save(ACustomer: TCustomer);
end;

// 2. Implementation in the Infrastructure
TCustomerRepository = class(TInterfacedObject, ICustomerRepository)
  constructor Create(AConnection: TSQLConnection); // Or another SQLdb/Zeos component
end;
```

## Service Creation Pattern

```pascal
// 1. Interface in the Application
ICustomerService = interface
  ['{GUID}']
  procedure CreateCustomer(const AName, ACpf: string);
end;

// 2. Implementation with constructor injection
TCustomerService = class(TInterfacedObject, ICustomerService)
  constructor Create(ARepository: ICustomerRepository);
end;
```

## Checklist

- [ ] Interfaces defined in the Domain
- [ ] Constructor injection for all dependencies
- [ ] Guard clauses at the start of methods
- [ ] Try/finally for temporary objects
- [ ] XMLDoc on public methods
- [ ] No global variables, no `with`, no generic catch

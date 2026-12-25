# Constitution — FreePascal/Lazarus Spec-Kit

> Fundamental principles that govern all development in this project.

## Language and Platform

This project uses **FreePascal/Lazarus (Object Pascal)** with the **LCL** visual framework and data access via **SQLdb** or **ZeosLib**. All generated code MUST follow the native conventions of the **Object Pascal Style Guide** and LCL clean-code best practices.

## Non-Negotiable Principles

### 1. SOLID Always

- **SRP:** One class, one responsibility. Separate validation, persistence and visual presentation.
- **OCP:** Extension via interfaces and inheritance, not modification of existing classes.
- **LSP:** Subtypes substitutable without breaking behavior.
- **ISP:** Small, focused interfaces.
- **DIP:** Depend on abstractions (interfaces), use constructor injection.

### 2. Clean Code Always

- Methods ≤ 20 statements
- Self-descriptive names in PascalCase
- Guard clauses instead of nesting
- Named constants (no magic numbers)
- XMLDoc or PasDoc for public APIs and base classes

### 3. Layered Architecture

```
Presentation → Application → Domain ← Infrastructure
```

The **Domain never depends** on other layers. The Infrastructure implements the interfaces defined in the Domain.

### 4. Pascal Guide Conventions

- Mandatory prefixes: `T`, `I`, `E`, `F`, `A`, `L`
- Units named as: `Project.Layer.Domain.Feature.pas` (example: `App.Domain.User.Entity.pas`)
- LCL components with a 3-letter prefix: `btn`, `edt`, `lbl`, `cmb`, `qry`, `ds`, etc.

### 5. Absolute Prohibitions

- ❌ `with` statement
- ❌ Dynamic global variables
- ❌ Business logic in LCL form event handlers
- ❌ Generic catching of exceptions that hides native errors
- ❌ God classes ou God units
- ❌ Ignoring memory management (forgetting Try/Finally)

## Development Process

1. **Specify** — Define requirements and acceptance criteria
2. **Plan** — Design interfaces and classes before implementing
3. **Implement** — Clean code following SOLID and conventions
4. **Test** — FPCUnit for unit tests with a TDD focus
5. **Review** — Check compliance with the rules of this constitution

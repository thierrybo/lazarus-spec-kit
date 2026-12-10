# Structure and Conventions — FreePascal/Lazarus

## Layered Architecture

```
src/
├── Domain/           ← Entities, Value Objects, Repository interfaces
├── Application/      ← Services, Use Cases, DTOs
├── Infrastructure/   ← Concrete implementations, SQLdb components, Zeos connections
└── Presentation/     ← Native LCL Forms and IntraWeb `TIWAppForm`, ViewModels
```

## Dependency Rule

```
Presentation → Application → Domain ← Infrastructure
```

- **Domain** never knows the local infrastructure (e.g. SQLdb). It holds declarative interfaces.
- **Application** orchestrates flows and depends primarily on the Domain.
- **Infrastructure** provides the concrete injections required by the strict contracts.
- **Presentation** only triggers Application layer flows (never firing queries or direct DB commands through the Form events of LCL `OnClick` buttons).

## Unit Naming

### Pattern
```
{Project}.{Layer}.{Domain}.{Feature}.pas
```

*(Example: `MyApp.Domain.Customer.Entity.pas`, `MyApp.Presentation.Customer.Edit.pas`)*

## Standard Naming of LCL Components in Forms

| LCL Component | Pattern (Prefix) |
|---|---|
| TButton | btn |
| TEdit | edt |
| TLabel | lbl |
| TComboBox | cmb |
| TPanel | pnl |
| TStringGrid | grd |
| TSQLQuery / TZQuery | qry |
| TSQLConnection | con |

## FPC Unit Sections

The `interface` and `implementation` scopes must be used surgically, avoiding leaking global functions or polluting Units in the `uses` context. Any utility reference that can be loaded directly by the local implementation classes should go in the `implementation`-only uses.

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

## Coding Conventions

See the `freepascal-conventions`, `clean-code` and `memory-exceptions` steering files, loaded with Pascal files.

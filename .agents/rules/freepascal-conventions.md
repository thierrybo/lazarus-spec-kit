---
trigger: glob
globs: "**/*.pas, **/*.pp, **/*.lpr, **/*.inc, **/*.lfm"
description: "FreePascal/Lazarus conventions: FPC vs Delphi patterns, naming, formatting, unit sections, documentation"
---

# FreePascal / Lazarus Conventions

## FPC Patterns, Not Delphi

- **Interfaces:** declare a GUID (`['{GUID}']`). **Never** use `override` on the methods that implement an interface, unless they override a method inherited from the base class.
- **Generics:** use `specialize TFPGList<T>` (unit `fgl`), not Delphi's direct `TList<T>` syntax.
- **JSON:** use `FpJSON` (`fpjson`, `jsonparser`), not `System.JSON`.
- **Regional formatting:** use `DefaultFormatSettings` (unit `sysutils`), not `GetLocaleFormatSettings`.
- **Forms:** `.lfm` only. Never create or reference a `.dfm`.

> A Delphi migration or a framework skill may require other choices (e.g. `{$mode delphi}` for Horse). In that case, follow the skill.

## Naming

**PascalCase** for all identifiers. Reserved words in **lowercase** (`begin`, `end`, `if`, `nil`, `string`).

| Element | Convention | Example |
|------|---------|---------|
| Class, enumerated type | `T` prefix | `TCustomerRepository`, `TOrderStatus` |
| Interface | `I` prefix | `ICustomerRepository` |
| Exception | `E` prefix | `ECustomerNotFound` |
| Private field | `F` prefix | `FCustomerName` |
| Parameter | `A` prefix | `ACustomerName` |
| Local variable | `L` prefix | `LCustomer` |
| Enum items | short lowercase prefix | `osNew`, `osPending` |
| Constant | SCREAMING_SNAKE | `MAX_RETRY_COUNT` |
| Method | verb + noun | `CreateOrder`, `ValidateCustomer` |
| Getter / setter | `Get` / `Set` prefix | `GetCustomerName`, `SetCustomerName` |
| Boolean | `Is`, `Has`, `Can` prefix | `IsValid`, `HasPermission`, `CanDelete` |
| Unit | `Project.Layer.Domain.Feature.pas` | `MyApp.Domain.Customer.Entity.pas` |
| Form | `Tfrm` / `frm` | `TfrmCustomerEdit`, `frmCustomerEdit` |
| DataModule | `Tdm` / `dm` | `TdmDatabase`, `dmDatabase` |
| Unit test | `Action_Condition_ExpectedResult` | `ProcessOrder_WithoutStock_RaisesException` |
| Test fake | `TFake` prefix | `TFakeInventoryRepository` |

- Names reveal intent: `LCustomerCount`, not `N`.
- If a name needs a comment to explain it, rename it.

## Components in Forms

| Component | Prefix | Component | Prefix |
|-----------|--------|-----------|--------|
| TButton | `btn` | TCheckBox | `chk` |
| TEdit | `edt` | TDateTimePicker | `dtp` |
| TLabel | `lbl` | TImage | `img` |
| TComboBox | `cmb` | TListView | `lvw` |
| TDBGrid | `dbg` | TTreeView | `tvw` |
| TStringGrid | `grd` | TToolBar | `tlb` |
| TPanel | `pnl` | TActionList | `act` |
| TPageControl | `pgc` | TPopupMenu | `pmn` |
| TTabSheet | `tab` | TTimer | `tmr` |
| TMemo | `mmo` | TStatusBar | `stb` |
| TDataSource | `ds` | TSQLQuery / TZQuery | `qry` |
| TSQLConnection / TZConnection | `con` | | |

Example: `btnSave`, `edtName`, `qryCustomers`.

## Formatting

- Indentation: 2 spaces, no tabs
- Limit: 120 characters per line
- `begin` on its own line, for method bodies and for `if`/`for`/`while` blocks

## Unit Sections

```pascal
unit Name;

interface

uses
  { RTL/LCL units, then project units };

type
  { Enums and records → Interfaces → Classes }

implementation

uses
  { Units needed only by the implementation };

{ Implementation grouped by class }

end.
```

- Put a unit in the `implementation` uses clause when the `interface` section does not need it.
- Declare local variables in the method's `var` section, before `begin`. FPC has no inline variables.

## Documentation

- PasDoc or XMLDoc for public methods and properties
- Comments in **English**, for consistency across an international codebase
- Do not comment self-explanatory code

```pascal
/// <summary>
///   Finds a customer by the given CPF.
/// </summary>
function FindByCpf(const ACpf: string): TCustomer;
```

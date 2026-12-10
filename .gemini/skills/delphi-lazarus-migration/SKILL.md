---
name: "Delphi IntraWeb to Lazarus Migration"
description: "Delphi IntraWeb -> Lazarus IntraWeb migration with functional equivalence, without refactoring business rules. Includes FireDAC->Zeos conversion, DFM->LFM, adjusting Delphi units for FPC and a checkpoint workflow (RESUME/STATUS/PAUSE)."
---

# Delphi IntraWeb to Lazarus Migration - Skill

Use this skill when the user asks for a Delphi -> Lazarus migration, an IntraWeb port, a project conversion, or to continue an interrupted migration.

## Activation Triggers

Activate this skill when there are terms such as:
- migrate Delphi to Lazarus
- IntraWeb to Lazarus
- FireDAC to Zeos
- DFM to LFM
- System.* to Lazarus/FPC
- RESUME (in a migration context)

## Non-Negotiable Rules

1. Do not refactor business logic.
2. Do not fix SQL, column or table names.
3. Do not change functional behavior.
4. Do not create an .ini file for the database connection.
5. Keep HTTP.SYS runtime compatibility.
6. Update migration_log.md after each completed file.
7. Never skip a step without recording it in the log.

## Output Contract

Always deliver:
- list of files migrated in the current cycle
- objective summary of what was converted
- pending risks (if any)
- clear next step
- updated status in migration_log.md

## Checkpoint Workflow

Mandatory file: migration_log.md at the project root.

Control commands:
- RESUME: read migration_log.md, find the last completed item and continue from the next pending one.
- STATUS: show progress per step, done/in progress/pending.
- PAUSE: save the current state and stop safely.

Recommended minimum structure for the log:
- project context
- current step
- last completed file
- ordered pending list
- blockers
- next action

## Migration Order

### Step 1 - Project Base
- create backup/, lib/, temp/, src/
- create ProjectName.lpi
- create ProjectName.lpr
- create ProjectName.lres (empty)
- initialize migration_log.md

### Step 2 - IntraWeb Core
Migrate in this order:
1. servercontroller.pas/.lfm
2. usersessionunit.pas/.lfm
3. udm.pas/.lfm (convert FireDAC -> Zeos)
4. uBase.pas/.lfm (if it exists)

### Step 3 - Rest of the Application
Migrate main forms first, then secondary forms, then helper units.

### Step 4 - Wrap-up
- test build
- check DLLs in lib/
- smoke test of critical features

## Mandatory Conversions

### Files
- .dpr -> .lpr
- .dproj -> .lpi
- .dfm -> .lfm
- .pas -> .pas

### Database
- TFDConnection -> TZConnection (unit ZConnection)
- TFDQuery -> TZQuery (unit ZDataset)
- TFDStoredProc -> TZStoredProc (unit ZDataset)
- TFDTable -> TZTable (unit ZDataset)

### Delphi Units to Lazarus/FPC
- System.SysUtils -> SysUtils
- System.Classes -> Classes
- System.JSON -> JsonDataObjects
- REST.Client/TRESTClient -> RESTRequest4D
- FireDAC.* -> ZConnection, ZDataset
- VCL.* -> LCL.* (or remove when not applicable)
- System.Generics.Collections -> Generics.Collections

## Required Directives in Every .pas

Add after "unit UnitName;":

```pascal
{$mode delphiunicode}
{$codepage utf8}
```

## .lpr Baseline Template

```pascal
program ProjectName;

{$mode delphiunicode}
{$codepage utf8}

uses
  Interfaces,
  IWStartHSys,
  servercontroller,
  usersessionunit;

{$R *.res}

begin
  {$ifndef release}
  TIWStartHSys.Execute(True);
  {$else}
  TIWStartHSys.Execute(False);
  {$endif}
end.
```

## .lpi Required Packages

```xml
<RequiredPackages>
  <Item><PackageName Value="LazDaemon"/></Item>
  <Item><PackageName Value="LCL"/></Item>
  <Item><PackageName Value="FCL"/></Item>
  <Item><PackageName Value="dclIntraWeb_16_Lazarus"/></Item>
  <Item><PackageName Value="zcomponentdesign"/></Item>
  <Item><PackageName Value="zcomponent"/></Item>
</RequiredPackages>
```

## DB Connection Rule (No .ini)

Configure the connection in the login/authentication flow, not at DataModule startup.

```pascal
procedure TDM.ConfigurarConexao(AServer, ADatabase, AUser, APass: string);
begin
  ZConnection1.Protocol := 'mysql';
  ZConnection1.HostName := AServer;
  ZConnection1.Database := ADatabase;
  ZConnection1.User := AUser;
  ZConnection1.Password := APass;
  ZConnection1.Port := 3306;
  ZConnection1.Connected := True;
end;
```

## Fast Troubleshooting

- Unit not found: check OtherUnitFiles in the .lpi.
- Invalid compiler mode: confirm the mode/codepage directives.
- FireDAC symbol not found: check the replacement with Zeos and the uses.
- RESTRequest4D/JsonDataObjects missing: check the external library paths.
- error in .lfm: open it in Lazarus and save it again.
- executable does not start: check the DLLs in lib/.

## Quality Gate Before Marking Done

Before completing a migration batch, validate:
- build with no missing-unit errors
- forms load without resource errors
- login and connection flow working
- migration_log.md updated

If any gate fails, do not move on to the next step without recording it in the log.

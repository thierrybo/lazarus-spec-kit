---
description: "Activation and guardrails for Delphi/IntraWeb -> Lazarus migration with functional equivalence"
globs: ["**/*.pas", "**/*.lfm", "**/*.lpr", "**/*.lpi", "**/*.dpr", "**/*.dproj", "**/*.dfm"]
alwaysApply: false
---

# Delphi -> Lazarus Migration - Cursor Rules

Apply these rules when the request involves migrating from Delphi to Lazarus.

## Activation Trigger

Activate when there are terms such as:
- migrate Delphi to Lazarus
- IntraWeb migration
- FireDAC to Zeos
- DFM to LFM
- System.* or VCL.* to Lazarus/FPC
- RESUME migration

## Skill Mode

- Full mode: use `.gemini/skills/delphi-lazarus-migration/SKILL.md`
- Short/checklist mode: use `.gemini/skills/delphi-lazarus-migration-quick/SKILL.md`

### Automatic Priority of the Quick Version

If the prompt contains terms such as `short`, `summary`, `quick`, `checklist`,
`short version` or `objective`, prioritize:

- `.gemini/skills/delphi-lazarus-migration-quick/SKILL.md`

If the user asks for full detail, use:

- `.gemini/skills/delphi-lazarus-migration/SKILL.md`

## Mandatory Guardrails

1. Do not refactor business logic.
2. Do not fix SQL/tables/columns.
3. Do not change functionality.
4. Do not create a database .ini configuration.
5. Update migration_log.md after each completed file.

## Minimum Sequence

1. Convert the project structure (.dpr/.dproj/.dfm).
2. Convert Delphi units to FPC/Lazarus.
3. Convert FireDAC to Zeos in the DataModule.
4. Compile and record the status.

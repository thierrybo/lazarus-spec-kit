---
name: "Delphi to Lazarus Migration (Quick)"
description: "Short version for Delphi/IntraWeb -> Lazarus migration with functional equivalence. Focus on an objective checklist, no refactoring and with progress checkpoints."
---

# Delphi to Lazarus Migration (Quick)

Use when the user wants a quick and objective migration from Delphi to Lazarus, including IntraWeb, FireDAC -> Zeos or DFM -> LFM.

## Quick Trigger

- "migrate Delphi to Lazarus"
- "convert IntraWeb"
- "replace FireDAC with Zeos"
- "convert DFM to LFM"
- "RESUME" in a migration context

## Non-Negotiable Rules

1. Do not refactor logic.
2. Do not fix SQL or schema names.
3. Do not change functionality.
4. Do not create a database .ini.
5. Update migration_log.md after each file.

## Minimum Checklist

1. Read/create migration_log.md.
2. Migrate base files: .dpr -> .lpr, .dproj -> .lpi, .dfm -> .lfm.
3. Add to each .pas:

```pascal
{$mode delphiunicode}
{$codepage utf8}
```

4. Convert FireDAC -> Zeos (TFDConnection/Query/etc to TZ*).
5. Adjust Delphi units (System.* / VCL.*) to FPC/Lazarus.
6. Compile and record the final status in the log.

## Recommended Order

1. servercontroller
2. usersessionunit
3. udm (DB)
4. other forms/units

## Expected Result

Always deliver:
- converted files
- open issues/risks
- next step
- migration_log.md status

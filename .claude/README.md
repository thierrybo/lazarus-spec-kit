# Claude Skills

This directory holds the project's skills in the format adopted for Claude.

## Repository convention

- Each skill lives in `.claude/skills/<skill-slug>/SKILL.md`
- The same `<skill-slug>` must exist in `.gemini/skills/<skill-slug>/SKILL.md`
- The content of the Claude and Gemini skills must stay in sync

## Activating the Migration Skills

For requests with terms such as "migrate Delphi to Lazarus", "IntraWeb", "FireDAC to Zeos",
"DFM to LFM" or "RESUME" in a migration context:

- Use `.claude/skills/delphi-lazarus-migration/SKILL.md` for the full workflow
- Use `.claude/skills/delphi-lazarus-migration-quick/SKILL.md` for the short checklist

Mandatory guardrails:
- no refactoring of business rules
- no fixing of SQL/tables/columns
- no changes to functionality
- update `migration_log.md` for each migrated file

### Automatic Priority of the Quick Version

If the prompt contains terms such as "short", "summary", "quick", "checklist",
"short version" or "objective", prioritize:

- `.claude/skills/delphi-lazarus-migration-quick/SKILL.md`

If the user asks for full detail, use:

- `.claude/skills/delphi-lazarus-migration/SKILL.md`

## Packaging

To upload a skill to Claude, zip the entire skill folder, keeping the skill folder as the root of the archive.

Example:

```text
firebird-database.zip
└── firebird-database/
    └── SKILL.md
```

## Note

Although part of Claude's public documentation mentions `Skill.md`, the open specification and Anthropic's official examples use `SKILL.md`. The project adopts `SKILL.md` to stay consistent across Claude, Gemini and the Agent Skills ecosystem.
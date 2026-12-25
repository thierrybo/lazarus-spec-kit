# Claude Rules and Skills

This directory holds the project's rules and skills in the format adopted for Claude.

## Rules

`.claude/rules/*.md` holds constraints that Claude Code loads by itself:

- `ai-workflow.md` has no `paths`: it is loaded in every session
- `freepascal-conventions.md`, `clean-code.md` and `memory-exceptions.md` have `paths`: they are loaded when Claude reads or edits a matching Pascal file

The same four rules exist in `.cursor/rules/`, `.agents/rules/`, `.kiro/steering/` and `.github/instructions/`. Only the header differs: keep the content in sync.

Put a constraint in a rule only if it applies to every file of the type. Domain guidance (Firebird, Horse, threading...) stays in a skill.

### Applying the rules to all your projects

If all your projects use FreePascal, link the rules into your user configuration instead of copying them into each project. Run this from the root of the kit:

```bash
mkdir -p ~/.claude/rules && ln -s "$PWD"/.claude/rules/*.md ~/.claude/rules/
```

`paths` is then matched against the files of each project. The same can be done with the skill folders and `~/.claude/skills/`.

## Skills: repository convention

- Each skill lives in `.claude/skills/<skill-slug>/SKILL.md`
- The same `<skill-slug>` must exist in `.agents/skills/<skill-slug>/SKILL.md`
- The content of `.claude/skills/` and `.agents/skills/` must stay in sync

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

Although part of Claude's public documentation mentions `Skill.md`, the open specification and Anthropic's official examples use `SKILL.md`. The project adopts `SKILL.md` to stay consistent across Claude, Antigravity and the Agent Skills ecosystem.
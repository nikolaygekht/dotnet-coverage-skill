# Project: dotnet-coverage Skill for Claude Code

This repository is a **Claude Code skill** — a self-contained package that gets installed into a user's Claude Code environment. The skill itself lives in `skills/dotnet-coverage/`.

## What this repo is

- A **development and distribution repo** for the `dotnet-coverage` skill.
- The skill analyzes .NET unit test coverage from `dotnet-coverage` XML files.
- It includes Python scripts (stdlib only) that parse coverage XML and produce JSON reports.

## What this repo is NOT

- This is **not** a .NET project. There is no .NET code to build or test here.
- This is **not** the installed location of the skill. Users copy `skills/dotnet-coverage/` into `~/.claude/skills/` or their project's `.claude/skills/` to use it. See `INSTALL.md`.
- The `samples/` directory contains sample coverage XML files for testing the scripts during development — they are not part of the installed skill.

## Repo structure

```
skills/dotnet-coverage/           # THE SKILL (this is what gets installed)
  SKILL.md                        # Skill definition (frontmatter + instructions for Claude)
  scripts/
    parse_coverage.py             # Core XML parser → JSON
    coverage_report.py            # Summary and gap analysis
    coverage_plan.py              # Improvement plan with functional areas
    find_test_coverage.py         # Cross-reference full vs single-test coverage
  references/
    xml_format.md                 # XML schema documentation

samples/                          # Test data for development (not part of the skill)
README.md                         # User-facing documentation
INSTALL.md                        # Installation instructions
```

## When editing this project

- **The skill to edit is in `skills/dotnet-coverage/`**. That is the artifact this repo produces.
- `SKILL.md` is the skill definition — it has YAML frontmatter (`name`, `description`) and markdown instructions that Claude reads at runtime.
- The Python scripts in `scripts/` are the skill's analysis tools. They use only Python stdlib (no pip dependencies). They read coverage XML and output JSON to stdout.
- To test script changes, run them against the sample files in `samples/`:
  ```bash
  python3 skills/dotnet-coverage/scripts/coverage_report.py samples/coverage.xml --mode summary
  python3 skills/dotnet-coverage/scripts/coverage_report.py samples/coverage.xml --mode gaps --top 5 --group-by type
  python3 skills/dotnet-coverage/scripts/coverage_plan.py samples/coverage.xml --target-coverage 80
  python3 skills/dotnet-coverage/scripts/find_test_coverage.py --full samples/coverage.xml --test samples/coverage1.xml
  ```
- `README.md` and `INSTALL.md` are user-facing docs that should stay in sync with `SKILL.md` and actual script behavior.

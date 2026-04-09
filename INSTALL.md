# Installation

## Prerequisites

- Python 3.6+
- `dotnet-coverage` global tool:
  ```bash
  dotnet tool install -g dotnet-coverage
  ```

## Install as a Global Skill (available in all projects)

Copy the skill directory to your Claude Code skills folder:

```bash
cp -r skills/dotnet-coverage ~/.claude/skills/dotnet-coverage
```

The skill will be available in all Claude Code sessions.

## Install as a Project-Local Skill (available only in this project)

Create a `.claude/skills` directory in your project root and copy the skill there:

```bash
mkdir -p <project-root>/.claude/skills
cp -r skills/dotnet-coverage <project-root>/.claude/skills/dotnet-coverage
```

The skill will be available only when working within that project directory.

## Verify Installation

Start a Claude Code session and ask:

```
Show me my test coverage summary
```

Claude should recognize the skill and use the bundled scripts to analyze coverage. If it doesn't trigger, try being more explicit:

```
Use the dotnet-coverage skill to analyze coverage.xml
```

## Updating

To update, replace the skill directory with the new version:

```bash
# Global
rm -rf ~/.claude/skills/dotnet-coverage
cp -r skills/dotnet-coverage ~/.claude/skills/dotnet-coverage

# Project-local
rm -rf <project-root>/.claude/skills/dotnet-coverage
cp -r skills/dotnet-coverage <project-root>/.claude/skills/dotnet-coverage
```

## Uninstall

Remove the skill directory:

```bash
# Global
rm -rf ~/.claude/skills/dotnet-coverage

# Project-local
rm -rf <project-root>/.claude/skills/dotnet-coverage
```

# dotnet-coverage — .NET Test Coverage Analyzer Skill

A Claude Code skill for collecting and analyzing unit test coverage in .NET projects using `dotnet-coverage` XML data.

The skill goes beyond raw line counts — it connects coverage gaps to real user scenarios and produces actionable improvement plans with scenario-based test suggestions.

## What It Does

- **Collect coverage** from `dotnet test` or convert Visual Studio `.coverage` binary files to XML
- **General coverage report** — overall percentage, per-module breakdown, function counts
- **Top N least covered items** — grouped by function, type, namespace, or module
- **Per-test coverage** — find what code a specific test exercises and where it contributes to weakly-covered areas
- **Coverage improvement plan** — functional areas ranked by gap size, quick wins, target gap analysis

## Bundled Scripts

All analysis is done by pre-built Python scripts (stdlib only, no pip packages required):

| Script | Purpose |
|--------|---------|
| `parse_coverage.py` | Core XML parser, outputs full structured JSON |
| `coverage_report.py` | Summary and gap analysis with grouping options |
| `coverage_plan.py` | Improvement plan with functional areas and quick wins |
| `find_test_coverage.py` | Cross-reference full-suite and single-test coverage |

## Prerequisites

- Python 3.6+
- `dotnet-coverage` global tool:
  ```bash
  dotnet tool install -g dotnet-coverage
  ```

## Usage Examples

### Collect coverage and get a summary

```
> Collect coverage for my solution and give me a summary

Claude will run:
  dotnet-coverage collect "dotnet test MySolution.sln" -f xml -o coverage.xml
  python3 scripts/coverage_report.py coverage.xml --mode summary
```

### Find the biggest coverage gaps

```
> Show me the top 20 least covered classes in the Gehtsoft.EF namespace

Claude will run:
  python3 scripts/coverage_report.py coverage.xml --mode gaps --top 20 --group-by type --namespace Gehtsoft.EF
```

### See what a specific test covers

```
> What code does the DeleteSuccess test cover?

Claude will run:
  dotnet-coverage collect "dotnet test MySolution.sln --filter FullyQualifiedName~DeleteSuccess" -f xml -o test_single.xml
  python3 scripts/find_test_coverage.py --full coverage.xml --test test_single.xml
```

### Create a coverage improvement plan

```
> Create a plan to get coverage to 80%, focus on the SqlDb module

Claude will run:
  python3 scripts/coverage_plan.py coverage.xml --target-coverage 80 --module SqlDb
Then write a coverage_plan.md report and discuss the top gaps interactively.
```

### Convert Visual Studio coverage

```
> I have a .coverage file from Visual Studio, analyze it

Claude will run:
  dotnet-coverage merge --output coverage.xml my_results.coverage -f xml
  python3 scripts/coverage_report.py coverage.xml --mode summary
```

## Filtering

By default the scripts:
- **Exclude test assemblies** (`*.Test.dll`, `*.Tests.dll`) — these are the tests, not the code under test
- **Exclude mechanical methods** — property accessors, constructors, `Dispose`, `ToString`, `GetHashCode`, `Equals`, operator overloads, and compiler-generated types (async state machines, closures, record members)
- Pass `--include-mechanical` or `--include-tests` to override

Coverage collection often instruments third-party libraries. Use `--module` or `--namespace` to scope analysis to your project code.

## Scenario-Based Analysis

The skill is designed to present coverage gaps in terms of user-facing behavior, not just code metrics:

- Gaps are grouped by functional area, not listed method-by-method
- Each gap area includes an explanation of what behavior is at risk
- Test suggestions are scenario-based: "Test that filtering orders by date range returns correct results" rather than "Write a test for ParseWhereClause"
- Business logic is prioritized over infrastructure plumbing

## Script Reference

All scripts accept `--help` for full option details. Common options:

```
--module <name>           Filter to modules containing this string
--namespace <name>        Filter to namespaces containing this string
--include-mechanical      Include getters/setters/ctors/etc
--include-tests           Include test assembly modules
```

### coverage_report.py

```
python3 scripts/coverage_report.py <xml> --mode {summary|gaps} [options]

Summary mode:  --mode summary
Gap mode:      --mode gaps --top 20 --group-by {function|type|namespace|module}
```

### coverage_plan.py

```
python3 scripts/coverage_plan.py <xml> [options]

--target-coverage N    Target line coverage % (default: 90)
--max-areas N          Max functional areas to report (default: 10)
```

### find_test_coverage.py

```
python3 scripts/find_test_coverage.py --full <full.xml> --test <test.xml>
```

### parse_coverage.py

```
python3 scripts/parse_coverage.py <xml> [options]

--min-uncovered-lines N    Only include functions with at least N uncovered lines
```

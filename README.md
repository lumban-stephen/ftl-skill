# FTL Skill

FTL is a reusable coding-agent workflow: **Fix the problem, Test the solution with its surrounding flow, then Loop until everything works together.**

## What it enforces

1. Reproduce the problem and trace the relevant process end to end.
2. Fix the root cause with the smallest safe change.
3. Add or update regression coverage.
4. Run focused, unit, integration, surrounding-flow, and applicable project checks.
5. Diagnose failures and repeat the loop until all relevant checks pass together.
6. Report the validation evidence and any remaining risk honestly.

FTL follows the repository's existing architecture, style, security rules, and test conventions. It does not treat mocked unit coverage as an integration test or claim that unrun checks passed.

## Install in Pi

```bash
git clone https://github.com/lumban-stephen/ftl-skill.git ~/.pi/agent/skills/ftl
```

Pi discovers skills at startup, so start a new session after installation.

## Use

Invoke it directly:

```text
/skill:ftl
```

You can also ask Pi to use FTL while fixing a bug, regression, failing test, or integration problem.

## Contents

- [`SKILL.md`](SKILL.md) — Agent Skills-compatible instructions and trigger metadata.

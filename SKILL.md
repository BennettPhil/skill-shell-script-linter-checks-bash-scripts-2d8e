---
name: shell-script-linter-checks-bash-scripts-2d8e
description: A shell script linter that checks bash scripts for common mistakes, security issues, and style violations....
version: 0.1.0
license: Apache-2.0
---

# shell-script-linter-checks-bash-scripts-2d8e

## Purpose

Use this skill to implement and operate: A shell script linter that checks bash scripts for common mistakes, security issues, and style violations. Provide actionable fix suggestions for each issue found..

## Instructions

1. Run `./scripts/run.sh --help` to inspect supported inputs.
2. Run `./scripts/run.sh "<target>"` to generate an execution plan and recommended checks.
3. Review the emitted checklist and adapt it for your repository or environment.

## Inputs

- A target name or path as the main argument.
- Optional `--context` text to provide extra constraints.

## Outputs

- A structured checklist printed to stdout.
- Exit code `0` on success and non-zero on invalid usage.

## Constraints

- This starter implementation is intentionally minimal.
- Tailor the generated checklist before using it in production workflows.

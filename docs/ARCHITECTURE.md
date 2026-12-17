# Architecture

## Overview

Default community health files for repositories owned by [@kernelkoi](https://github.com/kernelkoi).

## Stack

- Primary: generic
- Detected: none detected

## Directory Layout

```text
.github/
├── ISSUE_TEMPLATE/
│   ├── bug_report.yml
│   ├── config.yml
│   ├── feature_request.yml
│   └── question.yml
├── PULL_REQUEST_TEMPLATE.md
└── VULNERABILITY_REPORT.yml
docs/ARCHITECTURE.md
.gitignore
AGENTS.md
CHANGELOG.md
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
SUPPORT.md
```

## Key Files

- `README.md`: explains the repository's role as default community health files
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`: account-wide default documents
- `.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md`: default issue and PR templates
- `.github/VULNERABILITY_REPORT.yml`: default private vulnerability report form

## Data Flow / Runtime

This repository contains no executable code. GitHub automatically applies these default community health files to repositories under `@kernelkoi` that do not provide their own file of the same type. Files in `.github/` take precedence over the repository root and `docs/`; issue templates are applied all-or-nothing. `LICENSE` is not inherited and must be committed to each repository separately.

## Development Commands

- No build/test commands; changes are documentation and template files reviewed by maintainers.

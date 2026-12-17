# Contributing

Thanks for taking the time to contribute. These guidelines apply to every repository in this account unless that repository provides its own `CONTRIBUTING.md`.

## Before you start

- **Bugs and small fixes** (typos, documentation, obvious defects): open a pull request directly, or an issue if you are unsure about the cause.
- **Features and larger changes**: open an issue first so the approach can be agreed on before you invest time. Issue templates are provided when you create an issue.
- **Security issues**: do not open a public issue. Follow [SECURITY.md](SECURITY.md).
- **Questions and usage help**: see [SUPPORT.md](SUPPORT.md).

## Pull requests

1. Fork the repository and create a topic branch from the default branch, for example `fix/...` or `feat/...`.
2. Keep the change focused: one logical change per pull request, with no unrelated reformatting.
3. Follow the conventions already used in the project (formatting, linting, tests, commit style). Project-specific rules take precedence over this file.
4. Add or update tests and documentation when behavior changes.
5. Make sure the project's tests and checks pass locally.
6. Fill in the pull request template: what changed, why, and how it was verified.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/) where practical:

```text
<type>(<optional scope>): <summary>
```

Common types: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`. Write the summary in the imperative mood and keep the subject line short.

## AI-assisted contributions

AI-assisted work is welcome under the same standards as any other contribution:

- **You own the change.** Review every line before submitting and be able to explain what it does and why.
- **Test for real.** Run the project's tests and checks yourself, and report what actually ran, including skipped or failing checks. Do not claim a check passed without running it.
- **No unreviewed bulk output.** Keep pull requests focused, and do not file AI-generated issues or pull requests that have not been checked against the codebase.
- **Protect privacy.** Do not paste credentials, tokens, private data, or other people's personal information into AI tools, commits, issues, or logs.
- **Check security and licensing.** Review generated code and dependencies for vulnerabilities, unwanted telemetry or network calls, and license compatibility.
- **Same review process.** Maintainers review AI-assisted contributions like any other; generated code gets no shortcuts.

## Licensing of contributions

Unless a repository states otherwise, contributions are accepted under the license of that repository.

# kernelkoi/.github

Default community health files for repositories owned by [@kernelkoi](https://github.com/kernelkoi).

GitHub automatically uses the files in this repository for any repository under this account that does not provide its own file of the same type. The rules are defined in GitHub's documentation: [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

## Contents

| File | Purpose |
| --- | --- |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to propose changes, write commit messages, open pull requests, and use AI assistance responsibly |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Community expectations, based on Contributor Covenant 2.1, with reporting channels |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability privately |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask questions and report problems |
| [`.github/VULNERABILITY_REPORT.yml`](.github/VULNERABILITY_REPORT.yml) | Default private vulnerability report form (used when private vulnerability reporting is enabled) |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Bug report, feature request, and general question forms, plus the issue template configuration |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | Default pull request description |

## How inheritance works

- These defaults apply to every repository owned by this account, **public or private**, that does not define its own version of a file.
- A repository overrides a default by adding its own file. When a file may live in several places, GitHub checks `.github/`, then the repository root, then `docs/`.
- Issue templates are **all-or-nothing**: if a repository has any file in its own `.github/ISSUE_TEMPLATE/` folder (including `config.yml`), none of the defaults here are used for that repository.
- `VULNERABILITY_REPORT.yml` only takes effect where private vulnerability reporting is enabled on the repository; that setting is per repository and is not enabled by this file.
- Default files are not cloned, packaged, or shown in a project's file browser or Git history. Anything that must travel with the code — most importantly `LICENSE` — has to be committed to each repository. GitHub does not support a default license.
- The issue forms here intentionally set no labels, because a label set by a template must already exist in every repository that uses it.

## Intentionally not included

- **`FUNDING.yml`**: there are no sponsorship channels to declare. Add it here if that changes.
- **`LICENSE`**: licenses are not inheritable and must be chosen per project.
- **`ACCESSIBILITY.md`**: most projects here are CLI tools or libraries without a user interface, so an account-wide accessibility statement would be boilerplate. UI projects should add their own `ACCESSIBILITY.md`.
- **Language- or stack-specific content**: project README, `.gitignore`, CI, tests, `AGENTS.md`, and setup instructions belong to each repository (or to project scaffolding tools).

## Maintenance

Edit files here directly on `main`; changes take effect for every inheriting repository once pushed. Keep the content short, generic, and accurate. Do not add contact details, response-time promises, or policies that cannot be honored.

## 中文说明

本仓库是 `@kernelkoi` 账号的公共社区规范仓库。GitHub 会自动把这里的文件用于账号下所有未自带同名文件的仓库，公开仓库和私有仓库均适用。

- 需要覆盖某项规范时，项目只需在自己的仓库中放入同名文件；同名文件优先取项目自身的版本。
- Issue 模板为整体覆盖：项目只要有自己的 `.github/ISSUE_TEMPLATE/` 目录（含 `config.yml`），就不会使用这里的默认模板。
- `.github/VULNERABILITY_REPORT.yml` 是私有漏洞报告表单，仅在目标仓库启用了 Private vulnerability reporting 时生效；该开关按仓库单独设置，本仓库无法代为开启。
- 许可证不能继承，必须由每个项目自行添加；目前没有赞助渠道，因此未创建 `FUNDING.yml`。
- 未提供账号级 `ACCESSIBILITY.md`：本账号项目以命令行工具和库为主，带界面的项目应在各自仓库中单独编写。
- 各项目的 README、`.gitignore`、CI、测试、`AGENTS.md` 等由项目自己维护，不在本仓库范围内。

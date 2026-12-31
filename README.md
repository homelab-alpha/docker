<!-- markdownlint-disable MD041 -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/branding/logo_dark.svg" />
    <img src=".github/branding/logo_light.svg" alt="docker" height="100" />
  </picture>
</p>

[![Super Linter](https://github.com/homelab-alpha/docker/raw/badges/super_linter.svg)](https://github.com/homelab-alpha/docker/actions/workflows/lint_repository.yml)
[![CodeQL](https://github.com/homelab-alpha/docker/raw/badges/codeql.svg)](https://github.com/homelab-alpha/docker/actions/workflows/codeql.yml)
[![Last commit](https://github.com/homelab-alpha/docker/raw/badges/last_commit.svg)](https://github.com/homelab-alpha/docker/commits/main/)
[![Repo size](https://github.com/homelab-alpha/docker/raw/badges/repo_size.svg)](https://github.com/homelab-alpha/docker/tree/main)
[![Changelog: Keep a Changelog 1.1.0](https://github.com/homelab-alpha/docker/raw/badges/changelog.svg)](https://github.com/homelab-alpha/docker/blob/main/CHANGELOG.md)
[![Contributor Covenant: 3.0](https://github.com/homelab-alpha/docker/raw/badges/contributor_covenant.svg)](https://github.com/homelab-alpha/docker/blob/main/CODE_OF_CONDUCT.md)
[![Conventional Commits: 1.0.0](https://github.com/homelab-alpha/docker/raw/badges/conventional_commits.svg)](https://conventionalcommits.org)
[![Semantic Versioning: 2.0.0](https://github.com/homelab-alpha/docker/raw/badges/semver.svg)](https://semver.org/spec/v2.0.0.html)
[![License](https://github.com/homelab-alpha/docker/raw/badges/license.svg)](https://github.com/homelab-alpha/docker/blob/main/LICENSE)

# Docker

Docker Compose stacks, network guides, and an image template for a self-hosted
homelab.

<details>
  <summary>Table of Contents (click to expand)</summary>
  <p>

1. [Docker](#docker)
   1. [Description](#description)
   2. [Features](#features)
      1. [Stacks](#stacks)
   3. [Project Status](#project-status)
   4. [Getting Started](#getting-started)
      1. [Requirements](#requirements)
      2. [Installation](#installation)
   5. [Development](#development)
   6. [Project Structure](#project-structure)
   7. [CI/CD and Automation](#cicd-and-automation)
      1. [Workflows](#workflows)
      2. [Linting](#linting)
      3. [Dependency Management](#dependency-management)
   8. [Policies and Standards](#policies-and-standards)
   9. [Working with Claude](#working-with-claude)
   10. [Known Issues](#known-issues)
       1. [Currently Being Addressed](#currently-being-addressed)
   11. [Contributing](#contributing)
   12. [Support](#support)
   13. [Accessibility](#accessibility)
   14. [Security](#security)
   15. [Roadmap](#roadmap)
   16. [License](#license)

  </p>
</details>

## Description

**docker** is a collection of Docker Compose stacks for a self-hosted homelab,
together with guides for Docker networks and a template for building your own
container image. It helps you package, distribute, and manage containerized
applications.

More documentation is on the
[Homelab-Alpha documentation site](https://homelab-alpha.nl/docker/).

## Features

- **28 Docker Compose stacks** in `compose-files/`, each in its own directory
  with a `compose.yml`, a `README.md` with a quick start, and its environment
  files.
- **Network guides** — Setup guides for `bridge`, `ipvlan`, and `macvlan` Docker
  networks in `docker-network-configurations/`.
- **Image template** — A simple Node.js and Express web server in a Docker
  container, as a starting point for your own image, in `image-template/`.

### Stacks

`adguard-home`, `cloudbeaver`, `dockge`, `dozzle`, `freshrss`, `haproxy`,
`harborguard`, `immich`, `it-tools`, `jellyfin`, `mariadb`, `mini-qr`,
`netboot`, `netdata`, `nginx-proxy-manager`, `openspeedtest`, `pi-hole`, `plex`,
`portainer`, `portainer-edge-agent`, `postgresql`, `speedtest-tracker`,
`speedtest-tracker-beta`, `unifi-network-application`, `uptime-kuma`,
`uptime-kuma-beta`, `watchtower`, `xen-orchestra`

## Project Status

> [!NOTE]
>
> **Status:** Maintained
>
> The repository is maintained and updated through pull requests and automated
> dependency updates. Planned work is listed in [ROADMAP.md](./ROADMAP.md).

## Getting Started

### Requirements

Docker with the Docker Compose plugin, version 2.24.0 or later. The Compose
files follow the [Compose Specification](https://compose-spec.io) and list both
environment files with `required: false`, so Compose loads the one that exists:
`.env` for the Docker Compose CLI, `stack.env` for Portainer. Each file sets its
project name with a top-level `name:`.

### Installation

Copy the directory of a stack, review the values in its environment files
(`.env` and `stack.env`), and start it:

```bash
git clone https://github.com/homelab-alpha/docker.git
cd docker/compose-files/<stack>
docker compose up -d
```

> [!IMPORTANT]
>
> Change the passwords and secrets in the environment files before you start a
> stack.

## Development

Set up the dev tooling on any computer. It needs Node.js 26 (see `engines` in
`package.json`); on Linux, the official binaries also need libatomic, which some
distributions install separately:

```bash
git clone https://github.com/homelab-alpha/docker.git
cd docker
npm ci
npm run lint
```

Linting has two parts. Every pull request runs `npm run lint` (Prettier,
textlint terminology, and merge conflict markers on the changed files), which
you can also run locally. `npm run lint:fix` repairs formatting and terminology
for you. Every push to `main` runs the full Super Linter, which you can run
locally with Docker:

```bash
docker run --rm -e RUN_LOCAL=true -e USE_FIND_ALGORITHM=true \
  -e VALIDATE_ALL_CODEBASE=true --env-file .github/super_linter.env \
  -v "$PWD":/tmp/lint ghcr.io/super-linter/super-linter:v9.0.0
```

For quick formatting of a single file, `npx prettier --write <file>` uses the
same `.prettierrc`.

## Project Structure

```treeview
docker/
├── .claude/                                    # Claude Code project settings
│   └── settings.json                           # Shared permissions for Claude Code
├── .github/                                    # GitHub-specific configuration and automation
│   ├── DISCUSSION_TEMPLATE/                    # GitHub Discussions templates
│   │   ├── announcements.yml                   # Template for announcements
│   │   ├── feature-request.yml                 # Template for feature requests
│   │   ├── feedback.yml                        # Template for feedback
│   │   ├── help-support.yml                    # Template for help and support
│   │   └── q-a.yml                             # Template for Q&A
│   ├── ISSUE_TEMPLATE/                         # GitHub issue templates
│   │   ├── accessibility_report.yml            # Template for accessibility barriers
│   │   ├── bug_report.yml                      # Template for bug reports
│   │   ├── config.yml                          # Issue template configuration
│   │   ├── i18n_issue.yml                      # Template for translation & localization
│   │   └── security_report.yml                 # Template for security issues
│   ├── branding/                               # Brand guide, logo, icons, and social preview
│   │   ├── brand_guide.md                      # Brand guide
│   │   ├── favicon.svg                         # Favicon
│   │   ├── icon_dark.svg                       # App icon (dark tile)
│   │   ├── icon_light.svg                      # App icon (light tile)
│   │   ├── logo_dark.svg                       # Logo (dark backgrounds)
│   │   ├── logo_light.svg                      # Logo (light backgrounds)
│   │   ├── logo_tagline_dark.svg               # Logo with slogan (dark)
│   │   ├── logo_tagline_light.svg              # Logo with slogan (light)
│   │   ├── mark_dark.svg                       # Mark (dark backgrounds)
│   │   ├── mark_light.svg                      # Mark (light backgrounds)
│   │   ├── social_preview.png                  # GitHub social preview (1280x640)
│   │   └── social_preview.svg                  # Source of the social preview
│   ├── docs/                                   # Repository style guide (not project docs)
│   │   ├── code_style_and_standards_guides.md  # Coding standards and style guidelines
│   │   ├── conventional_commits_cheatsheet.md  # Quick reference for commit messages
│   │   └── conventional_commits_flowchart.svg  # Flowchart to choose the commit type
│   ├── linters/                                # Configuration files for Super Linter
│   │   ├── .checkov.yaml                       # Infrastructure-as-code security rules
│   │   ├── .gitleaks.toml                      # Gitleaks secret scanning configuration
│   │   ├── .markdown-lint.yml                  # Markdown linting rules
│   │   ├── .powershell-psscriptanalyzer.psd1   # PowerShell static analysis rules
│   │   ├── .textlintrc                         # Terminology linting rules (textlint)
│   │   ├── .yaml-lint.yml                      # YAML linting rules
│   │   ├── actionlint.yml                      # GitHub Actions workflow linting rules
│   │   └── zizmor.yml                          # GitHub Actions workflow security rules
│   ├── policies/                               # Internal policies and documentation
│   │   ├── ai_contribution_policy.md           # AI contribution policy (ENG-AI-001)
│   │   ├── github_actions.md                   # Workflow standards (ENG-CI-001)
│   │   ├── labels.md                           # Label color strategy and rules
│   │   ├── logs.md                             # Logging policies and practices
│   │   ├── review_process.md                   # Code review process
│   │   ├── security.md                         # Security policy
│   │   └── tests.md                            # Testing policy
│   ├── scripts/                                # Repository tooling (not project code)
│   │   ├── announcement_body.py                # Builds a release announcement from the form
│   │   ├── copyright_year.py                   # Sets the copyright year of the holder to this year
│   │   ├── generate_badges.py                  # Renders the README badges as SVG files
│   │   ├── lint.sh                             # Local lint (Prettier, textlint, conflict markers)
│   │   ├── pull_request_body.py                # Builds a pull request description from the template
│   │   ├── setup_signing.sh                    # Configures API or GPG signing for Git operations
│   │   └── verify_signatures.sh                # Verifies commit and tag signatures
│   ├── workflows/                              # GitHub Actions workflows
│   │   ├── badges.yml                          # Self-hosted README badges
│   │   ├── cleanup_actions.yml                 # Cache and run cleanup
│   │   ├── codeql.yml                          # CodeQL security analysis
│   │   ├── contributors.yml                    # Contributors list generator
│   │   ├── copyright_year.yml                  # Yearly copyright year update
│   │   ├── dependency_review.yml               # Dependency review
│   │   ├── issues.yml                          # Issue automation
│   │   ├── lint_pull_request.yml               # npm linting for pull requests
│   │   ├── lint_repository.yml                 # Super Linter
│   │   ├── manage_workflows.yml                # Switches the other workflows on or off
│   │   ├── merge_conflicts.yml                 # Merge conflict detection
│   │   ├── milestone_manager.yml               # Milestone automation
│   │   ├── pull_request.yml                    # Pull request automation
│   │   ├── release_manager.yml                 # Release automation
│   │   ├── signing_test.yml                    # Test API-based commit and tag signing
│   │   ├── stale_issues_and_pull_requests.yml  # Stale issue management
│   │   ├── sync_labels.yml                     # Label synchronization
│   │   ├── unreproducible_issues.yml           # Unreproducible issue management
│   │   ├── update_changelog.yml                # Changelog entry for merged pull requests
│   │   └── validate_compose_files.yml          # Compose Specification check for pull requests
│   ├── CODEOWNERS                              # Code ownership definitions
│   ├── labels.yml                              # Repository label definitions
│   ├── pull_request_template.md                # Pull request template
│   ├── renovate.json                           # Renovate dependency automation
│   └── super_linter.env                        # Super Linter environment configuration
├── compose-files/                              # 28 Docker Compose stacks
├── docker-network-configurations/              # Docker network setup guides
│   ├── bridge_network_setup.md                 # Create a bridge network, and the IP plan
│   ├── choosing_a_network_driver.md            # Compare bridge, ipvlan, and macvlan
│   ├── ipvlan_network_setup.md                 # Create an ipvlan network
│   └── macvlan_network_setup.md                # Create a macvlan network
├── image-template/                             # Template for a Node.js container image
│   ├── app.js                                  # Express web server
│   ├── compose.yml                             # Compose file for the template
│   ├── Dockerfile                              # Image build instructions
│   ├── package.json                            # Node.js dependencies of the template
│   └── README.md                               # Usage of the template
├── .editorconfig                               # Editor settings (indent, line endings)
├── .gitignore                                  # Git ignore rules
├── .gitleaksignore                             # Gitleaks secret scanning allowlist
├── .npmrc                                      # npm supply-chain hardening
├── .pre-commit-config.yaml                     # Local pre-commit hooks (yamllint, markdownlint)
├── .prettierignore                             # Files excluded from Prettier formatting
├── .prettierrc                                 # Prettier configuration file
├── ACCESSIBILITY.md                            # Accessibility statement
├── CHANGELOG.md                                # Project change history
├── CLAUDE.md                                   # Project rules for Claude Code
├── CODE_OF_CONDUCT.md                          # Contributor Covenant Code of Conduct
├── CONTRIBUTING.md                             # Contribution guidelines
├── CONTRIBUTORS.md                             # Auto-generated contributors list
├── GOVERNANCE.md                               # Project governance model
├── LICENSE                                     # Creative Commons BY-NC-SA 4.0 license
├── MAINTAINERS.md                              # Project maintainer list and process
├── NOTICE                                      # Attribution and license notice
├── package-lock.json                           # Locked versions of the dev tooling
├── package.json                                # Dev tooling (Prettier, textlint) and lint scripts
├── README.md                                   # Primary repository documentation
├── ROADMAP.md                                  # Planned features and milestones
├── SECURITY.md                                 # Security policy and reporting guidelines
├── SUPPORT.md                                  # Support channels and response times
└── TERMS_OF_SERVICE.md                         # Terms of service
```

## CI/CD and Automation

The repository includes a set of GitHub Actions workflows that run automatically
on push, pull request, and scheduled triggers.

### Workflows

| Workflow                             | Trigger                                | Purpose                                                                  |
| :----------------------------------- | :------------------------------------- | :----------------------------------------------------------------------- |
| `badges.yml`                         | Workflow run, daily, manual            | Renders the README badges to the `badges` branch                         |
| `cleanup_actions.yml`                | Weekly schedule, manual                | Cleans up old workflow runs and Actions caches                           |
| `codeql.yml`                         | Push, PR, weekly, manual               | CodeQL static analysis for security vulnerabilities                      |
| `contributors.yml`                   | Push to `main`, manual                 | Auto-generates `CONTRIBUTORS.md`                                         |
| `copyright_year.yml`                 | Yearly (1 January), manual             | Sets the copyright year of the holder to the current year                |
| `dependency_review.yml`              | PR, manual                             | Reviews dependency changes for known vulnerabilities                     |
| `issues.yml`                         | Issue events, manual                   | Automates issue labeling and triage                                      |
| `lint_pull_request.yml`              | PR, weekly, manual                     | Runs `npm audit`, and `npm run lint` on the changed files                |
| `lint_repository.yml`                | Push to `main`, manual                 | Runs Super Linter across the codebase                                    |
| `manage_workflows.yml`               | Manual                                 | Switches the other workflows on or off, one checkbox each                |
| `merge_conflicts.yml`                | Push, PR                               | Detects merge conflicts in open pull requests                            |
| `milestone_manager.yml`              | Manual                                 | Automates milestone creation and lifecycle                               |
| `pull_request.yml`                   | PR events, reviews, manual             | Pull request automation and validation                                   |
| `release_manager.yml`                | Manual                                 | Automates GitHub Releases                                                |
| `signing_test.yml`                   | Manual                                 | Tests API-based commit and tag signing                                   |
| `stale_issues_and_pull_requests.yml` | Daily schedule, manual                 | Marks and closes stale issues and pull requests                          |
| `sync_labels.yml`                    | Push, manual                           | Synchronizes repository labels from `.github/labels.yml`                 |
| `unreproducible_issues.yml`          | Issue events, comments, weekly, manual | Manages issues that cannot be reproduced                                 |
| `update_changelog.yml`               | Every 8 hours, manual                  | Adds an entry to `CHANGELOG.md` for merged pull requests, except of bots |
| `validate_compose_files.yml`         | PR, manual                             | Checks every Compose file with `docker compose config`                   |

All workflows follow the standards documented in
[`.github/policies/github_actions.md`](./.github/policies/github_actions.md),
including actions pinned to a commit SHA, concurrency controls, timeout limits,
and structured job summaries.

The README badges are not fetched from a third-party service. `badges.yml`
renders them with `.github/scripts/generate_badges.py` (Python standard library
only) and publishes the SVG files to the `badges` branch, which the README links
to through `github.com/<owner>/<repo>/raw/badges/`, which also works in a
private repository for signed-in viewers with access. The Super Linter and
CodeQL badges show the latest finished run on the default branch: passing or
failing. A workflow that exists but is turned off shows disabled. A workflow
that does not exist gets an empty badge, a transparent image, so the README
shows nothing and no broken image. Remove its badge line from this README when
you no longer need it. A cancelled or skipped run is ignored, and a workflow
without a finished run shows unknown. The workflow does not start on a push: it
starts when Lint Repository or CodeQL finishes, whatever the result (the
`workflow_run` trigger lists their names, so update it when you rename them),
and once a day. It creates the branch on its first run. The badges follow the
colors in [`.github/branding/brand_guide.md`](./.github/branding/brand_guide.md)
and switch to a dark variant with the system theme.

### Linting

Pull requests are linted with `npm run lint` (`.github/scripts/lint.sh`), which
uses Prettier, textlint, and a merge conflict marker check with the
configuration files below. Pushes to `main` run
[Super Linter](https://github.com/super-linter/super-linter), configured through
`.github/super_linter.env`. The following linters are enabled: Bash, Bash Exec,
Checkov, ENV, GitHub Actions (actionlint and zizmor), Gitleaks, Git merge
conflict markers, JSON (Prettier), Markdown (Prettier), Natural Language
(textlint), Pre-commit, Renovate, and YAML (Prettier).

Super Linter reads its configuration files from `.github/linters/`: the rules
for Checkov, Gitleaks, textlint, actionlint, zizmor, and PowerShell. The same
folder holds the rules for markdownlint and yamllint, which only the local
pre-commit hooks use.

### Dependency Management

Dependency updates are managed by [Renovate](https://github.com/apps/renovate).
The configuration in `.github/renovate.json` pins GitHub Actions to commit SHAs
and npm packages to exact versions, pins container images and pre-commit hooks
to digests or commit SHAs, opens a pull request for the newest release that is
at least 3 days old, and prioritizes security updates. Renovate groups updates
by kind, and all non-major npm updates arrive in one pull request, as do all
non-major Docker Compose image updates. Nothing is automerged; a maintainer
reviews every update. Pull Request Automation does not put the pull requests of
Renovate back to draft. Renovate also keeps a dependency dashboard issue. Every
Monday morning, it refreshes the lockfile, which also updates the indirect
dependencies.

## Policies and Standards

The repository includes internal policies that define how the project operates.
These are documented in `.github/policies/` and in root-level files:

| Document                                                                                               | Purpose                                              |
| :----------------------------------------------------------------------------------------------------- | :--------------------------------------------------- |
| [`.github/policies/ai_contribution_policy.md`](./.github/policies/ai_contribution_policy.md)           | Rules for AI-assisted contributions and code agents  |
| [`.github/policies/github_actions.md`](./.github/policies/github_actions.md)                           | Workflow structure, security, and logging standards  |
| [`.github/policies/labels.md`](./.github/policies/labels.md)                                           | Label naming, color strategy, and usage rules        |
| [`.github/policies/logs.md`](./.github/policies/logs.md)                                               | Logging conventions for workflows and scripts        |
| [`.github/policies/review_process.md`](./.github/policies/review_process.md)                           | Code review stages, criteria, and merge strategy     |
| [`.github/policies/security.md`](./.github/policies/security.md)                                       | Security scanning and vulnerability management       |
| [`.github/policies/tests.md`](./.github/policies/tests.md)                                             | Testing standards, structure, and conventions        |
| [`.github/docs/code_style_and_standards_guides.md`](./.github/docs/code_style_and_standards_guides.md) | Coding style guidelines and Prettier configuration   |
| [`.github/docs/conventional_commits_cheatsheet.md`](./.github/docs/conventional_commits_cheatsheet.md) | Quick reference for commit messages and PR titles    |
| [`GOVERNANCE.md`](./GOVERNANCE.md)                                                                     | Project governance model and decision-making process |
| [`MAINTAINERS.md`](./MAINTAINERS.md)                                                                   | Maintainer roles, responsibilities, and current list |
| [`TERMS_OF_SERVICE.md`](./TERMS_OF_SERVICE.md)                                                         | Terms of use for the repository                      |

## Working with Claude

Project rules and conventions for Claude Code live in
[`CLAUDE.md`](./CLAUDE.md). The shared settings are in
[`.claude/settings.json`](./.claude/settings.json). The code style guide is in
[`.github/docs/code_style_and_standards_guides.md`](./.github/docs/code_style_and_standards_guides.md),
so a session on any computer follows the same rules.

## Known Issues

The maintainers strive to provide a seamless experience. Below are any known
bugs, limitations, or issues you might encounter. This section is updated
regularly.

### Currently Being Addressed

No known issues at this time.

If you discover a bug or experience an issue not listed here, please
[open an issue on GitHub](https://github.com/homelab-alpha/docker/issues/new/choose).

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) for
contribution guidelines, branch naming conventions, commit message format, and
the review process. AI-assisted contributions follow
[ai_contribution_policy.md](./.github/policies/ai_contribution_policy.md).

## Support

For setup questions, troubleshooting, and general help, see
[SUPPORT.md](./SUPPORT.md).

## Accessibility

Our accessibility goals, the known limitations, and how to report a barrier are
described in [ACCESSIBILITY.md](./ACCESSIBILITY.md).

## Security

To report a security vulnerability, please follow the process described in
[SECURITY.md](./SECURITY.md). Do **not** report security issues via public
GitHub issues or discussions.

## Roadmap

Planned features, milestones, and the long-term direction of the project are
documented in [ROADMAP.md](./ROADMAP.md).

## License

This project is licensed under the **Creative Commons
Attribution-NonCommercial-ShareAlike 4.0 International License** (CC BY-NC-SA
4.0). See the [LICENSE](./LICENSE) and [NOTICE](./NOTICE) files for the full
license text and attribution requirements.

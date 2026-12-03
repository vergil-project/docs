# Vergil

**Vergil** is a fleet-management and repository-governance system: a Python
toolchain (`vergil-tooling`), a Claude Code behavioral plugin, reusable CI/CD
actions, and isolated container/VM environments — all coordinated by a two-tier
**epic / task** planning model.

This site is the project's home: what Vergil is, where each part of it is
documented, and where to start. Every section below is reachable from this
page.

## Logbook

The **[Logbook](logbook/index.md)** is the written record of the management
cadence: a dated review at the start and end of each day, and at each week,
month, quarter and year boundary, run with `/vergil:hoshin`.

- [Daily](logbook/daily/index.md), [weekly](logbook/weekly/index.md),
  [monthly](logbook/monthly/index.md), [quarterly](logbook/quarterly/index.md)
  and [yearly](logbook/yearly/index.md): the entries at each level, newest
  first.
- [Hoshin](logbook/hoshin.md): the direction document, holding the fleet's
  vital few.
- [Fleet](logbook/fleet.md): the fleet roster, each org active or inactive.

## Management

**[Management](management/index.md)** is how work is organized and moved, from
a raw idea to a merged, closed change, across every repository and org.

- [Epics & tasks](management/epics-and-tasks.md): finite epics in `.github`,
  the single-PR tasks under them, and the per-repository ad-hoc epic.
- [Intake, planning & deferred](management/intake.md): the standing queues
  that catch raw input and hold it until it is ready.
- [Workflow](management/workflow.md): how an idea becomes an epic becomes
  shipped tasks.
- [Tools & skills](management/tools-and-skills.md): how the `vrg-*` commands
  and the skills fit together.
- [Hoshin kanri](management/hoshin-kanri.md): the management cadence behind
  the logbook.
- [Navigation standard](management/navigation-standard.md): the rules every
  Vergil docs site follows.
- [Roadmap](roadmap.md): generated from the open epics across the org, one view
  of every cross-cutting initiative.
- [Activity](activity/index.md): the by-date record of recently closed work
  across the whole org.

## Platform

**[Platform](platform/index.md)** describes what every Vergil repository builds,
tests and ships on.

- [Supported languages](platform/languages.md): Python, Go, Rust, C++ and
  **TypeScript**, each containerized and multi-version.
- [Continuous integration](platform/ci.md): the workflows that validate, build,
  release and govern the fleet.
- [Package repository](platform/packages.md): the signed apt and dnf
  repository that carries the released tools.

## Getting started

New here? Start with **[Getting started](getting-started.md)**.

## The repositories

| Repo | Delivers |
| --- | --- |
| [`vergil-tooling`](https://github.com/vergil-project/vergil-tooling) | the `vrg-*` Python CLIs, hooks, and the audit/reporting tools |
| [`vergil-claude-plugin`](https://github.com/vergil-project/vergil-claude-plugin) | Claude Code skills, hooks, agents, commands |
| [`vergil-actions`](https://github.com/vergil-project/vergil-actions) | reusable CI/CD workflows |
| [`vergil-containers`](https://github.com/vergil-project/vergil-containers) | dev / prod container images |
| [`vergil-vm`](https://github.com/vergil-project/vergil-vm) | isolated VM environments |
| [`vergil-python`](https://github.com/vergil-project/vergil-python) | the pinned CPython runtime, packaged as `.deb`/`.rpm` for the Python products |
| [`packages`](https://github.com/vergil-project/packages) | the signed apt/dnf [package repository](platform/packages.md) and `vergil-archive-keyring` |
| `vergil-fixture-{python,rust}-{lib,app}` | four test fixtures with no users ([`python-lib`](https://github.com/vergil-project/vergil-fixture-python-lib), [`python-app`](https://github.com/vergil-project/vergil-fixture-python-app), [`rust-lib`](https://github.com/vergil-project/vergil-fixture-rust-lib), [`rust-app`](https://github.com/vergil-project/vergil-fixture-rust-app)), driven through the full change → release → validate cycle by the `fixture-run` skill to validate released Vergil changes ([spec](https://github.com/vergil-project/.github/blob/develop/epics/1091-language-fixture-repos/spec.md)) |
| [`.github`](https://github.com/vergil-project/.github) | epics + org metadata |
| `docs` | this site |

Ubuntu 24.04 is the shared base platform of the containers, agent VMs and CI
runners. vergil-containers'
[OS usage](https://vergil-project.github.io/vergil-containers/latest/operations/os-usage/)
table lists every place an OS is chosen and why.

---

_The Roadmap and Activity pages are generated from GitHub issue/epic data — do
not edit them by hand._

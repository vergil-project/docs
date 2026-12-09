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

- [Architecture](platform/architecture.md): the picture of the fleet, from the
  engineer's host through the VM sandbox to the forge and CI.
- [Supported languages](platform/languages.md): Python, Go, Rust, C++ and
  **TypeScript**, each containerized and multi-version.
- [Continuous integration](platform/ci.md): the workflows that validate, build,
  release and govern the fleet.
- [Package repository](platform/packages.md): the signed apt and dnf
  repository that carries the released tools.

Ubuntu 24.04 is the shared base platform of the containers, agent VMs and CI
runners. vergil-containers'
[OS usage](https://vergil-project.github.io/vergil-containers/latest/operations/os-usage/)
table lists every place an OS is chosen and why.

## Repositories

**[Repositories](repositories.md)** lists every repository of the org: the
tools, containers, VM environments, fixtures and this site. Each repo with a
docs site links to that site, and every other repo links to its GitHub page.

## Getting started

New here? Start with **[Getting started](getting-started.md)**.

---

_The Roadmap and Activity pages are generated from GitHub issue/epic data — do
not edit them by hand._

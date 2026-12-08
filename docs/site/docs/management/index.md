# Management

Vergil's **Management** layer is how work is organized and moved — from a raw
idea to a merged, closed change — across every repository and org in the fleet.
It is one of several Vergil frameworks (alongside Security, Testing, and the
VM/identity and container layers); this one owns the *work itself*: what we are
doing, why, in what order, and how it gets done.

It is deliberately **two-directional**. Looking *down*, it lets you manage and
zoom into the smallest unit — a single task, one pull request. Looking *up*, it
lets you zoom out to the strategic view — every cross-cutting initiative in
flight, across the whole organization, in one place. The same model serves both,
and the point is to keep climbing: once you can manage tasks, you manage epics;
once you can manage epics, you manage how epics interrelate.

## Units of work and delivery

Two definitions do the load-bearing work here:

- **The unit of *work* is the task** — an issue that represents a single task,
  implemented by a single pull request and closed the moment that PR merges.
  This one-issue-to-one-PR discipline is exactly what makes the trailing end of
  the process — closing and roll-up — automatable.
- **The unit of *delivery* is the epic** — a collection of related tasks that
  together implement a larger, more complex body of functionality. You *deliver*
  epics; the tasks are the to-dos that implement them.

Historically the unit was the *issue*: have an idea, file an issue, go do it.
That broke down — a single issue was often complex enough to need many pull
requests, sometimes across repositories. Splitting work from delivery fixes it:
the task is small and mechanical, the epic is the meaningful whole.

## Three invariants

Everything in this layer follows from three rules:

1. **Every issue belongs to an epic.** An issue is either an epic (or one of
   the bookkeeping kinds: a per-quarter archive bucket, a release tracking
   issue) or it has an epic parent. There is no "unlinked" state — even a
   one-line idea is captured under the intake epic — and the parent *is* the
   issue's state: intake, planning, deferred, or ready to build.
2. **All epics live in the organization's `.github` repository** — one place to
   see every initiative in the org.
3. **Every other repository holds nothing but single-PR tasks** — each closed by
   exactly one pull request in that same repository.

The load-bearing principle behind the third rule is **task↔PR locality**: a task
lives in the repository whose pull request closes it. Cohesion between a task and
the change that completes it matters more than a pristine issue list. In practice
the `.github` list reads as "epics, and the issues linked under them" — you
filter by the `epic` label for the initiatives — and the items that live there
(queue items under the intake, planning and deferred epics, and the rare task whose PR
edits `.github` itself) are linked like everything else.

## The shape of the model

- **Epics & tasks** — finite epics (in `.github`), plus one perpetual **ad-hoc**
  epic per repository for the small, unplanned work that should never accrete
  into a larger initiative.
- **Intake, planning & deferred** — three standing queues that catch raw input
  the moment it occurs and hold it until it is ready: work flows **intake →
  planning → ready**, an evaluated item that cannot move yet waits in
  **deferred** with the conditions that will bring it back, and only ready work
  can be built, so nothing is lost before it is planned.
- **Workflow** — how an idea becomes an epic becomes shipped tasks: the
  `epic-create` orchestrator and a front-loaded design pipeline with human-gated
  review rounds that makes implementation near-bulletproof.
- **Tools & skills** — how the `vrg-*` commands and the skills fit together: what
  each does at the story level, and which are driven by a human versus an agent.
  The per-command reference lives in the repositories where the code does.
- **[Hoshin kanri](hoshin-kanri.md)** — the management cadence: reviews at the
  start and end of each day and at week, month, quarter and year boundaries,
  modelled on 方針管理 hōshin kanri and recorded in the
  [logbook](../logbook/index.md).
- [Operations review](operations-review.md) — the daily review of the fleet's
  operations epics: the failing and recovered ops issues that unattended jobs
  file, triaged and decided in one confirmation.
- **[Navigation standard](navigation-standard.md)** — the rules every Vergil
  docs site follows, so that each site's navigation reads the same way and
  every page is reachable from its home page.

One convention is worth stating up front, because it shapes the whole lifecycle:
an epic **opens** with a documentation task and does not **close** until you have
reviewed it, decided what comes next, and confirmed the docs reflect what
changed. Nothing is ever "done" without asking what comes next.

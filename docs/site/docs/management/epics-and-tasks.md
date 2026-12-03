# Epics & tasks

The model has exactly two artifacts — the **task** (the unit of work) and the
**epic** (the unit of delivery) — plus a family of perpetual **standing epics**
for the work that is not (or not yet) part of a plan.

## Tasks

A **task** is an issue that represents a single, self-contained change:

- It is implemented by **exactly one pull request**, in the repository where
  that PR lands (**task↔PR locality**).
- It is **born linked** to an epic — as is every issue: see
  [Every issue belongs to an epic](#every-issue-belongs-to-an-epic). On GitHub the link is a native
  *sub-issue*; on forges without sub-issues it degrades to a portable
  `Parent: <owner>/<repo>#<n>` line in the task body. Either way, the tooling
  speaks one vocabulary and never the underlying mechanism.
- It **closes when its PR merges**. A task with an epic parent links its PR with
  the `Closes` keyword, so the merge closes the task automatically; the one close
  keyword is `Closes` (`Fixes`/`Resolves` are banned to keep it unambiguous).

Because a task is exactly one PR, "done" is unambiguous: once the change is in
the trunk, the task is finished. Any later change is a *new* task, never a
reopening.

The tasks of one epic in one repository may share a **batch PR**: 2 to 20 of
them on one branch, each still its own commit and its own `Closes` line. A
batch is the unit of release. A **release group** is the set of tasks of one
epic that go out in one PR, and a PR that holds any member of a release group
holds every member, so release groups decide what must batch; a batch may also
carry other runnable tasks of the epic along. The 20 is a high safety ceiling
that refuses a runaway list, not a sizing guideline. The batch PR is
rebase-merged, not squashed, so each task keeps its own commit and changelog
entry on the trunk and still closes when the PR merges. A single-task PR is
squash-merged as before. The
[worktree convention](https://github.com/vergil-project/vergil-tooling/blob/develop/docs/specs/worktree-convention.md#batches)
names a batch's worktree and branch.

## Finite epics

A **finite epic** is a cross-cutting initiative with an end — a real project made
of related tasks, often spanning several repositories. It carries the `epic`
label and lives in the org's `.github`. Its spec and plan live beside it, at
`epics/<n>-<slug>/` in `.github`.

When **every** child task of a finite epic is closed, the epic **rolls up** — it
auto-closes. Roll-up is event-driven: an `on: issues.closed` Action fires the
check on every issue close, so an epic wraps itself up the moment its last task
lands, with no human bookkeeping.

## Ad-hoc epics

Not all work belongs to an initiative. The small, unplanned, standalone
things — fix a typo in a man page, bump a pin — would clutter the model if each
demanded its own epic. So every repository has exactly one **ad-hoc epic**:
`Epic (ad hoc): <repo>`, labelled `epic` + `ad-hoc`, and (like all epics) located
in `.github`. Its tasks live in the target repository, linked across.

An ad-hoc epic holds **standalone work only**: each of its tasks can be picked
up, merged and released on its own. A task owned by another epic or by a skill
never goes there. A task of another org's epic goes under that epic's
[proxy](#proxy-epics), and the `Logbook:` tasks that `/vergil:hoshin` files go
under the [hoshin epic](#standing-epics). No filing-time guard enforces this:
`vrg-epic-audit` reports an open ad-hoc task that looks misplaced (a
`Logbook:` title, or a body naming an epic in another org) for a human to rule
on, and a [trusted](#trusted-content) `Standalone-confirmed` comment on a task ruled standalone
stops the report.

`ad-hoc` is the **single** marker for this perpetual variant. An earlier
`standing` alias has been retired — removed from the code and the label
registry — so `ad-hoc` is the only form the model recognises.

An ad-hoc epic is **perpetual**: created once, never auto-closed, kept open even
when empty, and it holds only work that stands alone. The name does deliberate
work — "ad hoc" is the smell a serious
engineer drives toward zero. The long-term goal is for ad-hoc work to become the
rare exception as real work is increasingly shaped into finite, tidy,
self-closing epics.

As its children close they drain into per-quarter archive buckets, so the live
ad-hoc epic shows only work still in flight.

Ready ad-hoc tasks are worked with `epic-implement` in its `adhoc` mode, which
collects them across every ad-hoc epic with `vrg-queue adhoc` and proposes one
strategy for the human to confirm; see
[Working the ad-hoc tasks](workflow.md#working-the-ad-hoc-tasks).

## Standing epics

The ad-hoc epic is one of six **standing epics** — perpetual umbrellas that
are created once, reused, and never roll up:

| Standing epic | Holds |
| --- | --- |
| `Epic (ad hoc): <repo>` | ready one-off work for one repository |
| `Epic (intake): <name>` | captured, unreviewed items — and every orphan the sweep finds |
| `Epic (planning): <name>` | items waiting for (or undergoing) epic creation |
| `Epic (deferred): <name>` | evaluated items parked until their revival conditions are met |
| `Epic (hoshin): <org>` | the `Logbook:` tasks that `/vergil:hoshin` files and works |
| `Epic (operations): <org>` | the ops issues of the org's unattended jobs, each in its job's own repository |

There is one ad-hoc epic per repository. The intake, planning and deferred
epics come as a set per **queue home**: the org's `.github`, shared by every
repository in the org. They are the three queues that hold work before it is
ready to build — see [Intake, planning & deferred](intake.md).

There is one **hoshin epic** per org, labelled `epic` + `hoshin`. It is always
homed in `<org>/.github`. It is not a queue: its tasks are ready to build, but
only `/vergil:hoshin` (the [hoshin kanri](hoshin-kanri.md) review cadence) files
and works them, so no queue review or ad-hoc run picks them up, and no intake
route moves an item into it. Its closed children drain into per-quarter
archives like the other standing epics'.

There is one **operations epic** per org, labelled `epic` + `operations`
(and the `epic-management` [category label](#epic-categories)). It is always
homed in `<org>/.github`. It is not a queue either: it holds one open **ops
issue** per failing unattended job and repository. Each ops issue is filed
in the repository its job ran in and linked under the org's operations epic
as a sub-issue: a failing `branch-sweep` run in `<org>/widget` is filed in
`<org>/widget` as `ops: widget / branch-sweep failing`. An ops issue is never
closed automatically: a person closes it by hand once the problem is dealt
with, and the daily sweep's drift close never closes one that a merged PR
names. It is not PR-workable: `vrg-pr-workflow report-ready` and
`vrg-submit-pr` refuse it as they refuse a queue item, and a code fix found
while working one is filed as a follow-up task in its own repository. No
intake route moves an ops issue out of the operations epic, but an intake
item can be routed *into* it as a one-off (`--epic operations`), so an
operational problem captured by hand reaches the queue through intake
review. Its closed children drain into per-quarter archives like the other
standing epics'.

## Proxy epics

A development epic's work sometimes lands in a repository of another org. A
**proxy epic** is the same-org umbrella for those tasks: titled
`Epic (proxy): <owner>/<repo>#<N> — <primary's title without "Epic: ">` (the
primary's full ref, then its title), labelled `epic` + `proxy`, and homed in
that org's `.github`. The development epic it serves is its **primary**. The
link runs both ways: the proxy's body carries one `Primary: <owner>/<repo>#<N>`
line, and the primary records each proxy in a trusted comment carrying a
`Proxy: <owner>/.github#<N>` line.
`vrg-epic-create --proxy-for <primary ref> --repo <owner>/<repo>` reuses an
open proxy or creates one, with its `Proxy:` comment on the primary. It never
reopens one: when the primary's only proxy is closed it refuses before any
write, naming the proxy. A person may reopen it by hand, and a re-run then
reuses it.

A proxy is **not a development epic**. It has no spec, plan or bookends, since
the primary carries them; the roll-up never closes it; and the roadmap does not
list it. Its tasks are driven from the primary: `epic-implement` on the primary
works them beside the primary's own, and refuses the proxy itself. The proxy's
own org closes it: the daily sweep closes a proxy once its primary is closed
and it has no open task. `vrg-epic-audit --epic` reports a `Primary:` /
`Proxy:` link where the two sides disagree.

## Epic categories

Every epic carries exactly one **category label**, so one label filter in the
GitHub UI shows each category:

| Category | Epics | Category label |
| --- | --- | --- |
| Development | every [finite epic](#finite-epics): planned with `epic-create`, closed by roll-up | `epic-development` |
| Management | the intake, planning, deferred, hoshin and operations [standing epics](#standing-epics) | `epic-management` |
| Ad hoc | each repository's [ad-hoc epic](#ad-hoc-epics) | `ad-hoc` |
| Proxy | each [proxy epic](#proxy-epics) | `proxy` |

`ad-hoc` and `proxy` are both the marker the tools read and the category
label. `epic-development` and `epic-management` are new, and they are **for
display only**: no tool reads either of them to decide behaviour or to find an
epic. An archive bucket is not an epic and has no category.

The tools apply the category label when they create an epic.
[`vrg-epic-create`](https://vergil-project.github.io/vergil-tooling/latest/reference/cli-tools-overview/#vrg-epic-create)
derives it from the epic's other labels, and refuses, creating nothing, a
caller-given `epic-development` or `epic-management` label and labels that
mark two categories at once (for example `ad-hoc` and `proxy`). The path that
creates a standing epic on demand adds `epic-management` to a new intake,
planning, deferred, hoshin or operations epic.

Epics created before the category labels existed are labelled once, by the
one-off deployment
[vergil-project/.github#1460](https://github.com/vergil-project/.github/issues/1460).
[`vrg-ensure-label --repo <owner>/<repo> --label <name>`](https://vergil-project.github.io/vergil-tooling/latest/reference/cli-tools-overview/#vrg-ensure-label)
creates one registered label from the label registry.

## Every issue belongs to an epic

In any managed repository, **every issue is either a legitimate top-level kind
or has an epic parent.** The top-level kinds are epics (including the standing
ones), the per-quarter archive buckets, and the release tracking issue a
release opens for its duration. Everything else — tasks, operational tasks,
intake, planning and deferred items — hangs under an epic.

There is no opt-out and no "unlinked" state, and the parent is not just
bookkeeping: it *is* the issue's state. Under the intake epic it has been
captured; under the planning epic it awaits a design; under the deferred epic it
waits for its revival conditions; under an ad-hoc, finite or proxy epic it is
ready to build. The sanctioned tools create every issue already
linked, and an issue born outside them is **healed, not rejected** — the daily
sweep attaches it to its home's intake epic, unless an outsider opened it. An
outsider's issue is never attached: it is reported, metadata only (see
[Trusted content](#trusted-content)).

## Chained epics

GitHub allows at most 100 sub-issues under one parent, so an epic of any kind
grows past that as a **chain**: its **head** (the epic as created, the ref
everything names) followed by **continuations**, issues labelled `epic` +
`continuation`, each linked in the last slot of the container before it.
Every reader sees one flat list of the chain's items, and a task's epic is
always the head, whichever container holds it; a continuation's ref given to
a command is resolved to its head. Writers link by first fit across the
chain and create the next continuation only when every container is full. A
development or proxy epic's rollover is loud (it comments on the head,
suggesting a split), and a link that would pass GitHub's nesting limit of
eight levels is refused before anything is created.

The exact rules, including how the daily sweep heals a broken chain, are in
vergil-tooling's
[Chained epics](https://vergil-project.github.io/vergil-tooling/latest/standards/github-issues/#chained-epics)
and
[The chain heals](https://vergil-project.github.io/vergil-tooling/latest/standards/github-issues/#the-chain-heals).

## The bookend convention

An epic is never truly "done" the instant its implementation lands, because
almost no real problem is 100% closed by a single initiative. So every epic
carries **bookend** tasks:

- **It opens** with a **documentation task** — the spec and plan, born from
  planning. `epic-create` creates it with the epic, before any design work.
- **It closes** with two tasks, in order: a **documentation review** (confirm
  the change is reflected in the docs — especially this site) and then the
  **retrospective**, the terminal gate — a single backward-looking record that
  partners the spec and plan and records what comes next. Its docs PR closes
  the epic. Both are filed with the plan's tasks, in `epic-create`'s
  `file-tasks` stage, since the design decides where the review's sweep lands.
- A **follow-on brainstorm** is a task only when a known enabling chain exists
  when the epic is planned: it is then a plan task like any other, filed in the
  `file-tasks` stage. Otherwise follow-on work accrues as specific tasks during
  implementation, and its outcome is recorded in the retrospective.

A stale epic may also gain a **rebase task**, a tracking task for a refresh of
its spec and plan (see
[`epic-rebase`](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/site/docs/skills/index.md#epic-rebase)).
Its docs PR closes the rebase task. The rebase task is not one of the bookends,
and it does not change the epic's closing gates.

This rides the roll-up: because the epic cannot close until *all* its tasks
close, the closing bookends *gate* completion. You cannot finish an epic without
answering "now what?" and confirming the story is documented. Nothing is ever
done without asking what comes next.

## Trusted content

The tools and skills act only on content they can trust. A body, comment,
review or title counts only when an identity with a role wrote it and every
identity that edited it holds one too. There are three roles: the human and
the agent Apps, trusted in every Vergil org, and each org's automation App,
trusted only in its own org's repositories. Content that anyone else wrote or
edited is never acted on: it is reported as metadata only (the item, the
account and the time), never its text. A task whose body is not trusted stops
for the human instead of being worked.

Agents read issue and PR content through `vrg-issue-read`, the trusted read
command, which prints only what the trust rule accepts; the hook guard refuses
their raw content reads. Two checks keep watch, and the daily
[hoshin](hoshin-kanri.md) review shows both: the **outsider report**
(`vrg-epic-audit --untrusted`), which lists what accounts outside the roles
did in each Vergil org, and the nightly **trusted-authors check**, which
checks each org's published copy of the configuration (see
[Nightly governance](../platform/ci.md#nightly-governance-opsyml)).

The roles are configured once, on the human's host, and published to each org
for its GitHub Actions jobs. The configuration is described in vergil-tooling's
[Trusted authors](https://vergil-project.github.io/vergil-tooling/latest/guides/account-setup/#trusted-authors)
section, and the order in which to publish it in vergil-actions'
[VRG_TRUSTED_AUTHORS](https://vergil-project.github.io/vergil-actions/latest/configuration/#vrg_trusted_authors)
section.

## Compliance invariants

These guarantees are enforced, not just documented. `vrg-epic-audit` is a
read-only sweep that flags drift and invariant violations. Its `--close` runs
only as the verified automation identity (as the scheduled sweep does) or as a
human outside GitHub Actions:

- **Epics live in `.github`.** Every repository's epics belong in the org's
  `.github`; an epic that has leaked out is flagged.
- **No stray `.github` issues.** The epic home holds only epics, the
  per-quarter archive buckets, and issues linked under an epic — tasks and
  intake, planning and deferred queue items alike. Any other open issue there is a stray.
- **An epic is never closed while a child is open.** Roll-up closes a finite
  epic only once *all* its children are closed; a closed epic with a still-open
  child is a violation, reported for a human: neither the audit nor the sweep
  reopens the epic. (Standing epics never roll up; their closed children drain
  into archives instead.)
- **Closed is closed.** No tool reopens a closed epic: linking or moving an
  issue into one is refused, naming the epic, and a closed standing epic is
  never reopened or replaced. A person may reopen a closed epic by hand.
- **Every issue has an epic parent.** An **orphan** — an open issue that is
  neither a top-level kind nor linked under an epic — is reported, along with
  any issue still carrying the retired `triage` / `idea` / `research` labels.

The daily sweep (`vrg-epic-audit --close`) does more than report: its **orphan
pass** auto-heals the model. It converts body-only parent links into native
ones, strips the retired labels, and attaches every orphan to its home's intake
epic, except one an outsider opened, which it reports instead. It never
closes an item. Every link goes through the epic's
[chain](#chained-epics), so a full queue rolls over rather than stopping the
pass; an intake queue left holding 95 open items or more prints a nudge to
run intake review, a report line, not a failure. A link into a closed epic is
refused by name, the rest of the pass runs, and the run exits 1. Before the
orphan pass, the sweep also closes finished chains whole and heals chain
drift, listing what it could not heal for a human.

The sweep does not run the **security-records pass**: `vrg-epic-audit --close`
makes no security-advisory call. The pass is `vrg-security-record sync`, which
the human or the user agent runs over the private draft advisories in the org's
`.github`; nothing runs it on a schedule, and the read-only `vrg-epic-audit`
only previews it. Each advisory follows the neutral `security` issues it
tracks: closed once every one of them is closed as completed and none is a
queue item, a draft while any is open. The **close guard** keeps an advisory
`draft`, reported on a `held:` line, while any issue it tracks is a queue item
(live or archived) or was closed with a reason other than completed; retarget
it to the task that fixes it, or close it with `vrg-security-record close` and
a reason. Broken pairs are reported for a human to resolve, never repaired. See vergil-tooling's
[Security Records](https://vergil-project.github.io/vergil-tooling/latest/guides/security-records/#managing-a-record-through-its-issue)
guide.

When a **finite epic** is found outside its home, relocate it: move the issue
into `.github` with `vrg-gh issue transfer`, then re-establish its task links
with `vrg-epic-link`.

The exact rules and commands are in vergil-tooling's
[GitHub Issue Standards](https://vergil-project.github.io/vergil-tooling/latest/standards/github-issues/#compliance-invariants).

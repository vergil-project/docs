# Workflow

Getting an idea into shipped, closed tasks is a pipeline — and the whole bet is
that **front-loading the analysis** makes the implementation near-bulletproof.
Hours spent up front on design and planning pay for themselves when the pull
requests just work the first time.

## `epic-create` is the entry point

For non-trivial work, the starting move is **`epic-create`**, not brainstorming
directly. A solution worth thinking through is worth recording as work, so there
is little value in designing something and then walking away from it untracked.
`epic-create` opens *into* brainstorming and orchestrates the whole sequence. If
the design collapses to a trivial, single-PR change, it is a **task**, not an
epic — filed under the target repository's ad-hoc epic, and done.

Every run is tracked in a **planning item** — an issue in the
[planning queue](intake.md) that records its own epic creation. Its body
carries the run's stage checklist and its comments record each stage's
progress, so a session can pause and resume days later at the first unticked
stage:

- **`epic-create <issue>`** starts or resumes that planning item (an intake or
  deferred item is first moved to the planning queue).
- **`epic-create` with a free-text idea** first turns the idea into a new
  planning item.
- **`epic-create`** with no argument summarizes the planning queue and asks
  which item to work on.

Choosing which item to plan next is the human's act: they pick it and run
**`epic-create`** on it, picking only what will be implemented soon, since a
plan left sitting goes stale. **`epic-review planning`** does not choose; it
keeps the planning queue correct. Each item that is still valid stays, and the
rest are deferred, dropped or, unusually, sent to a repo's ad-hoc epic as a
one-off. The pass ends by listing the surviving queue to help the human choose.
A planning item can carry an estimated [epic size](intake.md#the-lifecycle)
(S, M, L or XL). Sizing is optional: an unsized item shows `?` in
`vrg-queue`. For the small-end cadence,
`vrg-queue planning --sort size --size S` lists the small items (an
estimated 1–9 tasks), oldest first, and any item whose sizing is in error
(`!`), which is always listed whatever the filter.

The planning item closes once the epic exists, its docs task has merged, and
its tasks are filed — "planned as" the epic it became.

## The pipeline

`epic-create` drives these stages in order:

1. **Bootstrap** — create the epic in `.github` and its documentation task
   (the opening bookend), before any design work.
2. **Brainstorm** — explore intent, converge on an approved design, commit the
   spec and write the epic body from it.
3. **Spec pushback rounds → human review** — critique the spec adversarially
   in spec pushback rounds, then have a human review it.
4. **Plan → plan pushback rounds → alignment rounds** — write the
   implementation plan in one automated pass, critique it in plan pushback
   rounds, then reconcile the spec and the plan in alignment rounds, which may
   change both.
5. **File tasks** — create the implementation tasks from the plan, each in the
   repository where its PR will land and each keyed `Plan task: <id>`, with
   the closing bookends (the documentation review and the retrospective).
6. **Docs PR** — land the spec and plan as a single documentation PR (which
   closes the documentation task).

The review steps in stages 3 and 4 run in **human-gated rounds**, described
below.

The run is **checkpointed**. Its nine stages (`bootstrap`, `brainstorm`,
`spec-pushback`, `spec-review`, `plan`, `plan-pushback`, `alignment`,
`file-tasks` and `docs-pr`) are a checklist in the planning item's body,
written only by
[`vrg-checkpoint`](https://vergil-project.github.io/vergil-tooling/latest/reference/cli-tools-overview/#vrg-checkpoint).
Each stage makes its work durable, posts its progress comment and ticks its
box, then pauses with the commands to reset the session ready to paste. A
fresh session, after `/clear`, resumes at the first unticked stage, with no
decision lost and nothing created twice. The stages and what re-entry does
in each are in the plugin's
[`epic-create` reference](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/site/docs/skills/index.md#epic-create).

## The interaction doctrine

The design and review steps are not hand-waving — each runs a concrete,
reusable **skill**,
composed from two packages: **Superpowers** (`brainstorming`, `writing-plans`)
and **PAAD** (`pushback`, `alignment`). Brainstorming produces the spec,
pushback critiques the spec, writing-plans generates the plan, pushback
critiques the plan, and alignment confirms the spec and the plan match. The
pipeline mixes interactive, human-gated and automated stages on purpose:

| Stage | Mode | Contract |
| --- | --- | --- |
| `superpowers:brainstorming` | **interactive** | Explore intent, one question at a time — produces the spec. |
| Design review (pushback on the spec, pushback on the plan, alignment) | **human-gated rounds** | A fresh review-only subagent per round, run by paad's unattended runner. The main session walks the human through the findings, and the human decides every further round. |
| `superpowers:writing-plans` | **automated** | Generate the implementation plan in one pass; no gating. |

Each design-review round reviews the whole document, and the main session
records it as a comment on the planning item. The human decides every finding
and whether to run another round of the stage. The rules are in the
[paad review doctrine, mode 1](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/paad-review-doctrine.md#2-mode-1-human-gated-design-review).
How the workflow uses PAAD, and every place it deviates from the PAAD authors'
recommendations, is recorded in the
[paad usage policy](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/paad-policy.md).
How the workflow uses Superpowers, and every place it deviates from the
Superpowers authors' defaults, is recorded in the
[Superpowers policy](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/superpowers-policy.md).

Every design-review round needs paad's unattended runner,
`paad:paad-delegate`. Every box, the host, Lima VMs and cloud VMs alike,
installs paad from the vergil fork through the ordinary plugin refresh, so
every session has the delegate. A session without it is on a misconfigured
box and runs no review round: `epic-create` stops and tells the human how
to fix the box
([paad usage policy §10](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/paad-policy.md#10-paad-from-the-fork);
[doctrine §1.8](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/paad-review-doctrine.md#18-the-delegate-requirement);
[paad review rounds: what a session needs](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/site/docs/skills/index.md#paad-review-rounds-what-a-session-needs)).

The **human-judgment principle** governs brainstorming: stop and ask *only* for
ambiguities or judgment calls that **materially affect** the outcome; handle
minor, obvious corrections by **batching them to the end** as a single
"here are the no-brainers — correct me if I'm wrong" review, rather than gating
each one.

**Design review** walks the findings one at a time, in severity order, except
for one batch at the end: low findings, each with its own decision, and known
findings, which keep their earlier decision unless the human pulls one out
([doctrine §2.2](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/paad-review-doctrine.md#22-one-round),
step 4).

The goal of all this front-loading is blunt: plans that just work — on the order
of 90–99% of tasks green on first implementation. Real-world misses still happen
and get patched, but the more upfront refinement, the higher the success rate,
and the more mechanical work can eventually be forked off and trusted to run on
its own.

Each task is then implemented with the `issue-implement` skill, which
implements the issue, validates it to green and hands the PR off to the
human. Between a green `vrg-validate` and the hand-off with `report-ready`,
it runs the **`merge-review`** skill: one review of the change by the
read-only `merge-reviewer` agent, at most one fix and a check of that fix,
and every stop for the human through an authenticated `vrg-ruling` request
on the task issue. Its eligibility line goes into the PR notes. The detail
is in vergil-tooling's
[Merge Review](https://vergil-project.github.io/vergil-tooling/latest/guides/merge-review/)
guide.

Given a list of issues of one epic in one repository, `issue-implement`
implements them as one **batch**: one branch, one commit per issue, each
issue validated and merge-reviewed on its own, and one hand-off that becomes
one PR with a `Closes` line per issue. A batch is the unit of release, and
its size is 2 to 20 issues, a high safety ceiling rather than a sizing
guideline. `epic-implement` batches the same way: a release group (the tasks
of one epic that go out in one PR) must batch together, since a PR holding
any member of a group holds every member, and other runnable tasks may ride
along. What may be batched, and how a batch is stopped or resumed, is in the
plugin's
[`issue-implement`](https://vergil-project.github.io/vergil-claude-plugin/latest/skills/#issue-implement)
reference and the skill's
[Batch mode](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/skills/issue-implement/SKILL.md#batch-mode--a-list-of-issues)
section.

Merge review is not paad: `issue-implement` runs no paad review of its own,
so it works the same in a Lima or a cloud session; paad's review rounds
belong to design review in `epic-create`.

## Refreshing a stale epic

An epic that is planned but left unbuilt can go stale, and its spec and plan
then need refreshing. The human runs **`epic-rebase`** on it. The run lists
what has changed since the epic's baseline and ends in one of two outcomes:
a quick exit, with one `Rebase check` comment when nothing matters, or a
**rebase task**. The rebase task is the tracking issue for design review
rounds, in which the spec and plan are edited in place. The human approves
the design, and the task changes are applied through a docs PR that closes
the rebase task. The
[`epic-rebase` reference](https://github.com/vergil-project/vergil-claude-plugin/blob/develop/docs/site/docs/skills/index.md#epic-rebase)
has the details.

## Working the ad-hoc tasks

Not every ready task belongs to a planned epic: a one-off routed out of a
queue, or a design that collapsed to a single PR, is a task under its
repository's ad-hoc epic. Those tasks are worked with **`epic-implement`** in
its `adhoc` mode — org-wide with `/vergil:epic-implement adhoc`, or for one
repository with `adhoc --repo <owner>/<repo>` or that repository's ad-hoc epic
ref.

Ad-hoc tasks are standalone work only, each picked up, merged and released on
its own. Two kinds of ready task that are not standalone have homes of their
own, and `epic-implement` refuses both epics:

- **Hoshin's logbook tasks** sit under the org's hoshin epic. Given it,
  `epic-implement` stops and points to `/vergil:hoshin`, which files and works
  them.
- **Another org's epic tasks** sit under that epic's
  [proxy](epics-and-tasks.md#proxy-epics). Given a proxy, `epic-implement`
  stops and points to its primary: running it on the primary works the proxy's
  tasks beside the primary's own.

1. **Collect.** It gathers the open tasks under the ad-hoc epics with
   `vrg-queue adhoc` and summarizes them by repository. A task already handed
   off or worked elsewhere (an open PR, a report-ready record, a remote
   branch) is left alone; one that stopped on this machine is resumed the way
   the development path resumes a task.
2. **Propose a strategy.** There is no plan to set an order, so it proposes
   one: which tasks to batch together per repository, which to run alone,
   which to leave for later, and the order, oldest first unless there is a
   reason to differ. Ad-hoc tasks are filed one at a time and rarely say what
   they depend on, so the strategy judges overlap explicitly: tasks that touch
   the same files are batched or run one after another, the later one in a
   later pass once the earlier has merged, and the strategy names which tasks
   run at the same time.
3. **One confirmation.** The human confirms the whole strategy once.
4. **Dispatch and gate.** It dispatches the tasks under the same gates, ruling
   relay and batching rules as a development epic, brings everything that
   needs the human to one gate, and stops. Its records go on the ad-hoc epic of
   the repository concerned.

The `adhoc` mode reads no plan and drafts no retrospective: an ad-hoc epic has
no plan and never closes. Like the development path, it is stateless, so
re-running it re-derives where things stand from GitHub.

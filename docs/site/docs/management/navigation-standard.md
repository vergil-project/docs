# Navigation standard

Every Vergil docs site follows one navigation standard, so the sites read as
one system. This page states the standard. The check that enforces part of it
points here, and the hub's [Management](index.md) section links to it.

## What counts as a docs site

A **docs site** is a published MkDocs site, built from a repo's
`docs/site/mkdocs.yml`. A repo that publishes something else on GitHub Pages
is not one. The `packages` repository publishes an apt and dnf package index,
which the hub links from its [Platform](../platform/index.md) section, so the
standard, the check and the audit do not apply to it.

## The rules

Every docs site follows these six rules.

1. **A short top tab row.** The site's top-level sections appear as the
   MkDocs Material tab row (`navigation.tabs`), with at most **7** top-level
   entries, Home included. A site that needs more switches to layout B: no
   tab row, with the full tree shown in the side panel.
2. **The home page is a map.** The home page's own content links to every
   top-level section, with each section's key pages, so the home page alone
   reaches every section without the tab row or the menu.
3. **Every section of more than one page has an index page that lists its
   pages** (`navigation.indexes`), and the side panel lists the same pages
   within the section.
4. **Related sections link to each other**, where one describes what the
   other records or uses. On the hub, [Hoshin kanri](hoshin-kanri.md) and the
   [Logbook](../logbook/index.md) link each other.
5. **Every member site links back to its org's hub** with one standard link
   in the site header, labelled for the project's docs (for example "Vergil
   project docs"). The rule applies only in an org that has a `docs` repo; in
   an org without one it is skipped.
6. **The hub links to every member site of its org**, from a Repositories
   page that lists every repo of the org: a repo with a docs site links to
   that site's home, and any other repo links to the repo on GitHub. The page
   is generated from the org's lists on every build of the hub, so it cannot
   drift from them.

**Orphan rule.** Every page of a docs site must be reachable from that site's
home page, by in-page links and the site's own navigation. A page that is not
is an **orphan**, and an orphan is a defect.

## How it is judged

Rules 1, 2 and 5, and the orphan rule, are checked mechanically. The check
runs as a gate in `vrg-validate`'s docs stage, right after the strict MkDocs
build, and in pull-request CI. It crawls the built site from its home page,
follows every link and navigation entry, and fails on any built page the crawl
never reaches. A site the check cannot judge, because its build fails or a
page cannot be read, is a failure, never a pass.

The docs deploy runs the same check before it publishes anything. The check
is enforcing in vergil-project, logical-minds-foundry and mnemosys-project:
there a finding fails the docs stage, the pull-request docs job and the docs
deploy. In mq-rest-admin-project and any org not listed, it is report-only.
If an enforcing check wrongly blocks an org, a patch release of vergil-tooling
sets that org's `enforcing` back to `False` in its docs lists, and consumers
pick it up when they update their pinned release. See the
[`vrg-docs-nav-check` reference](https://vergil-project.github.io/vergil-tooling/latest/reference/cli-tools-overview/#vrg-docs-nav-check).

A daily `docs-coverage` job checks each org's docs-site lists. It reports the
org's non-archived repositories the lists do not name, and repositories with
`docs/site/mkdocs.yml` on `develop` that the lists do not mark as docs sites.

Rule 6 holds by construction, because the Repositories page is generated from
the org's lists rather than written by hand.

Rules 3 and 4 are reviewed, not checked. Whether a section's index lists its
pages well, and which sections are related, are judgments.

## Scope

The standard is **intra-org**. It makes each org's documentation coherent
within itself. A site in another org may link to the vergil-project docs as a
reference, but no rule requires or forbids such a link.

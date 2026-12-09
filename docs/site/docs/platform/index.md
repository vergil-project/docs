# Platform

The **Platform** section describes the shared platform every Vergil repository
builds, tests and ships on: the languages it supports, the continuous
integration that runs on every pull request and release, and the package
repository that carries the released tools to machines.

- [Architecture](architecture.md): the picture of the fleet, from the engineer's
  host through the VERGIL-VM sandbox and its containers to the forge and CI.
- [Supported languages](languages.md): the first-class languages, their
  containerized multi-version support and where each one's standards live.
- [Continuous integration](ci.md): the workflows that validate, build, release
  and govern the fleet, and how each repository calls them.
- [Package repository](packages.md): the signed apt and dnf repository that
  publishes the `.deb` and `.rpm` packages, and how a machine installs from it.

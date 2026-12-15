# Architecture

This page shows how the pieces of the Vergil fleet fit together: the engineer's
machine, the sandboxed VM that agents work in, the containers that run the
checks, and the forge where the work is shared and tested.

![Vergil architecture: the engineer's macOS host runs a VERGIL-VM sandbox
that holds Claude Code, the plugin, the tooling, the projects tree and the
containers; the tooling reaches GitHub, and GitHub's VERGIL-Actions CI runs
the same container images.](architecture.svg)

## The macOS host and the engineer

The picture starts with the engineer, on a MacBook running macOS. The engineer
works through iTerm and a browser, and from the terminal they drive a Claude
Code session. The agent itself runs inside the sandbox described below, not on
the host.

## The VERGIL-VM sandbox

The sandbox is the VERGIL-VM, an Ubuntu 24.04 virtual machine that the host
runs. It is where Claude Code runs, and it is the boundary the agents work
behind. Its parts are:

- **Claude Code** is the agent itself. Its tool calls pass through the
  **VERGIL-Claude-Plugin**, which holds the hooks that gate those calls and
  the skills that the agent follows.
- **VERGIL-Tooling** is the set of `vrg-*` command-line tools. The plugin
  invokes them, and they read and write the repository files on behalf of the
  agent.
- **Git projects** is the only tree the VM can see. It is the host's projects
  directory, mounted into the VM at the same path, so an agent edits the same
  files the engineer does and nothing else on the host is reachable.
- **VERGIL-Containers** are the language images that `vrg-container-run`
  starts. They hold the Python, Go, Rust, C++ (Clang and GCC) and TypeScript
  toolchains, which run inside the VM under rootless containerd. The projects
  tree is mounted into each container, so lint, test and validate run against
  the real files.

The VM and its containers are documented in the
[Vergil VM architecture](https://vergil-project.github.io/vergil-vm/latest/architecture/)
and the
[Vergil Containers architecture](https://vergil-project.github.io/vergil-containers/latest/architecture/)
pages.

## The forge

Work leaves the VM through `vrg-git` and `vrg-gh`. Today the forge is
**GitHub**. A local **Forgejo** forge also runs on the owner's Mac, in the
dedicated `services` VM, and is used for trials. The fleet has not moved
onto it: the move is still being planned, so it is drawn dashed.

GitHub runs **VERGIL-Actions**, the shared CI. On each pull request it runs
the same container images that the VM uses, across the full matrix of
languages and versions. A check that passes locally in a container therefore
runs the same way in CI.

The identities that reach the forge are **role-scoped**: `vrg-git` and
`vrg-gh` act under the identity for the role the agent is in, so each
operation carries only the rights of that role.

## Further reading

- [Vergil VM architecture](https://vergil-project.github.io/vergil-vm/latest/architecture/):
  the VM's anatomy, its provisioning pipeline and how the projects tree is
  mounted.
- [Vergil Containers architecture](https://vergil-project.github.io/vergil-containers/latest/architecture/):
  how the images are built, how they are layered, and the common tooling they
  share.
- [Continuous integration](ci.md): how each repository's CI calls the shared
  workflows.

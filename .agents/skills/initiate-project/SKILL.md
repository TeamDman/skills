---
name: initiate-project
description: Explore or start a new software project using Teamy's repository roots, Rust CLI template, dependency vetting, and publication checks. Use for new-project setup and project-initiation discussions, not routine edits in an existing repo.
---

# Initiate a Project

Set up new projects cleanly using Teamy's maintained defaults and references.

## Exploration vs. creation

- Answer feasibility and design questions with read-only research first.
- Before creating a new directory or GitHub remote, confirm the project name, owner, destination, visibility, and license in one concise prompt (and check for local or remote name collisions first).

## Local defaults and Git workflow

- **New projects:** create under `G:\Programming\Repos` unless the user specifies another location.
- **Reference checkouts:** `D:\Repos` holds older projects for reference, not as a default destination for new work.
- **Work in place by default:** reuse existing checkouts under `G:\Programming\Repos` and `D:\Repos`. Do not silently create fresh duplicate clones or stray worktrees in `Documents` or temp folders where work can be lost; if isolation genuinely helps, recommend a worktree and agree on its location. See `G:/Programming/Repos/teamy-docs/src/repository-hygiene.md`.
- **GitHub defaults:** prefer a public repository with an `MPL-2.0` license unless requested otherwise. Run authenticated `gh` commands outside the sandbox when sandbox credentials or PATH are missing instead of copying tokens or mutating global Git config.
- **Discovery tools:** use `locate-git-projects-on-my-computer.exe` or `teamy-mft` to find existing local checkouts before proposing a new clone.

## Dependencies and third-party clones

Rein in autonomous dependency and clone additions. Before introducing a new dependency or cloning a third-party repository, state why it is needed and check:

- age, maintenance activity, and license;
- how well-known and established the author or maintainers are;
- adoption and download volume;
- open issues or history suggesting abandonment or suspicious supply-chain behavior.

See `G:/Programming/Repos/teamy-docs/src/teamystyle.md` ([Justify every dependency](https://teamdman.github.io/teamy-docs/teamystyle.html#justify-every-dependency)).

## Scaffold by stack

Choose the stack that fits the project (Rust is preferred for CLIs and systems tools, not mandatory for everything).

### Rust CLIs and tools

- Follow `G:/Programming/Repos/teamy-docs/src/teamystyle.md` (and `D:/Repos/Azure/Cloud-Terrastodon` for CLI/request/operation boundaries and domain-type inspiration, without importing Azure dependencies).
- Start from `G:\Programming\Repos\teamy-rust-cli`. Read its current `README.md` and `AGENTS.md`, then initialize with `cargo run -- init <destination>` rather than the legacy `init-other-repo.ps1`.
- Replace template crate identity, repository URLs, env-var prefixes, README content, and example commands, then run the project's quality gate (`./check-all.ps1` or `cargo test`) and verify `--help` and `--version`.

### Other stacks

- Use a small, conventional scaffold with `MPL-2.0`, appropriate `.gitignore`, concise README, and build/test checks.

## Before the first push

Run a `publishing-hygiene` check on outgoing files and commit metadata: no secrets, non-Gmail personal email, real/family names, or hardcoded personal device names; warn on incidental local paths.

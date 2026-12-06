---
name: locate-git-projects
description: Use the installed locate-git-projects-on-my-computer CLI (backed by Teamy MFT) to find local Git repositories, Rust/Cargo crates, and cached dependencies across all drives in ~3 seconds before cloning, downloading, or running slow filesystem walks.
---

# Locate Git Projects

Use the installed `locate-git-projects-on-my-computer` CLI whenever you need to check whether a repository, crate, or dependency already exists on disk before proposing a clone or download, or before falling back to recursive directory scans.

It queries the published `teamy-mft` index across all indexed drives and finishes typical `--name` lookups in ~3 seconds. Check `locate-git-projects-on-my-computer --help` when flags are uncertain.

## Fast Discovery Commands

- **Find local checkouts and crates by name** (case-insensitive substring match; normalizes `-` and `_`; repeatable `--name`):
  ```powershell
  locate-git-projects-on-my-computer --name powershell --name opencode
  ```
- **Color legend in interactive terminals:**
  - **Cyan:** Directories discovered via `.git` (actual Git repositories, worktrees, or submodules, including ones that also contain `Cargo.toml`).
  - **Orange:** Directories discovered via `Cargo.toml` only (nested workspace member crates inside a monorepo, unpacked snapshots, or cached crates).
  - Redirected/piped output defaults to structured JSON (`--output-format text` forces plain uncolored paths; `NO_COLOR=1` disables color; `CLICOLOR_FORCE=1` forces color).
- **Include Cargo cache sources** (excluded by default) when inspecting a locked dependency's implementation:
  ```powershell
  locate-git-projects-on-my-computer --name facet --include-cargo-cache
  ```
- **Emit a full provenance catalogue** (marker evidence, Git topology, containing checkout, and coverage unknowns):
  ```powershell
  locate-git-projects-on-my-computer --catalogue --name facet
  ```
- **Filter by Git state or metadata:**
  - `--author <substr>` (case-insensitive substring)
  - `--url <exact>`
  - `--activity <duration>` (e.g. `7days`, `24h`)
  - `--dirty`, `--ahead`, `--ahead-or-dirty`, `--no-upstream`
- **Propose a clone destination without cloning or mutating disk:**
  ```powershell
  locate-git-projects-on-my-computer source propose --repo-url https://github.com/example/project.git --clone-root '<clone-root>'
  ```

## Operational Notes

- **Freshness:** Results come from the published `teamy-mft` index. If a newly created repo is missing, refresh the index with `teamy-mft sync --daemon` first.
- **No broad single-letter/two-letter needles:** Very short names like `--name pi` match unrelated substrings (`api`, `pipeline`, `picante`). Use specific repository or crate names (for example `--name pi-mono` or `--name pi-coding-agent`).
- **Verify identity before relying on a hit:** A matching directory name is not proof of upstream origin or revision — inspect `--catalogue` or the checkout's Git remote and commit before reusing it.
- For deeper reference on Cargo cache inspection and provenance fields, see `teamy-docs/src/source-lookup.md`.

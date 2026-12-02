---
name: teamystyle
description: Apply TeamyStyle when designing, implementing, refactoring, or reviewing Teamy's software, especially Rust domain types, validated boundaries, CLI tooling, dependency vetting, and associated methods. Read the maintained Teamy Docs sections relevant to the task.
---

# TeamyStyle

Use the maintained Teamy Docs to make concrete design decisions. This skill points to and applies the live standard rather than duplicating it.

## Find the authoritative guidance

- On Teamy's desktop, start at `G:/Programming/Repos/teamy-docs/src/teamystyle.md` (with `src/SUMMARY.md` and `src/problem-index.md` for navigation). The local source checkout is authoritative; generated `book/` output may lag.
- On another machine, look for a sibling `teamy-docs` checkout or read the published [TeamyStyle](https://teamdman.github.io/teamy-docs/teamystyle.html) and [source repository](https://github.com/TeamDman/teamy-docs).

## Read only the chapters the task needs

- **Domain/API design:** `src/teamystyle.md` (CLI → request → operation boundaries, one type per file, associated methods, dependency vetting, self-reporting completion budgets) and `src/plan-records.md`.
- **Rust CLI foundations and lints:** `src/rust-cli-template.md`, `src/code-standards.md`, `src/teamystyle-template-audit.md`.
- **CLI interfaces and diagnostics:** `src/good-cli.md`, `src/cli-parsing.md`, `src/output-shape.md`, `src/logging.md`, `src/performance-analysis.md`.
- **Stateful effects and hygiene:** `src/cancellation.md`, `src/moving-files.md`, `src/repository-hygiene.md`, `src/publication.md`.

## Key conventions to apply

- Model meaningful identities, policies, and states with domain types/newtypes that validate invariants at construction or the effect boundary; avoid needless wrappers without domain meaning.
- Prefer associated constructors, conversions, and methods when behavior naturally belongs to a type (while allowing standalone operation functions where they express the domain cleanly).
- For tooling that performs build, discovery, or repeated checks, bake in explicit completion expectations (`CommandTimer` / `CliOutput` budgets) so slow commands self-report via `warn!`.
- Justify and vet every new dependency (age, maintainer reputation, adoption/downloads, suspicious open issues) before adding it.
- Preserve existing dirty work and respect target repository instructions; cite the relevant `teamy-docs` section when explaining consequential design choices.

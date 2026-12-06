---
name: pi-delegation
description: Use the installed Pi (pi.dev) CLI with the teamy-command-guard extension whenever delegating coding or shell work to an external worker harness, instead of unguarded runners like opencode run.
---

# Pi Delegation

Prefer your host harness's native subagent mechanism first (for example Antigravity's built-in `invoke_subagent`) so the harness stays informed and tracks delegated work cleanly rather than hiding ad-hoc worker shells in background terminals.

When you specifically need to delegate coding or shell work to an **external CLI worker harness** (for example to save tokens or run an isolated worker loop), use **`pi`** ([pi.dev](https://pi.dev)) with the installed command-guard extension instead of unguarded runners like `opencode run`.

## Single Source of Truth

Do **not** rely on memorized flags or allowlists — read the live extension directly before delegating:

- **Active extension path:** `%USERPROFILE%\.pi\agent\extensions\teamy-command-guard.ts` (a directory junction linked to `teamy-pi-extensions/extensions/` so edits stay in Git).
- **Live CLI flags:** run `pi --help` to confirm currently registered extension flags and Pi options.

Reading the extension file gives the exact, up-to-date flag names, environment variable switches, PowerShell AST rules, workspace-boundary checks, and `--safe-delegate` allowlist without risking drift between this skill and the extension.

## Minimal Delegation Pattern

1. Verify `pi --help` lists the guard extension flags (for example `--safe-delegate` and `--llm-guard`).
2. Read `%USERPROFILE%\.pi\agent\extensions\teamy-command-guard.ts` if you need to check what commands a non-interactive worker is allowed to run or what environment toggles exist.
3. Run `pi` from inside the intended target repository directory with the appropriate guard flag enabled for unattended workers (such as `--safe-delegate`) and a tightly scoped prompt.
4. Inspect `git status` and `git diff` yourself after the worker finishes.

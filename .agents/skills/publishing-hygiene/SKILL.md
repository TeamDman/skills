---
name: publishing-hygiene
description: Check outgoing commits, docs, skills, code, and artifacts for secrets, personal identity leaks, hardcoded device names, or local path references before committing or publishing.
---

# Publishing Hygiene

Apply Teamy's publication boundary before committing, pushing, or sharing artifacts. The maintained reference is `G:/Programming/Repos/teamy-docs/src/publication.md` (or [Publication and audiences](https://teamdman.github.io/teamy-docs/publication.html)).

## Forbid (hard stop — never commit or publish)

- **Secrets and credentials:** API keys, tokens, private keys, password values, and raw vault or HAR captures containing auth headers or cookies.
- **Personal and family identity:** Teamy's real legal first or last name, or the names of family and friends.
- **Non-public personal emails:** private/non-Gmail email addresses in source files or Git commit metadata. The public pseudonym (`TeamDman`) and the Gmail address already tied to public Git history are acceptable where needed.
- **Hardcoded personal device names or host identifiers:** machine- or phone-specific names (for example phone device names in `teamy-broker`). Pull these from 1Password or store them in machine-local configuration updated via CLI commands instead of hardcoding them in tracked files.

## Warn (flag for review — do not hard-block)

- **Local filesystem paths:** concrete local path references such as `G:\Programming\Repos\...` or `D:\Repos\...`. Warn the user and suggest a placeholder (`<repo-root>`, `%USERPROFILE%\...`) when writing portable docs, rather than treating local path references as a hard prohibition.

## Pre-publish checklist

1. Inspect staged changes, newly added assets, generated manifests/outputs, and outgoing commit `author`/`committer` email (`git log` / `git config user.email`).
2. Remember `.gitignore` does not remove already-tracked files, and static site builders (like `mdBook`) copy unlinked files under `src/`.
3. If a forbidden item is present, remove it from the outgoing artifact or report the file and concern category without echoing the secret value before publishing.
4. If incidental local paths appear in a public doc or template, flag them as a warning so the user can decide whether to keep or template them.

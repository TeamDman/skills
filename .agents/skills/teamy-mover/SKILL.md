---
name: teamy-mover
description: Use the teamy-mover CLI for planned, verified, resumable file reconciliation, large-scale copying, and Recycle Bin or permanent deletion instead of brittle PowerShell Remove-Item or Copy-Item scripts.
---

# Teamy Mover

Use the installed `teamy-mover` CLI for bulk filesystem reconciliation, backup restoration, verified copying, and large-scale deletion. Avoid ad hoc PowerShell `Remove-Item -Recurse`, `Copy-Item`, or `Move-Item` scripts for multi-file operations. Check `teamy-mover --help` or `<subcommand> --help` when syntax is uncertain.

## Why `teamy-mover`

- **Plan → review → apply → verify:** Every mutating operation runs from a versioned, fail-closed JSON plan with resumable checkpoints and human-readable byte/file ETAs.
- **Cooperative interruption:** Pass global `--stop-after-duration <duration>` (for example `15s`, `2m`) to run bounded canary batches that drain in-flight workers and flush checkpoints cleanly.
- **Safety rails:** `reconcile` treats the oracle as strictly read-only; `delete` refuses protected roots (drive roots, `%USERPROFILE%`, `C:\Windows`, etc.) and never traverses symlinks or NTFS junctions.

## Reconcile / Restore / Verified Copy

1. Build a read-only byte- and metadata-compared plan (preserves timestamps, Windows attributes, and NTFS Alternate Data Streams by default; defaults to `missing: temp-rename` and `existing: in-place-patch`):
   ```powershell
   teamy-mover reconcile plan --oracle-root '<oracle-dir>' --destination-root '<dest-dir>' --plan-file '<plan.json>' --quarantine-root '<quarantine-dir>' --quarantine-mode copy
   ```
   Use repeatable `--exclude '<relative-prefix>'` to protect active directories. Per-file destination lock/read errors are recorded as `skip-plan-error` unless `--fail-fast` is passed.
2. Review the summary counts (`missing_count`, `differing_count`, `metadata_only_count`, `plan_error_count`) before applying.
3. Apply safely:
   - Restore only missing files first (zero overwrites):
     ```powershell
     teamy-mover reconcile apply --plan-file '<plan.json>' --only-missing
     ```
   - Apply specific reviewed paths (like `terraform apply -target`, repeatable):
     ```powershell
     teamy-mover reconcile apply --plan-file '<plan.json>' --target '<relative/path>'
     ```
   - If the plan recorded `plan_errors` (such as live Windows-locked files), review `plan_errors` and pass `--allow-plan-errors` explicitly to acknowledge and proceed.
   - To upgrade an older v1 plan or change policy fields without re-scanning, run `teamy-mover reconcile upgrade --plan-file '<plan.json>'`.
4. Independently byte- and metadata-verify the destination against the untouched oracle:
   ```powershell
   teamy-mover reconcile verify --plan-file '<plan.json>'
   ```

## Planned Deletion & Recycle Bin

Never pass an unverified delete command or use `Remove-Item -Recurse` on user directories. Use `teamy-mover delete` (`recycle-bin` is the default mode; use `--mode permanent` only when reclaiming disk space intentionally):

1. Plan the deletion:
   ```powershell
   teamy-mover delete plan --root '<target-dir>' --plan-file '<delete.plan.json>' --mode recycle-bin
   ```
   Pass repeatable `--exclude '<relative-prefix>'` as needed.
2. Review `delete_count` and `total_bytes_to_delete`, then apply (supports `--target`, `--allow-plan-errors`, `--keep-empty-dirs`, and `--stop-after-duration`):
   ```powershell
   teamy-mover delete apply --plan-file '<delete.plan.json>'
   ```
3. Inspect, restore, or selectively purge Recycle Bin items:
   - `teamy-mover delete recycle-bin list [--drive <letter>] [--path-contains <substr>]`
   - `teamy-mover delete recycle-bin restore --id '<id>' [--overwrite]`
   - `teamy-mover delete recycle-bin purge --id '<id>'`

## If PowerShell Must Be Used

When a small one-off PowerShell command is unavoidable:

- Always pass `-LiteralPath` with a **single-quoted string literal** (`'...'`) instead of double-quoted interpolation, variables, or `foreach` / `ForEach-Object` loops around destructive commands.
- Never assign to PowerShell automatic or read-only variables (such as `$home`, `$pwd`, or `$pid`): a failed assignment is non-terminating and leaves the original value (for example `$HOME`) intact.
- Separate temporary directory creation from cleanup into distinct steps: create the directory, print and inspect its canonical absolute path, and then clean it up using that exact single-quoted absolute literal path (or `teamy-mover delete plan` → `delete apply`) rather than a variable computed in the same script.

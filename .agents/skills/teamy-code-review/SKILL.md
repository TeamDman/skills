---
name: teamy-code-review
description: Review Teamy's code changes, pull requests, or staged and unstaged diffs against maintained TeamyStyle guidance and relevant Cloud Terrastodon design patterns.
---

# Teamy Code Review

## Load the design references

- Read `G:/Programming/Repos/teamy-docs/src/teamystyle.md` and the linked chapters relevant to the change. Preserve its distinctions between established requirements (**MUST**), recommendations (**SHOULD**), and proposals.
- Use `D:/Repos/Azure/Cloud-Terrastodon` as design inspiration for CLI/request/operation separation, semantic domain types, file organization, output, cancellation, and resource ownership. Cite specific examples; borrow applicable patterns, not Azure dependencies or historical quirks.
- On another machine, use the published [TeamyStyle](https://teamdman.github.io/teamy-docs/teamystyle.html) and [Cloud Terrastodon](https://github.com/AAFC-Cloud/Cloud-Terrastodon).
- Read the target repository's own `AGENTS.md` and design decisions; surface conflicts explicitly rather than silently overriding project policy.

## Review the change

- Establish the requested comparison (commit range, PR, staged diff, or unstaged diff) and keep HEAD, index, and worktree changes distinct.
- Check correctness and invariants first, then evaluate design against TeamyStyle: meaningful type ownership, enums over interchangeable strings for closed states, validated boundaries, one type per discoverable file, CLI/domain separation, dependency vetting, self-reporting timing on slow tooling, and evidence for claimed behavior.
- Use Cloud Terrastodon examples to illustrate concrete alternatives when helpful, without pushing broad rewrites merely for stylistic similarity.

## Report actionable findings

- Lead with confirmed findings ordered by impact: file/lines, reachable failure or specific design mismatch, supporting guidance section, and a focused fix.
- Separate correctness defects, style violations, recommendations, and open questions, and state what was inspected or tested.
- Keep the review boundary: report findings and offer concrete patches, and apply edits/commits only when requested.

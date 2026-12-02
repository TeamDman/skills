---
name: writing-prose
description: Write, edit, or review human-facing prose (documentation, release notes, PR descriptions, reports, posts) for plain English, clarity, and natural cadence without AI writing smells. Use when drafting or polishing prose rather than authoring code.
---

# Writing Prose

Make prose clear, direct, and natural while keeping every supported fact, qualification, and technical detail intact. For deeper examples and technical release-report conventions, read `G:/Programming/Repos/teamy-docs/src/writing-and-review.md` (or [Write and review precise prose](https://teamdman.github.io/teamy-docs/writing-and-review.html)).

## Core principles

- **Front-load the point.** Put the conclusion, decision, or main change first, then give the detail needed to support it.
- **Plain English and active voice.** Say who does what. Prefer concrete verbs and familiar words over corporate padding (`use` instead of `utilize`/`leverage`, `help` instead of `facilitate`, `start` instead of `commence`).
- **Keep precision, cut bloat.** Never dumb down technical accuracy or introduce fake errors to look human. Preserve exact versions, identifiers, counts, units, timings, and conditions. Delete sentences that only add rhythm or restate the heading.
- **Match the voice.** If the user supplies a writing sample, match its sentence length, punctuation, and tone. Without a sample, keep technical and reference prose neutral and direct; let essays and personal posts keep the writer's voice and opinions.

## AI writing patterns to fix

Apply editorial judgment to each passage rather than treating any word as a mechanical blacklist. Keep legitimate technical terms (`contract`, `artifact`, `canonical`, `normalized`, `seam`, `smoke test`, `robust`) when they carry precise technical meaning.

- **Staged contrasts:** cut "not just X, but Y", "this isn't about X, it's about Y", and split-sentence denials unless the negative half corrects a real misconception. State the positive claim directly.
- **Manufactured drama:** remove one-line summary closers ("That is the real win."), aphorisms ("Efficiency becomes a trap."), staccato fragment runs ("No prior. No nostalgia."), and staged run-ups ("Let's dive in.", "Here's the thing:", "Honestly?").
- **Chatbot residue and fake authority:** strip wrappers ("Great question!", "I hope this helps", "Let me know if...") and unnamed appeals ("experts argue", "stands as a testament", "marks a pivotal shift").
- **Rhythm and formatting by rule:** break up forced triads, decorative bold labels on every bullet, emoji icons in prose, and repetitive `The <Noun>` headings. Avoid overusing em dashes—mix commas, periods, colons, and parentheses based on how the clauses relate.
- **Filler intensifiers and stock buzzwords:** cut weak props (`genuinely`, `truly`, `seamlessly`, `effortlessly`, `quietly`, `delve`, `tapestry`, `underscore`, `pivotal`, `vibrant`, `landscape`, `elevate`, `unlock`, `harness`, `foster`).

## Technical release notes and reports

For each change, state the triggering situation, previous behavior, new behavior, and concrete validation evidence:

- Name the component or operation that acts instead of personifying it.
- Distinguish measured results from expected behavior and untested assumptions.
- Keep code blocks, inline code, commands, paths, YAML frontmatter, and link targets unchanged when editing prose in an existing file.

## Output behavior

- **Rewrite mode (default):** rewrite the underlying sentences cleanly rather than swapping individual synonyms, and return the final text directly.
- **File mode:** edit prose only, leave code and metadata intact, and give a short summary of what changed.
- **Review mode:** list each issue with its location, why it hurts clarity, and a concrete replacement.

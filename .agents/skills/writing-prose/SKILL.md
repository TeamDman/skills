---
name: writing-prose
description: Write, edit, or review human-facing prose and UI layouts/copy (documentation, release notes, PR descriptions, dialogs, web and desktop interfaces) for plain English, visual restraint, and natural craft without AI writing or UI smells.
---

# Writing Prose & Avoiding AI UI Smells

Make prose and user interfaces clear, direct, and restrained while keeping every supported fact, qualification, and functional detail intact. For deeper prose examples and technical release-report conventions, read `G:/Programming/Repos/teamy-docs/src/writing-and-review.md` (or [Write and review precise prose](https://teamdman.github.io/teamy-docs/writing-and-review.html)).

## Core prose principles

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

## AI UI and interface smells to fix

Every visual flourish, animation, border, and label must serve a concrete purpose: orient the user, communicate state, or guide attention to a real action. If an element only announces that the author knew how to add it, delete it.

- **Monospace eyebrows and tactical furniture:** cut decorative uppercase or monospace tags stamped above headings and sections (`01 // OVERVIEW - ACTIVE`, `CONFIGURATION MODULE`). Reserve monospace for real identifiers, paths, commands, code, or tabular readouts.
- **Context leakage in UI copy:** keep build tools, backend implementation details, prompt instructions, and raw schema/field names out of user-facing strings. Audit every label through the user's eyes and cut anything they do not need to act.
- **Fake telemetry and perpetual badges:** show badges, status pills, and animated indicators only for exceptional, critical, or in-flight state changes (`DISCONNECTED`, `ERROR`, `TEST / NO VAULT`, `WAITING`). Never badge a normal, permanent default state.
- **Generic purple monoculture and second-order clichés:** avoid unprovoked indigo/violet (`#6366f1`/`#8b5cf6`) accents, decorative gradients, or reflexive "tasteful AI" templates (oatmeal backgrounds, editorial serifs paired with JetBrains Mono, terracotta/sage accents, `//` headings). Match the host platform and domain with high-contrast neutrals and one deliberate accent color.
- **Card inception and fingernail tabs:** avoid nesting bordered rounded cards inside cards or adding decorative colored tabs to containers. Use whitespace, alignment, typographic scale, and subtle divider hairlines to separate sections.
- **Emoji decoration and study-group copy:** ban emojis in UI headings and controls (use a consistent icon set only when an icon adds clarity). Cut startup slogans, marketing verbs (`elevate`, `supercharge`, `unleash`, `streamline`, `empower`), and helper hints that merely restate the adjacent button or control label.

## Technical release notes and reports

For each change, state the triggering situation, previous behavior, new behavior, and concrete validation evidence:

- Name the component or operation that acts instead of personifying it.
- Distinguish measured results from expected behavior and untested assumptions.
- Keep code blocks, inline code, commands, paths, YAML frontmatter, and link targets unchanged when editing prose in an existing file.

## Output behavior

- **Rewrite mode (default):** rewrite the underlying sentences or UI copy cleanly rather than swapping individual synonyms, and return the final result directly.
- **File mode:** edit prose or UI text/styling in scope, leave unrelated code and metadata intact, and give a short summary of what changed.
- **Review mode:** list each issue with its location, why it hurts clarity or restraint, and a concrete replacement.

## References

- UI smell taxonomy adapted from [LLM_UI_SMELLS.md](https://gist.githubusercontent.com/birep/bb865b2799d3f86d55fde62d7911afbb/raw/3a763f1c06cd710e21c7d5966256ac6ac8809e2c/LLM_UI_SMELLS.md) ("The Motivated Move").

# Skills

Personal agent skills for [TeamDman](https://github.com/TeamDman). Each skill lives under `.agents/skills/<skill-name>/SKILL.md` as a concise trigger and executable procedure; broader standards and deep reference material live in [teamy-docs](https://teamdman.github.io/teamy-docs/).

## Available Skills

| Skill | Summary |
| --- | --- |
| [`add-tracy-spans`](.agents/skills/add-tracy-spans/SKILL.md) | Add or refine Rust tracing spans for Tracy profiling, deciding between always-on and `feature = "tracy"`-gated spans. |
| [`edward-tufte-data-visualization-principles`](.agents/skills/edward-tufte-data-visualization-principles/SKILL.md) | Ideate and critique data visualizations using Edward Tufte's principles (data-ink ratio, chartjunk elimination, graphical integrity, small multiples). |
| [`initiate-project`](.agents/skills/initiate-project/SKILL.md) | Explore or start a new software project using Teamy's repository roots, Rust CLI template, dependency vetting, and publication checks. |
| [`locate-git-projects`](.agents/skills/locate-git-projects/SKILL.md) | Find local Git repositories, Cargo crates, and cached dependencies across drives with `locate-git-projects-on-my-computer`. |
| [`pi-delegation`](.agents/skills/pi-delegation/SKILL.md) | Delegate coding or shell work to the external `pi` CLI with the `teamy-command-guard` extension when native subagents are not used. |
| [`publishing-hygiene`](.agents/skills/publishing-hygiene/SKILL.md) | Check outgoing commits, docs, skills, code, and artifacts for secrets, personal identity leaks, hardcoded device names, and local path references. |
| [`reproduce-reduce-regress`](.agents/skills/reproduce-reduce-regress/SKILL.md) | Debug systematically by reproducing bugs with real data, reducing to minimal test cases, and adding regression tests. |
| [`resumable-implementation-plans`](.agents/skills/resumable-implementation-plans/SKILL.md) | Write and maintain living Markdown implementation plans that survive thread restarts, compaction, or multi-turn runs. |
| [`teamy-code-review`](.agents/skills/teamy-code-review/SKILL.md) | Review code changes, pull requests, and diffs against TeamyStyle guidance and Cloud Terrastodon design patterns. |
| [`teamy-mover`](.agents/skills/teamy-mover/SKILL.md) | Run planned, verified, resumable file reconciliation, copying, and deletion with the `teamy-mover` CLI instead of ad hoc PowerShell scripts. |
| [`teamy-skill-creator`](.agents/skills/teamy-skill-creator/SKILL.md) | Create or update personal skills in this repository, update `README.md`, and link each skill into the Windows user skills folder. |
| [`teamy-subs`](.agents/skills/teamy-subs/SKILL.md) | Find, download, extract, and convert subtitles for local media with the `teamy-subs` CLI. |
| [`teamy-voice-transcription`](.agents/skills/teamy-voice-transcription/SKILL.md) | Resolve common voice-transcription variants of "Teamy" across names, tools, repositories, and projects. |
| [`teamystyle`](.agents/skills/teamystyle/SKILL.md) | Apply TeamyStyle standards (Rust domain types, validated boundaries, CLI tooling, dependency vetting) from Teamy Docs. |
| [`windows-owned-handles`](.agents/skills/windows-owned-handles/SKILL.md) | Use `windows-rs` owned handle patterns (`windows::core::Owned` and built-in wrappers) in Rust Win32 code. |
| [`windows-temporary-secret-cleanup`](.agents/skills/windows-temporary-secret-cleanup/SKILL.md) | Stage temporary Windows credentials safely and schedule cleanup without exposing secrets in source, command arguments, or logs. |
| [`writing-prose`](.agents/skills/writing-prose/SKILL.md) | Write, edit, or review human-facing prose and UI copy for plain English, visual restraint, and clarity without AI writing or UI smells. |

## Usage

Each skill directory contains a `SKILL.md` file with YAML frontmatter (`name` and `description`) and optional supporting files.

On Windows, expose a skill to user-level agents with a directory junction under `%USERPROFILE%\.agents\skills`:

```powershell
$skillName = '<skill-name>'
$source = Join-Path '<repo-root>\.agents\skills' $skillName
$destination = Join-Path (Join-Path $env:USERPROFILE '.agents\skills') $skillName
New-Item -ItemType Junction -Path $destination -Target $source
```

## License

Licensed under the [Mozilla Public License 2.0](LICENSE).

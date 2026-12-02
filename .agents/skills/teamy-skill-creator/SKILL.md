---
name: teamy-skill-creator
description: Create or update Teamy's personal skills in the Skills repo and link them into the Windows user skills folder. Use for personal skill authoring on this machine.
---

# Teamy Skill Creator

Keep personal skill sources in `G:\Programming\Repos\skills\.agents\skills\<skill-name>` and expose each skill with a per-skill Windows junction at `%USERPROFILE%\.agents\skills\<skill-name>`. Keep broader standards and deep reference material in `G:\Programming\Repos\teamy-docs`, with skills acting as concise triggers and executable procedures.

1. Inspect `G:\Programming\Repos\skills` status and `%USERPROFILE%\.agents\skills` before editing. Use a lowercase, hyphenated folder name and create or update its `SKILL.md` with YAML frontmatter whose `name` matches the folder name and whose `description` clearly states when the skill applies. Add supporting files only when they have a concrete use.
2. For a new skill, confirm the user-folder destination does not exist, then create a Windows junction to the repo folder rather than copying it. If a destination already exists, verify its `LinkType` and `Target` before modifying.
3. Validate manually: check frontmatter and instructions, confirm the junction target, and read `SKILL.md` through the junction. Skip Python's `quick_validate.py` and do not install Python packages just to run it.
4. Apply `publishing-hygiene` (no secrets, non-Gmail personal email, real/family names, or hardcoded personal device names). Report the source file, junction, and repo changes; commit or push only when asked.

PowerShell junction command:

```powershell
$skillName = '<skill-name>'
$source = Join-Path 'G:\Programming\Repos\skills\.agents\skills' $skillName
$destination = Join-Path (Join-Path $env:USERPROFILE '.agents\skills') $skillName
New-Item -ItemType Junction -Path $destination -Target $source
```

# Hackathon Organization Skill

Public-shareable skills and planning assets for organizing internal hackathon activities across OpenClaw and Codex.

## Goal

This repository holds reusable skill instructions, activity planning templates, and coordination notes for running practical internal hackathons without project-specific private context.

## Status

First skill implementation is available in `hackathon-organization-skill/`.

## Skill Package

- `hackathon-organization-skill/SKILL.md` contains the main trigger behavior, intake flow, decision rules, and output contract.
- `hackathon-organization-skill/references/` contains checklists, templates, pitfalls, beginner guidance, and the canonical output format.
- `dist/hackathon-organization-skill.zip` is a portable folder archive.
- `dist/hackathon-organization-skill.skill` is the same zip-format archive with a `.skill` extension for tools that accept skill archives.
  - PowerShell `Expand-Archive` does not accept `.skill` directly; rename or copy it to `.zip` for manual inspection.

Validation:

```bash
python ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py hackathon-organization-skill
```

Quality checks:

- `qa-reports/hackathon-organization-skill-qa-2026-05-18.md`
- `qa-reports/hackathon-organization-skill-forward-test-2026-05-18.md`
- `qa-reports/hackathon-organization-skill-overall-qa-2026-05-18.md`

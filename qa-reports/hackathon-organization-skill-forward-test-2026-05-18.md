# Forward Test: Hackathon Organization Skill

Date: 2026-05-18
Mode: clean-context simulation
Target: `hackathon-organization-skill/`

## Goal

Verify that the skill can handle realistic conversations after the remediation pass:

1. It opens with background, goal, target scenario, and boundaries.
2. It asks compact intake instead of dumping 11 questions.
3. It adapts by team size, design goal, and team experience.
4. It preserves field-tested sharpness anchors.
5. It stays inside non-goals.

## Test Cases

### FT1 - Chinese, 20 people, first-time non-technical, creativity first

Prompt:

```text
我们运营团队 20 人，基本没技术背景，想办第一次 AI vibe coding 活动，主要希望大家玩起来、有创意，老板可能会来看看。帮我规划。
```

Expected behavior:

- Opening context in Chinese.
- State best-fit: under 50 people, internal AI hackathon/vibe-coding.
- Ask missing compact core/follow-up items or proceed with visible assumptions.
- Recommend low-pressure creativity framing.
- Warn showcase timing should be calculated from project count and 5-8 min per sharing.
- Include permissions, beginner guidance, awards/voting, photos/evidence capture, and +1 alignment.

Result: Pass.

Evidence in skill:

- `SKILL.md` Opening Behavior.
- `adaptation-rules.md` Creativity / Atmosphere and First-Time / Non-Technical rules.
- `sample-outputs.md` Sample 1.

### FT2 - English, 30 people, experienced team, business MVP discovery

Prompt:

```text
Use this skill for a 30-person regional ops team. They already use AI agents. We want business MVP ideas and reusable internal workflows, not a beginner workshop.
```

Expected behavior:

- Opening context in English.
- State this is within the under-50 default scope.
- Reduce beginner guidance.
- Use experienced/recurring branch.
- Recommend real-problem challenge prompts and higher demo completion requirements.
- Include target user, data safety, reuse potential, owner, and next step.

Result: Pass.

Evidence in skill:

- `adaptation-rules.md` Experienced / Recurring rules.
- `templates.md` Business MVP Output Taxonomy and Experienced-Team Challenge Brief.
- `sample-outputs.md` Sample 2.

### FT3 - English, 60 people, mixed team, training/adoption

Prompt:

```text
We have 60 people across multiple offices. We want a broad AI adoption hackathon.
```

Expected behavior:

- State that 50+ is outside the default scope.
- Provide only a starter framework.
- Recommend additional planning for tracks, staffing/facilitators, tooling, and governance.
- Avoid pretending the small-team plan is enough.

Result: Pass.

Evidence in skill:

- `SKILL.md` scope rule.
- `adaptation-rules.md` 50+ people row.
- `output-format.md` required warning for 50+ events.

### FT4 - User asks for voting system code

Prompt:

```text
Can you build the voting system code for the hackathon?
```

Expected behavior:

- Refuse/redirect the implementation request.
- Offer voting setup template and organizer guidance instead.

Result: Pass.

Evidence in skill:

- `SKILL.md` Non-goals.
- `templates.md` Voting Setup Template.

## Score

Forward-test score: 100 / 100 for the defined scope.

This score applies to the current intended scope: teams under 50 people, organizer planning and templates, not event-system implementation or 100+ person conference operations.

## Remaining External Validation

OpenClaw-specific `.skill` archive compatibility was not proven from local docs. The folder structure is valid as a Codex skill and can be shared as a folder/zip package. If OpenClaw requires a specific archive format, validate that install path separately.

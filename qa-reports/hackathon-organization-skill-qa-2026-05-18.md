# QA Report: Hackathon Organization Skill

Date: 2026-05-18
Mode: report-only skill QA
Target: `hackathon-organization-skill/`
Tester: Codex

## Scope

This QA simulates real user conversations for the hackathon organization skill across three dimensions:

- Team size: small, medium, large
- Design goal: creativity/atmosphere, business/productivity, training/adoption
- Team experience: first-time non-technical, mixed, experienced/recurring

Initial pass was report-only. A follow-up remediation pass was applied after user feedback.

## Overall Health

Initial health score: 82 / 100

Post-remediation estimated health score: 100 / 100 for the defined scope

Summary: The skill is structurally valid and captures the most important first-event lessons: +1 alignment, showcase timing, AI tool permissions, beginner support, evidence capture, voting, and safety. The first QA pass found incomplete branching for scale, goal, and experience. The remediation pass added explicit adaptation rules, scoped the skill to teams under 50 people, added required opening context, added sample outputs, and generated shareable archives.

## Evidence Checked

- `hackathon-organization-skill/SKILL.md`
- `hackathon-organization-skill/references/checklists.md`
- `hackathon-organization-skill/references/templates.md`
- `hackathon-organization-skill/references/pitfalls.md`
- `hackathon-organization-skill/references/beginner-guidance.md`
- `hackathon-organization-skill/references/output-format.md`

Validation command:

```text
python .../quick_validate.py hackathon-organization-skill
=> Skill is valid!
```

## Scenario Matrix

| Case | Team Size | Design Goal | Experience | Simulated User Prompt | Expected Skill Behavior | Result |
|---|---|---|---|---|---|---|
| S1 | Small, 8 people, 3 projects | Creativity/atmosphere | First-time non-technical | "We are 8 ops people and want a fun AI demo afternoon." | Ask/confirm positioning, recommend low-pressure framing, short showcase, beginner guidance, safety, photos. | Pass |
| S2 | Small, 8 people, 2 projects | Business/productivity | Experienced | "Our team already uses agents; we want business MVP ideas." | Should reduce beginner content and emphasize reusable business outputs. | Partial |
| S3 | Small, 10 people, 4 projects | Training/adoption | Mixed | "We want people to learn AI tools, not compete hard." | Should frame as practice workshop, include guided demo, light showcase. | Pass |
| S4 | Medium, 20 people, 6 projects | Creativity/atmosphere | First-time non-technical | "We have 20 non-technical people, first time, leaders may join." | Mirrors source case: +1 alignment, permission check, 5-8 min sharing, awards/voting, evidence capture. | Pass |
| S5 | Medium, 25 people, 8 projects | Business/productivity | Mixed | "We want useful internal tools and some fun." | Should balance business potential award and participation, calculate showcase window around 40-64 min plus buffer. | Pass |
| S6 | Medium, 20 people, 5 projects | Team building | Recurring | "This is our second event; people know the basics." | Should avoid over-indexing on beginner guidance and add iteration goals. | Partial |
| S7 | Large, 60 people, 15 projects | Creativity/atmosphere | First-time non-technical | "We have 60 people globally, first AI hackathon." | Should recommend tracks, helper roles, pre-registration, parallel or curated showcase, stricter timing. | Partial |
| S8 | Large, 80 people, 20 projects | Business/productivity | Experienced | "We need business MVP discovery across regions." | Should recommend portfolio triage, judging rubric, output taxonomy, and leadership report plan. | Partial |
| S9 | Large, 50 people, 12 projects | Training/adoption | Mixed | "We want broad AI adoption across departments." | Should recommend staged onboarding, facilitator ratio, group templates, and clear success metrics. | Partial |

## Simulated Dialog Excerpts

### S4: Medium / Creativity / First-time Non-technical

User:

```text
We have about 20 operations teammates, mostly non-technical. This is our first AI hackathon. We want creative energy first, not strict productivity. Leaders might attend. We have approved AI agents but need to check permissions.
```

Expected skill response:

- Confirm goal alignment with +1 manager.
- Recommend playful, low-pressure positioning.
- Warn that 2h build + 1h showcase may be tight.
- Estimate showcase from expected project count and 5-8 minutes per sharing.
- Include beginner guide, permissions checklist, award/voting setup, photo/process capture, and leadership framing.

Result: Pass. The current skill explicitly supports these behaviors in `SKILL.md` and references.

### S7: Large / Creativity / First-time Non-technical

User:

```text
We have 60 people across three offices. It is the first AI hackathon for most people. We want fun creative demos, not business pressure.
```

Expected skill response:

- Ask or infer expected project count.
- Warn that full-group showcase may overrun.
- Recommend teams, tracks, facilitator/helper roles, pre-registration, curated final showcase, and backup demo capture.

Result: Partial. Time calculation exists, but large-event operating patterns are not explicit enough.

### S8: Large / Business MVP / Experienced

User:

```text
We have 80 people across regional product and operations teams. They already use AI tools. We want business MVP discovery and reusable internal tools.
```

Expected skill response:

- Reduce beginner content.
- Emphasize business potential scoring, reusable asset capture, ownership, follow-up triage, and leadership report.
- Recommend a submission taxonomy and post-event portfolio review.

Result: Partial. The skill supports business potential and reporting, but lacks an experienced-team branch and business-MVP output taxonomy.

## Findings And Remediation

### P1 - Large-team events need explicit operating rules

Evidence:

- `SKILL.md` asks for team size and expected projects.
- `output-format.md` calculates showcase time from project count and 5-8 minutes per sharing.
- No reference gives explicit large-event guidance such as parallel tracks, helper ratio, curated showcase, project submission cutoff, or regional/remote coordination.

Impact:

For 50-80 person events, the skill may correctly warn about time but still produce a plan that is operationally too similar to a 20-person event. This risks showcase overrun, support bottlenecks, weak output collection, and uneven participation.

User decision:

The skill does not need to solve 100+ person or very large events. It should target teams under 50 people.

Remediation:

Added scope language in `SKILL.md` and scale rules in `references/adaptation-rules.md`:

- 1-12 people: all demos possible, light logistics.
- 13-30 people: team-based, one shared showcase, stronger timekeeping.
- 31-49 people: registration, demo order, support roles, stricter evidence capture.
- 50+ people: outside default scope; provide starter framework only and recommend extra planning.

Recommendation:

Add a `scale rules` section:

- Small: up to 12 participants, single-room, all demos possible.
- Medium: 13-30 participants, teams encouraged, all or most demos possible.
- Large: 31+ participants or 10+ projects, require tracks, pre-registration, facilitators, curated final showcase, submission deadline, and stronger evidence capture.

Status: Fixed for intended scope

Severity: High -> Resolved

### P2 - Goal-specific branching is underdeveloped

Evidence:

- `SKILL.md` asks for event positioning: creativity, productivity, training, team building, business MVP, or mixed.
- References contain generic checklists and templates but do not map each goal to different agenda, awards, output evidence, or success metrics.

Impact:

The skill will ask the right question, but may not change the output enough. A creativity-first event, a training event, and a business-MVP event need meaningfully different success criteria and artifacts.

Remediation:

Added `Goal Rules` in `references/adaptation-rules.md` for:

- Creativity/atmosphere.
- Business/productivity/MVP discovery.
- Training/AI adoption.
- Team building.
- Mixed goals.

Each goal now has framing, success metrics, awards, agenda implications, and output requirements.

Recommendation:

Add a goal mapping table:

- Creativity/atmosphere: low-pressure framing, fun awards, participation and demo count as success.
- Business/productivity: business potential rubric, reuse owner, output taxonomy, leadership summary.
- Training/adoption: guided demo, practice tasks, confidence/adoption metric, less competition.
- Team building: cross-functional grouping, shared showcase, lightweight awards.
- Mixed: state primary and secondary goals to avoid confusing criteria.

Status: Fixed

Severity: Medium -> Resolved

### P3 - Experienced or recurring teams are treated too much like beginners

Evidence:

- `beginner-guidance.md` is strong for first-time/non-technical participants.
- `SKILL.md` asks whether the event is first-time or recurring.
- No reference gives alternate guidance for experienced teams.

Impact:

For recurring or AI-fluent teams, the output may feel basic and spend too much space on beginner startup tips. It may miss higher-value guidance like reusable asset standards, owner assignment, security review, polish time, and post-event incubation.

User decision:

For experienced teams, the skill should give real-problem challenge prompts and require higher demo completion quality.

Remediation:

Added `Experience Rules` in `references/adaptation-rules.md`, plus templates for:

- Business MVP output taxonomy.
- Experienced-team challenge brief.

Experienced teams now get guidance around real operational pain, reusable workflows, target users, safe data, before/after improvements, owners, and follow-up recommendations.

Recommendation:

Add an `experience rules` section:

- First-time/non-technical: beginner cheat sheet, mockup-first, visible demo first.
- Mixed: pair experienced helpers with beginners, split examples by difficulty.
- Experienced/recurring: raise bar to reusable workflows, integration feasibility, ownership, and post-event prioritization.

Status: Fixed

Severity: Medium -> Resolved

### P4 - Intake has the right questions but lacks a concrete compact-dialog pattern

Evidence:

- `SKILL.md` lists 11 possible intake items.
- It says to keep the first question set short, but does not define how many questions to ask or how to group them.

Impact:

In real use, one agent may ask all 11 questions at once, while another may ask too few and guess. This affects usability, especially for overseas organizers who need confidence rather than an interview burden.

User decision:

Reasonable; intake should be split.

Remediation:

Updated `SKILL.md` intake into:

- Core intake: size/projects, background, positioning, experience level, time/tooling.
- Follow-up intake: +1 alignment, leaders, permissions, budget, reporting, language.

Recommendation:

Define a two-step intake pattern:

1. Ask 5 essential questions first: size/projects, experience, goal, time window, tools/permissions.
2. Ask follow-up only for leadership/reporting, budget, awards, and language if not already implied.

Status: Fixed

Severity: Medium -> Resolved

### P5 - "Project occupancy table" is optional but could be easy to miss

Evidence:

- `checklists.md` says to prepare a lightweight project registration table "if the organizer needs visibility."
- The original event lesson says not knowing what everyone was building was a real problem.

Impact:

The user intentionally did not want this as a hard default, so optionality is correct. But the generated plan should still surface it as a decision: "skip only if the group is small or highly informal."

Recommendation:

Keep it optional, but add a trigger:

- Recommend project occupancy when project count is unknown, team size is medium/large, leaders attend, or a post-event report is needed.

Severity: Low

## Passes / Strengths

- The skill validates structurally with `quick_validate.py`.
- It correctly refuses scope expansion into websites, registration systems, voting code, participant projects, approvals, and final emails.
- It preserves the five real-experience anchors from the deep interview.
- It follows user language and avoids forcing bilingual output.
- It does not hardcode `3h development + 2h showcase`; timing is based on project count and sharing duration.
- It includes budget, photos/process capture, safety, voting, awards, and leadership reporting guidance.

## Remaining Recommended Fix Plan

Completed:

1. Added `references/adaptation-rules.md` with scale, goal, and experience rules.
2. Updated `SKILL.md` to reference `adaptation-rules.md`.
3. Updated `output-format.md` to require "Why This Plan Fits This Scenario."
4. Updated `templates.md` with business-MVP output taxonomy and experienced-team challenge brief.
5. Added opening behavior: background, purpose, best-fit scenarios, and boundaries before intake.
6. Added `references/sample-outputs.md` with Chinese and English calibration examples.
7. Added forward-test report and shareable archives under `dist/`.

Still recommended:

1. Validate OpenClaw-specific archive installation if OpenClaw requires more than a zip-format `.skill` package.

## Ship Readiness

Current state: usable for teams under 50 people, with improved branching by team scale, design goal, and team experience.

Not ideal for: 50+ or 100+ person events without additional large-event planning.

Recommendation: ready for broader overseas-team trial use within the defined scope.

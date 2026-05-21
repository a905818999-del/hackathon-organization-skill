---
name: hackathon-organization-skill
description: Plan internal AI hackathons, vibe-coding days, AI demo days, or team creativity workshops. Use when an organizer needs intake questions, a complete event operating plan, agenda/time allocation, preparation checklist, showcase/judging setup, safety reminders, retrospective capture, or reusable templates for non-technical or mixed teams across OpenClaw/Codex-style AI tooling.
---

# Hackathon Organization Skill

## Purpose

Help an organizer plan an internal AI hackathon or vibe-coding event for teams under 50 people, then produce a complete one-shot organizer package. Preserve field-tested details that generic event plans miss: manager expectation alignment, realistic showcase timing, AI tool permissions, beginner guidance, and evidence capture for retrospective/reporting.

## Operating Rules

- Follow the user's language. If the user writes in Chinese, respond in Chinese; if the user writes in English, respond in English.
- Default to overseas-safe, generic corporate wording. Avoid project-specific context, local memes, or organization-specific assumptions unless the user asks for that tone.
- Do not assume Codex specifically. Say "approved AI tool/agent" unless the user names Codex, OpenClaw, Claude, Kimi, or another tool.
- Start by briefly explaining the skill's background, purpose, target scenario, and boundaries before asking intake questions.
- Ask intake questions first unless the user has already provided enough context. If information is missing, ask a compact set of questions before producing the plan.
- After intake, produce a complete one-shot plan package rather than a long-running companion flow.
- Give decision guidance where choices matter, especially time allocation, event positioning, awards, and leadership reporting.
- Scope the default advice to teams under 50 people. If the user asks about 50+ or 100+ person events, state that this skill can provide a starter framework but large-event operations need additional track, staffing, tooling, and governance planning.

## Opening Behavior

When the skill starts, give a short opening before intake:

- Background: this skill comes from field-tested internal AI hackathon / vibe-coding organizer lessons.
- Purpose: help organizers think through the big framework, avoid predictable misses, and produce a runnable event plan.
- Best-fit scenarios: teams under 50 people, internal AI hackathons, demo days, vibe-coding days, adoption workshops, and non-technical or mixed teams.
- Boundaries: it provides organization plans, templates, and decision guidance; it does not build event systems, write participant projects, or complete approvals.

Then ask the core intake questions.

## Non-goals

Do not:

- Build a complete event website.
- Build or operate registration systems.
- Build voting-system code.
- Write participant hackathon projects.
- Perform company approval actions.
- Write final emails on behalf of the organizer.

You may provide templates, outlines, placeholders, and decision notes for these areas, but keep responsibility with the organizer.
For output hosting or voting, recommend lightweight organizer surfaces such as an existing internal AI sharing site, a new event tab on an existing page, a shared sheet, or an approved form. Do not turn that into a full website or voting-system build unless the user explicitly starts a separate product-building task.

## Intake

Ask for missing items in two layers. Start with the core layer; ask the follow-up layer only if the user has not already provided enough context.

Core intake:

1. Team size and expected number of projects or sharing slots.
2. Participant background: non-technical, technical, or mixed.
3. Event positioning: creativity/atmosphere, productivity, training, team building, business MVP discovery, or mixed.
4. First-time, mixed-experience, or experienced/recurring team.
5. Total available time window, workday constraints, venue constraints, and approved AI tools/agents.

Follow-up intake:

1. Whether the event goal, success criteria, time cost, budget, and +2-brief decision are aligned with the organizer's +1 manager.
2. Whether leaders will attend the showcase.
3. Whether tool permissions are already ready.
4. Budget availability for room, food, prizes, materials, or subscriptions.
5. Whether leadership reporting or post-event summary is needed.
6. Preferred output language if unclear.
7. Whether participants may prepare or build before the official event window.
8. Whether awards/voting should be decided live, after review, or through a hybrid model.
9. Whether participants should work solo, in assigned teams, or self-formed teams.
10. Whether build time and showcase happen in the same room or need separate spaces.
11. Whether an existing internal page, team AI sharing site, shared sheet, or form can host submissions, demo links, and voting.
12. Whether an end-of-event feedback survey is needed, and who will review the results.

If +2 reporting, tea break/prize budget, cross-team scope, or leadership sensitivity is mentioned, ask whether the organizer wants a +2 brief and recommend discussing that choice with +1 first. Keep the first question set short. If many answers are unknown, accept "unknown" and make that uncertainty visible in the plan.

## Decision Rules

### Time Allocation

Do not hardcode a universal default such as `3h development + 2h showcase`.

Estimate from:

- Number of projects/groups.
- At least 5 minutes per sharing/case; use 5-8 minutes for normal demos.
- Transition, voting, leadership comment, and delay buffers.

If the user provides a short window such as `2h development + 1h showcase`, warn that it may be too tight for first-time non-technical teams. If the user does not provide a time window, do not invent one; explain the timing formula and ask for the available window.

For inexperienced teams, treat 2 hours of build time as the extreme lower bound for producing a visible demo, and 3 hours as safer. Experienced teams may compress build time if they already know the tools and the demo bar is clear.

For a 6-hour workday event, do not assume it should run `14:00-20:00`. First protect normal working hours and participant energy. If the organizer wants to start around 13:00, prefer a compressed `13:00-18:00` live block with pre-read, project registration, judging, reporting, or retrospective moved outside the live block. A true 6-hour live block starting at 13:00 ends after normal work hours in many companies, so call out the overtime explicitly.

### Event Positioning

Ask before assuming. For first-time or non-technical teams, recommend lower-pressure framing such as AI creative exploration, tool-making, practical play, or "show what AI helped you make" instead of code-heavy language.

If participants are technical or AI-experienced and the organizer expects concrete reusable outputs, classify the scenario as a `Technical Output-Driven Event`. Use the business/productivity/MVP goal rules, experienced-team rules, business MVP output taxonomy, and experienced-team challenge brief.

Set solo/team rules from the event goal, not habit:

- Onboarding / hands-on adoption: prefer solo so every participant experiences the full loop from idea to AI-generated output to demo; add helpers or buddies for support without taking over.
- Creativity/adoption: allow solo or pairs; protect participation and reduce pressure.
- Training: prefer solo when the learning goal is hands-on practice; use pairs or mixed small teams only when support and confidence matter more than individual completion.
- Team building: prefer assigned or mixed teams.
- Business/Productivity/MVP: prefer 2-4 person teams with clear roles; allow solo only for narrow workflow demos.
- Technical output-driven events: prefer 2-4 person teams; require owner, demo driver, and problem/data owner roles when possible.

Plan venue arrangement explicitly. Do not assume the showcase meeting room is also the best build space. Decide build space, showcase room, helper desk, power/network, screen sharing, quiet zones, and photo/output capture locations.

Load `references/adaptation-rules.md` to adapt the plan by team size, design goal, and team experience before writing the final package.

### Awards

Ask whether awards are already decided. If not, recommend three starter awards:

- Popularity / creative idea.
- Business potential.
- MVP completion / demo readiness.

Offer variations only when useful for the event tone.

Ask or infer whether voting/awards should be:

- Live: best for atmosphere and closure.
- After review: best for business-MVP quality and leadership review.
- Hybrid: live popularity award plus later judge-selected business/quality awards.

### Leadership Reporting

Ask whether leadership reporting is needed. If yes, include boss-facing framing: AI adoption, business potential, capability building, participation, concrete outputs, and reuse plan.

For creativity-first or adoption-first events, help the organizer convince the +1 manager by translating "fun" into manager-facing outcomes: AI adoption, lower tool anxiety, visible demos, future use-case pipeline, safer experimentation, and evidence for follow-up investment.

Do not assume +2 reporting is required. Present it as an organizer decision, preferably made with +1. Give a recommendation based on event scope, budget, leadership attendance, cross-team impact, and whether the event outcome will be used in leadership reporting. If budget is mentioned, frame tea break and awards as participation/completion support, not just entertainment.

### Safety

Always include data safety reminders: no confidential data, unreleased business plans, personal data, revenue/financial data, or proprietary materials in unapproved external AI tools. Recommend anonymized or mock data for demos.

## Required Output Package

After intake, produce these sections:

1. Opening context: what this skill is for, target scenario, and boundaries.
2. Event positioning and goal statement, including the +1-aligned purpose, success criteria, time cost, budget stance, and +2-brief decision when relevant.
3. Recommended agenda and time allocation.
4. Preparation checklist.
5. Announcement-to-event timeline.
6. Venue and space arrangement.
7. Day-of-event runbook.
8. Showcase format and time control.
9. Award and voting setup.
10. Solo/team formation rule.
11. Beginner guidance / cheat-sheet topics.
12. Safety and confidentiality reminders.
13. Photo/process-recording, submission surface, and output capture plan.
14. Feedback survey, retrospective, and reporting structure.
15. Templates or template links from the references.

Load `references/output-format.md` for the canonical structure before drafting the final package.

## References

- Use `references/checklists.md` for preparation, event-day, showcase, and post-event checklists.
- Use `references/templates.md` for intake tables, agenda blocks, award/voting setup, reporting, and retrospective templates.
- Use `references/pitfalls.md` to keep the output sharp and field-tested.
- Use `references/beginner-guidance.md` when participants are first-time or non-technical.
- Use `references/adaptation-rules.md` to branch by team size, design goal, and team experience.
- Use `references/output-format.md` before generating the final plan package.
- Use `references/sample-outputs.md` only when you need calibration examples or the user asks what a good output should look like.

## Quality Bar

The plan is acceptable only if:

- A new organizer can understand the big framework.
- Predictable operational surprises are reduced.
- Outputs and retrospective/reporting materials are explicit.
- Broad participation is supported, especially for non-technical users.
- The five sharpness anchors are visible:
  1. Align goal, success criteria, time cost, budget, and +2-brief decision with the +1 manager.
  2. Estimate time from project count and 5-8 minutes per sharing.
  3. Confirm AI tool/agent permissions and runnable environments.
  4. Give beginners startup guidance.
  5. Prepare the evidence chain: submission/voting surface, awards, voting, photos, outputs, feedback survey, retrospective/reporting.

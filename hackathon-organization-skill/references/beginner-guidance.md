# Beginner Guidance

Use this when participants are first-time, non-technical, or mixed-background. Keep guidance practical and confidence-building.

## Core Message

Participants do not need to "know coding" first. They need to describe a small outcome clearly, ask the AI tool/agent for a visible first version, then iterate.

## Vibe-Coding Fast Start

Use this as the organizer's beginner mini-workshop. It is designed for people who need to make something visible quickly.

1. **Write the vibe first**: describe the desired interaction or outcome in one paragraph. Who uses it? What should happen on screen? What is the smallest impressive version?
2. **Make the smallest visible demo**: ask for a one-file page, mockup, image workflow, spreadsheet helper, or simple prototype before asking for complex logic.
3. **One change at a time**: ask for one feature or one visual improvement per prompt. Do not give the AI a long feature list.
4. **Run or view after every change**: do not let the AI make many changes before checking whether the demo still works.
5. **Paste errors back plainly**: copy the exact error or screenshot description and ask the AI to explain why it breaks and give the smallest fix.
6. **Use screenshots for UI repair**: describe what looks wrong or paste a screenshot if the tool supports it. Ask for spacing, hierarchy, and layout fixes.
7. **Drop stubborn details**: if a small UI detail eats time, move on and protect the demo.
8. **Reset when stuck**: if the AI loops on the same issue, ask it to summarize the current problem and start a fresh chat with that summary.
9. **Keep a working version**: save/copy a working demo before asking for risky changes.

## Recommended First Projects

- Single-file HTML webpage or mini game.
- Simple UI mockup.
- Image generation workflow.
- Spreadsheet helper or formula generator.
- Text rewrite / summary workflow.
- Local data cleanup demo with mock data.
- Lightweight chatbot or prompt assistant.
- One-slide demo explaining a workflow.

## Mockup-First Flow

1. Ask the AI tool to create a static mockup of the final screen or output.
2. Review layout and wording before adding logic.
3. Add one feature at a time.
4. Keep a working version before requesting major changes.
5. If the result breaks, ask the AI to return to the last working version and patch only one issue.

## Useful Participant Prompts

```text
I am not technical. Help me create the simplest visible demo for this idea: [idea].
Use one file if possible. Explain how I can run or show it.
```

```text
First create a mockup only. Do not add complex logic yet. Make it easy to demo in 3 minutes.
```

```text
The UI looks rough. Improve spacing, hierarchy, labels, and visual polish without changing the function.
```

```text
Here is the error I see: [error]. Explain what it means in plain language and give the smallest fix.
```

```text
Reduce the scope so I can finish a demo today. Keep only the most impressive visible part.
```

```text
Explain why this breaks in plain language. Then give me the smallest safe fix. Do not rewrite unrelated parts.
```

```text
Here is the vision: [one paragraph]. Break it into 3 small steps. Do not move to step 2 until step 1 works.
```

## UI And Image Guidance

- Ask for a mockup before asking for full functionality.
- For visual demos, prioritize clear screens, readable text, and obvious interaction.
- For generated images, remind participants to avoid confidential art, unreleased assets, or protected IP unless company policy allows it.

## Demo Preparation

Ask each participant/team to prepare:

- One-sentence problem or idea.
- What AI helped create.
- Live demo or recorded fallback.
- What worked.
- What they would improve next.
- Whether it could become a reusable workflow or tool.

## Community-Informed Notes

Public beginner guides and community discussions commonly emphasize the same pattern: describe the goal clearly, build a tiny prototype, test after each change, paste errors back to the AI, keep prompts small, and document the project vision so the AI does not drift. Treat these as practical habits, not formal engineering doctrine.

Reference signals used for this section:

- DataCamp beginner guide: goal -> AI output -> run/review -> adjust/fix loop.
- Tom's Guide beginner tips: start with a simple project, test quickly, and add features one at a time.
- Reddit vibe-coding community discussions: document the vision, test after each change, use small prompts, and ask the AI to explain failures.

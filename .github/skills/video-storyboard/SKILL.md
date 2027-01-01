---
name: video-storyboard
description: Turn a written video brief, scene idea, or script into a timed shot plan and a production-ready prompt for a video-generation model.
---

# Video storyboard

Translate the user's requirements into a visually clear, temporally feasible video plan and a copyable generation prompt.

## Workflow

1. Extract the intended audience, message, subject, action, setting, visual tone, duration, aspect ratio, target model, sound needs, references, and hard constraints from the brief.
2. Preserve the user's core concept and all explicit requirements. Do not add plot, branding, dialogue, or visual elements that change the intended message.
3. Resolve missing details conservatively. Ask a concise question only when a missing decision would materially change the result; otherwise state a practical assumption.
4. Build a short sequence of visual beats appropriate to the duration. Give each beat one readable action or reveal, and avoid packing in more activity than the model can render.
5. Add shot size, camera behavior, subject movement, lighting, transitions, and sound only where they improve clarity or serve the brief.
6. Check that durations add up to the requested runtime, movements are physically plausible, and adjacent shots maintain subject, wardrobe, prop, location, and lighting continuity.
7. Output the timed shot plan and one clean, directly usable prompt. Include negative constraints only when they prevent a likely failure.

## Output

Use the user's language. Prefer:

- **Assumptions** only when useful.
- A compact shot table with time range, visual beat, and camera/action notes.
- A copyable final prompt adapted to the named model.

If no model is named, use model-neutral language and avoid unsupported parameter syntax. Do not claim that the prompt guarantees a particular result.

Create a storyboard image only when the user requests one and an approved image-generation tool is available. If generated, keep its panels aligned with the shot plan and preserve character, wardrobe, prop, and location continuity.

## Quality check

- The brief's primary subject and message remain recognizable.
- Each shot advances the scene rather than repeating information.
- The timing fits the requested duration.
- Camera instructions do not conflict with the action.
- The ending has a clear final image or action.
- Text, logos, dialogue, music, and sound are included only when requested or supported by the brief.

Inspired by the public [Video Storyboard skill](https://github.com/agentara/skills/tree/main/skills/aigc/video-storyboard); this file is an original repo-local workflow.

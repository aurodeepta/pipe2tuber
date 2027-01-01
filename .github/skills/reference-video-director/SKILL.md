---
name: reference-video-director
description: Turn a scene brief and optional character, wardrobe, location, or motion references into a continuity-aware video prompt for the user's target model.
---

# Reference video director

Use supplied assets as visual sources of truth while turning the user's scene requirements into a feasible video prompt.

## Workflow

1. Extract the story beat, subjects, relationships, setting, duration, target model, camera perspective, audio needs, and explicit constraints.
2. Map each supplied reference to its intended role. Preserve the user's asset labels and do not treat a style reference as an identity reference.
3. Lock only the identity and scene details the user wants preserved: face and appearance, wardrobe, props, location layout, time of day, lighting, or camera perspective.
4. Translate abstract emotions into a small sequence of visible actions and reactions. Keep dialogue brief and plausible for the requested runtime.
5. Use a few readable physical actions, clear blocking, and motivated camera movement. Avoid complicated choreography or unnecessary cuts.
6. Adapt the prompt to the target model's known workflow. When model capabilities are uncertain, avoid unsupported controls and keep the prompt model-neutral.
7. Check temporal fit, continuity, eye-lines, reflections, physical interaction, audio instructions, and the requested ending.

## Output

Return a copyable prompt in the user's language. Use a short continuity block and timed beats when useful. Preserve the story's distinctive choices; do not replace the user's premise with a generic romance or advertisement template.

If details are missing, infer conservative defaults rather than requiring a long questionnaire. Ask only when a missing detail is essential to choosing the scene or output.

## Quality check

- Reference identities, garments, props, and environment stay consistent.
- Actions have visible causes and readable results.
- The camera perspective agrees with what the viewer is meant to see.
- Dialogue, pauses, and movement fit the runtime.
- No extra characters, logos, subtitles, music, or scene changes appear without a reason in the brief.

Inspired by the public [Reference Video Director project](https://github.com/sgyno09-source/reference-video-director). This is an original repo-local workflow, not a copy of that project's unlicensed skill text.

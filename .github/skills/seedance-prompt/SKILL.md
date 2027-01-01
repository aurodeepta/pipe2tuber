---
name: seedance-prompt
description: Write or improve Seedance video prompts from creative briefs, including image/video references, timed action, and continuation requests.
---

# Seedance prompt writer

Turn the user's brief into an executable Seedance prompt without changing its story or inventing platform capabilities.

## Workflow

1. Identify the requested output: text-to-video, image-to-video, video continuation, or another workflow explicitly supported by the user's setup.
2. Extract the subject, action, setting, intended mood, duration, aspect ratio, audio, references, and constraints.
3. Keep any user-provided reference labels and ordering exactly as supplied. Describe the role of each reference (for example, identity, opening frame, motion, or visual style) without swapping their functions.
4. Describe a clear action progression. Use time ranges when multiple beats or precise timing matter; otherwise write a concise continuous description.
5. State only the continuity requirements relevant to the scene, such as identity, clothing, object appearance, environment, motion direction, and lighting.
6. For a continuation, begin from the supplied clip's ending state and carry forward its action and camera movement; do not restart the scene unless requested.
7. Review for conflicting camera directions, too many simultaneous actions, timing that exceeds the duration, and details unsupported by the brief.

## Prompt format

Return a directly copyable prompt in the user's language unless they request another language. A useful order is:

1. Main subject and scene.
2. Action and temporal progression.
3. Camera and composition.
4. Visual treatment and lighting.
5. Sound or spoken words, if requested.
6. Continuity and failure-prevention constraints.

Do not assume a fixed duration limit, reference count, aspect ratio, audio feature, or prompt syntax. If an exact platform setting matters, ask the user or qualify it as something to verify in their current Seedance interface.

If editing an existing prompt, preserve its distinctive ideas and make the smallest changes needed to improve clarity, continuity, and renderability.

## Final check

- References are labeled and used consistently.
- The requested action is understandable in the allotted time.
- Camera movement and subject movement can coexist.
- No unrequested captions, logos, soundtrack, or dialogue were introduced.
- The prompt does not ask for a close imitation of a copyrighted character or brand identity; use a distinct original design when needed.

Inspired by the public [Seedance 2.0 prompt-engineering skill](https://github.com/nolanx-ai/nolanx.ai/tree/main/skills/sd2-pe); the upstream file referred to unavailable prompt-template resources, so this is a self-contained original workflow.

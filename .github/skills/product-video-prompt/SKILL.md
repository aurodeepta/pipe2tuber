---
name: product-video-prompt
description: Turn product, launch, or advertising requirements into a polished video-generation prompt with a clear visual story and brand-safe product details.
---

# Product video prompt writer

Convert the product brief into a focused commercial video prompt that communicates the requested value and preserves the product's recognizable details.

## Workflow

1. Extract the product and its intended audience, primary benefit, supporting features, desired brand impression, call to action, duration, aspect ratio, target model, and required assets.
2. Keep claims, labels, and product behavior within what the user provided. Do not invent performance claims, certifications, UI, or brand assets.
3. Select one visual concept that supports the positioning. Use the user's brand guidance when available; otherwise choose a restrained style and state the assumption briefly.
4. Plan a simple visual arc: establish the product, demonstrate one or two benefits, and end on a clear product or message reveal. Match the number and complexity of beats to the runtime.
5. Specify the product's shape, color, material, and visible marks consistently. If reference images are supplied, identify what each should control and preserve the supplied labels.
6. Add camera, lighting, motion, transitions, music, sound effects, and voiceover only when they support the brief. Keep any spoken line short enough for the runtime.
7. Adapt formatting to the named generation model. If none is named, produce a model-neutral prompt and avoid invented syntax or hard character limits.

## Output

Provide a brief concept summary if helpful, followed by a timed sequence and a copyable prompt. Keep mandatory brand and product details explicit; avoid overloading the prompt with decorative adjectives.

Do not execute shell commands, install a generator CLI, upload assets, or start video generation as part of writing a prompt. Only do those actions if the user separately requests them and the required tools and approvals are available.

## Quality check

- The main product benefit is immediately legible.
- Product appearance remains consistent across shots.
- Visuals support rather than distract from the product.
- All claims and brand details come from the user or supplied references.
- The final frame communicates the requested product, brand, or call to action.
- Text-heavy packaging or logos are not left to unreliable generated typography when a supplied asset can be referenced instead.

Informed by the public [Seedance Product Video project](https://github.com/op7418/Seedance-Product-Video). This is an original repo-local workflow, not a copy of that project's unlicensed skill text.

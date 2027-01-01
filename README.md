# pipe2tuber
AI Content Generator Pipeline

## Prompt-writing skills

Copilot-compatible prompt-writing skills are in `.github/skills/`:

- [Video storyboard](.github/skills/video-storyboard/SKILL.md): turn a creative brief into a timed shot plan and video prompt.
- [Seedance 2.0 prompt writer](.github/skills/seedance-prompt/SKILL.md): structure Seedance prompts around ordered references, action beats, and continuity.
- [Product video prompt writer](.github/skills/product-video-prompt/SKILL.md): convert product requirements into a polished commercial video prompt.
- [Reference video director](.github/skills/reference-video-director/SKILL.md): preserve visual identity and scene continuity while adapting a brief to a target video model.

The Seedance and product skills write prompts only; they do not install or invoke generation CLIs. The storyboard skill creates a storyboard image only when an image-generation tool is available and requested.

The skills are original repo-local workflows informed by the linked public projects, not verbatim copies. Two upstream projects did not publish a license with the referenced skill files, and one referenced prompt-template set was unavailable.

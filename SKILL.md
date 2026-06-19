---
name: korean-ai-retouch
description: Korean AI beauty portrait retouch workflow for user-provided photos, especially when the user asks for 韩系修图, 女生修图, AI 精修, 小红书感, 骨相调整, 奶油肌, 小 V 脸, 大眼, 窄鼻, or wants to match an ideal reference image. Use to analyze reference-vs-source differences, derive retouch parameters, build image-edit prompts, and iterate portrait edits while preserving identity, pose, clothing, scene, and age.
---

# Korean AI Retouch

Use this skill to turn a user-provided portrait into a polished Korean AI beauty-photo style, or to analyze why a reference edit looks better than an attempted edit.

## Core Workflow

1. Identify the edit target and any reference image.
2. If a reference is provided, compare it against the source across face shape, eyes, nose, lips, skin, makeup, hair, lighting, background, crop, and overall AI strength.
3. Translate the comparison into parameter ranges using `references/parameter-presets.md` when the user asks for values, differences, or repeatable settings.
4. Ask at most one clarification only if the target strength is unclear. Otherwise choose the closest preset:
   - `Natural Korean`: recognizable daily-photo polish.
   - `Ideal Korean AI`: strong social-media beauty retouch.
   - `Max AI Doll`: extreme stylized look, only when the user explicitly wants it.
5. Use image editing, not pure generation, when a user provides a photo. Preserve identity and the original scene unless the user asks otherwise.
6. After each output, summarize what changed and offer a focused next increment such as stronger V-line, bigger eyes, whiter skin, softer nose, or more background blur.

## Default Retouch Direction

For the user's established ideal, use `Ideal Korean AI`:

- Small smooth oval/V-line face.
- Narrower lower face and cleaner jawline.
- Softer cheekbones with fuller lifted midface.
- Larger round-almond eyes, brighter catchlights, subtle aegyo-sal.
- Slimmer nose bridge, smaller refined nose tip, reduced nostril prominence.
- Soft pink gradient lips.
- Porcelain/creamy white skin with heavy texture cleanup.
- Dark glossy tidy hair.
- Slightly darker and blurrier background for subject separation.

## Prompt Rules

When editing a portrait, include these invariants:

- Preserve the same person enough to remain recognizable.
- Preserve age, ethnicity, pose, outfit, jewelry, hand placement, props, background, and crop unless explicitly changed.
- Keep anatomy realistic, especially hands, arms, candle flames, food, accessories, and hair edges.
- Remove visible UI text, watermarks, or "before/after" labels only if the user asks or if they are clearly screenshot artifacts.
- Avoid complete face swap, changed age, changed ethnicity, plastic skin, warped hands, melted props, or overly sharp eyes.

Use a compact edit prompt shaped like:

```text
Use case: identity-preserve
Asset type: portrait retouch preview
Input image: the uploaded portrait is the edit target.
Primary request: Retouch this portrait into <preset> Korean AI beauty-photo style while preserving <identity, age, pose, outfit, props, scene, crop>.
Facial structure edits: <face, jaw, cheekbones, midface, chin, symmetry>.
Feature edits: <eyes, aegyo-sal, lashes, nose, lips>.
Skin and makeup: <skin strength, whitening, blush, contour, highlights>.
Hair/background: <hair polish, lighting, background blur/darkening>.
Constraints: <identity and anatomy preservation; no text/watermark; avoid artifacts>.
```

## Reference Use

Read `references/parameter-presets.md` when:

- The user asks for parameter differences or numeric strength.
- The user wants to reproduce a prior ideal look.
- The first result is not strong enough and needs calibrated iteration.
- The task involves explaining why one edit looks more Korean, more AI, or more 小红书.

## Safety And Taste

Keep edits non-explicit and beauty-focused. Do not sexualize a subject, especially if age is uncertain. Do not present attractiveness, ethnicity, or facial structure as objective worth; frame all changes as a chosen style.

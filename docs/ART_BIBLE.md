# Art Bible — [Project Name]

> Replace every bracketed placeholder before generating assets or running visual polish passes.
> This document is the single visual and feel constraint for the entire project.

## Core Identity

| Dimension | Specification |
| :--- | :--- |
| **Worldview / Setting** | [e.g., Miniature cozy toy city] |
| **Target Emotion / Tone** | [e.g., Warm, tactile, playful, crisp] |
| **Character / Model Shape Language** | [e.g., Rounded, plump, moderately exaggerated silhouettes] |
| **Materials** | [e.g., Matte plastic, soft painted wood — no wet/photorealistic PBR] |
| **Lighting** | [e.g., Soft warm key light from upper-left, cool fill, unified direction] |
| **Color Palette** | [e.g., Low-saturation environment colors; vivid focal/interactive colors] |
| **Camera / Perspective** | [e.g., Fixed isometric / 3/4 view, consistent FOV] |
| **UI Style** | [e.g., Rounded corners (12px), unified shadow token, consistent component set] |
| **Motion / Animation** | [e.g., Light, bouncy, snappy — no sluggish linear fades] |

## Locked Tokens

- **Primary Palette (Focal / Interactive):** `[#HEX]`, `[#HEX]`, `[#HEX]`
- **Environment / Background Palette (Muted):** `[#HEX]`, `[#HEX]`
- **Semantic Colors (Success / Warning / Danger):** `[#HEX]`, `[#HEX]`, `[#HEX]`
- **Typography:** `[Display font]`, `[Body / UI font]`, minimum readable size `[px/pt]`
- **Corner Radii:** Cards `[px]`, Buttons `[px]`, Modals `[px]`
- **Shadow Direction:** Matches key light (`[x]px [y]px [blur]px rgba(...)`)
- **Easing Curves:**
  - Tap / Press feedback: `[e.g., 60–90ms ease-out scale 0.94 -> 1.0]`
  - Select / Highlight: `[e.g., 120ms overshoot 1.06]`
  - Movement: `[e.g., ease-in-out cubic]`
  - Reward / Clear: `[e.g., pop + particles + SFX synchronized]`

## Visual Hierarchy Rule

When opening any core screen:
1. **First glance:** Core gameplay / interactive area.
2. **Second glance:** Current objective / progress.
3. **Third glance:** Secondary controls, shop, settings, badges.

## Explicit Prohibitions ("Anti-AI-Slop Rules")

- Do **not** mix photorealistic, flat vector, and stylized 3D assets in the same scene.
- Do **not** add gratuitous gradients, outlines, drop shadows, glow, and particles all at once to a single UI element.
- Do **not** introduce long unskippable animations on frequent player actions.
- Do **not** mass-produce levels/skins before the **home screen + 1 benchmark level** pass human review.

## Approved Reference Assets

- Character / object turnaround: `[path/to/reference]`
- Environment mood board: `[path/to/reference]`
- UI component kit: `[path/to/reference]`

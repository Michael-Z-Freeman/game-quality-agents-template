---
trigger: always_on
---

# Art Bible & Polish Guardrails

- Always treat `docs/ART_BIBLE.md` as authoritative for art style, palette, materials, lighting, camera angle, UI styling, and motion feel.
- Never invent a new visual style per asset or per screen; stay inside the existing design tokens.
- Prefer restraint over decoration: remove competing noise before adding new effects.
- Every interactive action must have clear, timely feedback (visual + motion + audio hook).
- Reusable feedback (tap, select, clear, combo, fail, win) must live in shared components/helpers rather than duplicated per screen.
- During quality-polish passes, do **not** add unrelated gameplay features or batch-generate extra content before the benchmark level passes human review.
- Keep builder and reviewer roles separated: never score your own changes as "passed."

---
name: game-quality-audit
description: Structured game quality checklist and weighted scoring rubric covering art consistency, control feel, animation feedback, UI design, core gameplay, sound design, and performance. Activate when auditing, polishing, or running QA acceptance on a game build.
---

# Game Quality Audit Checklist & Rubric

Use this checklist and rubric to turn subjective "feels cheap" feedback into actionable, repeatable checks.

> **Important:** Weights below are early-stage reference values, **not** industry standards. Adjust them for your genre, and never treat a numeric score as a substitute for human playtesting.

## 1. Acceptance Checklist

### Art Check
- [ ] Characters, environment, props, and UI share one unified style (`docs/ART_BIBLE.md`).
- [ ] Color palette is harmonious; background is muted relative to focal elements.
- [ ] Materials and lighting direction are consistent across assets.
- [ ] No obvious mismatched or "pieced-together" AI assets.

### Interaction Check
- [ ] Inputs respond immediately (no perceptible lag).
- [ ] Every action gives clear visual, motion, and/or audio feedback.
- [ ] Hitboxes / touch targets prevent accidental mis-taps.
- [ ] Animations do not unnecessarily block or delay player input.

### Motion / Animation Check
- [ ] Animations have pacing and rhythm (crisp light actions, weighty key actions, ceremonial rewards).
- [ ] No over-reliance on sluggish linear transitions.
- [ ] Particle effects and visual noise are restrained and purposeful.
- [ ] No unnecessary dead time or waiting between interactions.

### Overall Experience Check
- [ ] Home screen is visually appealing and clearly prioritized (gameplay → goal → secondary).
- [ ] Benchmark / Level 1 objective is immediately understandable.
- [ ] Completing a level or key goal feels rewarding.
- [ ] A human playtester wants to keep playing.

## 2. Reference Scoring Rubric

| Dimension | Default Weight | Score (0–100) | Evidence / Notes |
| :--- | :---: | :---: | :--- |
| Art Consistency | 20% | — | |
| Control Feel | 20% | — | |
| Animation Feedback | 15% | — | |
| UI Design | 15% | — | |
| Core Gameplay | 15% | — | *(Requires human playtest)* |
| Sound Design | 10% | — | |
| Performance | 5% | — | |
| **Weighted Total** | **100%** | — | |

## 3. Optimization Loop

1. Run the build and capture **before** screenshots of the home screen + benchmark level.
2. Score strictly (never let the builder agent grade its own work).
3. Produce a prioritized fix list (`P0` / `P1` / `P2`) — **no unrelated feature additions**.
4. Execute only the approved fixes.
5. Re-run, capture **after** screenshots from the exact same views, and compare.
6. Update `docs/ART_BIBLE.md` and save any reusable feedback components.
7. Stop at the **human playtest gate** before scaling out more levels/content.

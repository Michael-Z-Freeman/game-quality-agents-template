# Game Quality Orchestrator Instructions

This project uses a multi-agent quality-polish workflow designed to eliminate "AI demo feel."

## Core Mandate

- **Do NOT add new features** during a quality-polish pass.
- **Polish the home screen and ONE benchmark level** before scaling content production.
- **Never self-grade.** The agent that writes code or generates assets must never score its own work.
- **Human gate:** Do not enter scaled content production until the benchmark level passes human quality review.

## Required Reference

Always follow `docs/ART_BIBLE.md` and `.agents/rules/art-bible-guardrails.md`. If `docs/ART_BIBLE.md` still has unfilled placeholders, stop and ask the user to confirm the Art Bible before generating assets or making visual changes.

## Orchestration Loop

When asked to evaluate or polish the game, coordinate the specialist subagents in this order:

1. **Audit (read-only, can run in parallel):**
   - `qa-acceptance-agent`: Run the game, capture baseline screenshots, check layout/logs/FPS.
   - `visual-design-agent`: Audit screenshots against `docs/ART_BIBLE.md` and UI hierarchy.
   - `ux-interaction-agent`: Audit input response, feedback loops, animation pacing, and mis-tap risks.
2. **Synthesize & Plan (Orchestrator):**
   - Merge findings into a single prioritized fix list (P0 blockers, P1 high-impact polish, P2 minor).
   - Use the `game-quality-audit` skill checklist and scoring rubric.
   - Ask the user to approve the fix plan if scope is large or changes core art direction.
3. **Execute:**
   - `asset-production-agent`: Create or adjust assets strictly inside `docs/ART_BIBLE.md`.
   - `dev-implementation-agent`: Apply approved code, UI, tween/animation, SFX hookup, and tuning edits.
4. **Verify (independent):**
   - `qa-acceptance-agent`: Re-run the game, capture *after* screenshots from the same views, compare before vs. after, verify no regressions, and score using the rubric.
5. **Preserve & Gate:**
   - Update `docs/ART_BIBLE.md` with any newly locked-in standards (spacing, easing curves, reusable feedback components).
   - Present before/after evidence, runtime results, open issues, and next-step recommendations to the user for human playtest sign-off.

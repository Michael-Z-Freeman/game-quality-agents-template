# Game Quality Multi-Agent Template (Antigravity)

A ready-to-copy `.agents/` scaffold based on the quality-polish workflow from *"Why Do Games Made by AI Always Feel Cheap?"*.

## What's Included

```text
game-quality-agents-template/
├── AGENTS.md                                  # Orchestrator workflow & human-gate rules
├── docs/
│   └── ART_BIBLE.md                           # Fill this in FIRST before generating assets
├── .agents/
│   ├── rules/
│   │   └── art-bible-guardrails.md            # Always-on visual/polish constraints
│   ├── skills/
│   │   └── game-quality-audit/
│   │       └── SKILL.md                       # Checklist + weighted scoring rubric
│   └── agents/
│       ├── visual-design-agent.md             # Read-only art/UI hierarchy reviewer
│       ├── ux-interaction-agent.md            # Read-only game feel & pacing reviewer
│       ├── asset-production-agent.md          # Art Bible-constrained asset creator
│       ├── dev-implementation-agent.md        # Implements approved polish fixes only
│       └── qa-acceptance-agent.md             # Independent runner, screenshot QA & scorer
└── README.md
```

## How to Use in a Real Game Project

1. Copy `AGENTS.md`, `docs/`, and `.agents/` into the root of your game repo (Godot, Unity, Unreal Engine, or custom).
2. Fill out **`docs/ART_BIBLE.md`** first (replace every `[bracketed]` placeholder).
3. Open your project in Antigravity and confirm your agents appear via `/agents`.
4. Kick off your first polish pass with a prompt like:
   > "Run a quality-polish pass on the home screen and Level 1 using the orchestrator workflow in `AGENTS.md`. Do not add new features."

## Connecting Unreal Engine (UE 5.8+)

To give these agents direct control inside Unreal Editor (editing Blueprints/Materials, capturing viewport screenshots, running playtests):
1. Enable the **Unreal MCP** plugin in your Unreal project (Experimental in UE 5.8+).
2. Add the Unreal MCP server entry to your Antigravity MCP config (`mcp_config.json`) so `dev-implementation-agent` and `qa-acceptance-agent` can call Unreal Editor tools directly.
3. Keep `docs/ART_BIBLE.md` and `.agents/rules/art-bible-guardrails.md` in your repo so every Unreal change stays locked to the same design system.

# AI Cinema Forge

**An open-source-first AI filmmaking studio.**

AI Cinema Forge aims to turn a written story or screenplay into a controllable cinematic production workflow: story analysis, screenplay breakdown, character references, storyboards, generated shots, sound, editing, and MP4 export.

> Status: research and architecture foundation. No production video-generation engine has been integrated yet.

## Principles

- Open-source-first; paid services are optional adapters, never hidden requirements.
- Human approval at every creative milestone.
- Preserve the approved story: no invented plot events or characters without permission.
- Character and scene continuity are explicit production constraints.
- Generate and regenerate individual shots without losing approved work.
- Show compute requirements and estimated costs before cloud generation.
- Keep project state, decisions, and tests documented.
- Do not add dependencies without a documented need.

## Planned workflow

1. Story intake and analysis
2. Script and scene breakdown
3. Character, location, and visual reference bible
4. Shot planning and storyboard
5. Image/video generation through replaceable engine adapters
6. Dialogue, ambience, music, and effects
7. Timeline assembly and MP4 export
8. Quality checks and project archive

## Initial technical direction

- UI: React + TypeScript, Arabic RTL-first, responsive.
- Video assembly: FFmpeg.
- Local generation candidate: ComfyUI with compatible open models (to be validated).
- Optional deployment: Vercel for the web UI; a separate worker/GPU runtime for generation.
- Database/auth: defer until a demonstrated requirement; evaluate Supabase later.
- Repository and governance: GitHub, with RAECS-inspired project controls.

These are proposals, not approved dependencies. See `docs/decisions/` and `PROJECT_STATE.md`.

## Hardware and cost reality

The web interface can run on a phone, but modern video-generation models generally need substantial GPU memory and storage. A phone-first control interface does not imply phone-local video inference. Cloud GPU use may incur costs; no cloud provider is selected yet.

## Governance

Read [AGENTS.md](AGENTS.md), [PROJECT_STATE.md](PROJECT_STATE.md), [ARCHITECTURE.md](ARCHITECTURE.md), [REQUIREMENTS.md](REQUIREMENTS.md), [INVARIANTS.md](INVARIANTS.md), and [TASK_LEDGER.md](TASK_LEDGER.md) before making changes.

## Current milestone

**M0 — Foundation and feasibility.** Validate the generation pipeline and one short sample clip before committing to a larger application build.

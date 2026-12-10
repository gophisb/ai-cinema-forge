# AI Cinema Forge

**An open-source-first AI filmmaking studio.**

AI Cinema Forge aims to turn a written story or screenplay into a controllable cinematic production workflow: story analysis, screenplay breakdown, character references, storyboards, generated shots, sound, editing, and MP4 export.

> Status: research and architecture foundation. The open media stack has been curated in documentation, but no engine or model has been installed, benchmarked, or integrated into a running application.

## Principles

- Open-source-first; paid services are excluded from the baseline.
- Human approval at every creative milestone.
- Preserve the approved story: no invented plot events or characters without permission.
- Character and scene continuity are explicit production constraints.
- Generate and regenerate individual shots without losing approved work.
- Show compute requirements and estimated costs before any future paid/cloud generation.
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

## Curated open stack

The architecture baseline is recorded in [docs/architecture/SELECTED_OPEN_STACK.md](docs/architecture/SELECTED_OPEN_STACK.md), with a machine-readable inventory in [config/open-stack.yaml](config/open-stack.yaml).

- Primary video benchmark: Wan 2.2 TI2V-5B
- Workflow runtime candidate: ComfyUI
- Reference-image candidate: FLUX.1 schnell
- Optional pose/identity controls: ControlNet and PuLID
- Arabic speech benchmark: VoxCPM2
- MP4 assembly: FFmpeg
- Optional post-processing: RIFE and Real-ESRGAN
- Secondary video benchmark: LongCat-Video
- Meta AI research watch: SAM 3 (optional post-production research), V-JEPA 2 (research-only), Movie Gen (research reference only)

The Meta research assessment and reusable agent skill are documented in:
- [Meta AI research assessment](docs/research/META_AI_RESEARCH_ASSESSMENT_2026-12-10.md)
- [Meta AI research intelligence skill](skills/meta-ai-research-intelligence/SKILL.md)

These are research candidates, not installed dependencies. Code and model-weight licenses are checked separately. The stack selection does not provide free GPU compute; no cloud host or paid service is selected.

## Architecture boundary

See [docs/architecture/ENGINE_ADAPTER_CONTRACT.md](docs/architecture/ENGINE_ADAPTER_CONTRACT.md). Project data and shot specifications remain model-neutral. Do not put model weights, generated media, credentials, or large checkpoints in this Git repository.

## Hardware and cost reality

The web interface can run on a phone, but modern video-generation models generally need substantial GPU memory and storage. A phone-first control interface does not imply phone-local video inference. Wan's documented 720p single-GPU baseline is at least 24 GB VRAM. Free hosted GPU quotas are variable and not guaranteed. No paid GPU job or subscription is authorized.

## Governance

Read [AGENTS.md](AGENTS.md), [PROJECT_STATE.md](PROJECT_STATE.md), [ARCHITECTURE.md](ARCHITECTURE.md), [REQUIREMENTS.md](REQUIREMENTS.md), [INVARIANTS.md](INVARIANTS.md), and [TASK_LEDGER.md](TASK_LEDGER.md) before making changes.

The repository includes the reusable Meta research instructions at `skills/meta-ai-research-intelligence/SKILL.md`. Research findings never authorize installation, model downloads, or cloud execution by themselves.

## Current milestone

**M0 — Foundation and feasibility.** Curate the stack, pin exact revisions/licenses, establish a feasible no-cost execution environment, and validate one short sample before building the application.

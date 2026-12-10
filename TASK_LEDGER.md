# Task Ledger

## M0 — Foundation, stack curation and feasibility

- [x] Confirm public repository and default branch.
- [x] Inspect initial repository contents and governance files.
- [x] Record product direction and engineering constraints.
- [x] Record Runway Free-plan video-generation blocker.
- [x] Create preliminary open media stack research inventory with primary-source license references.
- [x] Verify official Wan 2.2 TI2V-5B ↔ ComfyUI workflow path and hardware caveats.
- [x] Confirm LongCat-Video feature scope and identify unresolved VRAM requirement.
- [x] Confirm VoxCPM2 lists Arabic; record Algerian dialect as an unproven benchmark requirement.
- [x] Curate a small composable stack and document primary/secondary roles.
- [x] Add machine-readable component registry and model-neutral adapter contract.
- [x] Add manual GitHub Actions → Kaggle notebook sync scaffold using `--no-run` only.
- [x] Add private Kaggle notebook metadata template and secret-handling instructions.
- [x] Record sync-only boundary and unverified status in project state.
- [ ] Configure Kaggle credentials as GitHub Actions secrets.
- [ ] Run sync-only workflow and verify notebook is saved on Kaggle without execution.
- [x] Refactor the notebook into a single guided Kaggle run with one approved reference-image upload.
- [ ] Pin exact upstream commits, model revisions, weight hashes and license snapshots.
- [ ] Establish available GPU host specifications or compare no-cost options.
- [x] Pin ComfyUI source commit and official Wan 2.2 workflow-template repository commit.
- [ ] Run technical smoke test in Kaggle: model load, sample, decode and MP4 inspection (requires the user to start the GPU notebook session).
- [ ] Generate and review one five-second cinematic sample.
- [ ] Complete Arabic MSA / Algerian Darija speech benchmark.
- [ ] Review technical validity and cinematic quality as separate acceptance gates.

## M1 — Product specification

- [ ] Approve detailed user journeys and screen map.
- [ ] Approve project data model and asset lifecycle.
- [ ] Approve frontend and API architecture based on evidence.
- [ ] Select storage and job-queue approach only when justified.

## M2 — MVP implementation

- [ ] Story and screenplay workspace.
- [ ] Scene breakdown and approval.
- [ ] Character/location continuity bible.
- [ ] Shot planner and preview queue.
- [ ] First ComfyUI/Wan adapter.
- [ ] VoxCPM2 speech adapter after benchmark.
- [ ] Timeline and MP4 export.
- [ ] Mobile usability and recovery tests.

## Decision log

- Baseline excludes paid APIs, paid subscriptions, credit purchases and paid cloud jobs.
- Open weights do not provide free GPU compute; no GPU host is selected.
- Primary video benchmark: Wan 2.2 TI2V-5B; official 720p single-GPU guidance is at least 24 GB VRAM.
- Workflow runtime candidate: ComfyUI; audit GPL-3.0 obligations and custom nodes separately.
- Reference-image candidate: FLUX.1 schnell only; do not substitute FLUX.1-dev.
- ControlNet is optional; checkpoint licenses must be checked individually.
- PuLID is conditional on base-model compatibility and exact weight license.
- VoxCPM2 lists Arabic; Algerian Darija quality is unverified.
- FFmpeg is required for assembly; document build flags and codec obligations.
- RIFE and Real-ESRGAN are optional post-processors, not mandatory dependencies.
- LongCat-Video is the secondary candidate; target VRAM/runtime remain unverified.
- LTX-2.x, HunyuanVideo 1.5, SkyReels V2 and CogVideoX are not approved for the initial baseline pending license/terms review.
- Kaggle sync is manual-only and must retain `--no-run`; any GPU execution requires a separate explicit approval.
- Kaggle credentials belong only in GitHub Actions secrets; never commit `kaggle.json`, keys or tokens.
- No upstream source code has been vendored and no runtime dependencies have been installed.

- [x] Fix duplicate full-size model download/copy in the Kaggle notebook.
- [x] Correct the text encoder repository to match the official Wan 2.2 ComfyUI template.
- [x] Correct the ComfyUI SaveVideo dynamic-combo API input and remove a widget-only KSampler field.
- [x] Add native-node preflight, ComfyUI job diagnostics, FFprobe validation and SHA-256 provenance output.
- [ ] Execute the corrected notebook on a Kaggle GPU and inspect the first MP4 (not yet run).

- [x] Merge the corrected first-video notebook and its operating instructions into `main` (PR #4).


## Duaa seven-shot production path (2026-12-09)

- [x] Inspect current `main` and preserve the existing single-image smoke-test notebook.
- [x] Verify the pinned ComfyUI Wan 2.2 latent node supports an optional start image, enabling text-to-video with no uploaded still.
- [x] Add `experiments/kaggle/duaa_story_7shots.ipynb` on branch `feat/duaa-seven-shot-t2v`.
- [x] Include seven fictional, non-graphic shot prompts, portrait clip generation, FFmpeg assembly, Algerian Arabic TTS via `edge-tts==7.4.2`, synthetic ambient music, and FFprobe validation.
- [x] Syntax-check notebook Python cells and validate notebook JSON.
- [ ] Import and run the seven-shot notebook on Kaggle GPU.
- [ ] Inspect generated MP4 for motion quality, visual consistency, audio sync, and story fidelity.
- [ ] Revise individual prompts or shots only after reviewing actual outputs.

The Kaggle GPU run remains a manual user-started step; no paid cloud job or API has been authorized.


## Meta AI research integration (2026-12-10)

- [x] Review the official Meta AI Research index and relevant official repositories/publications.
- [x] Add `skills/meta-ai-research-intelligence/SKILL.md` with source verification, licensing, hardware, and approval gates.
- [x] Assess SAM 3 / SAM 3.1 as an optional post-production segmentation/tracking candidate only.
- [x] Assess V-JEPA 2 as research-only video-understanding work, not a generator.
- [x] Keep Movie Gen as a research reference unless an official runnable release and compatible terms are verified.
- [x] Update the machine-readable stack registry, selected stack documentation, and README.
- [x] Merge the research-only integration into `main` through PR #6.
- [ ] Benchmark SAM 3 only after separate approval, checkpoint access, license review, and target-GPU compatibility checks.
- [ ] Define a measurable V-JEPA 2 evaluation task before considering any runtime experiment.

No Meta model was installed or run. No generation dependencies, model weights, paid compute, or cloud jobs were added.

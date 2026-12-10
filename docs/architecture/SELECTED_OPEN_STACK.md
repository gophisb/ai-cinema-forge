# Curated Open Media Stack

Status: curated architecture baseline — NOT installed, downloaded, benchmarked, or production-approved.
Decision date: 2026-12-10.

## Decision summary

| Layer | Selected project | Role | License / caveat | Decision |
|---|---|---|---|---|
| Video generation | [Wan 2.2](https://github.com/Wan-Video/Wan2.2), TI2V-5B | First text-to-video and image-to-video baseline | Official model repository states Apache-2.0. Official 720p single-GPU path documents at least 24 GB VRAM. | PRIMARY — benchmark first |
| Workflow runtime | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Execute repeatable workflows | GPL-3.0; audit custom nodes separately. | PRIMARY — runtime candidate |
| Still references | [FLUX.1 schnell](https://github.com/black-forest-labs/flux) | Character, location, costume and prop references | Schnell is Apache-2.0; do not substitute FLUX.1-dev. | SELECTED |
| Pose / structure | [ControlNet](https://github.com/lllyasviel/ControlNet) | Pose, depth and composition control | Check each checkpoint license separately. | OPTIONAL |
| Identity conditioning | [PuLID](https://github.com/ToTheBeginning/PuLID) | Improve character identity consistency | Verify checkpoint terms and base-model compatibility. | CONDITIONAL |
| Arabic speech | [VoxCPM](https://github.com/OpenBMB/VoxCPM), VoxCPM2 | Dialogue and narration | Apache-2.0 stated by project; Arabic listed, Algerian Darija quality unproven. | ARABIC BENCHMARK |
| Assembly | [FFmpeg](https://github.com/FFmpeg/FFmpeg) | Mux, trim, subtitle and encode MP4 | Build flags determine LGPL/GPL obligations. | REQUIRED UTILITY |
| Frame interpolation | [RIFE](https://github.com/hzwer/ECCV2022-RIFE) | Optional motion smoothing | MIT code; inspect model files. | OPTIONAL |
| Upscaling | [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | Optional frame enhancement | BSD-3-Clause code; verify weights. | OPTIONAL |
| Secondary video | [LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) | Long-video, continuation and I2V comparison | Repository states MIT for weights; target VRAM/runtime unknown. | SECONDARY |
| Video segmentation / tracking | [Meta SAM 3](https://github.com/facebookresearch/sam3) | Optional subject masks, object isolation and tracking after generation | Custom SAM License; gated checkpoints; official setup currently documents Python 3.12+, PyTorch 2.7+, CUDA 12.6+. | RESEARCH-ONLY — optional post-production candidate |
| Video understanding | [Meta V-JEPA 2](https://github.com/facebookresearch/vjepa2) | Possible future analysis/understanding experiments | Majority MIT, with separately licensed components; audit exact assets. Not a generator or turnkey quality scorer. | RESEARCH-ONLY |

## Meta AI research integration

The official [Meta AI Research index](https://ai.meta.com/research/) is now a monitored research source, not an automatic dependency source.

- [SAM 3 / SAM 3.1](https://github.com/facebookresearch/sam3): the only current Meta candidate with a direct potential post-production role. It may be evaluated later for segmentation and tracking; it is not part of the first-video path.
- [V-JEPA 2](https://github.com/facebookresearch/vjepa2): research-only until a measurable video-understanding task and benchmark are defined.
- [Movie Gen](https://ai.meta.com/research/movie-gen/): research reference for generation/editing/audio. No official runnable release with compatible terms was verified for this project.

The detailed assessment and integration gates are in [META_AI_RESEARCH_ASSESSMENT_2026-12-10.md](../research/META_AI_RESEARCH_ASSESSMENT_2026-12-10.md). The reusable agent instructions are in [meta-ai-research-intelligence skill](../../skills/meta-ai-research-intelligence/SKILL.md).

## Explicitly not selected

- LTX-2.x: model weights use the LTX-2.x Community License; not treated as unrestricted open source.
- HunyuanVideo 1.5: community license and territorial/usage restrictions require full review.
- SkyReels V2: community-license review required.
- CogVideoX: model-specific license and registration conditions require review.
- LivePortrait: auxiliary InsightFace detector weights have non-commercial restrictions unless replaced or separately licensed.
- Movie Gen: research reference only; a compatible official runnable model/checkpoint release was not verified in this assessment.
- Paid APIs, Runway generation, paid credits and mandatory subscriptions are excluded from the baseline.

## Integration topology

    Human-approved story and screenplay
        -> model-neutral scene and shot specifications
        -> FLUX.1 schnell reference images
             -> ControlNet pose/structure (optional)
             -> PuLID identity conditioning (conditional)
        -> ComfyUI workflow adapter
             -> Wan 2.2 TI2V-5B (primary)
             -> LongCat-Video (secondary, not enabled)
        -> generated shots with provenance metadata
        -> optional SAM 3 masks/tracking (future, not enabled)
        -> VoxCPM2 dialogue / narration (Arabic benchmark gate)
        -> FFmpeg timeline assembly and MP4 export
             -> RIFE / Real-ESRGAN only when justified by quality tests
        -> optional V-JEPA 2 analysis research (not on critical path)

## Why this stack

1. Wan 2.2 TI2V-5B is first because the official repository, license and ComfyUI workflow path are documented in the existing research record.
2. ComfyUI provides a replaceable workflow boundary; it must not own the project's data model.
3. FLUX schnell, ControlNet and PuLID address distinct reference-image needs. The latter two remain optional/conditional.
4. VoxCPM2 explicitly lists Arabic; Algerian Darija requires a human-reviewed benchmark.
5. FFmpeg provides deterministic assembly. RIFE and Real-ESRGAN are optional, not automatic.
6. LongCat is a genuine alternative, not a second mandatory engine.
7. SAM 3 is a possible later post-production tool, not a generation engine; its custom license, checkpoint access and GPU needs block immediate adoption.
8. V-JEPA 2 is research-only until it demonstrates value on a defined analysis task.

## Cost and deployment boundary

- The baseline must not require paid APIs, subscriptions, credits or paid cloud jobs.
- Open weights do not provide free GPU compute. No GPU host is selected.
- Free hosted GPU quotas are variable and not guaranteed.
- Android is the control/review device, not the assumed inference host.
- Never store model weights, generated media, secrets or large checkpoints in this Git repository.

## Acceptance gates

### License and provenance
- Pin upstream commit and exact model revision.
- Record license separately for code, weights, VAE, text encoder, adapters and auxiliary models.
- Reject unclear or incompatible assets until resolved.

### Runtime feasibility
- Record GPU, VRAM, RAM, disk, OS and runtime versions.
- Prove model load, sample generation, decode and MP4 export.
- Measure peak VRAM, wall time, dimensions, duration and failure rate.
- Treat Wan's documented 24 GB 720p single-GPU path as the conservative baseline.
- For SAM 3, separately verify access, terms, CUDA/PyTorch compatibility and short-clip inference before any post-production test.

### Creative quality
- Compare candidates using the same reference, prompt, duration and settings.
- Review prompt adherence, identity drift, anatomy, flicker, temporal coherence and camera motion.
- Evaluate Arabic MSA and Algerian Darija separately.
- Technical success and cinematic acceptance are separate gates.

## Current status

- [x] Curated component roles and initial selection recorded.
- [x] Primary and secondary video engines documented.
- [x] License and cost caveats recorded.
- [x] Meta AI research candidates assessed without installing dependencies.
- [ ] Exact revisions and hashes pinned.
- [ ] GPU host and runtime versions established.
- [ ] ComfyUI workflow smoke-tested.
- [ ] Wan sample generated and reviewed.
- [ ] VoxCPM2 Arabic/Darija benchmark completed.
- [ ] Engine adapter implemented and tested.
- [ ] MP4 export tested end-to-end.
- [ ] SAM 3 optional post-production feasibility benchmark (not approved/started).
- [ ] V-JEPA 2 analysis use case and benchmark (research only).

## Primary references

- Wan 2.2: https://github.com/Wan-Video/Wan2.2
- ComfyUI: https://github.com/Comfy-Org/ComfyUI
- Official ComfyUI Wan examples: https://github.com/comfyanonymous/ComfyUI_examples/tree/master/wan22
- FLUX: https://github.com/black-forest-labs/flux
- ControlNet: https://github.com/lllyasviel/ControlNet
- PuLID: https://github.com/ToTheBeginning/PuLID
- VoxCPM: https://github.com/OpenBMB/VoxCPM
- FFmpeg: https://github.com/FFmpeg/FFmpeg
- RIFE: https://github.com/hzwer/ECCV2022-RIFE
- Real-ESRGAN: https://github.com/xinntao/Real-ESRGAN
- LongCat-Video: https://github.com/meituan-longcat/LongCat-Video
- Meta AI Research: https://ai.meta.com/research/
- SAM 3: https://github.com/facebookresearch/sam3
- V-JEPA 2: https://github.com/facebookresearch/vjepa2
- Movie Gen: https://ai.meta.com/research/movie-gen/

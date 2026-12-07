# Open Media Stack Research — 2026-12-07

Status: preliminary desk research; candidates are NOT approved runtime dependencies.
Scope: open-source/open-weight tools for a cinematic story-to-MP4 production pipeline.
Policy: distinguish source-code license from model-weight license; verify the exact model revision and every bundled dependency before deployment.

## Executive findings

1. Wan 2.2 is the strongest first video-engine candidate for a license-first feasibility test: the official repository states Apache-2.0 for its models and documents TI2V-5B at 720p with a 24 GB VRAM single-GPU baseline. This is still far beyond the user's Android phone; generation requires a separate GPU host.
2. LongCat-Video is a strong secondary research candidate: its repository states MIT for model weights and includes long-video, continuation, image-to-video and avatar-oriented demos. Its practical VRAM requirement and generation speed remain unverified.
3. LTX-2.5 is technically attractive because it supports synchronized audio/video, but its code is Apache-2.0 while model weights are under LTX-2.x Community License. It must not be described as fully OSI-open; the license has commercial and other restrictions.
4. HunyuanVideo 1.5 and SkyReels V2 are conditional candidates only after a full territory/usage-license review. Hunyuan's published license expressly excludes the EU, UK and South Korea. Do not infer legal eligibility from the user's country without reviewing the complete agreement.
5. Build the system around replaceable engine adapters and a ComfyUI-compatible workflow layer. Do not couple project data or UI to one model.
6. The first sample should be a short, single-shot image-to-video test using one approved character reference. Multi-scene consistency comes later.

## Video generation candidates

| Candidate | Intended role | License evidence | Hardware / maturity notes | Preliminary status |
|---|---|---|---|---|
| Wan 2.2 TI2V-5B | Primary text+image-to-video baseline | Official model repository says Apache-2.0 | Official README says 720p 1280x704 and at least 24 GB VRAM for its single-GPU command; do not assume phone execution | P1 — test first |
| Wan 2.2 T2V/I2V A14B | Higher-capability text/image-to-video comparison | Apache-2.0 per official model repository | Official instructions cite 80 GB VRAM for the high-end single-GPU path | P2 — only with suitable GPU |
| LongCat-Video | Long video, continuation, I2V and avatar workflows | Official repository says MIT for model weights | 13.6B-class model; exact VRAM/runtime must be benchmarked on target host | P2 — investigate |
| LTX-2.5 | Audio-video generation and multi-shot workflows | Code Apache-2.0; weights LTX-2.x Community License | Do not conflate repository code license with weights license; review current license dated/amended 2026-11-11 | P2 — conditional |
| HunyuanVideo 1.5 | Video quality and lower-memory comparison | Tencent Hunyuan Community License, not standard OSI license | License explicitly excludes EU, UK and South Korea; review complete territorial definition and terms | P3 — legal gate |
| SkyReels V2 | Long/infinite-length film generation research | Skywork Community License, not plain Apache/MIT | Requires review of linked community agreement and model-specific restrictions | P3 — legal gate |
| Mochi 1 | Baseline open video research / comparison | Apache-2.0 | Earlier-generation model; quality and current workflow compatibility need direct test | P3 — comparison only |
| CogVideoX | Alternate text-to-video baseline | Model weights have a separate CogVideoX license; commercial use requires registration per model terms | Check each model variant and current registration procedure | P3 — conditional |

Official references:
- Wan 2.2: https://github.com/Wan-Video/Wan2.2
- Wan license: https://github.com/Wan-Video/Wan2.2/blob/main/LICENSE.txt
- Wan 2.2 TI2V-5B hardware instructions: https://github.com/Wan-Video/Wan2.2/blob/main/README.md
- LongCat-Video: https://github.com/meituan-longcat/LongCat-Video
- LongCat license: https://github.com/meituan-longcat/LongCat-Video/blob/main/LICENSE
- LTX-2: https://github.com/Lightricks/LTX-2
- LTX-2.5 license: https://github.com/Lightricks/LTX-2/blob/main/LICENSE-2_x
- HunyuanVideo 1.5 license: https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5/blob/main/LICENSE
- SkyReels V2: https://github.com/SkyworkAI/SkyReels-V2
- Mochi: https://github.com/genmoai/mochi
- CogVideo: https://github.com/THUDM/CogVideo

## Supporting production tools

| Layer | Candidate | Role | License / caution | Status |
|---|---|---|---|---|
| Workflow orchestration | ComfyUI | Node-based workflows and model execution; keeps model selection modular | Verify core and custom-node licenses individually; custom nodes can add dependencies | P1 — architecture candidate |
| Still-image generation | FLUX.1 [schnell] | Generate character/location/prop reference images | Official model card lists Apache-2.0; distinguish from FLUX.1 [dev], which is non-commercial | P1 — candidate |
| Pose / structure control | ControlNet | Control composition, pose and depth for reference images | Repository Apache-2.0; check each downloaded checkpoint separately | P2 — candidate |
| Character identity conditioning | PuLID | Help maintain identity in generated reference images | Code Apache-2.0; test compatibility with chosen base model and video workflow | P2 — candidate |
| Portrait animation | LivePortrait | Animate approved portrait references | Code MIT, but README warns InsightFace detection model weights are non-commercial; replace or separately license those models before commercial use | P3 — conditional |
| Relighting | IC-Light | Adjust lighting on reference images | Check model weights and dependencies separately; use only if lighting mismatch is a measured issue | P3 — optional |
| Arabic / multilingual TTS | VoxCPM2 | Dialogue and voice generation; repository lists Arabic among 30 languages | Repository and weights state Apache-2.0; benchmark Algerian Arabic pronunciation, dialect, emotion and voice consistency | P1 — Arabic benchmark |
| Audio-video generation | LTX-2.5 | Potential single-model synchronized picture/audio path | Same LTX community-license gate as above | P2 — conditional |
| Frame interpolation | RIFE | Smooth motion / increase frame rate | MIT repository license; test for warping/ghosting | P2 — post-processing candidate |
| Image/video upscaling | Real-ESRGAN | Upscale frames and improve detail | Repository BSD-3-Clause; inspect model weights and output artifacts | P2 — post-processing candidate |
| Final mux/render | FFmpeg | Assemble clips, audio, subtitles, encode MP4, inspect streams | Core mainly LGPL; optional GPL components change distribution obligations; choose build flags/codecs deliberately | P1 — production utility |

Official references:
- ComfyUI: https://github.com/comfyanonymous/ComfyUI
- FLUX.1 model licenses: https://github.com/black-forest-labs/flux
- ControlNet: https://github.com/lllyasviel/ControlNet
- PuLID: https://github.com/ToTheBeginning/PuLID
- LivePortrait: https://github.com/KlingAIResearch/LivePortrait
- IC-Light: https://github.com/lllyasviel/IC-Light
- VoxCPM2: https://github.com/OpenBMB/VoxCPM
- RIFE: https://github.com/hzwer/ECCV2022-RIFE
- Real-ESRGAN: https://github.com/xinntao/Real-ESRGAN
- FFmpeg license: https://github.com/FFmpeg/FFmpeg/blob/master/LICENSE.md

## First shortlist — not final adoption

- Video baseline: Wan 2.2 TI2V-5B.
- Second video comparison: LongCat-Video.
- Audio/visual alternative: LTX-2.5 only after license approval.
- Workflow: ComfyUI, subject to extension/dependency audit.
- Character/reference stills: FLUX.1 schnell.
- Arabic dialogue: VoxCPM2, subject to dialect benchmark.
- Final assembly: FFmpeg.
- Optional quality pass: RIFE and Real-ESRGAN after baseline tests prove a need.

## Feasibility constraints

- The user's Android phone is the control/review device, not the assumed inference host.
- No local GPU specifications have been established. Do not claim any model will run until GPU model, VRAM, RAM, disk and operating environment are known.
- The official Wan TI2V-5B 24 GB VRAM guidance is the current conservative baseline for its documented single-GPU path.
- Cloud GPU is not free merely because model weights are open. Any paid host requires an explicit cost estimate and user approval before provisioning or execution.
- Vercel is suitable only as a possible web control-plane host; it is not a GPU video-generation runtime.
- No database, queue, storage provider, UI framework, model runtime or custom node is approved by this research note.

## Standardized benchmark to run later

Use the same source image, prompt, aspect ratio, duration and output settings across candidates. Record:
- exact repository commit / model revision and license URL;
- GPU model, VRAM peak, system RAM, disk use and generation time;
- resolution, frame count, FPS, clip duration and file size;
- prompt adherence, subject identity drift, anatomy defects, temporal flicker, camera motion and scene coherence;
- audio presence/synchronization where supported;
- reproducibility (seed/settings) and failure rate.

Test 1: one 5-second cinematic shot from one approved character/location reference. No multi-scene film until this passes.

## Unresolved research

- Verify ComfyUI native support and custom-node maintenance for each shortlisted model at the time of implementation.
- Inspect complete current licenses for HunyuanVideo, SkyReels, LTX and all auxiliary model weights.
- Benchmark Arabic (MSA and Algerian dialect) using user-approved text and voice references.
- Confirm LongCat-Video VRAM and runtime from official documentation or controlled benchmark.
- Evaluate storage, resumable jobs, queue, GPU host security and media retention only after M0 proves a viable generation route.

## Sources checked

Primary project repositories and license files linked above; supporting comparison context:
- https://github.com/Wan-Video/Wan2.2
- https://github.com/meituan-longcat/LongCat-Video
- https://github.com/Lightricks/LTX-2
- https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5
- https://github.com/SkyworkAI/SkyReels-V2
- https://github.com/OpenBMB/VoxCPM
- https://github.com/FFmpeg/FFmpeg

Research date: 2026-12-07.


## Verification addendum — ComfyUI integration and practical limits (2026-12-07)

### Wan 2.2 TI2V-5B: integration confirmed, hardware statement qualified

- The official Wan repository states TI2V-5B supports both text-to-video and image-to-video, 720p-class 1280x704 output at 24 FPS, and a documented single-GPU path requiring at least 24 GB VRAM (with model offload and CPU text encoder options).
- The official Wan repository also states that Wan 2.2 was integrated into ComfyUI in July 2025.
- ComfyUI's official example repository provides separate 5B text-to-video and image-to-video workflow files and identifies the required diffusion model, VAE and text encoder assets.
- Therefore, integration is not merely speculative: there is an official ComfyUI workflow path. Exact compatibility must still be pinned to a ComfyUI version, workflow revision and model file hashes before a reproducible deployment.
- Some community memory guides claim much lower VRAM with native offloading or quantized files. These are configuration-specific, not a replacement for the official 24 GB baseline. Do not promise that 8 GB or any particular low-memory GPU will work without a measured smoke test.

### LongCat-Video: strong features, hardware gap remains

- The official repository documents a 13.6B model supporting text-to-video, image-to-video and video continuation, plus long-video and interactive generation demos.
- The repository describes 720p/30 FPS output and long-video generation, and its published code license is MIT.
- The repository's public README and requirements list do not establish a reliable minimum VRAM figure. This remains an unresolved hardware gate, not an assumed low-cost alternative.
- It is therefore a useful second candidate, but it should not displace Wan as the first benchmark until a target-GPU run is measured.

### VoxCPM2: Arabic is listed; Algerian dialect is not proven

- The official repository lists Arabic among 30 supported languages and identifies code and weights as Apache-2.0.
- The repository advertises voice design/cloning and 48 kHz output.
- Language inclusion does not guarantee natural Algerian Darija, regional accent, names, or dramatic delivery. A dedicated human-reviewed Arabic/Darija pronunciation and emotion benchmark is mandatory before selection.

### Updated feasibility conclusion

- ComfyUI + Wan 2.2 TI2V-5B is the most evidence-backed first integration route in the current shortlist.
- Use image-to-video for the first cinematic shot because it lets the project lock a character/location reference before adding motion. Also run a text-to-video control if resources allow.
- Do not install custom nodes for the first smoke test if the official native workflow covers the needed path. Every custom node expands the dependency and security surface.
- The benchmark must use a small diagnostic frame count first to prove load → sample → decode → MP4 export. Then run the intended five-second clip and judge visual quality separately.
- A successful five-frame technical smoke test is not proof of cinematic quality. Keep technical validation and artistic acceptance as separate gates.

### Primary evidence added

- Wan official repository and feature/integration statement: https://github.com/Wan-Video/Wan2.2
- Wan official Apache-2.0 license: https://github.com/Wan-Video/Wan2.2/blob/main/LICENSE.txt
- Wan TI2V-5B model card and 24 GB single-GPU guidance: https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B
- ComfyUI official Wan 2.2 workflows: https://github.com/comfyanonymous/ComfyUI_examples/tree/master/wan22
- LongCat official repository: https://github.com/meituan-longcat/LongCat-Video
- LongCat MIT license: https://github.com/meituan-longcat/LongCat-Video/blob/main/LICENSE
- VoxCPM official repository, languages and license: https://github.com/OpenBMB/VoxCPM

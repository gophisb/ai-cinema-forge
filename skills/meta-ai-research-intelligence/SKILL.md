---
name: meta-ai-research-intelligence
description: Evaluate official Meta AI research for practical, license-safe improvements to AI Cinema Forge.
---

# Meta AI Research Intelligence

## Mission

Use Meta AI Research as a research source for improving AI Cinema Forge. The goal is to identify practical capabilities for cinematic video production, not to collect projects or add dependencies indiscriminately.

Official discovery index: https://ai.meta.com/research/
Official research code organization: https://github.com/facebookresearch/

## Research procedure

For each relevant discovery:

1. Start from the official Meta research page, publication, or Meta-controlled GitHub repository.
2. Identify the exact task: video generation, image generation, video understanding, segmentation/tracking, audio, 3D reconstruction, editing, or watermarking.
3. Locate official code, checkpoints, demos, papers, and model cards. Do not treat a paper or demo as a downloadable model.
4. Inspect code, checkpoint, dataset, and auxiliary-model licenses separately. Record access gates, attribution, redistribution, commercial-use, and territory restrictions.
5. Record exact repository commit, model revision, checkpoint source, hardware/software requirements, and date checked before any runtime test.
6. Compare the capability against the current stack and the specific production bottleneck. Prefer a replaceable adapter or optional post-process stage.
7. Do not add packages, custom nodes, model weights, secrets, or cloud services during research.
8. Present a recommendation with evidence, costs, hardware, risks, and a minimal test. Only implement after explicit human approval.
9. After a test, record reproducible settings, output checksums, quality observations, and unresolved limitations.

## Current findings and project fit

### SAM 3 / SAM 3.1 — optional post-production candidate

Official code: https://github.com/facebookresearch/sam3  
Research page: https://ai.meta.com/research/sam3/

Potential use: text- or visual-prompted object detection, segmentation, and tracking in images and video. This may support selective masking, subject isolation, shot cleanup, and later compositing. It is NOT a text-to-video or image-to-video generator and must not replace Wan 2.2.

Gate before adoption:
- SAM License is a custom license, not Apache/MIT. Review the complete current terms for the intended use and redistribution.
- Checkpoint access requires a Hugging Face access request and authentication.
- The official repository documents Python 3.12+, PyTorch 2.7+, and CUDA 12.6+ for its current installation path.
- Benchmark on the actual target GPU and short representative clips; do not assume Kaggle free GPU compatibility or availability.
- Keep it optional and outside the first-video critical path.

### V-JEPA 2 — research-only video understanding candidate

Official code: https://github.com/facebookresearch/vjepa2  
Research index: https://ai.meta.com/research/

Potential use: learned video representations and downstream video understanding/action anticipation research. It may inform a future automated review assistant, but it is not a video generator, editor, or turnkey cinematic quality scorer.

Gate before adoption:
- The repository states that most code is MIT while some components have separate terms; audit the exact files, datasets, and checkpoints used.
- Establish hardware, inference interface, and a measurable evaluation task before considering an adapter.
- Do not add it to the active baseline without a demonstrated quality benefit.

### Movie Gen — research reference only

Research: https://ai.meta.com/research/movie-gen/  
Publication: https://ai.meta.com/research/publications/movie-gen-a-cast-of-media-foundation-models

The research describes text-to-video, video editing, personalization, and audio generation. Do not assume the research models or weights are publicly downloadable or licensed for this project. Use the papers and published results as research references unless an official, usable release with explicit terms is found.

## Current stack integration rule

- Keep Wan 2.2 TI2V-5B + ComfyUI as the current primary generation benchmark.
- SAM 3 may be tested later as an optional post-production segmentation/tracking tool.
- V-JEPA 2 remains research-only until a concrete evaluation use case is proven.
- Movie Gen remains a research reference, not an engine dependency.
- No Meta model is installed, downloaded, enabled, or added to a Kaggle notebook by this skill.
- No paid compute or cloud job may be started without explicit user approval.

## Required research record

For every candidate, document:
- capability and intended pipeline stage;
- official source URLs and date checked;
- code, weights, dataset, and auxiliary licenses separately;
- checkpoint access restrictions;
- exact revisions and hashes when tested;
- Python, CUDA, PyTorch, VRAM, RAM, disk, and runtime needs;
- cost and availability of compute;
- comparison against the existing stack;
- test plan, acceptance criteria, result, and decision.

Decision labels: `research-only`, `candidate`, `approved-for-benchmark`, `approved-for-integration`, or `rejected`.

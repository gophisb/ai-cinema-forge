# Meta AI Research Assessment — 2026-12-10

Status: research integration only. No model, package, checkpoint, custom node, or runtime dependency has been installed.

## Decision summary

| Research | Relevant capability | AI Cinema Forge decision | Reason |
|---|---|---|---|
| [SAM 3 / SAM 3.1](https://github.com/facebookresearch/sam3) | Open-vocabulary detection, segmentation, and object tracking in images/video | OPTIONAL post-production candidate; not enabled | Could support subject masks, selective cleanup, and compositing. It does not generate video. Custom SAM License, gated checkpoints, and substantial GPU requirements must be reviewed. |
| [V-JEPA 2](https://github.com/facebookresearch/vjepa2) | Video representations and downstream understanding/action anticipation | Research-only | Possible future automated shot-review research; not a generator or turnkey quality scorer. Repository says most code is MIT but some files have separate licenses. |
| [Movie Gen](https://ai.meta.com/research/movie-gen/) | Text-to-video, instruction-based editing, personalization, audio | Research reference only | Valuable research direction, but this assessment did not verify a public runnable model/checkpoint release with usable project terms. Do not treat the paper or demos as an available engine. |

## SAM 3 assessment

Official sources:
- Research: https://ai.meta.com/research/sam3/
- Code and model instructions: https://github.com/facebookresearch/sam3
- License: https://github.com/facebookresearch/sam3/blob/main/LICENSE

The official repository describes promptable detection, segmentation, and tracking for images and video. The repository also documents SAM 3.1 Object Multiplex updates.

Potential pipeline position:

```
Approved generated shot
  -> optional SAM 3 subject/object masks and tracking
  -> optional compositing or selective correction
  -> human review
  -> FFmpeg assembly
```

Important constraints:
- SAM 3 is not a text-to-video or image-to-video model.
- The code and checkpoints are covered by the SAM License, not a generic Apache-2.0/MIT assumption. Review the current full terms before use or redistribution.
- Checkpoint access requires requesting access on the Hugging Face model page and authenticating after approval.
- The current official repository installation instructions specify Python 3.12+, PyTorch 2.7+, and a CUDA 12.6+ capable GPU. Treat this as a separate optional environment until compatibility is demonstrated.
- No claim is made that the user's Kaggle account has access to a compatible GPU or that a free session is available.

Decision: record as an optional candidate; do not install or add it to the first-video notebook.

## V-JEPA 2 assessment

Official sources:
- Code: https://github.com/facebookresearch/vjepa2
- Research index: https://ai.meta.com/research/

The project provides video-trained representations and downstream evaluation examples. This could become a research path for machine-assisted video understanding, but it is not a ready-made cinematic quality evaluator. A useful future experiment would need a clearly defined task (for example, action/scene classification or temporal event recognition), a labeled validation set, and human comparison.

License note: the repository says most of V-JEPA 2 is MIT, while some listed dataset utility files are Apache-2.0. Audit all exact code, data, and checkpoint terms for the selected workflow rather than assigning one license to the whole stack.

Decision: research-only; no dependency or adapter now.

## Movie Gen assessment

Official sources:
- Research page: https://ai.meta.com/research/movie-gen/
- Publication: https://ai.meta.com/research/publications/movie-gen-a-cast-of-media-foundation-models

Movie Gen research is relevant to the product vision because it studies video generation, editing, personalization, and synchronized audio. However, research descriptions and published papers do not establish that the underlying model weights, code, or inference pipeline are available for this repository under compatible terms.

Decision: keep as a research reference. Reassess only if Meta publishes an official runnable release and explicit code/weight terms that can be audited.

## Impact on the existing architecture

- Keep Wan 2.2 TI2V-5B as the primary generation benchmark.
- Keep ComfyUI as the replaceable workflow runtime candidate.
- Do not insert SAM 3 into the first-video generation path.
- If SAM 3 is later approved, expose it as an optional post-production adapter that consumes an existing clip and produces versioned masks/derived assets. It must not overwrite approved source clips.
- V-JEPA 2, if ever tested, belongs behind a separate analysis/evaluation adapter and must not block generation or export.
- Movie Gen does not enter the engine registry until an official usable release is verified.
- No model weights, generated media, secrets, paid API, or GPU job are introduced by this research update.

## Acceptance gates before any future integration

1. Re-check official code, model, dataset, and auxiliary licenses.
2. Pin exact repository commits and model revisions; record hashes.
3. Verify checkpoint access and redistribution restrictions.
4. Confirm target GPU, VRAM, CUDA, PyTorch, RAM, disk, and runtime compatibility.
5. Define one narrow measurable task and compare with the current baseline.
6. Run only after explicit approval; record cost/compute source and human-reviewed results.
7. Preserve source media and create new versioned outputs only.

## Sources checked

- Meta AI Research index: https://ai.meta.com/research/
- SAM 3 research: https://ai.meta.com/research/sam3/
- SAM 3 code/requirements: https://github.com/facebookresearch/sam3
- SAM 3 license: https://github.com/facebookresearch/sam3/blob/main/LICENSE
- V-JEPA 2 code: https://github.com/facebookresearch/vjepa2
- V-JEPA 2 license notes: https://github.com/facebookresearch/vjepa2
- Movie Gen research: https://ai.meta.com/research/movie-gen/
- Movie Gen publication: https://ai.meta.com/research/publications/movie-gen-a-cast-of-media-foundation-models

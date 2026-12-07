# Architecture — Curated Proposal, Not Yet Implemented

## Product shape

A phone-friendly Arabic RTL control studio backed by asynchronous media-generation workers. The UI does not perform heavy video inference in the browser.

## Logical components

1. **Project workspace** — stories, scripts, approvals, assets, and versions.
2. **Story planner** — converts approved prose into scenes and shot specifications.
3. **Continuity bible** — canonical character, costume, location, and prop references.
4. **Shot planner** — camera, framing, lighting, movement, duration, and prompt specification.
5. **Reference-image pipeline** — FLUX.1 schnell candidate; ControlNet and PuLID are optional/conditional controls.
6. **Engine adapters** — model-neutral contract; first runtime candidate is ComfyUI with Wan 2.2 TI2V-5B.
7. **Secondary engine adapter** — LongCat-Video, gated by measured VRAM/runtime.
8. **Asset manager** — source images, generated clips, audio, metadata, provenance and checksums.
9. **Audio pipeline** — VoxCPM2 Arabic benchmark candidate for dialogue/narration; ambience and effects remain separate assets.
10. **Timeline renderer** — FFmpeg for assembly, muxing, subtitles and MP4 export.
11. **Optional quality passes** — RIFE and Real-ESRGAN only when measured quality issues justify them.
12. **Quality gate** — duration, resolution, frame rate, audio, continuity review and export integrity.

## Selected stack details

- docs/architecture/SELECTED_OPEN_STACK.md
- config/open-stack.yaml
- docs/architecture/ENGINE_ADAPTER_CONTRACT.md

## Proposed deployment boundaries

- Frontend: static web application; framework not selected.
- API/control plane: to be selected after workflow/security requirements are validated.
- Generation worker: separate GPU-capable runtime; ComfyUI is the first candidate.
- Media storage: object storage is required for large assets; provider not selected.
- Database/authentication/queue: defer selection until persistence and job-recovery requirements are concrete.
- No paid generation API or paid cloud job is part of the baseline.

## Key design decisions

- Engine adapters prevent a single model/provider from owning project data.
- Persist scene and shot specifications separately from generated media.
- Every generation records model/version, prompt, seed when available, parameters, license notes, source references, workflow revision and output checksum.
- A failed shot must not invalidate approved scenes or other completed shots.
- Human approval is required before rendering the full film.
- Model weights and generated media are not stored in Git.

## Not decided

Frontend framework/version, API framework, database, authentication, queue, object storage, GPU host, pinned model revisions, ComfyUI version, and production deployment.

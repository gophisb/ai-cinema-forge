# Architecture — Proposal, Not Yet Implemented

## Product shape
A phone-friendly web control studio backed by asynchronous media-generation workers. The UI must not perform heavy video inference in the browser.

## Logical components
1. **Project workspace** — stories, scripts, approvals, assets, and versions.
2. **Story planner** — converts approved prose into scenes and shot specifications.
3. **Continuity bible** — canonical character, costume, location, and prop references.
4. **Shot planner** — camera, framing, lighting, movement, duration, and prompt specification.
5. **Engine adapters** — replaceable interfaces for local/open-source or optional hosted generators.
6. **Asset manager** — source images, generated clips, audio, metadata, and provenance.
7. **Audio pipeline** — dialogue, ambience, effects, music, and synchronization.
8. **Timeline renderer** — assemble approved clips and audio into MP4.
9. **Quality gate** — check duration, resolution, frame rate, audio, continuity review, and export integrity.

## Proposed deployment boundaries
- Frontend: static web application; Vercel is a candidate, not yet adopted.
- API/control plane: to be selected after workflow and security requirements are validated.
- Generation worker: separate GPU-capable runtime; local ComfyUI is the first candidate to investigate.
- Media storage: object storage is required for large assets; provider not selected.
- Database/authentication: defer selection until persistence and collaboration requirements are concrete.

## Key design decisions
- Engine adapters prevent a single model or provider from owning the project format.
- Persist scene and shot specifications separately from generated media.
- Each generation records model/version, prompt, seed when available, parameters, license notes, source references, and output checksum.
- A failed shot must not invalidate approved scenes or other completed shots.
- Keep a human approval gate before rendering the full film.

## Not decided
Framework versions, database, authentication, queue, object storage, GPU host, video model, speech model, and payment integration.

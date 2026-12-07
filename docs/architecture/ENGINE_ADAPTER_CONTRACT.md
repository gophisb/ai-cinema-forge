# Engine Adapter Contract

Status: interface proposal only; no runtime code or dependencies added.

## Purpose

Keep project, story, scene, shot, approval and asset formats independent of ComfyUI, Wan, LongCat or any future model.

## Required input

Each generation request must include:
- project_id, scene_id, shot_id and immutable request_id;
- approved prompt and negative prompt, if supported;
- reference asset IDs, checksums and declared roles;
- requested duration, dimensions and frame rate;
- seed and parameters when supported;
- engine_id and exact model revision;
- license/provenance record reference;
- execution mode and cost authorization state.

## Required output

Return a job record:
- job_id and status: queued, running, succeeded, failed or cancelled;
- engine_id, engine version, model revision and workflow revision;
- input request hash and reference checksums;
- output asset URI/path, SHA-256, media type and file size;
- measured duration, dimensions, frame rate and frame count;
- resource metrics when available;
- structured error details on failure.

A job is succeeded only after the output exists, decodes, passes media inspection and is linked to its provenance record.

## ComfyUI adapter

- Submit a pinned workflow through the ComfyUI API.
- Fill only documented workflow input nodes.
- Track execution using ComfyUI job identifiers.
- Retrieve outputs and validate them before success.
- Version workflow JSON, model filenames, hashes and custom-node inventory.
- Avoid custom nodes for the first Wan smoke test if the official native workflow is sufficient.

## Wan adapter

- First target: Wan 2.2 TI2V-5B image-to-video.
- Text-to-video may be a separate workflow under the same contract.
- Treat 24 GB VRAM as the official documented 720p single-GPU baseline until measured evidence supports another configuration.
- Never silently downgrade resolution, frame count or quality to force a run.

## LongCat adapter

- Secondary engine only.
- Must pass the same request/output contract and benchmark.
- Do not activate until target GPU memory and runtime are measured.

## Safety, cost and recovery

- No paid API or paid cloud execution path in the baseline.
- Any future paid provider requires a separate explicit user decision and visible cost approval.
- Never put credentials in workflow JSON, repository files, prompts or logs.
- A failed job must not overwrite approved assets or unrelated job state.
- Regeneration creates a new version; accepted shots are immutable.
- Preserve prompt, seed, model revision, workflow revision and checksums.

## Acceptance tests

1. Reject requests missing approved shot ID or provenance.
2. Reject unknown/unpinned model revisions.
3. Submit a diagnostic job and observe queued/running/terminal state.
4. Validate output exists and FFprobe can inspect it.
5. Verify output metadata against requested or reported settings.
6. Simulate failure and confirm approved assets remain unchanged.
7. Verify no paid generation API is called.

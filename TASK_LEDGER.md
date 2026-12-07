# Task Ledger

## M0 — Foundation and feasibility

- [x] Confirm public repository and default branch.
- [x] Inspect initial repository contents.
- [x] Record product direction and engineering constraints.
- [x] Record Runway Free-plan video-generation blocker.
- [x] Create preliminary open media stack research inventory with primary-source license references.
- [x] Verify official Wan 2.2 TI2V-5B ↔ ComfyUI workflow path and document hardware caveats.
- [x] Confirm LongCat-Video feature scope and identify its unresolved VRAM requirement.
- [x] Confirm VoxCPM2 lists Arabic; record Algerian dialect as an unproven benchmark requirement.
- [ ] Verify shortlisted exact model revisions, full weight licenses, and pinned ComfyUI workflow compatibility.
- [ ] Establish available GPU host specifications or compare no-cost hosted/community options.
- [ ] Choose a feasible first-generation route and disclose any cost.
- [ ] Generate a technical smoke clip, then one five-second cinematic sample.
- [ ] Review technical validity and visual quality as separate acceptance gates.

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
- [ ] One generation adapter.
- [ ] Timeline and MP4 export.
- [ ] Mobile usability and recovery tests.

## Decision log
- No runtime dependencies, custom nodes, generation engines, hosting providers, database, queue, or storage service have been approved.
- Leading first integration route: official ComfyUI Wan 2.2 TI2V-5B workflow. This is a feasibility candidate, not a deployed or approved runtime.
- Wan official single-GPU 720p path documents at least 24 GB VRAM; lower-memory community configurations require direct measurement and are not promised.
- LongCat-Video remains a secondary candidate; its VRAM requirement is unresolved.
- VoxCPM2 lists Arabic, but Algerian Darija quality is unverified.
- LTX-2.5, HunyuanVideo 1.5, and SkyReels V2 remain conditional on complete license review.

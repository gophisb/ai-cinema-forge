# Requirements

## Product goal
Help a creator turn a written story or screenplay into a realistic cinematic video through a guided, controllable workflow.

## Functional requirements
- FR-01: Create and save a project with title, language, aspect ratio, and target duration.
- FR-02: Import or write a story and screenplay.
- FR-03: Produce a proposed scene breakdown without silently changing the source story.
- FR-04: Require creator approval before locking the scene list.
- FR-05: Maintain reusable character and location reference sheets.
- FR-06: Define shots with framing, camera movement, action, lighting, duration, and visual references.
- FR-07: Generate a preview for one shot at a time through a replaceable engine adapter.
- FR-08: Allow accept, reject, annotate, and regenerate actions per shot.
- FR-09: Preserve versions and approved assets.
- FR-10: Assemble selected shots, audio, and subtitles into MP4.
- FR-11: Display generation status, hardware requirements, and estimated cost before paid/cloud jobs.
- FR-12: Export project metadata and asset manifest.

## Non-functional requirements
- NFR-01: Arabic RTL-first interface, responsive on mobile.
- NFR-02: No secret keys in frontend code or Git.
- NFR-03: No unapproved paid jobs.
- NFR-04: Recoverable workflow; a failed generation must not erase completed work.
- NFR-05: Every external model/service must have a documented license and usage review.
- NFR-06: Avoid unnecessary dependencies and vendor lock-in.
- NFR-07: Clear distinction between generated, edited, and human-approved assets.

## Acceptance criteria for first feasibility sample
- A short clip is actually generated and playable.
- Source prompt and model/settings are recorded.
- Output duration and resolution are verified.
- Limitations (artifacts, identity consistency, motion, audio) are reviewed honestly.
- Cost and hardware path are documented.
- No claim of full application readiness based on one sample.

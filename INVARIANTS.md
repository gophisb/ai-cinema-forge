# Project Invariants

These rules must remain true unless the user explicitly changes them.

1. The creator owns the story; AI may propose but cannot silently rewrite it.
2. Approved scenes and assets are immutable in place; revisions create new versions.
3. Character identity references are reused consistently across shots.
4. A single failed generation cannot destroy unrelated project state.
5. No hidden paid generation, cloud compute, or subscription dependency.
6. No credentials or private keys are committed to Git.
7. Engine-specific settings stay behind adapters where practical.
8. MP4 export must be reproducible from a recorded timeline and asset manifest as far as the chosen tools allow.
9. Every claimed test or output must have verifiable evidence.
10. Do not introduce UI or backend dependencies before the relevant requirement exists.

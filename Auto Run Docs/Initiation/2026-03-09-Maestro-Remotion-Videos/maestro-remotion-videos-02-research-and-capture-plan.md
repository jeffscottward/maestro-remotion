# Phase 02: Research And Capture Plan

This phase turns the prototype workspace into a reliable source-of-truth production system by documenting exact Maestro feature behavior, locking the narrative strategy for each standalone video, and collecting the live or documentation-backed UI states that later scene work will depend on. When this phase is complete, the project should have capture manifests, storyboards, and per-feature specs grounded in real product behavior rather than guesses.

## Tasks

- [x] Create structured feature research docs for all three videos before refining scenes:
	- Reinspect `docs/symphony.md`, `docs/director-notes.md`, `docs/autorun-playbooks.md`, `docs/git-worktrees.md`, `SYMPHONY_ISSUES.md`, `src/main/services/symphony-runner.ts`, `src/renderer/components/SymphonyModal.tsx`, `src/renderer/components/DirectorNotes/DirectorNotesModal.tsx`, `src/renderer/components/AutoRunSetupModal.tsx`, `src/renderer/components/WorktreeRunSection.tsx`, and any closely related components you discover from those entry points
	- Create `video-production/maestro-remotion/docs/research/features/` with one markdown file per feature, each using YAML front matter and wiki-links
	- For each feature doc, capture the required planning outputs: one-sentence takeaway, value proposition, technical description, before/after workflow, primary pain solved, who benefits most, and the transformation shown on screen
	- Treat `Auto Run Worktree Spin-offs` as the marketing wrapper for the video, but preserve Maestro’s exact in-product labels in research notes and on-screen UI plans
	- Note: Added structured research docs for Symphony, Director's Notes, and Worktree Spin-offs under `video-production/maestro-remotion/docs/research/features/` plus a validation test in `video-production/maestro-remotion/tests/feature-research-docs.test.ts`.
	- Note: Captured the current Symphony behavior mismatch where implementation creates an empty commit and draft PR during setup even though the docs still describe first-commit PR claiming.

- [x] Define the video strategy and narrative structure for each standalone feature video:
	- Create `video-production/maestro-remotion/docs/strategy/` documents with YAML front matter for Symphony, Director's Notes, and Worktree Spin-offs
	- For each video, choose runtime target, tone, copy density, voiceover-vs-text approach, platform targets, and the best narrative structure from the approved set
	- Explain briefly why the chosen structure fits the feature and the developer audience
	- Link all strategy docs back to `[[master-production-plan]]` and the per-feature research files
	- Note: Added `symphony-prototype-plan.md`, `director-notes-prototype-plan.md`, and `worktree-spin-offs-prototype-plan.md` under `video-production/maestro-remotion/docs/strategy/`, each linked to `[[master-production-plan]]`, `[[project-sources]]`, the new `[[approved-feature-video-narrative-structures]]` reference, and the relevant feature research doc.
	- Note: Locked primary runtime targets at `45s` for Symphony, `40s` for Director's Notes, and `35s` for Worktree Spin-offs, with muted-safe text carrying the core story in every plan.
	- Note: Added `video-production/maestro-remotion/tests/feature-strategy-docs.test.ts` so the strategy docs and approved narrative-structure reference fail validation if links, sections, or core planning decisions disappear.

- [x] Convert the strategy into scene-level storyboard assets and production specs:
	- Create one storyboard markdown file per feature with the required columns: `scene_number`, `purpose`, `on_screen_copy`, `visual_composition`, `ui_state_shown`, `user_action`, `system_response`, `motion_style`, and `duration_seconds`
	- Create matching machine-readable specs in `video-production/maestro-remotion/src/data/specs/` that include runtime, fps, scene data, capture requirements, aspect-ratio intent, and asset placeholders
	- Keep each feature to roughly 6 to 10 scenes and ensure every scene communicates a real product workflow, not abstract branding
	- Reuse or extend the Phase 01 schemas instead of creating parallel spec formats
	- Note: Added `video-production/maestro-remotion/docs/storyboards/symphony-storyboard.md`, `director-notes-storyboard.md`, and `worktree-spin-offs-storyboard.md`, each with structured front matter, wiki-links, delivery snapshots, and scene tables using the required columns.
	- Note: Added `symphony-standalone-spec.ts`, `director-notes-standalone-spec.ts`, and `worktree-spin-offs-standalone-spec.ts` under `video-production/maestro-remotion/src/data/specs/`, each with `30 fps` runtime-locked scene data, capture plans, aspect-ratio intent, and asset placeholders.
	- Note: Extended `video-production/maestro-remotion/src/data/production-schema.ts` so storyboard metadata, asset placeholders, richer capture modes, and aspect-ratio intent ride on the existing Phase 01 video-spec schema instead of a parallel format.
	- Note: Added `video-production/maestro-remotion/tests/feature-storyboard-specs.test.ts` and ran `pnpm validate` in `video-production/maestro-remotion` to confirm the new docs and specs stay schema-valid.

- [x] Build the capture pipeline and storage layout for live, doc-based, and fallback assets:
	- Search the isolated video workspace for existing utilities before adding new capture scripts or manifest types
	- Create a capture folder structure such as `capture/live/`, `capture/docs/`, `capture/derived/`, `capture/manifests/`, and `capture/recordings/`
	- Add scripts or utilities for file naming, metadata extraction, crop bookkeeping, ffmpeg trimming, and mapping captured states back to storyboard scenes
	- Do not change Maestro product code to make capture easier; keep all capture helpers inside the video-production folder
	- Note: Added `video-production/maestro-remotion/src/data/capture-schema.ts`, `src/lib/capture-pipeline.ts`, `scripts/export-capture-manifests.mjs`, and `scripts/validate-capture-pipeline.mjs` to generate per-feature capture manifest scaffolds from the standalone specs, parse planned asset metadata, build raw-recording paths, and prepare `ffmpeg` trim commands without touching Maestro product code.
	- Note: Created the checked-in capture scaffold under `video-production/maestro-remotion/capture/`, added `docs/research/feature-capture-plan.md`, and generated `capture/manifests/symphony/symphony-capture-manifest.json`, `capture/manifests/director-notes/director-notes-capture-manifest.json`, and `capture/manifests/worktree/worktree-capture-manifest.json`.
	- Note: Updated `video-production/maestro-remotion/package.json` and `scripts/validate-workspace.mjs`, added `video-production/maestro-remotion/tests/capture-pipeline.test.ts`, and ran `pnpm validate` in `video-production/maestro-remotion` to confirm the capture pipeline stays schema-valid and workspace-valid.

- [x] Collect stateful source material for all three feature flows:
	- Attempt live product capture first by running Maestro in a safe dev or demo mode and recording meaningful states for each feature flow
	- Use `agent-browser` for browser-based documentation or web capture that does not require authentication; avoid login-gated browser workflows so the phase stays autonomous
	- Where live capture is impractical or incomplete, use repository documentation screenshots, repo source, and exact UI reconstruction plans as fallback inputs
	- Cover entry, interaction, intermediate, completion, and review/comparison states for each feature
	- Save one manifest per feature describing the source of every state, whether it is live capture, doc capture, reconstructed UI, or screenshot fallback
	- Note: Launched Maestro successfully in safe demo mode with `pnpm dev:demo` on March 10, 2026, which confirmed the live runtime path but also showed the fresh demo profile did not include seeded Symphony, Director's Notes, or worktree states rich enough for autonomous end-to-end capture.
	- Note: Attempted the required `agent-browser` doc-capture path after `agent-browser install`, but browser navigation remained blocked by `Daemon not found. Set AGENT_BROWSER_HOME environment variable or run from project directory.`, so the checked-in repo docs/screenshots became the doc-backed fallback source for this pass.
	- Note: Copied the shipped Maestro screenshots into `video-production/maestro-remotion/capture/docs/`, added reconstruction references under `video-production/maestro-remotion/docs/research/reconstructions/`, materialized derived proof-card JSON in `capture/derived/`, and updated all three feature manifests to resolve every planned state to a concrete source path.
	- Note: Added `video-production/maestro-remotion/docs/research/phase-02-source-material-log.md` plus `video-production/maestro-remotion/tests/capture-source-material.test.ts`, then validated the workspace so this source-material pass stays checked in and test-covered.

- [x] Validate that capture coverage is sufficient for scene implementation:
	- Add validation tests or scripts that compare each feature storyboard/spec against its capture manifest and fail when required states or assets are missing
	- Verify that every planned scene has a declared visual source and a declared fallback path
	- Record unresolved capture gaps in `video-production/maestro-remotion/docs/reports/phase-02-capture-readiness.md` with YAML front matter and wiki-links to the affected feature docs
	- Note: Added `video-production/maestro-remotion/tests/capture-readiness.test.ts` plus `validateFeatureCaptureReadiness()` in `src/lib/capture-pipeline.ts`, then wired the readiness check into `scripts/validate-capture-pipeline.mjs` so `pnpm validate:capture` now enforces per-scene resolved source coverage and declared fallback paths.
	- Note: Added `video-production/maestro-remotion/docs/reports/phase-02-capture-readiness.md` with YAML front matter, wiki-links to all three feature research docs, scene-implementation readiness status, and the remaining non-blocking `capture/live/` trim gaps.
	- Note: Ran `pnpm validate` in `video-production/maestro-remotion` on March 10, 2026; workspace validation, typecheck, and all `38` Vitest checks passed with the new readiness coverage in place.

- [x] Run the capture-readiness checks and close the gaps:
	- Execute the new validation/test commands inside the isolated video workspace
	- Fix missing manifests, broken links, mismatched scene IDs, or invalid schema data until the workspace is ready for per-feature implementation
	- Update the readiness report with the final status for Symphony, Director's Notes, and Worktree Spin-offs
	- Note: Re-ran `pnpm validate:capture`, `pnpm test -- tests/capture-readiness.test.ts`, and full `pnpm validate` in `video-production/maestro-remotion` on March 10, 2026; capture validation, workspace validation, typecheck, and all `38` Vitest checks passed with no further manifest, link, scene-ID, or schema fixes required.
	- Note: Updated `video-production/maestro-remotion/docs/reports/phase-02-capture-readiness.md` so Symphony, Director's Notes, and Worktree Spin-offs each carry an explicit final status of ready for per-feature implementation while preserving the remaining non-blocking `capture/live/` trim placeholders as future asset work.

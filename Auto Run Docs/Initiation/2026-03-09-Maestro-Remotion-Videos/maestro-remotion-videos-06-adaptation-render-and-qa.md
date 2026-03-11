# Phase 06: Adaptation Render And QA

This phase turns the three 16:9 masters into a finished video package by adapting layouts for 1:1 and 9:16, tightening motion and copy, rendering all required outputs, and verifying that the final assets are clean enough to publish. The result should be a dependable production pipeline with clear output manifests, safe-area-aware variants, and QA reports for every feature video.

## Tasks

- [x] Build a reusable aspect-ratio adaptation system for all three videos:
	- Search the video workspace for existing scene shells, layout wrappers, and responsive helpers before creating new ratio-specific abstractions
	- Add layout adapters, safe-area constants, and composition metadata so the Symphony, Director's Notes, and Worktree Spin-offs videos can target `16:9`, `1:1`, and `9:16`
	- Preserve critical UI readability by repositioning or re-staging scenes when cropping would hide important Maestro controls
	- Keep ratio logic data-driven so all three features can share the same adaptation system
	- Note: Added `src/lib/aspect-ratio-adaptation.ts`, threaded composition metadata through the Remotion manifest/schema, registered square and vertical standalone variants, and restaged the standalone scene shells to use shared ratio-aware layout tokens. Verified with `pnpm validate`.

- [x] Finalize copy pacing, CTA treatment, and optional audio layers:
	- Review each feature’s on-screen copy for density, readability, and consistency with the approved runtime
	- If audio or voiceover is added, keep it inside the isolated workspace and align scripts, timing, and captions to the final scene specs
	- If the videos remain text-led, polish the text timing and emphasis so muted playback still communicates the full story
	- Update the per-feature specs when final copy, CTA, or audio decisions change
	- Note: Tightened the Symphony, Director's Notes, and Worktree standalone copy directly in the structured specs, shifted dense proof beats to longer holds where needed, and mirrored the same final-edit decisions into the matching storyboard and strategy docs. Locked the workspace to a text-led v1 delivery with no voiceover, music, or SFX assets planned in the isolated workspace, added tests that enforce the no-audio decision, analyzed 6 checked-in reference screenshots while refining CTA emphasis and copy density, and verified with `pnpm validate:capture`, `pnpm validate:workspace`, `pnpm typecheck`, and `pnpm test`.

- [x] Add final render orchestration for the full delivery matrix:
	- Create or refine scripts that render all required combinations across the three features and supported aspect ratios
	- Use descriptive output paths and filenames so each render can be traced back to its feature, aspect ratio, FPS, and version
	- If render jobs need to stay running after the task completes, manage them with PM2 using descriptive process names instead of leaving attached shells open
	- Keep all render tooling inside the `video-production/maestro-remotion/` folder
	- Note: Added `src/lib/render-orchestration.ts` plus `scripts/render-delivery-matrix.mjs`, exposing `pnpm render:matrix:plan` and `pnpm render:matrix` for the 3-feature x 3-ratio delivery matrix. The generated targets now reuse the checked-in composition metadata and canonical capture feature slugs, write traceable paths like `renders/delivery/<feature>/<variant>/<version>/<feature>-standalone-<variant>-30fps-<version>.mp4`, emit JSON manifests under `renders/manifests/`, and are covered by new orchestration/script tests plus `pnpm validate`. No PM2 render job was started in this task because the next checkbox is the actual full-matrix execution pass.

- [x] Write final QA checks before full delivery:
	- Add QA scripts or checklist-driven validations for schema integrity, missing assets, text overflow, safe-area violations, timing drift, broken fallbacks, and composition registration
	- Create `video-production/maestro-remotion/docs/reports/qa/` with one structured markdown report per feature, each using YAML front matter and wiki-links to the corresponding strategy and render reports
	- Include explicit review of whether the reconstructed UI still matches Maestro closely enough, and flag any scene that should switch to capture fallback instead
	- Note: Added `src/lib/final-delivery-qa.ts` and `scripts/validate-delivery-qa.mjs`, exposed `pnpm validate:qa`, and folded the new QA pass into the workspace `pnpm validate` chain plus `validate-workspace` expectations. The automated QA now checks schema integrity, missing assets, text overflow pressure, safe-area coverage, timing drift, fallback integrity, and data-driven composition registration across all three standalone features and aspect ratios. Created structured reports under `video-production/maestro-remotion/docs/reports/qa/` for Symphony, Director's Notes, and Worktree Spin-offs with explicit UI-fidelity and fallback decisions, analyzed 11 checked-in reference screenshots while making those calls, and verified with `pnpm validate`.

- [x] Run the full render matrix and fix delivery issues:
	- Execute the final validation and render scripts for all required feature/aspect-ratio outputs
	- Fix any QA failures, then rerun only the affected outputs until the reports are clean
	- Confirm the final outputs exist in the expected render directories and are tied back to the correct production specs
	- Note: Ran `pnpm validate` and `pnpm render:matrix` inside `video-production/maestro-remotion/` on March 10, 2026, and the full 3-feature x 3-ratio delivery matrix completed cleanly with no QA failures or rerender loops required. Confirmed the generated manifest at `renders/manifests/delivery-render-matrix-v1.json`, verified all 9 MP4 outputs exist under `renders/delivery/<feature>/<variant>/v1/`, and spot-checked every file with `ffprobe` against the manifest metadata: Symphony `45s` / `1350` frames, Director's Notes `40s` / `1200` frames, and Worktree Spin-offs `35s` / `1050` frames, all at `30fps` with the expected `1920x1080`, `1080x1080`, or `1080x1920` dimensions.

- [x] Publish the final delivery manifest inside the video workspace:
	- Save `video-production/maestro-remotion/docs/reports/final-delivery-manifest.md` with YAML front matter, all output file locations, aspect ratios, FPS values, durations, and any remaining follow-up work
	- Link the manifest to the three feature research docs, strategy docs, storyboard docs, render reports, and QA reports so the full project is navigable through DocGraph-style wiki-links
	- Note: Added `video-production/maestro-remotion/docs/reports/final-delivery-manifest.md` with structured front matter, all 9 shipped delivery outputs plus the machine-readable render manifest and 16:9 master provenance paths, and explicit wiki-links out to the research, strategy, storyboard, render, and QA docs for Symphony, Director's Notes, and Worktree Spin-offs. No task-specific reference images were attached to this checkbox, so `0` images were analyzed for this publish step.

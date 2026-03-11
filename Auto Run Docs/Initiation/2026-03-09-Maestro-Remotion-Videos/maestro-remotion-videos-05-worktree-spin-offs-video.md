# Phase 05: Worktree Spin-Offs Video

This phase builds the standalone Auto Run Worktree Spin-offs video, showing how Maestro lets developers branch off isolated implementations, run work in parallel, and keep the main working tree clean. The key requirement is to package the story under the user’s requested feature framing while keeping all on-screen product labels aligned with Maestro’s real worktree and Auto Run UI.

## Tasks

- [x] Lock the final worktree video story and terminology before scene implementation:
	- Reopen the Worktree Spin-offs research doc, strategy doc, storyboard, capture manifest, `docs/autorun-playbooks.md`, `docs/git-worktrees.md`, `src/renderer/components/AutoRunSetupModal.tsx`, `src/renderer/components/WorktreeRunSection.tsx`, `src/renderer/components/CreateWorktreeModal.tsx`, and `src/renderer/components/WorktreeConfigModal.tsx`
	- Treat `Auto Run Worktree Spin-offs` as the video title and positioning, but keep all in-product copy exact to Maestro, including labels like `Run in Worktree`, `Dispatch to a separate worktree`, and `Create Pull Request`
	- Make sure the story shows the before/after workflow clearly: one branch bottleneck vs parallel isolated experiments with cleaner review paths
	- Update the feature spec and storyboard first if the best narrative structure changes during implementation
	- Note: Locked the delivery title as `Auto Run Worktree Spin-offs` across the worktree research, strategy, storyboard, and standalone spec while keeping product-facing copy tied to `Run in Worktree`, `Dispatch to a separate worktree`, `Automatically create PR when complete`, and `Create Pull Request`.
	- Note: Tightened the story around a single-checkout bottleneck becoming parallel isolated worktree execution with a cleaner review handoff, and aligned `docs/autorun-playbooks.md` with the shipped PR toggle label.

- [x] Build the worktree-specific UI modules and comparison scenes:
	- Search the shared video workspace for reusable panels, buttons, terminal blocks, and modal shells before adding new components
	- Implement the feature-specific surfaces needed by the storyboard: Auto Run setup context, worktree toggle area, base branch selection, new branch naming, worktree status, PR outcome, and side-by-side or sequential comparison states
	- Preserve Maestro’s actual visual hierarchy and keep theme handling consistent with the Phase 01 system
	- Keep all implementation inside `video-production/maestro-remotion/`
	- Note: Added `WorktreeSurfaceShowcase.tsx` with dedicated Auto Run setup, dispatch, inventory, and terminal-proof surfaces plus `WorktreeStandaloneScene.tsx` with a worktree-specific flow rail and before/after comparison lane; registered `WorktreeSpinOffsStandalone` in the composition manifest and added focused surface, scene, scaffold, and registry tests in the isolated Remotion workspace.

- [x] Wire capture-backed visuals and fallback states for the full worktree flow:
	- Use the approved capture manifest to connect real Maestro states to each planned scene
	- Prefer exact reconstruction for controls and data that are stable in source, and fall back to screenshots or trimmed recordings for complex views or OS-specific surfaces
	- Include meaningful states such as initial setup, worktree creation, Auto Run dispatch, parallel progress, comparison/review, and PR handoff
	- Keep capture source metadata current in the spec or asset manifest whenever a scene changes
	- Note: Promoted the standalone worktree fallback assets to checked-in doc captures and a derived proof asset, added explicit scene-source evidence cards that render the resolved worktree screenshots or derived proof metadata inside the composition, and expanded the inventory beat to track both the worktree list capture and the supporting configuration capture in the spec and manifest.

- [x] Implement the full Worktree Spin-offs composition and motion design:
	- Build the final composition using Remotion timing primitives only
	- Choose explicit FPS from the approved policy, leaning toward 60 fps only if the scene set truly depends on dense cursor or panel motion
	- Use motion to emphasize isolation, branching, and parallel progress rather than generic motion graphics
	- Make the video legible even with text-only playback, since developers may watch it muted
	- Note: Added a dedicated `worktree-choreography.ts` motion pass for camera pushes, focus frames, and guided cursor beats; upgraded `WorktreeStandaloneScene.tsx` with branching backdrops plus an animated single-checkout-vs-parallel-lanes comparison board; and made `WorktreeSurfaceShowcase.tsx` animate the worktree toggle, form reveal, and PR checkbox using Remotion timing primitives while keeping the standalone master at `30 fps`.

- [x] Write Worktree Spin-offs-specific tests and validation checks:
	- Add tests for schema validity, required scenes, state coverage, and any helpers that map branch/worktree data into rendered UI
	- Add a composition smoke render or equivalent check for the worktree master
	- Keep tests and validation local to the isolated video workspace
	- Note: Added `tests/worktree-standalone-validation.test.ts` to lock the standalone scene order, preserved worktree terminology, storyboard UI-state coverage, schema completeness, and capture-to-scene mapping; verified the existing local smoke render in `tests/worktree-render-smoke.test.ts`; and passed the worktree-focused Vitest suite plus `pnpm validate:workspace` and `pnpm validate:capture` inside `video-production/maestro-remotion/`.

- [x] Run validation and render the 16:9 worktree master:
	- Execute the feature tests, schema checks, and render smoke checks, then fix any regressions until they pass
	- Render the 16:9 Worktree Spin-offs master into the workspace output folder
	- Save `video-production/maestro-remotion/docs/reports/worktree-spin-offs-render-report.md` with YAML front matter, output paths, chosen FPS, capture sources used, and any remaining fidelity notes
	- Note: Ran `git up`, `pnpm test -- tests/worktree-standalone-validation.test.ts tests/worktree-render-smoke.test.ts`, `pnpm validate`, and `pnpm exec remotion render src/index.ts WorktreeSpinOffsStandalone renders/worktree-spin-offs-standalone-16x9-master.mp4`; exported `video-production/maestro-remotion/renders/worktree-spin-offs-standalone-16x9-master.mp4`, saved `video-production/maestro-remotion/docs/reports/worktree-spin-offs-render-report.md`, extracted spot-check frames to `Auto Run Docs/Working/`, and analyzed `5` worktree reference/render images while confirming the `30 fps` 16:9 master and source-backed fidelity notes.

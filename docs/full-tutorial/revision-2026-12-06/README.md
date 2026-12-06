# Financial Risk and Control: reviewed tutorial revision

6 December 2026. This is a presentation revision of the completed study. It changes no research algorithm, evidence, paper result or scientific conclusion. No training, data acquisition or new benchmark experiment was run.

## Corrections and additions

- Absolute QLIKE is introduced before deriving normalized QLIKE; the decision-loss comparison appears only after its definition.
- The correlation example changes from a circle at zero correlation to the appropriate ellipse at one half, with the direction label clear of the curve.
- The exposure graph retains the original variance for the per-asset allocation, then changes only when the variance is quadrupled.
- New worked examples cover overlapping HAR averages, training-only standardization, shared slopes/asset intercepts, ridge, smearing, logits-to-softmax weights and a two-outcome expected-loss minimizer. Historical monthly and synthetic 64-origin refits are distinguished.

- Both tutorials remove the tiny, faint previous-equation overlays and replace overlapping equation cross-fades with sequential fade-out/fade-in transitions. Needed premises appear in the current derivation.
- Caption phrases are balanced within measured sentences. Tiny final fragments have been removed. Michael (`am_michael`), the pinned Kokoro model/voice and the original Manim visual style are retained.

## Verification

- [x] Rechecked the paper/code mathematics using 29 fixed-input numerical/provenance checks, including actual implementation gradients. These are checks, not new empirical studies.
- [x] Passed 22 additional worked-example and preservation checks, including the new matching, forecasting and expectation calculations.
- [x] Inspected all 105 equation hold states across 44 scenes in this tutorial, with full-resolution follow-up on corrected diagrams and selected transitions.
- [x] Measured every caption, equation, heading, note and source text box: no collisions in the checked layout. Diagram internals were checked visually.
- [x] Verified all 570 captions reconstruct the narration. The shortest cue is 1.850 seconds; the maximum reading rate is 15.21 characters per second.
- [x] Rebuilt the complete video, all 9 chapters, subtitle tracks, SRT/WebVTT files and illustrated transcripts from the same timing manifest.
- [x] Decoded the entire video without errors and checked frame counts, chapter metadata, audio/video durations, source receipts and equation assets.

The check files in this directory record exact results. [Media verification](../verification.json) and [video hashes](../manifest.json) identify the published build. The production snapshot records the pinned voice and dependency versions. A transition-frame review caught double-exposed formulas in the cross-fade. Equations now fade out completely before the next equation fades in. All scenes were rendered again using the final renderer; source receipts identify that exact final build.

## Scope of the visual check

This covers every equation hold state, selected transition frames, text geometry and complete automated media decoding. It is not continuous human viewing of every second or an exhaustive pixel-level check of every animation frame. Caption boundaries inside long sentences are proportional estimates, not forced word alignment. Dense mathematical animation is best viewed full-screen; the illustrated transcript supports reading at one's own pace. Optional player-generated subtitles may duplicate the burned captions if enabled.

## Provenance and reproduction

The previous full tutorial remains in the `full-tutorial-2026-12-05` release and its repository commit history. The revised package uses `full-tutorial-2026-12-06-v2`. [Recorded production source](../production-source/README.md) documents build dependencies and workspace-path limitations. Audit scripts in this directory are the original paired-workspace checks and need those workspace paths and research checkouts configured when run elsewhere.

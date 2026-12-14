# ClickBot — Auto Click + Precision Buffer

## Target
- Geometry Dash PC Steam 2.2091
- Geode 6.x / Windows x64
- Work branch: `feature/auto-click-buffer`

## Goal
Add an opt-in macro playback mode to the Click Indicators codebase. The existing indicator is visual-only; this project adds a separate playback controller rather than silently changing existing input behavior.

## Planned behavior
1. Load a compatible macro and validate its input stream before playback.
2. Match the macro to its intended level using embedded level ID/name or an explicit user selection.
3. Schedule press and release events from macro timestamps using the game's gameplay timer, not monitor refresh rate.
4. Add a configurable timing offset and a bounded input buffer, with a visible countdown/status.
5. Keep player 1/player 2 streams separate for dual sections.
6. Fail closed: stop playback on death, reset, pause, level change, malformed macro, or timing desynchronization.
7. Keep manual input and playback states distinct to prevent accidental double-input.

## Precision model
- Macro frame -> seconds: `frame / macro_framerate`.
- Playback target: `macro_time + user_offset`.
- Buffer: schedule only events inside a short configurable horizon; do not move an event past its target time.
- Calibration: estimate a stable local input offset from repeated measured events; show the measured value and allow reset.
- No "perfect forever" promise: OS scheduling, game updates, macro quality, and unusual level mechanics can still cause timing variance.

## Level coverage and limitations
- Any level is supported only when a matching macro exists or the user explicitly loads/records one for that level.
- Start positions/checkpoints require a reliable time anchor; if the anchor is uncertain, playback must warn and remain disabled until aligned.
- Reverse gameplay and unusual teleports need separate handling; position alone cannot identify a unique time in those sections.
- Platformer and dual modes need dedicated validation before being marked supported.

## Safety and integrity
- Playback is opt-in and visibly marked as automated input.
- Intended for local practice/testing; automated completions may not be accepted as legitimate by community lists or leaderboards.
- The original visual-only indicator behavior remains available and unchanged.

## Implementation milestones
- [ ] M1: inspect and port the existing macro parser/timing core to the 2.2091 / Geode 6.x project.
- [ ] M2: add playback event scheduler with press/release state tracking.
- [ ] M3: add timing buffer, calibration, and status UI.
- [ ] M4: validate start-from-zero, checkpoints, dual, platformer, pause/death/reset.
- [ ] M5: produce and test a Windows `.geode` build.

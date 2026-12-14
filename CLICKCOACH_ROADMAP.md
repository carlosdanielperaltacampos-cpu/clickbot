# ClickCoach Pro — development roadmap

## Base and target

This branch starts from the successful Click Indicators port for Geometry Dash **2.2091 on Windows**, built against Geode **6.1.0**. It preserves the existing macro formats and opt-in macro playback as a compatibility layer.

The original Click Indicators author remains credited in the package metadata. The maintainer reports having permission from the original author to adapt and commercially distribute a derivative; this repository keeps that permission statement as project context, not as a substitute for the author's own written terms.

## v8.0 preview

- Modern dark in-game dashboard branded ClickCoach Pro.
- Macro manager, import, alignment and timing controls retained.
- Macro-free Practice Coach telemetry: manual jump-click count, inter-click interval average and variation, plus estimated timing phase relative to the game's update cadence.
- Existing macro playback remains opt-in and still requires a matching macro.

The no-macro telemetry reports rhythm and frame-phase measurements. It does **not** claim to know whether an isolated click was early or late, because that requires a target event or a level solver.

## Next engineering stages

1. **Input calibration:** validate frame-phase estimates across frame rates, pause/resume, start positions and devices. Do not silently rewrite manual clicks.
2. **Macro-free Auto Player research:** build a deterministic simulator for a narrow initial scope (classic cube mode), compare predictions with the game's actual player state, and expand only after repeatable tests. Slopes, portals, orbs, triggers, dual, platformer, ship, wave, swing and spider require separate validation.
3. **Cross-device builds:** add platform targets only after the same source and input hooks are validated on each target.
4. **Commercial release:** add a real licensing / entitlement service, update policy and support process before calling any build a paid release. This preview has no payment gate or license server.

## Quality gates

- Every build must pass Geode's compile and package step.
- Manual Coach Mode must work with an empty macro folder.
- Playback must stop and release held inputs on death, reset, quit, pause or invalid state.
- No claim of perfect timing, universal level solving or leaderboard acceptance without repeatable evidence.

# ClickCoach Pro

A Geode mod project for Geometry Dash **2.2091 (Windows)**, built from the Click Indicators port and extended into a precision training dashboard.

## Current preview

- Dark ClickCoach Pro in-game dashboard.
- Original macro manager, import and alignment.
- Optional macro playback with bounded buffer and timing calibration.
- Macro-free Coach Mode with manual click count, click-interval rhythm and estimated game-frame phase analytics.

Coach Mode works without a macro, but its rhythm and frame-phase measurements are not a prediction of whether a particular click was correct. The correct frame requires a level reference or a validated level solver.

## Build

The GitHub Actions workflow builds against Geode 6.1.0 for Geometry Dash 2.2091 on Windows. See [Actions](../../actions) for the current package and build status.

## Roadmap

See [CLICKCOACH_ROADMAP.md](CLICKCOACH_ROADMAP.md) for autonomous-play research, cross-device validation and commercial-release requirements.

The current preview does not include a payment gate or a macro-free autonomous level solver.

# Changelog

## v1.0.0 (2026-12-31)

- Package version `1.0.0`; `package.lock` committed for the pinned Blood `0.0.28` toolchain and BloodWorks `0.1.1` revision.
- Domain completion: added `total_clip_frames`, `active_tracks`, `empty_tracks`, `overlap_count`, `invalid_clips`, `max_clip_duration`, `occupancy_pct` and `clip_ids` to the response; existing `ok`, `error`, `end_frame` and `clip_count` semantics unchanged.
- Explicit bounds: `frames` and `tracks` in `1..=1_000_000`, at most `4096` clips; 1 MiB input cap returning `"input too large"`.
- Diagnostics: `invalid_clips` counts admission failures, `overlap_count` counts every same-track overlap pair; `occupancy_pct` guarded with `bloodworks.fits`.
- Benchmarks: added `bench_occupancy` alongside `bench_workflow`.
- Desktop app expanded: header, description, editable JSON input, Analyze / Load sample / Clear buttons, summary panel with end frame, clip count, active tracks, overlaps, occupancy, total frames and status line; `LoadSample` message added.
- Tests: 15 workflow tests, 8 desktop tests, 17 eval scorer tests; 13 integration cases; 16 held-out eval cases with native scorer (`evals/`).
- Docs: README, CHANGELOG, LICENSE (MIT), CONTRIBUTING, `docs/ARCHITECTURE.md`, `examples/valid.json`, `examples/invalid.json`.
- CI: verification workflow now runs `python3 evals/run.py`; desktop CI enforces the kernel mirror check.

## v0.2.0

- JSON CLI accepting a timeline request on stdin, returning a `Response` object; malformed input exits 2.
- Desktop prototype with editable input and Analyze / Clear actions.
- Unit tests, integration fixtures and desktop tests on Blood `0.0.28`.

## v0.1.0

- Initial contract helper `clip_admission(start, duration, project_frames, track_enabled)` and legacy four-field CLI command.

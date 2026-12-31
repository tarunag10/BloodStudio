# Architecture

## Overview

BloodStudio is a native Blood (toolchain `0.0.28`) project with two packages:

1. Root package `blood_studio` — the JSON timeline kernel, the CLI, benchmarks and evals.
2. `desktop/` package `studio_desktop` — a native Blood UI app over a namespace-renamed copy of the same kernel.

There is no rendering pipeline. The domain is pure validation of clip spans on enabled tracks inside a bounded frame timeline.

## Domain model

`workflow.blood` defines:

- `Clip { id, track, start, duration }` — `u64` fields, `@derive(Copy, std.Json)`.
- `Request { frames, tracks, clips }` — `@derive(std.Json)`.
- `Response` — the JSON contract. Original fields (`ok`, `error`, `end_frame`, `clip_count`) keep v0.x semantics; the rest are additive diagnostics.

Constants: `MAX_FRAMES = MAX_TRACKS = 1_000_000`, `MAX_CLIPS = 4096`, `MAX_INPUT_BYTES = 1_048_576`.

### Validation and diagnostics

`plan(req: Request) -> Response` performs a single pass over the input clips:

1. Budget check: `frames` and `tracks` must be in `1..=MAX_*` and `clips.len() <= MAX_CLIPS` via `bloodworks.fits`; otherwise `"timeline limit"`.
2. Per clip, in input order:
   - `clip_ids` receives the id.
   - Admission: `clip_ok(id, track, start, duration, frames, tracks)` requires `id != 0`, `bloodworks.valid_span(track, 1, tracks)` and the `clip_admission` contract (`duration > 0` and `bloodworks.valid_span(start, duration, frames)`). Failures increment `invalid_clips` and set the first error `"invalid clip"`.
   - Accepted clips update `end_frame`, `max_clip_duration`, `total_clip_frames` (guarded by `bloodworks.fits(..., std.u64.MAX)`) and record their track.
   - For every earlier accepted clip, duplicate ids set `"duplicate clip"` and an overlapping same-track pair (`start < prev.end && prev.start < end`) increments `overlap_count` and sets `"overlap within track"`. Both checks run inside the same inner loop so error precedence matches v0.x exactly.
3. If a first error exists, the response is `ok=false` with `error` set, zeroed aggregate metrics, the diagnostic `overlap_count` / `invalid_clips` and the full `clip_ids`.
4. Otherwise active tracks are counted from the sorted accepted track list, `empty_tracks = tracks - active_tracks`, and `occupancy_pct = total_clip_frames * 100 / (frames * tracks)` (only evaluated after a `bloodworks.fits(0, frames, u64::MAX / tracks)` guard and a `total_clip_frames <= u64::MAX / 100` guard).

Overlap is checked against earlier *accepted* clips only; `O(n^2)` pair counting is bounded by the 4096-clip limit.

### Error strings (stable)

`"timeline limit"`, `"invalid clip"`, `"duplicate clip"`, `"overlap within track"`, `"input too large"`.

### JSON boundary

`process_json(text) -> str fails { std.json.Bad }` rejects inputs over `MAX_INPUT_BYTES` with a domain `ok=false` response, decodes `Request`, calls `plan`, and re-encodes the `Response`. Malformed JSON propagates `std.json.Bad`, which the CLI maps to exit code `2`.

## CLI

`main.blood` reads at most `MAX_INPUT_BYTES + 1` bytes. Input starting with `{` is treated as a timeline request; otherwise it is parsed as the legacy four-field `clip_admission` command (`start duration frames track_enabled`). Exit codes: `0` processed, `1` I/O error, `2` malformed/overflow/JSON error.

## Desktop app

`desktop/main.blood` holds `Msg { Edit(str), Analyze, LoadSample, Clear }`, a `Summary` struct of panel lines, and `State` with the editable JSON, per-line labels and status. `analyze_summary` maps a `Response` (or `"Invalid JSON"` / `"Input exceeds 1 MiB"`) to the panel strings; `on` reduces messages; `draw` renders the header, description, field, buttons and summary panel with the same `ui` API used by the prototype.

`desktop/workflow.blood` and `desktop/engine.blood` are exact snapshots of the root kernels with the namespace renamed to `studio_desktop`, truncated before the first `pub fn bench_`. CI verifies this mirror property.

## Tests and evals

- `workflow_tests.blood` (15 tests), `engine_tests.blood` (4 tests), `desktop/desktop_tests.blood` (8 tests), `evals/eval_tests.blood` (4 tests).
- `tests/cases.json` (13 cases) is checked for exact JSON equality by `tests/integration.py` through the built `app` binary; malformed inputs must exit `2`.
- `evals/cases.json` (16 held-out cases) is scored by `evals/eval.blood` (`eval_main`) through `evals/run.py` with a 9000 bps gate. Blood requires the binary entry to be named `main`, so the file also exposes `blood_studio.eval_app.main` as a thin wrapper.

## Benchmarks

`bench_workflow` (JSON round-trip), `bench_occupancy` (512-clip plan), `bench_kernel` (`clip_admission` loop) and `bench_desktop_action` (desktop analysis path). All use `std.perf.Bencher` and `black_box` to resist constant folding.

## Trade-offs and limits

- Integer-only outputs; `occupancy_pct` floors.
- `O(n^2)` same-track overlap counting.
- Desktop app is stateless beyond the session.
- Blood `0.0.28` is pre-alpha; external security-sensitive components should come from mature reviewed sources.

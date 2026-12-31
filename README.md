# BloodStudio

Status: **complete v1.0.0**. Native Blood JSON CLI and desktop app that validate a bounded multitrack timeline: clip spans on enabled tracks, within a fixed frame range. It performs **no video or audio rendering**, no decoding, no media import and no file mutation.

BloodStudio consumes [BloodWorks](https://github.com/tarunag10/BloodWorks) `0.1.1` at immutable revision `1530f09bf38057655e7bdf5b6d4a698cc35c6191` for overflow-safe span and budget checks (`valid_span`, `fits`).

## Capabilities

For a timeline request `{frames, tracks, clips}` with clips `{id, track, start, duration}`, BloodStudio validates every clip and reports:

- `ok`, `error`: validation verdict and the first error message (unchanged from v0.x)
- `end_frame`: max `start + duration` across accepted clips (unchanged from v0.x)
- `clip_count`: number of input clips (unchanged from v0.x)
- `total_clip_frames`: overflow-safe sum of clip durations
- `active_tracks`: enabled tracks that carry at least one accepted clip
- `empty_tracks`: enabled tracks with no clips (`tracks - active_tracks`)
- `overlap_count`: number of overlapping clip pairs on the same track (cross-track overlap is allowed)
- `invalid_clips`: clips rejected by admission (zero id, unknown track, zero duration, or span beyond `frames`)
- `max_clip_duration`: longest accepted clip duration
- `occupancy_pct`: `total_clip_frames * 100 / (frames * tracks)`, integer floor, guarded against overflow
- `clip_ids`: clip ids in input order

Accepted plans report every field. Rejected plans keep `ok=false`, `error`, and zeroed `end_frame`/`clip_count`/aggregate metrics, but still report the diagnostic counts `overlap_count` and `invalid_clips` and the full input `clip_ids`.

## Rules and limits

- `frames`: `1..=1_000_000`; `tracks`: `1..=1_000_000`; `clips.len()`: `<= 4096`; otherwise `"timeline limit"`.
- Input JSON larger than 1 MiB returns `ok=false` with `"input too large"`.
- Each clip: `id != 0`, `track < tracks`, `duration > 0`, and `start + duration <= frames` with overflow-safe comparison; otherwise `"invalid clip"` (`invalid_clips` counts these).
- Duplicate clip ids are rejected with `"duplicate clip"`.
- Overlapping clips on the same track are rejected with `"overlap within track"`; `overlap_count` counts every offending pair.
- Overlap across distinct tracks is allowed.
- Error precedence follows input order: clip admission, duplicate id, then same-track overlap.
- `occupancy_pct` is floored integer percentage; the `frames * tracks` product is only computed after a `bloodworks.fits` overflow guard.

## JSON contract

Input (stdin for the CLI):

```json
{"frames":30,"tracks":2,"clips":[{"id":1,"track":0,"start":0,"duration":10},{"id":2,"track":1,"start":0,"duration":15},{"id":3,"track":0,"start":10,"duration":20}]}
```

Output (stdout):

```json
{"ok":true,"error":"","end_frame":30,"clip_count":3,"total_clip_frames":45,"active_tracks":2,"empty_tracks":0,"overlap_count":0,"invalid_clips":0,"max_clip_duration":20,"occupancy_pct":75,"clip_ids":[1,2,3]}
```

Example files: `examples/valid.json` and `examples/invalid.json` (domain rejection).

CLI exit codes: `0` input processed (including `ok: false` validation responses), `1` I/O failure, `2` malformed JSON or non-UTF-8 input. The CLI is read-only and makes no network calls.

The legacy four-field command still works: `printf '3 5 8 1\n' | ./app` prints `accept` or `reject`.

## Quickstart

```bash
blood pkg lock
blood pkg fetch
blood check
blood lint
blood test
blood test --engine native
blood build blood_studio.main -o app
./app < examples/valid.json
python3 tests/integration.py
blood bench
python3 evals/run.py
```

## Desktop app

`desktop/` is a native Blood UI app mirroring the CLI domain (`desktop/workflow.blood` and `desktop/engine.blood` are namespace-renamed snapshots of the root kernels, checked in CI). The app shows a header, description, editable timeline JSON, **Analyze**, **Load sample** and **Clear** buttons, and a summary panel with end frame, clip count, active tracks, overlaps, occupancy percentage, total clip frames and a status line.

```bash
cd desktop
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build studio_desktop.main -o desktop-app
blood bench
```

## Architecture

- `workflow.blood`: domain types (`Clip`, `Request`, `Response`, limits), `plan`, `process_json`, benchmarks `bench_workflow` and `bench_occupancy`.
- `engine.blood`: `clip_admission` contract helper and `bench_kernel`.
- `main.blood`: CLI (JSON stdin or legacy four-field mode).
- `workflow_tests.blood`, `engine_tests.blood`: unit tests for validation, limits, overlaps, overflow, 4096-clip capacity, occupancy rounding, determinism.
- `tests/cases.json` + `tests/integration.py`: black-box exact-JSON fixtures and malformed input exit-code checks.
- `desktop/`: UI app (`main.blood`), mirrored kernels, UI tests (`desktop_tests.blood`).
- `evals/`: held-out golden cases, native scorer binary, Python runner.
- `examples/`, `docs/ARCHITECTURE.md`: deeper design notes.

## Evaluation method

`evals/cases.json` holds 16 held-out golden cases (valid, boundary, rejection, limit and occupancy-rounding paths). `evals/eval.blood` decodes each case, runs `process_json`, compares the decoded response field-by-field, and emits `{total, passed, failed, pass_rate_bps, failed_ids}`. `python3 evals/run.py` builds `evals/eval_app` and gates on `pass_rate_bps >= 9000`.

## Benchmarks

`blood bench` runs `bench_workflow` (JSON round-trip on a small timeline), `bench_occupancy` (512-clip plan), `bench_kernel` and the desktop action bench on the pinned toolchain. No absolute numbers are claimed here; compare runs on the same hardware.

## Honest limitations

- This is a timeline validation kernel only: no video/audio rendering, no decoding, no GPU preview, no media import, no export.
- Clip overlap counting is `O(n^2)` over accepted clips (bounded by 4096 clips).
- Output is integer arithmetic only; `occupancy_pct` truncates toward zero rather than rounding.
- The JSON decoder relies on the Blood `0.0.28` standard library and accepts exactly the documented field set; unknown top-level fields are structural.
- The desktop app is a thin UI over the same kernel and does not persist state.
- The Blood compiler is pre-alpha; use reviewed mature external components for security-sensitive networking, credentials and native sandboxing.

## Blood fleet

Part of the [BloodWorks](https://github.com/tarunag10/BloodWorks) Blood fleet — hub README, [catalog](https://github.com/tarunag10/BloodWorks/blob/main/catalog.json) and the generated [verification ledger](https://github.com/tarunag10/BloodWorks/blob/main/docs/FLEET_VERIFICATION.md).

<details>
<summary>All 30 Blood repositories</summary>

- [BloodWorks](https://github.com/tarunag10/BloodWorks) — hub: catalog, ledger, shared packages
- [Blood-AI-Switchboard](https://github.com/tarunag10/Blood-AI-Switchboard)
- [BloodAPI](https://github.com/tarunag10/BloodAPI)
- [BloodAgentOS](https://github.com/tarunag10/BloodAgentOS)
- [BloodBenchmark](https://github.com/tarunag10/BloodBenchmark)
- [BloodBrowser](https://github.com/tarunag10/BloodBrowser)
- [BloodBuild](https://github.com/tarunag10/BloodBuild)
- [BloodCache](https://github.com/tarunag10/BloodCache)
- [BloodCode](https://github.com/tarunag10/BloodCode)
- [BloodContextForge](https://github.com/tarunag10/BloodContextForge)
- [BloodContract](https://github.com/tarunag10/BloodContract)
- [BloodDB](https://github.com/tarunag10/BloodDB)
- [BloodDeploy](https://github.com/tarunag10/BloodDeploy)
- [BloodDocument](https://github.com/tarunag10/BloodDocument)
- [BloodDrive](https://github.com/tarunag10/BloodDrive)
- [BloodEvidence](https://github.com/tarunag10/BloodEvidence)
- [BloodFlow](https://github.com/tarunag10/BloodFlow)
- [BloodGit](https://github.com/tarunag10/BloodGit)
- [BloodInference](https://github.com/tarunag10/BloodInference)
- [BloodLegalLint](https://github.com/tarunag10/BloodLegalLint)
- [BloodObserve](https://github.com/tarunag10/BloodObserve)
- [BloodQueue](https://github.com/tarunag10/BloodQueue)
- [BloodReason](https://github.com/tarunag10/BloodReason)
- [BloodRegulatory](https://github.com/tarunag10/BloodRegulatory)
- [BloodResearch](https://github.com/tarunag10/BloodResearch)
- [BloodStudio](https://github.com/tarunag10/BloodStudio)
- [BloodTerminal](https://github.com/tarunag10/BloodTerminal)
- [BloodTest](https://github.com/tarunag10/BloodTest)
- [BloodTransaction](https://github.com/tarunag10/BloodTransaction)
- [BloodVector](https://github.com/tarunag10/BloodVector)

</details>

## License

MIT, Copyright (c) 2026 Tarun Agarwal. See `LICENSE`.

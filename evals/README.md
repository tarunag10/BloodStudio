# Evals

Held-out evaluation harness for BloodStudio.

## Methodology

- **Golden cases**: `evals/cases.json` contains 16 held-out cases, each with an `id`, a raw JSON `input` string (fed to `process_json`) and the exact `expected` `Response` object. Cases cover full and exact-frame spans, multi-track occupancy rounding, empty timelines, highest valid track index, partial occupancy, allowed cross-track overlap, out-of-range starts, spans one frame over the timeline, track index equal to `tracks`, zero ids, zero durations, same-track overlap counting, duplicate ids across tracks and both timeline limits (`frames` and `tracks`).
- **Scorer**: `evals/eval.blood` decodes each case, runs `process_json`, compares the decoded `Response` field-by-field (`responses_equal`), and reports `{total, passed, failed, pass_rate_bps, failed_ids}` as JSON on stdout. `pass_rate_bps` is rounded to the nearest basis point by `score_bps`.
- **Gate**: the eval binary exits `0` iff `pass_rate_bps >= 9000` (`EVAL_THRESHOLD_BPS`).

## Running

```bash
python3 evals/run.py            # uses evals/cases.json
python3 evals/run.py path.json  # alternate case file
```

`run.py` builds the eval binary with `blood build blood_studio.eval_app.main -o evals/eval_app`
(Blood only allows a binary entry named `main`, so `evals/eval.blood` exposes
`blood_studio.eval_main` plus a thin `blood_studio.eval_app.main` wrapper),
runs it on the case file and asserts the threshold and report consistency.

Scorer helpers are unit-tested in `evals/eval_tests.blood` (`blood test`).

# Contributing to BloodStudio

Thanks for helping improve BloodStudio.

## Setup

- Install Blood `0.0.28` (`anomalyco/blood` release `v0.0.28`) and a C compiler (`clang`).
- Run `blood pkg lock` in the repository root and in `desktop/`.
- Run `blood pkg fetch` to download the pinned BloodWorks dependency.

## Verification

Run the same checks as CI before opening a pull request:

```bash
blood check
blood lint
blood test
blood test --engine native
blood build blood_studio.main -o app
python3 tests/integration.py
blood bench
python3 evals/run.py
```

Desktop changes additionally require:

```bash
cd desktop
blood check
blood lint
blood test
blood bench
```

`blood lint` must report `0 lint findings`.

## Ground rules

- Keep the response fields and error strings in `workflow.blood` in sync with `tests/cases.json` and `README.md`.
- `desktop/workflow.blood` and `desktop/engine.blood` are generated mirrors of the root kernels (namespace `blood_studio` -> `studio_desktop`, content up to the first `pub fn bench_`). Update both when changing the domain, and keep them byte-identical apart from the namespace so the desktop CI mirror check passes.
- Overflow-sensitive arithmetic must use `bloodworks.fits` / `bloodworks.valid_span` rather than unchecked `+`/`*`.
- Add a workflow test and, for behaviour visible through the CLI, an integration case for every new rule.
- Update `evals/cases.json` / `evals/README.md` when scoring behaviour changes.
- No network, filesystem mutation or rendering in the validation kernel.

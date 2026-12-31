# BloodStudio native desktop app

A small native Blood UI over the BloodStudio domain kernel. It validates bounded frame spans on enabled tracks and summarizes the timeline; it renders no video or audio.

## Features

- Header, short description and an editable timeline JSON input.
- Buttons: **Analyze**, **Load sample** (restores the built-in sample timeline) and **Clear**.
- Summary panel: end frame, clip count, active tracks (with empty-track count), overlaps, occupancy percentage, total clip frames with longest clip, and a status line (`Ready`, `Sample loaded`, `Analysis complete: N clips`, or an error such as `Invalid JSON`, `Input exceeds 1 MiB`, `timeline limit`, `invalid clip`, `duplicate clip`, `overlap within track`).

## Kernel mirror

`workflow.blood` and `engine.blood` are namespace-renamed snapshots of the root kernels (`namespace blood_studio` -> `namespace studio_desktop`), identical up to the first `pub fn bench_`. The desktop CI workflow verifies this mirror, so domain changes must be applied to the root files and copied over.

## Commands

```bash
blood pkg lock
blood check
blood lint
blood test
blood test --engine native
blood build studio_desktop.main -o desktop-app
blood bench
```

`desktop_tests.blood` covers the initial state, editing, the Analyze happy path via the UI scene, malformed input, domain and limit errors, the 1 MiB cap, Clear and Load sample.

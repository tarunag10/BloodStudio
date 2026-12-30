# BloodStudio

**Experimental first milestone, not a full application.** Timeline kernel for bounded frame spans on enabled tracks. No actual video/audio rendering in this first milestone.

Consumes BloodWorks 0.1.1 at immutable revision `1530f09bf38057655e7bdf5b6d4a698cc35c6191`. [BloodWorks](https://github.com/tarunag10/BloodWorks).

## Run native CLI

Requires Blood 0.0.26, Clang 16+ and Git. Run `blood pkg lock`, `blood pkg fetch`, `blood check`, `blood lint`, `blood test --engine native`, `blood build blood_studio.main -o app`, then `printf '3 5 8 1\n' | ./app`. Input is exactly four unsigned decimal fields separated by spaces; output is accept or reject, invalid input exits 2. This command is a small deterministic kernel interface, not a GUI.

## Contract

`clip_admission(start: u64, duration: u64, project_frames: u64, track_enabled: u64) -> bool`

## Benchmarks

Run `blood bench` on the same pinned toolchain and hardware for repeated results. No measured results have been claimed before CI verification.

## Remaining work

Timeline editing, motion, GPU preview, FFmpeg rendering, media import, captions, voiceover adapters and export.

The compiler is pre-alpha. Use reviewed mature external components for security-sensitive networking, credentials and native sandboxing.

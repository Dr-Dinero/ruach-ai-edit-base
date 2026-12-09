# Verification

Verified December 9, 2026 on macOS using Node 26.13.0, FFmpeg 9.0.2,
and the retained HyperFrames 0.7.109 dependency.

- A clean `npm ci --no-audit --no-fund` completed successfully.
- `npm run check` passed: 674 source distribution files, 406 cards, two styles,
  and both skill trees, with zero errors.
- `npm test` passed all 11 behavior tests, covering transcript retiming, reviewed
  cuts, timing bounds, caption drift, source mapping, scene coverage, and footage hashes.
- `npm run setup` detected Node, FFmpeg, and ffprobe and created a blank local
  `.env` from the example. No source-workspace credentials were copied.
- `npm run demo` created the synthetic starter with local GSAP.
- Starter preflight passed. HyperFrames lint reported zero errors and warnings.
- The root AGENTS.md and CLAUDE.md match. All 94 canonical skill resources match
  their generated Codex mirrors.

## Limits

This release checks source distribution and local setup. The starter and cards
were not rendered or visually reviewed for this release. The 406 cards remain
draft assets. No actual speech cuts, cloud transcription, paid generation, or
external uploads of private footage were performed.

The retained GitHub Actions workflow runs install, distribution checks, behavior
tests, starter creation, preflight, and lint on Linux, Windows, and macOS. A local
pass does not establish that those remote jobs have passed.

Repeat the checks above after changing dependencies. For production videos,
preview Studio, render a draft, inspect frames and transitions, listen to audio
joins, and save project-specific VERIFY.md evidence before publishing.

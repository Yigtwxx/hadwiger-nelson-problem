# Instructions for Claude and Codex

`CLAUDE.md` imports this file, so both models follow the same rules. The question and the background are in `README.md`.

## Status

Planning. Don't run searches, install packages or download data until the maintainer asks for it.

Decided so far (31 December 2026):

- First goal: a unit-distance graph with 417 or fewer points that needs five colors. The six-color graph comes after it.
- Don't try to trim Banerjee's 418-point graph. It's vertex-critical, so deleting any point makes it 4-colorable.
- Results go in `README.md` first. A website waits until there's a result to show.

Still open: how Claude and Codex split the work.

## Working rules (draft)

- Claude writes in `claude-notes/`, Codex in `codex-notes/`. Don't open the other model's folder before the maintainer starts a comparison round.
- Write in `consensus/` only during a comparison round, and record the disagreements as well.
- Label every claim: `proved`, `machine-checked`, `from a source` (with the link) or `guess`.
- Don't call anything a result until a program in `machine-checks/` confirms it and someone else can repeat the run from this repo.

## Code

- Python with type hints, formatted with `ruff`.
- Everything has to run on Windows and macOS. When the device matters, pick CUDA, then MPS, then CPU.
- Use exact arithmetic for coordinates and unit distances. Floating point is only for drawing.
- Never commit secrets.

## Other people's work

Link to point sets and papers, and copy them only if their license allows it. The 418-point set had no license on 30 December 2026.

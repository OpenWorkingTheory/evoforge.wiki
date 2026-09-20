# EvoForge

**A headless evolutionary artificial-life simulator written in Rust.**

Organisms built from jointed primitive parts and driven by small feed-forward controllers are evaluated in a purpose-built rigid-body simulator. Fitness drives selection, crossover and mutation. The `evo` command line is the only user-facing surface: no game engine, no ML framework, no GPU path, no rendering.

```text
Genome → Phenotype → Physical simulation → Behaviour → Fitness → Selection → Crossover + mutation → Next generation
```

EvoForge is a laboratory, not a game. Its goals are evolution first, physical embodiment, emergence, performance per unit of compute, bitwise determinism, headless operation, configurable experiments, and replayability of anything interesting.

## Start here

| If you want to… | Read |
|---|---|
| Build it and watch something evolve in fifteen seconds | [[Getting Started]] |
| Know what every `evo` subcommand and flag does | [[Command Line Reference]] |
| Write or modify an experiment | [[Configuration Guide]] then [[Configuration Reference]] |
| Pick a shipped experiment | [[Experiment Catalog]] |
| Understand what a run writes to disk and how resume works | [[Run Directories]] |
| Watch replays, on a laptop or a phone | [[Viewer]] |

## Doing science with it

| Topic | Page |
|---|---|
| Score a population where it did not evolve, or carry it there | [[Moving Populations Between Environments]] |
| Five guided experiments, with what was observed | [[Tutorials]] |
| Measured findings: terrain A/B, corpse gate, sensors, transfer | [[Results]] |
| The probes that decide whether a result is real | [[Diagnostic Probes]] |
| Where the project is going | [[Roadmap]] |
| Lab notes and design plans, with their status | [[Lab Notes]] |

## Working on the code

| Topic | Page |
|---|---|
| Why the code is shaped the way it is | [[Architecture]] |
| The correctness contracts and the golden tests | [[Invariants and Golden Tests]] |
| Build, test, CI, style, how to add things | [[Contributing]] |

## Status

Phase 0 of the [[Roadmap]] is complete: the pipeline works end to end, evolution demonstrably occurs, and it reproduces bit for bit on Linux, Windows and macOS. Current release is 0.3.0 with artifact format 10.

Implemented today: tree-structured bodies of five primitive shapes; fixed and hinged joints with limits, motors, optional passive tendons and optional wear; optional bilateral symmetry, segmentation and self-collision; a fixed-topology feed-forward controller that is evolved rather than trained; flat, sine and seeded fractal terrain behind one analytic height function; four base objectives plus elevation and jump terms over a recorded metric set; a lidar-like range sensor carried by a body part; `evo rescore`, `evo evaluate` and `--founders`; tournament selection with elitism, slot-aligned crossover, mutation and immigration; checkpoint, resume and extension; selective recording and exact re-simulation; and a browser replay viewer.

Open work: beacons, discrete obstacles, tasks other than travelling, beacon and camera sensors, recording sensor readings, the `HEIGHT` input audit, evolved network topology, cloud infrastructure.

## Canonical sources

This wiki is a guide. The repository's Markdown files remain the source of truth and are linked from every page:

- [README.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/README.md) — front door
- [CONFIG.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/docs/CONFIG.md) — configuration in prose
- [ARCHITECTURE.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/docs/ARCHITECTURE.md) — design rationale
- [RESULTS.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/docs/RESULTS.md) — measured findings
- [TUTORIALS.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/docs/TUTORIALS.md) — guided experiments
- [ROADMAP.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/docs/ROADMAP.md) — phases and open questions
- [CONTRIBUTING.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/CONTRIBUTING.md) and [CHANGELOG.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/CHANGELOG.md)

License: [MIT](https://github.com/OpenWorkingTheory/evoforge/blob/main/LICENSE).

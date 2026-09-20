# Contributing

EvoForge is an open artificial-life laboratory. The best contributions are new experiments, new diagnostic probes, and findings from running longer or differently-seeded versions of existing experiments. The canonical text is [CONTRIBUTING.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/CONTRIBUTING.md).

## Building and testing

```bash
cargo build --release
cargo test --workspace --all-targets          # full suite
cargo test --test golden                      # one test file
cargo test --test pipeline evolution_improves_the_population   # one test
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo run --release --bin evo -- verify experiments/first-walkers.toml --generations 3
```

The four CI gates are test, fmt, clippy and `evo verify`. A contribution should pass all four before review. Then run the widest regression check available:

```bash
cargo run --release --example reproduce_probe -- runs
```

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request:

| Job | Platforms | What it runs |
|---|---|---|
| `test` | Ubuntu, Windows, macOS | `cargo test --workspace --all-targets` |
| `verify` | Ubuntu | `evo verify experiments/first-walkers.toml --generations 3` |
| `lint` | Ubuntu | `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -- -D warnings` |
| `viewer` | Ubuntu | terrain mirror check, `library_check.mjs`, `serve_check.py` |

The three-platform matrix exists because the determinism contract is a cross-platform claim: `tests/golden.rs` compares against committed constants rather than another run on the same machine. All jobs pin Rust 1.98.1 via `rust-toolchain.toml`.

The viewer checks need Node (version in `.node-version`; anything from 18 works) and Python 3.7 or later:

```bash
cargo run --release --example terrain_samples > samples.json
node viewer/terrain_check.mjs samples.json
node viewer/library_check.mjs
python viewer/serve_check.py
```

## The rules that matter

Read [[Invariants and Golden Tests]] before touching `src/`. In short: evaluation is pure, randomness is derived, off is exact, fitness reads `Metrics` only, no `std` transcendentals, and a changed golden constant is a bug until proven otherwise.

## Adding an experiment

Copy the closest `experiments/*.toml`, change only the independent variable, name the file after it. Run it, document what you expected and observed, and whether the corpse gate passes:

```bash
cargo run --release --example dead_organism_probe -- runs/<your-run>
```

Keep your run: a finished run directory is a regression fixture. If dynamics change it is a new experiment, never a resume. See the [[Experiment Catalog]].

## Adding a probe

`examples/`, one question each, answer to stdout, run against a finished run or a fixed seed. Nothing needs registering. See [[Diagnostic Probes]].

## Adding a metric, objective or config field

Recipes are in [[Invariants and Golden Tests]]. A new objective is a function over recorded metrics, never a new sensor into the physics world; verify it with `evo rescore` on an existing run before breeding under it. If a metric changes the artifact format, bump `ARTIFACT_FORMAT` in `src/record.rs` and note it in `CHANGELOG.md`.

## Style

`rustfmt.toml`: `max_width = 100`, `use_small_heuristics = "Max"`. Run `cargo fmt` before committing. Clippy runs with `-D warnings`; fix warnings rather than `#[allow]`ing them without a comment explaining why. Commit messages: short, descriptive, no ticket numbers.

## Documentation

Each doc has one job. Put content in the right place rather than duplicating it.

| File | Job |
|---|---|
| `README.md` | Front door only, about 250 lines. No config essays, results tables or lab notes. |
| `docs/CONFIG.md` | TOML guide in prose. |
| `docs/ARCHITECTURE.md` | Why the code is shaped this way, including replaceable seams. |
| `docs/RESULTS.md` | Measured findings. |
| `docs/ROADMAP.md` | Phases and open questions. |
| `CHANGELOG.md` | `ARTIFACT_FORMAT` bumps. Do not invent history. |
| `docs/TUTORIALS.md` | Guided experiments: exact commands, what to look at, what was observed. |
| `docs/plans/*_PLAN.md` | Lab notes, status marked at top; finished ones under `docs/plans/archive/`. |

When fixing a stale claim, edit it in place. Do not add a correction note beside the wrong text. A source change touches at most one doc plus the changelog.

# Getting Started

You do not need to know Rust or write any. You need a terminal, the Rust toolchain, and this repository.

## 1. Install Rust

Install from [rustup.rs](https://rustup.rs) and accept the defaults. There is no compiler version to choose: `rust-toolchain.toml` pins Rust 1.98.1 and `cargo` fetches it the first time you build.

## 2. Build

From the repository folder:

```bash
cargo build --release
```

The first build takes a few minutes. The binary lands at `target/release/evo` (`evo.exe` on Windows).

## 3. Run the fifteen-second demo

```bash
# Unix and macOS
./target/release/evo run experiments/beginner-demo.toml

# Windows (PowerShell)
.\target\release\evo.exe run experiments/beginner-demo.toml
```

You get one row of table per generation. **Watch `mean` and `median` rather than `best`.** The best score can only ever go up, so it is the middle of the distribution rising that shows the population getting better rather than one lucky creature. Also watch `parts` and `uniq`: mean body size and how many distinct body plans survive are where different environments pull apart first.

At the end it prints where it put the results, something like `runs/beginner-demo-1789524059/`. That directory is described in [[Run Directories]].

## 4. Watch what evolved

```bash
python viewer/serve.py        # python3 on Unix
```

Open <http://localhost:8000>, choose the run under **Browse server runs…**, and press **Champions**. With ▶ and **auto** on, that plays the best organism of each recorded generation as a flipbook of the whole run. See [[Viewer]] for the rest, including running it from a phone.

## 5. Try the other experiments

```bash
# The fuller version of the demo: 100 generations of 100 organisms, under a minute on a laptop.
./target/release/evo run experiments/first-walkers.toml

# Stricter locomotion: signed +X progress and an upright bonus.
./target/release/evo run experiments/directed-walkers.toml

# The same with all five part shapes enabled.
./target/release/evo run experiments/shaped-walkers.toml

# Every animal-oriented constraint at once. Slow.
./target/release/evo run experiments/animals.toml
```

The full list is in the [[Experiment Catalog]]. Every experiment is a TOML file; the [[Configuration Guide]] explains what the knobs do.

## 6. Ask questions of a finished run

```bash
# Summarise a run.
./target/release/evo inspect runs/first-walkers-<timestamp>

# Re-simulate the best recorded organism at 60 Hz recording.
./target/release/evo replay runs/first-walkers-<timestamp> --best --hz 60

# Re-score under different fitness weights without re-simulating.
./target/release/evo rescore runs/first-walkers-<timestamp> --descent-penalty 8 --tail 10

# Prove reproducibility: identical results on 1 core and on N.
./target/release/evo verify experiments/first-walkers.toml
```

All subcommands and flags are in the [[Command Line Reference]].

## A short glossary

| Word | What it means here |
|---|---|
| **organism** | One creature: a body of jointed blocks plus a small brain driving those joints. |
| **genome** | The numbers describing an organism. Copy them with small random changes and you get a slightly different creature. |
| **brain** | A small fixed network turning what an organism senses into how hard it pushes each joint. Inherited, not trained. |
| **generation** | One whole population, evaluated and scored. The best become the parents of the next. |
| **fitness** | The single number each organism is scored on, usually how far it travelled. |
| **run** | One execution of an experiment, written to a directory under `runs/`. A run directory is also a population. |

## Notes for parents and instructors

The simulator makes no network connections and collects nothing. It writes only inside the project folder, under `runs/`. The browser viewer is the one exception: it loads its 3-D drawing library from a public CDN, and `serve.py` opens a read-only port on the local network unless started with `--host 127.0.0.1`.

## Determinism

Every run is reproducible from its configuration and seed, bit for bit, on any supported platform and any thread count. The same command on your machine gives the numbers in [[Results]] and [[Tutorials]] exactly. `evo verify` checks that claim on any config. See [[Invariants and Golden Tests]].

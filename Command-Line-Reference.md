# Command Line Reference

`evo` has seven verbs, no daemon, and no state outside the run directory. Definitions live in `src/bin/evo/main.rs`; each verb's body is a sibling module.

```text
evo run       Run a headless evolutionary experiment.
evo evaluate  Score a population under a configuration without evolving it.
evo bench     Measure evaluation throughput and its scaling across cores.
evo inspect   Summarise a completed or in-progress run.
evo replay    Re-simulate a recorded organism, optionally at higher fidelity.
evo verify    Check that an experiment reproduces exactly across thread counts.
evo rescore   Re-score a finished run under different fitness weights, without re-simulating.
```

On Windows write `.\target\release\evo.exe` wherever the examples say `./target/release/evo`.

## evo run

```bash
evo run <config.toml> [flags]
```

| Flag | Default | Meaning |
|---|---|---|
| `--threads <n>` | `0` | Worker threads; 0 uses one per core. Results do not depend on this. |
| `--resume <run-dir>` | | Resume from the newest checkpoint in this run directory. |
| `--out <dir>` | | Override the output directory. |
| `--seed <u64>` | | Override the experiment seed. |
| `--generations <n>` | | Override the number of generations. |
| `--population <n>` | | Override the population size. |
| `--climb-bonus <x>` | | Override fitness `climb_bonus`: per metre ended above the settled start. |
| `--descent-penalty <x>` | | Override fitness `descent_penalty`: per metre ended below it. |
| `--quiet` | | Suppress the per-generation table. |
| `--force-resume` | | Resume a checkpoint written by a different evoforge version. |
| `--founders <run-dir\|checkpoint>` | | Found generation 0 from this run's population (its latest checkpoint, or a checkpoint file) instead of the seed. Repeat to found from the union of several. The population must have been bred under the same `[body]` and controller layout; the environment may differ, which is the point. |

Overrides are applied to the config before its digest is taken, so the run directory records what actually produced it. `--resume` and `--founders` are mutually exclusive.

Resume allows raising `generations` to extend a finished run. Any change that affects the dynamics is refused rather than silently accepted, and there is deliberately no escape hatch. See [[Run Directories]].

Prints a table per generation, then the final-generation summary and the run directory path.

## evo evaluate

```bash
evo evaluate <config.toml> [--founders <src>]... [flags]
```

Scores a population under a configuration without breeding it. The config's `[environment]` is the point.

| Flag | Default | Meaning |
|---|---|---|
| `--founders <src>` | | Population(s) to score: run directories or checkpoint files. Repeat to score their union. With none, the seed's own founding population is scored, the naive baseline. |
| `--threads <n>` | `0` | As for `run`. |
| `--out <dir>` | | Override the output directory. |
| `--seed <u64>` | | Override the experiment seed. This moves the trial set every organism meets, so results are only comparable with others scored under it. |
| `--quiet` | | Suppress output. |

Writes an ordinary run directory holding exactly one generation, every organism's record, **every** organism's genome, the recording policy's replays, and no checkpoint. That directory is a `reproduce_probe` fixture and can itself be a `--founders` source. See [[Moving Populations Between Environments]].

## evo bench

```bash
evo bench [config.toml] [flags]
```

| Flag | Default | Meaning |
|---|---|---|
| `[config]` | built-in defaults | Experiment configuration to benchmark. |
| `--threads <list>` | sweep up to core count | Comma-separated thread counts, e.g. `1,2,4,8`. |
| `--repeats <n>` | `3` | Measurements per thread count; the fastest is reported. |
| `--population <n>` | | Override the population size used for the measurement. |
| `--price <usd>` | `0.01` | Price assumption for the cost model, USD per core-hour. |

Output columns: `threads | org/s | steps/s | speedup | efficiency | USD/M evals | gens/USD`. "More cores" and "more evolution per dollar" are not the same thing: on the development machine twelve threads deliver 6.7x throughput but each evaluation costs 1.8x more than single-threaded.

## evo inspect

```bash
evo inspect <run-dir> [--tail <n>]
```

| Flag | Default | Meaning |
|---|---|---|
| `--tail <n>` | `10` | How many of the most recent generations to show. |

Prints experiment id, name, version, seed and config digest; population and configured generations; the objective; `founded from …` when `founders.jsonl` exists; the tail of `stats.csv`; the checkpoint count; and the best stored genome with a ready-to-paste `evo replay` line.

## evo replay

```bash
evo replay <run-dir> (--organism <id> | --best) [flags]
```

| Flag | Default | Meaning |
|---|---|---|
| `--organism <u64>` | | Organism id to replay. |
| `--best` | | Replay the best organism whose genome was stored. |
| `--hz <f32>` | | Recording rate for the regenerated trajectory. |
| `--duration <s>` | | Simulate for this many seconds instead of the experiment's duration. |
| `--out <path>` | run's `replays/` | Where to write the replay. |

One of `--organism` or `--best` is required. `--hz` only changes sampling and refreshes the run's own recording. `--duration` changes the dynamics, so its output goes to a variant file name carrying a config digest and never overwrites the run's recording.

## evo verify

```bash
evo verify <config.toml> [--generations <n>] [--founders <src>]...
```

| Flag | Default | Meaning |
|---|---|---|
| `--generations <n>` | `3` | Generations to compare. |
| `--founders <src>` | | Prove determinism for a run founded from these populations instead of from the seed. |

Evolves the same experiment on one thread and on every available thread and compares the exact float bit patterns of every organism's id, parents and fitness. Writes no run directory. CI runs it against `experiments/first-walkers.toml` on every push.

## evo rescore

```bash
evo rescore <run-dir> [weight overrides] [--tail <n>] [--show-generation <g>]
```

| Flag | Meaning |
|---|---|
| `--tail <n>` | Generations to show (default 10). |
| `--climb-bonus <x>` | Per metre ended above the settled start. |
| `--descent-penalty <x>` | Per metre ended below it. |
| `--cumulative-climb-bonus <x>` | Per metre of total, hysteresis-filtered, ascent. |
| `--cumulative-descent-penalty <x>` | Per metre of total descent. |
| `--upright-bonus <x>` | Per second spent upright. |
| `--energy-penalty <x>` | Per unit of actuation impulse. |
| `--show-generation <g>` | Show the organisms each scoring promotes, for this generation. |

Works because `fitness::score` reads stored `Metrics` and nothing else. Reports best and median under both scorings and how much of the top ten survives the re-weighting. With no overrides it is a round trip and must reproduce recorded fitness exactly; the command prints the worst drift and flags a mismatch above 1e-3. Runs recorded before elevation metrics existed are re-scored on the net terms from their stored start and end positions.

Use it to calibrate a new fitness weight against what a population can actually reach before breeding under it. See [[Results]] for what happened when weights were not calibrated.

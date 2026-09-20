# Moving Populations Between Environments

A run directory is a population: its latest checkpoint holds every genome. Two commands treat it as one, which makes `environment → selection pressure → differential fitness → inherited traits → adaptation` demonstrable from the command line.

```bash
# Score a population under a configuration without breeding it.
./target/release/evo evaluate experiments/transfer/fractal.toml --founders runs/transfer-flat-<ts>

# Found a new run's generation 0 from a population instead of from the seed.
./target/release/evo run experiments/transfer/fractal.toml --founders runs/transfer-flat-<ts>

# Repeat --founders to use the union of several populations.
./target/release/evo run experiments/transfer/rough.toml \
    --founders runs/transfer-flat-<ts> --founders runs/transfer-fractal-<ts>

# Lay every evaluate directory out as a population x environment table.
cargo run --release --example transfer_matrix -- runs
```

Both accept a run directory (its latest checkpoint) or a checkpoint file. Both write `founders.jsonl`, one line per founder saying which run and which organism it came from, and `evo inspect` reports it because the manifest's seed did not produce that generation 0.

## Why it works

- Evaluation is pure and reaches the environment only through the config. The body a genome builds does not depend on the ground, so a genome bred on flat can be dropped onto fractal and simulated unchanged.
- A checkpoint already holds a whole population.
- `Population` never reads the environment.
- Generation 0 derives from the seed and nothing else, so two configs sharing a seed and differing only in `[environment]` start from byte-identical founders. Every organism evaluated under a config meets the same trial set. Common random numbers, already the norm.
- `Population::from_founders` draws no randomness, so a run without `--founders` is bit-identical to one from before the flag existed. The golden tests did not move.

The resume path could not be the answer: it refuses any change to the evolution digest, and the environment, fitness and seed are all in it, correctly. Carrying a population elsewhere is a new run, not a continuation.

## The family contract

A genome is only interpretable under the body limits and controller layout it was bred under. An import is **refused**, naming the run and the field, when any of these differ:

- `body.max_parts`
- `brain.hidden`
- the zero/non-zero state of `body.joint_endurance`
- `simulation.steer`
- the sensor channel count
- anything at all in `[body]`

or when any founder fails `Genome::is_valid`. Nothing is clamped to fit; a clamped founder is a different organism.

Differences in `[simulation]`, `[mutation]`, `[fitness]` or the seed are **reported**, not refused. They are legitimate things to vary, but they are a different experimental axis. The `experiments/transfer/` family holds every section but `[environment]` identical, and that is what makes a fitness difference attributable to the ground alone. To add an environment, copy `transfer/flat.toml` and change only the terrain fields. See the [[Experiment Catalog]].

## What `evo evaluate` writes

An ordinary run directory holding exactly one generation, every organism's record, **every** organism's genome, the recording policy's replays, and no checkpoint. So the directory is a `reproduce_probe` fixture and can itself be a `--founders` source. With no `--founders` it scores the seed's own founders: the naive baseline.

## Mixing populations

Founding a run from two populations makes their union generation 0, and the first generation of ordinary tournament selection and crossover does the mixing in whatever environment the run is in. That conflates selection with recombination: in a population's home ground its founders win most tournaments and much of the other population is purged before it recombines.

`transfer/mating.toml` is the controlled alternative: `tournament_size = 1`, `crossover_rate = 1.0`, no elites, no immigrants, one generation of 200. Its checkpoint is nothing but crossover children of uniformly chosen parents. Given how `genome::crossover` works, a hybrid is the body of the fitter parent with a controller blended from both, so the mating environment decides which parent donates the body. A first-generation hybrid is any organism whose two parents trace, through `founders.jsonl`, to different source runs.

## Things that bite

- **The checkpoint offset.** A checkpoint is written after breeding, so founders are one mutation step past the last evaluated generation and appear in no `organisms.jsonl`. Every cell of a comparison, the home cell included, must come from `evo evaluate`, never from a source run's `stats.csv`.
- **Not resume.** `--founders A` under A's own configuration restarts the reproduction stream at generation 0.
- **One seed drives founders and trials.** Keep one seed across a family, or both move at once.
- **Fitness scale.** Flat scores about 12 where fractal scores about 7 for reasons that have nothing to do with adaptation. Compare down a column (two populations in one environment, identical trials) or along a row against home. Never raw across columns.
- **Equal generations.** A mix run 50 generations is 150 old against 100-old parents. Every arm of a comparison gets the same `--generations`, with each population alone as a control beside the union.
- **Bottleneck.** 200 founders become 100 in one generation of selection. `mating.toml` keeps 200; `unique_structures` from generation 0 to 1 is the gauge.
- **Immigrants** reintroduce `[0, 0]` lineages that look like founders. Mixing runs set `immigrant_rate = 0`.
- **One checkpoint is one sample.** A population whose median swings between generations hands you whichever swing the checkpoint caught. The 100-generation home-advantage figures of 2.43× and 1.12× collapsed to 1.80× and 1.57× when five checkpoints were averaged. Score several checkpoints, which the schedule writes for free, and quote the spread.

## Where to go next

[[Tutorials]] walks through five experiments built on these commands with what was observed. [[Results]] summarises the measured findings. The design notes are in [TRANSFER_PLAN.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/docs/plans/archive/TRANSFER_PLAN.md).

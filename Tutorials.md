# Tutorials

Five experiments, run in order, each a few commands. Together they make one idea visible: **environment → selection pressure → differential fitness → inherited traits → adaptation**. Every figure was measured by running exactly these commands, and because EvoForge is deterministic, running them on your machine gives the same numbers bit for bit.

This page is the outline. The full write-up with every table and the reasoning is [TUTORIALS.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/docs/TUTORIALS.md).

## Before you start

Build once. The three grounds live in `experiments/transfer/` and are identical in everything but `[environment]`, share seed `20260906`, and so start from the **same hundred founders**. See the [[Experiment Catalog]].

Three rules for reading fitness:

1. Never compare raw scores across columns. A flat-ground metre and a fractal metre are not the same currency.
2. Every cell comes from `evo evaluate`, never from a run's own `stats.csv`. A checkpoint is one mutation step past the last scored generation.
3. One checkpoint is one sample. Score several and look at the spread before quoting a number.

Time on a twelve-core laptop: flat about 1½ minutes, rough about 3½, fractal about 13½. The whole sequence is a little under an hour; tutorials 1 to 3 are a quarter of that.

## 1. Two worlds, two populations

```bash
./target/release/evo run experiments/transfer/flat.toml      # → runs/transfer-flat-<ts>
./target/release/evo run experiments/transfer/fractal.toml   # → runs/transfer-fractal-<ts>
```

Watch `parts` and `uniq` as much as `best` and `median`.

**What we saw.** On flat ground a two-part vibrator sweeps the population inside ten generations, body size halves, four in five body plans vanish, and only after generation 40 does size climb back. On fractal ground bodies go to the eight-part maximum almost at once and nearly every body plan survives all hundred generations.

| | gen 0 | gen 10 | gen 50 | gen 99 |
|---|---|---|---|---|
| flat, median fitness | 1.07 | 3.61 | 10.12 | **11.62** |
| flat, mean parts | 4.52 | 2.11 | 3.06 | 4.09 |
| fractal, median fitness | 0.80 | 1.92 | 3.40 | **3.84** |
| fractal, mean parts | 4.52 | 7.74 | 7.61 | 7.92 |

**The concept.** Same genes, different pressure, different traits. Hard ground keeps many answers alive; easy ground finds one and runs with it.

## 2. Swap their environments

```bash
./target/release/evo evaluate experiments/transfer/flat.toml    --founders runs/transfer-flat-<ts>
./target/release/evo evaluate experiments/transfer/fractal.toml --founders runs/transfer-flat-<ts>
./target/release/evo evaluate experiments/transfer/flat.toml    --founders runs/transfer-fractal-<ts>
./target/release/evo evaluate experiments/transfer/fractal.toml --founders runs/transfer-fractal-<ts>
./target/release/evo evaluate experiments/transfer/flat.toml        # the founders, naive
./target/release/evo evaluate experiments/transfer/fractal.toml
cargo run --release --example transfer_matrix -- runs
```

**What we saw** (median fitness):

| population | in flat | in fractal |
|---|---|---|
| naive founders | 1.07 | 0.80 |
| evolved on flat | **11.80** | 3.32 |
| evolved on fractal | 4.86 | **3.73** |

At one checkpoint this reads as a flat specialist and a fractal generalist. **Half of it was noise.** Continuing both runs to 200 generations on copies and scoring every 25th checkpoint puts the home advantage at 1.80× on flat and 1.57× on fractal, nearly symmetric. What survives is the fragility of the flat population, which keeps 25% of its score on fractal and gets worse there as it keeps adapting at home, while the fractal population's score improves in every world at once.

**The concept.** Fitness is a property of an organism *in an environment*. The method lesson is as important as the result: a population whose median jumps around must be scored across several checkpoints.

Going deeper is cheap with resume:

```bash
cp -r runs/transfer-flat-<ts> runs/transfer-flat-200
./target/release/evo run experiments/transfer/flat.toml --resume runs/transfer-flat-200 --generations 200
for g in 100 126 151 176 200; do
  ./target/release/evo evaluate experiments/transfer/flat.toml    --founders runs/transfer-flat-200/checkpoints/gen_000$g.json
  ./target/release/evo evaluate experiments/transfer/fractal.toml --founders runs/transfer-flat-200/checkpoints/gen_000$g.json
done
```

## 3. Breed the populations

```bash
# Each alone on rough, then both together: the union before any selection.
./target/release/evo evaluate experiments/transfer/rough.toml --founders runs/transfer-flat-<ts>
./target/release/evo evaluate experiments/transfer/rough.toml --founders runs/transfer-fractal-<ts>
./target/release/evo evaluate experiments/transfer/rough.toml --founders runs/transfer-flat-<ts> --founders runs/transfer-fractal-<ts>

# One generation of pure crossover between uniformly chosen parents.
./target/release/evo run experiments/transfer/mating.toml --founders runs/transfer-flat-<ts> --founders runs/transfer-fractal-<ts>
./target/release/evo evaluate experiments/transfer/rough.toml --founders runs/transfer-mating-<ts>
```

**What we saw.** Of 200 children, 104 had one parent from each population. Scored on rough:

| children of | median | best |
|---|---|---|
| fractal × fractal | 3.30 | 7.67 |
| flat × flat | 1.49 | 2.43 |
| **flat × fractal** | **1.47** | 5.21 |
| *parents* | *4.69 / 1.49* | |

One unselected step of crossover costs a fractal lineage about 30%. Crossing populations costs the rest, down to the flat level, although 83 of the 104 cross children inherited a fractal body. It is the controller that breaks.

**The concept.** Outbreeding depression. Bodies and controllers co-adapt, and recombining across the divide separates parts that only worked together.

## 4. Adapt the hybrid population

```bash
./target/release/evo run experiments/transfer/rough.toml --generations 50 --founders runs/transfer-flat-<ts> --founders runs/transfer-fractal-<ts>
./target/release/evo run experiments/transfer/rough.toml --generations 50 --founders runs/transfer-mating-<ts>
./target/release/evo run experiments/transfer/rough.toml --generations 50 --founders runs/transfer-flat-<ts>
./target/release/evo run experiments/transfer/rough.toml --generations 50 --founders runs/transfer-fractal-<ts>
```

**What we saw.**

| founded from | median, gens 40–49 | best | ancestry at gen 49 |
|---|---|---|---|
| flat alone | 5.22 | 8.52 | flat |
| fractal alone | 5.98 | 12.07 | fractal |
| the raw union | 8.73 | 12.87 | 98 fractal-only |
| the mating generation | **10.63** | **13.24** | 98 mixed |

Thrown together, flat ancestry is extinct by generation 5, so the union arm's lead over fractal-alone measures run-to-run variance, not mixing. Passed through controlled crossover first, mixed lineages dip to 36% at generation 3 and are 98% of every generation from 10 on. The depression from tutorial 3 was gone within five generations of selection.

**The concept.** Gene flow depends on *how* populations meet. Thrown together under selection, the less fit lineage is gone before it can contribute. Forced through recombination first, its genes ride in on bodies that already work.

## 5. A population through a sequence of environments

```bash
./target/release/evo run experiments/transfer/fractal.toml --founders runs/transfer-flat-<ts>          # → S1
./target/release/evo run experiments/transfer/rough.toml   --founders runs/transfer-fractal-<S1 ts>   # → S2
./target/release/evo run experiments/transfer/flat.toml    --founders runs/transfer-rough-<S2 ts>     # → S3
./target/release/evo evaluate experiments/transfer/flat.toml --founders runs/transfer-flat-<S3 ts>
```

**What we saw.** The flat population kept its four-part body through all three legs. On fractal its median moved 3.32 to 3.53, finishing below the 3.84 naive founders reached from 0.80: arriving adapted to the wrong thing was worse than arriving naive. Returning to flat it scored 11.99 at generation 0, above the 11.62 it left with, and finished at 12.59 with the highest single score measured anywhere, 13.86.

**The concept.** Path dependence. The flat body plan was a trap on fractal ground and a treasure on the way home. Traits nothing selects against persist.

## Variations worth trying

- **Another seed.** `--seed` on all three arms moves the founders and trials together; the ground stays put. Three seeds is where a finding starts to earn the word.
- **Mate on a different ground.** `mating.toml` decides who donates the body by who is fitter there.
- **A fourth world.** Copy `flat.toml`, change only the terrain fields, add a column to the matrix.
- **Vary the question, not the ground.** Change `[fitness]` instead of `[environment]`. The import guard allows it and reports it. Keep that axis separate from this one.

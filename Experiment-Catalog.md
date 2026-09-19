# Experiment Catalog

Every experiment is a TOML file under `experiments/`. Run any of them with:

```bash
./target/release/evo run experiments/<name>.toml
```

Each file is a copy of its nearest neighbour with one variable changed, and is named after that variable. Its header comment says what it changes and why.

## Locomotion series

| Experiment | Based on | What it changes | What it demonstrates |
|---|---|---|---|
| `beginner-demo.toml` | `first-walkers` | Population, generations and recording cadence only | Finishes in about fifteen seconds and records every generation, so the viewer's **Champions** sequence plays as a flipbook. Start here. |
| `first-walkers.toml` | — | Baseline | Flat terrain, `distance` objective, 100 organisms for 100 generations, about a minute. Proves the pipeline works end to end and fitness genuinely improves. |
| `directed-walkers.toml` | `first-walkers` | `objective = "distance_x"`, `upright_bonus = 0.15` | Signed +X progress and an upright bonus, so a gait has to beat a fall. |
| `shaped-walkers.toml` | `directed-walkers` | All five part shapes enabled | Capsules pivot, spheres and cylinders roll: gaits that boxes cannot do. |
| `brittle-walkers.toml` | `shaped-walkers` | `joint_endurance = 25.0` plus a heritable `caution` gene | Motors can fail mid-trial and limbs fall away. Aggressive: a 120-generation run averaged 2.5 lost joints per organism. |
| `jumpers.toml` | `brittle-walkers` | `joint_endurance = 150.0`, `air_bonus = 3.0`, `height_bonus = 8.0` | Rewards leaving the ground. A 430-generation run produced a four-part organism making six distinct hops. |

## Animal series

| Experiment | Based on | What it changes | What it demonstrates |
|---|---|---|---|
| `animals.toml` | — | Bilateral symmetry, segmentation, muscle-limited torque, tendons, self-collision, rough terrain, three trials, commanded headings, `objective = "heading"` | Every animal-oriented constraint at once and no fitness term that mentions a leg. Roughly an order of magnitude slower than `directed-walkers`. Does not yet produce quadrupeds. |
| `fractal-animals.toml` | `animals` | `[environment]` only: `terrain = "fractal"` with all four noise bands | The same organisms on ground that is actually ground: hills, organism-scale detail, calm and savage regions, terraced cliffs. |
| `sensing-climbers.toml` | `fractal-animals` | `sensor_probability = 0.35`, a `[sensor]` block, `immigrant_rate = 0.12`, `climb_bonus = 10`, `descent_penalty = 8` | A one-ray lidar sensor with elevation scoring. Ships the best settings from the 300-generation comparison in [[Results]]. |

## Transfer family

`experiments/transfer/` holds configurations identical in every section but `[environment]`, so a population evolved in one can be scored in, or carried into, the others. All share `experiment.seed = 20260906` and a pinned `terrain_seed`. Do not change a value in one without changing it in all four.

| Experiment | Ground | What it asks of a body |
|---|---|---|
| `transfer/flat.toml` | A plane | Nothing. Vibrating is enough. |
| `transfer/rough.toml` | A 5 cm sine ripple every 1.6 m | Lift the feet, or stop buzzing. The third ground in the tutorials, which neither population evolved on. |
| `transfer/fractal.toml` | Seeded hills with 3 m of relief, fine detail, cliffs | A real gait, and a body that survives a drop. Byte-identical to the run behind the terrain A/B table in [[Results]]. |
| `transfer/mating.toml` | Rough | One generation of controlled crossover: population 200, `tournament_size = 1`, `crossover_rate = 1.0`, no elites, no immigrants. Its checkpoint is a hybrid population. |

How to use them is in [[Moving Populations Between Environments]] and [[Tutorials]].

## Adding an experiment

1. Copy the closest existing file.
2. Change only the independent variable.
3. Name the file after that variable: `brittle-walkers.toml`, not `joints-should-fail.toml`.
4. Run it and record what you expected, what you observed, and whether the corpse gate passes:

```bash
cargo run --release --example dead_organism_probe -- runs/<your-run>
```

The corpse gate can only measure an experiment whose `body.joint_endurance` is non-zero, since that is what lets `caution` switch the motors off. On any other config the probe says so rather than reporting a number.

If the dynamics change, it is a new experiment. Never resume an old run under new settings; resume refuses it anyway.

**Adding an environment to the transfer family:** copy `transfer/flat.toml`, change only the terrain fields of `[environment]`, keep the seed and pin `terrain_seed` non-zero. `--founders` refuses a `[body]` or controller-layout mismatch and reports the rest, but holding `[simulation]` and `[fitness]` fixed is what makes a fitness difference attributable to the ground.

Keep your run. A finished run directory is a regression fixture; see [[Diagnostic Probes]] for `reproduce_probe`.

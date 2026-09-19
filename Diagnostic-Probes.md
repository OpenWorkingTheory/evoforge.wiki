# Diagnostic Probes

Probes live in `examples/` and are auto-discovered; `Cargo.toml` deliberately carries no per-example entries. Each answers one question, "is what I measured real?", and writes its answer to stdout. They are observation instruments: their output belongs in the description of a result, never in a penalty term.

## Why they exist

Evolution under a simple objective finds simple answers, frequently not the ones anyone had in mind. Three things look alike from a fitness curve and must be told apart:

| | What happened | What it demands |
|---|---|---|
| **Simulation fault** | The score required the simulator to violate the physics it claims to implement. A body gained energy nothing supplied. | A bug fix and a standing test. Not a fitness change. |
| **Measurement fault** | The physics was right, but the metric did not measure what its name says. | Repair the instrument. Still not a fitness change, and never a penalty. |
| **Strategy** | Correct physics, honest measurement, and it scores anyway. | Nothing. It is a result. If we wanted something else, we should have asked a different question. |

Both faults have occurred here. The self-collision conveyor, organisms crossing 26 m with motors off, was a solver bug. Shedding a limb once moved the measured centre of mass for free, worth 3.34 m to one organism; the fix cancelled the discontinuity in the measurement. "Airborne" once meant "not touching", which a body hovering a millimetre up satisfies; `AIRBORNE_CLEARANCE` gave it a real margin. None of the fixes made a behaviour illegal.

## The probes

| Probe | Question | Invocation |
|---|---|---|
| `dead_organism_probe` | With motors off, how far does this champion still travel? Whatever it covers dead, it did not earn. **The corpse gate.** | `cargo run --release --example dead_organism_probe -- runs/<run> [runs/<run>...]` |
| `reproduce_probe` | Does this build still reproduce what a recorded run recorded? The widest regression check available. | `cargo run --release --example reproduce_probe -- runs` or `-- runs/<run>` or `-- runs --limit 8` |
| `transfer_matrix` | How does each population score in each environment, raw and relative to its home? | `cargo run --release --example transfer_matrix -- runs` |
| `conveyor_probe` | Which property of the ground gives distance away: steepness, feature size, or number of scales? | `cargo run --release --example conveyor_probe -- runs/<run>` |
| `drift_probe` | Is a bigger body genuinely better here, or is it collecting more free ride per part? | `cargo run --release --example drift_probe -- experiments/fractal-animals.toml` |
| `energy_probe` | Does a passive body ever end with more mechanical energy than it started with? | `cargo run --release --example energy_probe` |
| `terrain_probe` | Is the ground actually crossable, and how is its difficulty distributed? | `cargo run --release --example terrain_probe` |
| `leak_probe` | Where does un-earned travel come from: internal forces, positional correction, or friction? | `cargo run --release --example leak_probe -- runs/<run>` |
| `refine_probe` | Which subsystem loses its travel when the solver is refined? | `cargo run --release --example refine_probe -- runs/<run>` |
| `friction_probe` | Does a resting body get the friction Coulomb says it is owed? | `cargo run --release --example friction_probe` |
| `sensor_probe` | What do the sensors actually see? Informative, or ballast? | `cargo run --release --example sensor_probe -- runs/<run>` |
| `terrain_samples` | Export height samples for the viewer's terrain check. | `cargo run --release --example terrain_samples > samples.json` |
| `golden_probe` | Print the golden constants baked into `tests/golden.rs`. | `cargo run --release --example golden_probe` |

## The corpse gate

The gate is an absolute figure: motors off, under 2 m in eight seconds. Every arm of the terrain A/B clears it at 30, 100 and 300 generations; before the 0.3.0 split-impulse fix a champion covered 97% of its distance dead.

Two things to know:

- It can only measure an experiment whose `body.joint_endurance` is non-zero, since that is what lets `caution` switch the motors off. On any other config the probe says so rather than reporting a number.
- It measures free distance from where the organism **starts**. An organism that spends a little actuation getting to a cliff edge and then falls is doing something no corpse can imitate. The figure is a lower bound on how much of a score the terrain handed over, not a full accounting. The signature that catches fall-and-stop is temporal: the share of final displacement reached in the first half of the window. A gait splits it about 50/50; a fall-and-stop puts 80% or more in the first half.

## Refinement is the sharpest test

Real locomotion is a property of the equations, so solving them more accurately perturbs a trajectory without abolishing the distance covered. Travel that exists only at a coarse solve is the integrator moving the organism. Refining 12 solver iterations to 96 once removed 94% of an evolved champion's travel, which is how the Baumgarte default was found to be propelling a whole population. `travel_survives_refining_the_solver` is the standing gate.

## Every run is a fixture

A run directory's `config.toml` is fully resolved and evaluation is pure, so re-evaluating its stored genomes must reproduce the fitness and metrics it recorded, bit for bit. No second build is needed because the recorded numbers are the baseline. Run `reproduce_probe` over `runs/` after anything that touches the evaluation path; it exits non-zero on a mismatch, and it checks only the fields the run's artifact format actually claims, so an older run is not blamed for metrics added since.

Runs recorded by 0.2.x differ, and differ downwards: that is the record of a bug that was fixed, not a regression.

## Adding a probe

One question each, answer to stdout, run against a finished run or a fixed seed. Drop the file in `examples/`; nothing needs registering. See [[Contributing]].

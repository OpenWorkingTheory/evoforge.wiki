# Architecture

Why the code is shaped the way it is, and where it is expected to change. The full rationale is [ARCHITECTURE.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/docs/ARCHITECTURE.md).

## Three properties everything follows from

**1. Evaluation is a pure function of `(genome, config)`.** `sim::evaluate` reads no globals, no clock and no shared state. So population evaluation is embarrassingly parallel and distributable; any organism can be reconstructed from its genome alone, years later; and a champion can be re-simulated at higher fidelity without having stored anything extra.

**2. Randomness is derived, never ambient.** Every stream comes from `rng::derive_seed(&[experiment_seed, identity...])`. Nothing draws from a shared generator whose position depends on execution order. `evo verify` checks the consequence directly: identical results on 1 and N threads, bit for bit.

**3. Nothing renders.** The simulator writes trajectories for a handful of organisms and stops. Visualisation is a separate program reading a separate file.

## Module map

Straight-line pipeline, one module per stage, dependencies pointing downward only.

```text
math        Real (= f32), Vec3, Quat, Mat3, plus hand-rolled sin, cos, ln, tanh
rng         xoshiro256++, seed derivation
config      TOML experiment configuration; source of truth for types and defaults
genome      heritable description; mutation and slot-aligned crossover
brain       fixed-topology feed-forward controller over a weight slice
phenotype   genome -> bodies and joints; the only place genes become geometry
physics/    bodies, shapes, contacts, joints, motors, limits
physics/world/   the solver, one file per stage: contacts, joints, integration, queries, util
physics/terrain  the ground: Flat, Rough, Fractal behind one height function
sim         one evaluation: inputs -> controller -> motors -> step -> Metrics
fitness     Metrics -> scalar
evolution   population, selection, reproduction, lineage
record      run directories, checkpoints, replays, ARTIFACT_FORMAT
stats       per-generation aggregates
runner      the generation loop; the only module that does I/O or reads a clock
bench       throughput and cost measurement
```

`fitness` cannot see the physics world. `evolution` cannot see a rigid body. `physics/terrain` touches no rigid body, which is why it is a module of its own.

## One generation

1. Evaluate every organism in parallel with `rayon`, results collected by index.
2. Summarise into generation stats; append to `stats.csv` and the terminal table.
3. Append one `organisms.jsonl` line per organism.
4. If this is a recording generation, **re-simulate** the top N plus a few random samples with trajectory capture, and write replays and genomes.
5. Breed: elites, then tournament-selected offspring with crossover and mutation, then a few random immigrants.
6. Checkpoint if scheduled, **after** breeding, so the snapshot holds the new, unevaluated generation.

Step 4 works because evaluation is pure: recording costs a few extra evaluations rather than a flag through the hot loop. Step 6's ordering is what makes resume idempotent; see [[Run Directories]].

## The measured window

The controller is held off during `settle_time` while the organism drops. Every `Metrics` field describes the same interval, from the settled pose to the end of the evaluation, including `actuation`, which subtracts the impulse spent during the drop. Charging for the settle would turn `energy_penalty` into a morphology penalty applied before the controller has any say.

## Metrics, objectives, and what a trial asks for

Scoring is two stages, and the boundary is the most load-bearing seam after purity. `sim` produces `Metrics`, a flat struct of scalars. `fitness::score` reduces it to one number under a configured objective. An objective that could reach into solver state would acquire dependencies on solver details, and results would stop being comparable across the solver changes this project keeps making. The second consequence is `evo rescore`: full metrics are recorded for every organism, so a finished run can be scored under an objective that did not exist when it ran.

Above that sits something not yet named in the code: **what the trial asked for**. `sim` draws a commanded heading per trial and does three things with it that generalise exactly: it is a parameter of the world for that trial derived from seed and trial index; it is handed to the controller as input; and it is scored against. A beacon, a slope, or a sequence of targets has the same shape. Generalising it is Phase 1 of the [[Roadmap]].

Two constraints bind anything added here. **Input count sets the weight-vector length**, which sets how much randomness a genome consumes, which sets whether earlier results still reproduce; so every optional input is conditional. And **a metric must measure what its name says**: two have failed that test and both were repaired at the instrument, not by penalising the behaviour.

## Key data structures

| Type | Notes |
|---|---|
| `Genome { parts: Vec<PartGene>, weights: Vec<Real> }` | Body is a tree stored flat with `parts[i].parent < i`, so cycles are unrepresentable and construction is one forward pass. |
| `PartGene.slot` | Stable controller index, unique per genome, never reused. |
| `weights` | Fixed length for an experiment, sized for `max_parts`. Aligned crossover is a one-liner. |
| `RigidBody` | Flat `Vec`, referenced by index. No parent pointers, no `Rc`. |
| `Metrics` | The only thing `fitness` may read. |
| `Individual` | Genome plus id, generation and parent ids: the lineage record. |

**Why slots.** Controller inputs and outputs are indexed by slot, not by position in the part tree. If a mutation deletes a limb, every remaining limb keeps its slot and therefore the meaning of every weight referring to it. Indexing by tree position would silently rewire the whole controller whenever morphology changed, the "competing conventions" failure that makes naive morphology evolution not work.

## Determinism in detail

Reproducibility here means bitwise. Three threats, each closed at the level it occurs:

1. **libm.** `sin`, `cos`, `ln`, `tanh` are not bitwise portable across platforms. All four are implemented in `math` with fixed polynomials. Arithmetic and `sqrt` are IEEE-exact. Quaternion integration uses only multiplies and one `sqrt`; controller clocks are triangle waves; joint angles are carried as `(cos, sin)` pairs so no `atan2` is needed.
2. **RNG drift.** `rand` does not promise a stable stream across releases, so the generator is in-repo and pinned by a golden-value test.
3. **Scheduling.** Seeds derive from identity, not draw order; parallel results are collected by index.

The result is pinned end to end by `tests/golden.rs` on Linux, Windows and macOS. See [[Invariants and Golden Tests]].

`Real` is `f32`: bodies are few, so throughput matters more than precision. Config digests are a versioned field-by-field byte stream, so a serializer upgrade or a comment cannot change whether a checkpoint is the same experiment.

## Physics

Semi-implicit Euler with sequential-impulse constraint solving in maximal coordinates, split-impulse positional correction, per-shape contacts against a terrain height function, Coulomb friction.

**Why not Rapier.** General engines solve a much larger problem: arbitrary geometry, broad phase, continuous collision, sleeping, scene graphs. This needs a few convex primitives on a ground function connected by hinges. Each simplification deletes a subsystem; what remains is readable in one sitting, has no version-drift risk to reproducibility, and no per-evaluation setup cost, which matters when the workload is millions of very short evaluations.

**Self-collision is optional and off by default.** Off removes the broad phase entirely, as in Sims (1994). On, parts are approximated by capsules and jointed pairs are exempt. It is the single largest per-evaluation cost, and where the worst bug this project has had lived: positional correction was being added into real velocity, which made overlapping parts a motor.

**The intended replacement** is a reduced-coordinate articulated-body formulation (Featherstone's ABA), which for trees without self-collision is both faster and far more stable. Sequential impulses came first because they are much harder to get wrong.

## Assumptions that would affect scaling

- Self-collision off unless asked for; on costs roughly an order of magnitude.
- Small bodies, a few dozen parts at most. The solver is O(iterations × constraints) with dense 3×3 solves.
- Fixed controller topology, which is what makes crossover trivial. Evolving topology needs a different alignment scheme.
- Whole population evaluated per generation. A distributed version will want steady-state or island models.
- JSON persistence. Trajectories should become binary before recording gets aggressive. `organisms.jsonl` grows with population × generations.

## Deliberately replaceable seams

| Seam | Today | Replace with |
|---|---|---|
| `physics::World::step` | sequential impulses, split positional correction | Featherstone ABA |
| `physics::TerrainModel` | `Flat`, `Rough`, `Fractal` behind `height_at` / `normal_at` / `sample` | discrete obstacles |
| `fitness::Objective` | four variants over `Metrics` | anything that reads `Metrics` |
| `fitness::Metrics` | a fixed struct of scalars, recorded per organism | more fields |
| the per-trial command | one heading | a general task description |
| `brain`'s input set | fixed proprioceptive inputs plus budgeted sensors | more sensor kinds |
| `genome::crossover` | slot-aligned uniform | morphological crossover |
| `brain` | one hidden layer, fixed size | recurrent, or evolved topology |
| `record` | JSON / JSON Lines | binary traces, object storage |
| `evolution::next_generation` | generational, tournament + elitism | steady-state, islands, novelty search |
| generation 0 | from the seed, or imported from any run's checkpoint via `--founders` | a designed body, or a library of champions |

None are behind traits or plugin registries. Enums and free functions are enough for one implementation each; a trait added when a second implementation exists will be a better trait.

The generation-0 seam is deliberately not the resume path. Resume refuses any change to the evolution digest, and the environment, fitness weights and seed are all in it. Carrying a population elsewhere is a new run whose founders happen to come from an old one. `from_founders` draws no randomness, so a run without founders is bit-identical to one from before the seam existed.

## Cloud readiness

Design only, nothing built. The pieces that matter are in place: headless, checkpoint and restart with a dynamics-digest guard, idempotent resume, atomic writes, append-only text tolerant of a truncated last line, pure evaluation, and `evo bench` reporting scaling efficiency and cost per million evaluations. No AWS, Kubernetes, Terraform or object storage; those are premature until the simulator is fast and measured.

# Invariants and Golden Tests

These are correctness contracts, not style. Every one of them exists because breaking it silently changes numbers that other people have recorded.

## The invariants

**1. Evaluation is a pure function of `(genome, config)`.** `sim::evaluate` reads no globals, no clock, no shared state. Never add ambient state or side effects to the evaluation path.

**2. Randomness is derived, never ambient.** Every stream comes from `rng::derive_seed`. Never draw from a shared generator whose position depends on execution order.

**3. Off is exact.** A feature disabled by setting its rate, probability or weight to zero must draw the identical random stream, keep the identical controller input count, and reproduce every earlier result bit for bit. Never "almost disable" something with a tiny non-zero value: that draws randomness and changes the controller layout. A new optional feature needs a test asserting it reproduces the pre-feature golden before it merges.

**4. `fitness::score` reads `Metrics` and nothing else.** It must never reach into the physics world. New objectives go through recorded metrics and `evo rescore`, not through the solver.

**No `std` transcendentals in `src/`.** `f32::sin`, `cos`, `ln`, `tanh` are not bitwise portable. Use the `crate::math` versions. Arithmetic and `sqrt` are IEEE-exact and used freely.

**A metric must measure what its name says.** When a strategy exploits a metric, repair the instrument, not the behaviour. Do not add a penalty term to paper over a dishonest measurement.

## Golden tests

`tests/golden.rs` holds committed numeric constants for a frozen configuration, `tests/golden.toml` (16 organisms, 4 generations, seed 20260905), compared on Linux, Windows and macOS in CI. Every other determinism test compares two runs inside the same process on the same binary, which cannot catch the simulator quietly producing *different* numbers than it used to after a refactor, on another platform, or under another compiler. These compare against committed constants instead, and are sensitive enough to catch a change in the seventh decimal place of a cosine coefficient.

The four tests:

- `the_frozen_configuration_still_describes_the_same_experiment`
- `one_organism_evaluates_to_its_recorded_bits`
- `four_generations_reproduce_their_recorded_bits`
- `the_golden_run_is_independent_of_thread_count`

**A changed constant means either a deliberate versioned change or a bug. Treat it as a bug until proven otherwise.** A deliberate change means: bump `ARTIFACT_FORMAT` in `src/record.rs`, update `CHANGELOG.md`, regenerate with `cargo run --release --example golden_probe`, and explain it. The constants have been re-baselined exactly once, at 0.3.0, for the split-impulse solver fix. Do not edit `golden.toml` to make a test pass. Never `#[ignore]` a failing test.

## Standing gates

These tests must not be deleted or weakened:

| Test | Where | What it guards |
|---|---|---|
| `a_dead_organism_does_not_travel` | `src/sim/tests.rs` | Motors off, an organism does not cover distance. The self-collision conveyor cannot return. |
| `travel_survives_refining_the_solver` | `tests/pipeline.rs` | Distance that exists only at a coarse solve is the integrator propelling the organism. |
| `self_collision_is_not_a_motor` | `src/physics/world/tests.rs` | Positional correction between overlapping parts adds no momentum. |
| `standing_still_does_not_beat_travelling` | `src/fitness.rs` | A `descent_penalty` cannot make immobility the best strategy under the shipped objectives. |

Related gates: `bobbing_on_the_spot_earns_no_climb` (the deadband), `falling_is_charged_where_walking_downhill_is_not` and `fall_penalty_does_not_reward_standing_still` (the fall term), `trial_count_does_not_change_the_metrics_when_the_trials_are_identical`, `rng::stream_is_stable`, `parallel_and_serial_evaluation_agree`.

The runtime equivalent of the first gate is `dead_organism_probe`; see [[Diagnostic Probes]].

## Test strategy

- **Unit tests** for the deterministic components: RNG stream stability, transcendental accuracy against `std`, genome invariants under thousands of mutations, phenotype construction, and physics behaviours stated as properties. A dropped box comes to rest; free fall matches the analytic solution; friction stops a slide and its absence does not; a weld holds; a hinge motor turns; a hinge limit stops it.
- **Integration tests** (`tests/pipeline.rs`) for claims that only exist end to end: fitness improves, the same seed gives the same answer on any thread count, a recorded champion re-simulates to identical fitness, a run directory is self-describing.
- **Golden values** for the reproducibility contract itself.
- **CLI tests** (`tests/cli.rs`) drive the real binary: which file a command decides to write, and whether it survives a run directory damaged by a kill.
- **`evo verify`** does the determinism check as a command against a real experiment config.
- **`reproduce_probe`** over `runs/` is the widest regression check available, because every run directory is a fixture.

## Recipes for adding things

**A `Metrics` field:** add to the struct in `src/sim.rs` → record it in `sim::evaluate` or trial aggregation → expose as an optional `FitnessCfg` term in `src/fitness.rs` defaulting to zero → bump `ARTIFACT_FORMAT` in `src/record.rs` with a fallback default for older artifacts → add the off-is-exact gate test.

**A config field:** add to the right section struct in `src/config/sections.rs` with `#[serde(default)]`. Include it in `config/fingerprint.rs` only if it affects dynamics; that function is the resume guard, and recording or display-only fields do not belong there. There is deliberately no escape hatch for a changed fingerprint.

**A new objective:** a new function over the already-recorded metric set in `src/fitness.rs`, never a new sensor into the physics world. Verify with `evo rescore` that it is sensible on an existing run before breeding under it.

**An optional feature:** gate every random draw and every controller input on the feature being on, add a test that the default config reproduces the golden constants, and fold the feature's fields into the fingerprint only when it is on.

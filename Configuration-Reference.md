# Configuration Reference

Every field of the experiment TOML, with its type, default and meaning, taken from `src/config/sections.rs`. `Real` is `f32`. Every section and field has a default; unknown fields are rejected. For what the knobs mean in practice see the [[Configuration Guide]].

## [experiment]

| Field | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | `"unnamed"` | Human-readable name; also names the run directory. |
| `seed` | u64 | `1` | Root seed. Every random stream derives from this plus a stable identity, never a clock. |
| `output_dir` | path | `"runs"` | Directory under which run directories are created. |

## [evolution]

| Field | Type | Default | Meaning |
|---|---|---|---|
| `population_size` | usize | `100` | Individuals per generation. |
| `generations` | u32 | `100` | Generations to run. The one dynamics-adjacent field resume lets you raise. |
| `elite_count` | usize | `2` | Top individuals copied unchanged. |
| `tournament_size` | usize | `4` | Larger means stronger selection pressure. |
| `crossover_rate` | Real | `0.7` | Probability an offspring comes from crossover rather than cloning. |
| `immigrant_rate` | Real | `0.02` | Fraction of each generation replaced by fresh random genomes. |

## [mutation]

Rates are per-gene probabilities unless noted, so their effect does not change as organisms grow.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `weight_rate` | Real | `0.08` | Per-weight mutation probability. |
| `weight_sigma` | Real | `0.25` | Weight perturbation standard deviation. |
| `weight_reset_rate` | Real | `0.05` | Chance a mutated weight is redrawn from scratch. |
| `size_rate` / `size_sigma` | Real | `0.05` / `0.05` | Per-part size mutation. |
| `attach_rate` / `attach_sigma` | Real | `0.05` / `0.15` | Attachment-point mutation. |
| `joint_limit_rate` / `joint_limit_sigma` | Real | `0.05` / `0.2` | Joint-limit mutation. |
| `joint_kind_rate` | Real | `0.02` | Chance a joint flips hinge/fixed. |
| `joint_axis_rate` | Real | `0.03` | Chance a joint axis is redrawn. |
| `motor_rate` / `motor_sigma` | Real | `0.05` / `0.15` | Motor-parameter mutation. |
| `add_part_rate` | Real | `0.06` | Per-genome chance of appending one part. |
| `remove_part_rate` | Real | `0.05` | Per-genome chance of deleting one leaf part. |
| `shape_rate` | Real | `0.04` | Per-part chance of redrawing shape. Only when `body.shapes` has more than one entry. |
| `caution_rate` / `caution_sigma` | Real | `0.08` / `0.12` | Caution-gene mutation. Only when `body.joint_endurance > 0`. |
| `pair_rate` | Real | `0.04` | Per-part chance of flipping mirrored-pair status or drive. Only when `body.pair_probability > 0`. |
| `repeat_rate` | Real | `0.03` | Per-part chance of redrawing segment count. Only when `body.max_repeat > 1`. |
| `sensor_rate` | Real | `0.03` | Per-part chance a sensor is added or removed. Only when `body.sensor_probability > 0`. |
| `sensor_dir_sigma` | Real | `0.15` | Perturbation of a sensor's direction. |

## [body]

| Field | Type | Default | Meaning |
|---|---|---|---|
| `min_parts` / `max_parts` | usize | `2` / `6` | Parts per body. `max_parts` also fixes the controller width. |
| `min_half_extent` / `max_half_extent` | Real | `0.08` / `0.35` | Part half-extents, metres. |
| `density` | Real | `250.0` | kg/m³, deliberately far below water so torques stay plausible. |
| `min_joint_limit` / `max_joint_limit` | Real | `0.3` / `1.4` | Symmetric hinge limits, radians. |
| `max_motor_speed` | Real | `6.0` | Motor speed ceiling. |
| `max_motor_torque` | Real | `120.0` | Motor torque ceiling. |
| `hinge_probability` | Real | `0.85` | Chance a new joint is a hinge rather than fixed. |
| `shapes` | list | `["box"]` | Primitives parts may be carved from: `box`, `taper`, `sphere`, `capsule`, `cylinder`. A single entry spends no randomness. |
| `taper_top_scale` | Real | `0.45` | Taper far-end cross-section as a fraction of its base. Fixed, not evolved. |
| `joint_endurance` | Real | `0.0` | Radians of undelivered rotation a saturated joint survives before failing. `0` disables wear. |
| `min_drive` | Real | `0.2` | Floor on how far the caution gene may throttle motor demand. |
| `muscle_stress` | Real | `0.0` | Torque ceiling scales as `stress * area^1.5`. `0` leaves `motor_torque` a free gene. |
| `tendon_frequency` | Real | `0.0` | Natural frequency of every hinge's passive spring, rad/s. `0` is purely servo-driven. |
| `tendon_damping` | Real | `0.5` | Damping ratio of that spring. |
| `pair_probability` | Real | `0.0` | Chance a new part is a mirrored pair. `0` disables bilateral symmetry. |
| `max_repeat` | u8 | `1` | Longest chain of repeated segments. `1` disables segmentation. |
| `sensor_probability` | Real | `0.0` | Chance a newly drawn part carries a range sensor. `0` disables sensing exactly. |

## [brain]

| Field | Type | Default | Meaning |
|---|---|---|---|
| `hidden` | usize | `10` | Hidden units in the controller. |
| `init_sigma` | Real | `0.8` | Standard deviation for drawing fresh weights. |
| `weight_limit` | Real | `8.0` | Weights are clamped to ±this. |

The controller layout is sized from `max_parts`, `hidden`, whether joints can break, whether `steer` is on, and the sensor channel count. That is why those fields are part of the import guard for `--founders`.

## [simulation]

| Field | Type | Default | Meaning |
|---|---|---|---|
| `timestep` | Real | `1/120` | Physics step, seconds. |
| `duration` | Real | `8.0` | Measured simulation time per evaluation, seconds. |
| `control_hz` | Real | `20.0` | Controller update rate, decoupled from the physics rate. |
| `solver_iterations` | u32 | `10` | Constraint solver iterations. |
| `settle_time` | Real | `0.5` | Drop-and-settle window before measurement; the controller is held off. |
| `baumgarte` | Real | `0.05` | Fraction of positional error corrected per step. Low on purpose; see [[Results]]. |
| `slop` | Real | `0.002` | Penetration tolerated before correction. |
| `max_correction_speed` | Real | `2.0` | Ceiling on correction-injected velocity. |
| `max_linear_speed` | Real | `60.0` | Hard linear velocity clamp, m/s. |
| `max_angular_speed` | Real | `40.0` | Hard angular velocity clamp, rad/s. |
| `trials` | usize | `1` | Evaluations per organism. |
| `start_jitter` | Real | `0.0` | How much the start pose varies between trials, 0 to 1. |
| `aggregate` | enum | `"mean"` | How trials combine: `mean` or `worst`. |
| `steer` | bool | `false` | Each trial commands a heading, given as a controller input and scored by `objective = "heading"`. |
| `steer_spread` | Real | `1.0` | Widest angle, radians, a heading may stray from +X. |

## [environment]

| Field | Type | Default | Meaning |
|---|---|---|---|
| `terrain` | enum | `"flat"` | `flat`, `rough` or `fractal`. |
| `self_collision` | bool | `false` | Whether an organism's own parts collide. |
| `gravity` | Real | `9.81` | m/s². |
| `friction` | Real | `0.8` | Contact friction. |
| `restitution` | Real | `0.0` | Contact bounciness. |
| `linear_damping` / `angular_damping` | Real | `0.02` / `0.05` | Global damping. |
| `terrain_amplitude` | Real | `0.06` | Relief scale, metres. Non-flat only. |
| `terrain_wavelength` | Real | `1.5` | Distance between crests; for fractal, the largest feature. |
| `terrain_seed` | u64 | `0` | `0` derives the landscape from `experiment.seed`. Fractal only. |
| `terrain_octaves` | u32 | `4` | Octaves summed, 1 to 8. |
| `terrain_lacunarity` | Real | `2.0` | Frequency step between octaves. |
| `terrain_gain` | Real | `0.5` | Amplitude step between octaves. |
| `terrain_warp` | Real | `0.3` | Domain warp strength in wavelengths. `0` is plain fBm. |
| `terrain_detail_amplitude` | Real | `0.0` | Amplitude of a finer noise band. `0` leaves the field as before. |
| `terrain_detail_wavelength` | Real | `3.0` | Wavelength of that band. |
| `terrain_detail_octaves` | u32 | `4` | Octaves in the detail band. |
| `terrain_modulation` | Real | `0.0` | How strongly a slow field varies detail amplitude, 0 to 1. |
| `terrain_modulation_wavelength` | Real | `35.0` | Size of calm and savage regions. |
| `terrain_step` | Real | `0.0` | Terrace height. `0` is smooth. The only thing here that makes sheer faces. |
| `terrain_riser` | Real | `0.12` | Fraction of a terrace spent climbing. |
| `terrain_terrace_mask` | bool | `false` | Terrace only where modulation says the ground is savage. |
| `terrain_per_trial` | bool | `true` | Slide and turn the landscape each trial so no hill is memorised. |

## [fitness]

| Field | Type | Default | Meaning |
|---|---|---|---|
| `objective` | enum | `"distance"` | `distance`, `distance_x`, `speed` or `heading`. |
| `energy_penalty` | Real | `0.0` | Per unit of actuation impulse. |
| `upright_bonus` | Real | `0.0` | Per second the root block is upright. |
| `air_bonus` | Real | `0.0` | Per second with no attached part touching the ground. |
| `height_bonus` | Real | `0.0` | Per metre the centre of mass rises above its start. |
| `climb_bonus` | Real | `0.0` | Per metre ended above where it settled. |
| `descent_penalty` | Real | `0.0` | Per metre ended below where it settled. |
| `cumulative_climb_bonus` | Real | `0.0` | Per metre of total, hysteresis-filtered, ascent. |
| `cumulative_descent_penalty` | Real | `0.0` | Per metre of total descent. |
| `climb_deadband` | Real | `0.05` | Metres the centre of mass must move before a climb or descent registers. Affects recorded metrics whether scored or not. |
| `fall_penalty` | Real | `0.0` | Per metre lost while out of ground contact. |

## [sensor]

Experiment constants, not genes. `rays` fixes the controller input width.

| Field | Type | Default | Meaning |
|---|---|---|---|
| `range` | Real | `4.0` | Ray reach, metres. |
| `rays` | usize | `3` | Rays per sensor, 1 to 8. |
| `spread` | Real | `0.35` | Angular spread between adjacent rays, radians. |

## [recording]

| Field | Type | Default | Meaning |
|---|---|---|---|
| `top_n` | usize | `1` | Champions recorded per recorded generation. |
| `random_samples` | usize | `0` | Additional uniformly sampled organisms recorded. |
| `record_hz` | Real | `30.0` | Trajectory sample rate. |
| `every_generations` | u32 | `10` | Record every Nth generation. |
| `store_genomes` | bool | `true` | Store recorded genomes, enabling `evo replay`. |

## [checkpoint]

| Field | Type | Default | Meaning |
|---|---|---|---|
| `every_generations` | u32 | `25` | Full-population checkpoint every N generations. `0` disables. |
| `on_finish` | bool | `true` | Also checkpoint when the run finishes. |

## The resume guard: what is in the fingerprint

`src/config/fingerprint.rs` produces two digests from a canonical field-by-field byte stream, never from pretty-printed TOML. The full digest goes in the manifest. The **evolution digest** gates resume and excludes only bookkeeping: `experiment.name`, `experiment.output_dir`, `evolution.generations`, and the whole `[recording]` and `[checkpoint]` sections.

Fields of optional features are hashed only when the feature is on, so an experiment that predates a feature keeps the digest it always had:

| Folded in when | Fields |
|---|---|
| `muscle_stress > 0` | `muscle_stress` |
| `pair_probability > 0` or `max_repeat > 1` | those two, `pair_rate`, `repeat_rate` |
| `tendon_frequency > 0` | `tendon_frequency`, `tendon_damping` |
| `joint_endurance > 0` | `joint_endurance`, `min_drive`, `caution_rate`, `caution_sigma` |
| more than one shape, or one that is not `box` | each shape, `taper_top_scale`, `shape_rate` |
| `trials > 1` or `start_jitter > 0` | `trials`, `start_jitter`, `aggregate` |
| `steer` | `steer_spread` |
| terrain `rough` or `fractal` | `terrain_amplitude`, `terrain_wavelength` |
| terrain `fractal` | `terrain_seed`, octaves, lacunarity, gain, warp, `terrain_per_trial`; detail, modulation and terrace fields each when their own amplitude is non-zero |
| `self_collision` | a tag only |
| `sensor_probability > 0` | `sensor_probability`, all of `[sensor]`, `sensor_rate`, `sensor_dir_sigma` |
| `air_bonus` or `height_bonus` non-zero | both |
| any elevation term non-zero | all five plus `climb_deadband` |

Always hashed: the seed, the rest of `[evolution]`, `[brain]`, the core of `[simulation]`, gravity, friction, restitution, damping, `terrain`, the core of `[body]` and `[mutation]`, `objective`, `energy_penalty`, `upright_bonus`.

A new config field goes in the fingerprint only if it affects dynamics. Recording and display-only fields do not belong there.

## Validation

`Config::validate` refuses, among other things:

- rates and probabilities outside `[0, 1]`; negative sigmas; `elite_count >= population_size`; `tournament_size < 1`
- `min_parts > max_parts`, `max_parts > 255`, half-extents or joint limits out of order, `max_joint_limit >= π/2`
- `terrain_octaves` or `terrain_detail_octaves` outside 1 to 8; `terrain_lacunarity < 1`; `terrain_gain` outside `[0, 1]`
- **terrace walls too thin**: with `terrain_step > 0`, the riser width must exceed four integration steps at 3 m/s, or the solver meets a wall as one huge penetration. The message says which of `terrain_riser`, `terrain_step`, `terrain_amplitude` or `timestep` to move.
- `tendon_frequency * timestep > 0.5`, beyond which the explicit spring is unstable
- a negative `descent_penalty`, `cumulative_descent_penalty` or `fall_penalty`, which would pay an organism to fall
- **a cumulative elevation term with `climb_deadband = 0`**, since without a band bobbing on the spot accumulates ascent
- with sensing on: `rays` outside 1 to 8, `range <= 0`, `spread < 0`

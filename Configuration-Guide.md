# Configuration Guide

An experiment is one TOML file. Every section and field has a default, so a minimal file is legal, but unknown fields are rejected. This page explains the knobs in prose; the [[Configuration Reference]] has every field, type and default. The canonical source is `src/config/sections.rs`.

**The load-bearing rule: off is exact.** A feature disabled by setting its rate, probability or weight to zero must not consume any randomness, must not change the controller's input count, and must not alter any other experiment's output. Enabling a feature on an existing config is a new experiment, not an extension of the old one.

## Objectives

```toml
[fitness]
objective = "distance"     # horizontal distance in any direction
# objective = "distance_x" # signed displacement along +X
# objective = "speed"      # mean horizontal speed over the measured window
# objective = "heading"    # displacement along the commanded direction; needs simulation.steer
```

Fitness reads recorded `Metrics` and nothing else, which is why a finished run can be re-scored under weights that did not exist when it ran. See `evo rescore` in the [[Command Line Reference]].

## Part shapes

Each part is carved from the box its `half_extents` describe, as one of five primitives. The gene is only the kind; dimensions always come from the box.

| `shape` | What it is | Ground contact |
|---|---|---|
| `box` | fills the box | 8 corners |
| `taper` | rectangular frustum along the longest axis: a wedge, a foot, a claw | 8 corners |
| `sphere` | inscribed sphere | 1 point |
| `capsule` | inscribed capsule along the longest axis | 2 points |
| `cylinder` | inscribed cylinder along the longest axis | 3 points per rim |

```toml
[body]
shapes = ["box", "taper", "sphere", "capsule", "cylinder"]
taper_top_scale = 0.45   # a taper's far end, as a fraction of its base

[mutation]
shape_rate = 0.04        # per part, per generation
```

The default is `shapes = ["box"]`. A single-entry roster spends no randomness choosing.

## Toward animals

Animals are not the product of being scored on looking like animals. They fall out of several pressures at once, each a lever here and none a fitness term that mentions a leg. All are off by default.

**Bilateral symmetry and segmentation.** A part can be `paired`, appearing twice as mirror images and sharing one controller slot, so two legs are driven by one leg controller. `antiphase` chooses whether the halves alternate (a walk) or move together (a bound). A part can also `repeat` into a chain of segments.

```toml
[body]
pair_probability = 0.45   # 0 disables bilateral symmetry entirely
max_repeat = 3            # 1 disables segmentation
```

**Muscle-limited torque.** `muscle_stress` caps a joint's torque at what its own girth could host, scaling as `stress * area^1.5`. Without it `motor_torque` is a free gene.

```toml
[body]
muscle_stress = 12000.0   # 0 leaves motor_torque a free gene
```

**Tendons.** A passive spring on every hinge, expressed as a natural frequency so it means the same on a thigh and a toe.

```toml
[body]
tendon_frequency = 6.0    # rad/s; 0 for no tendon
tendon_damping = 0.5      # damping ratio
```

**Self-collision.** Parts stop passing through each other, so limbs are outside the torso rather than inside it. Parts are approximated by capsules; jointed pairs are exempt. It is the single largest per-evaluation cost in the codebase.

```toml
[environment]
self_collision = true
```

**Repeated trials and commanded headings.** Repeating each evaluation from varied starts means a single well-timed lunge no longer scores like a gait. A commanded heading, given to the controller as an input and scored along, means an organism has to be steerable.

```toml
[simulation]
trials = 3                # 1 is a single trial
start_jitter = 0.5        # how much the start pose varies
aggregate = "mean"        # or "worst": no bad day at all
steer = true              # each trial commands a direction
steer_spread = 0.9        # radians either side of +X

[fitness]
objective = "heading"
```

`experiments/animals.toml` turns all of it on at once. It is roughly an order of magnitude slower than `directed-walkers` and does not yet produce quadrupeds.

## Ground

**Flat** is the default.

**Rough** is two octaves of a sine field: no seed, one feature scale, the same ripple for every organism in every trial.

```toml
[environment]
terrain = "rough"
terrain_amplitude = 0.05
terrain_wavelength = 1.6
```

**Fractal** is four bands of seeded gradient noise behind one analytic height function, so contacts get the slope's exact normal and there is no mesh.

| Band | What it does |
|---|---|
| landscape | hills, tens of metres across and metres deep |
| detail | ground texture at the scale of an organism's own body |
| modulation | a slow field saying where the ground is calm and where it is savage |
| terracing | quantises height to steps, turning hillside into plateau and cliff |

```toml
[environment]
terrain = "fractal"
terrain_seed = 0                     # 0 derives it from experiment.seed
terrain_amplitude = 3.0
terrain_wavelength = 25.0
terrain_octaves = 5
terrain_warp = 0.6
terrain_detail_amplitude = 0.35
terrain_detail_wavelength = 3.0
terrain_modulation = 0.9
terrain_modulation_wavelength = 35.0
terrain_step = 0.8                   # terrace height: the cliffs
terrain_riser = 0.12                 # fraction of a terrace spent climbing
terrain_terrace_mask = true          # cliffs only where it is savage
terrain_per_trial = true             # move the landscape between trials
```

Terracing is what makes a sheer face; the riser is steeper than the underlying slope by `1 / terrain_riser`. Its floor is physics: a wall thinner than a few integration steps is a tunnelling bug, not a cliff, so `Config::validate` measures the walls a config would produce and refuses ones too thin. On the shipped settings `terrain_probe` reports 6.3 m of relief, median slope 8°, 93% of the plane walkable, and only 1 straight 20 m crossing in 400 that avoids a wall.

## Rewarding a jump

```toml
[fitness]
objective = "distance_x"
air_bonus = 3.0        # per second with every attached part clear of the ground
height_bonus = 8.0     # per metre the centre of mass rises above its start
```

Neither works alone: hang time rewards a long low skim, height rewards rearing up. Together, with distance as the base, they ask for locomotion that leaves the ground. "Clear" means a real margin of two centimetres, `AIRBORNE_CLEARANCE`, because a contact only exists once a point is below the terrain and evolution once spent forty generations producing organisms "airborne" a millimetre up.

## Joints that wear out

With `body.joint_endurance` set, exceeding a joint's `motor_torque` costs something: while a motor is saturated the joint loses health equal to the rotation it fell short by, and at zero health it fails and everything below it falls away. Detached parts keep tumbling but stop counting toward the centre of mass fitness measures, so losing a limb costs its usefulness and nothing else.

The organism gets both halves of the trade-off: each slot gains a controller input carrying that joint's remaining health, and a heritable `caution` gene in `[0, 1]` throttles how hard every motor is driven. `Metrics` gains `joints_lost`.

```toml
[body]
joint_endurance = 25.0   # radians of undelivered rotation a joint survives; 0 = off
min_drive = 0.2          # however cautious it gets, it can still move this hard

[mutation]
caution_rate = 0.08
caution_sigma = 0.12
```

`joint_endurance = 25.0` is aggressive; raise it for a gentler world. The default of 0 is exact: no caution gene is drawn and the controller keeps its input count.

## Sensing the ground

A sensor is carried by a part, not bolted to one. The part has mass, hangs off a joint, and is aimed by whatever drives that joint, so perception is paid for in weight and actuation like any limb. The rule that governs it: **anything an organism knows about the world outside its own body must arrive through a sensor with a position and an orientation on that body.**

The first kind is a lidar-like range sense: a fan of rays cast against the terrain, each returning `1 - distance / range`.

```toml
[body]
sensor_probability = 0.35   # chance a part carries one; 0 disables sensing exactly

[sensor]
range = 4.0     # how far a ray reaches
rays = 3        # readings per sensor, fanned about the aim
spread = 0.35   # angular spread between adjacent rays

[mutation]
sensor_rate = 0.04
sensor_dir_sigma = 0.15
```

One ray already separates climbing from falling; telling a gentle slope from a wall needs two. The sensor classifies nothing. Rays march at a fixed 100 mm stride refined by bisection, chosen against the 152 mm terrace risers the fractal field produces. Sensing costs about 23% of throughput at three rays, and the 300-generation comparison in [[Results]] found one ray beats three because the extra weights cost more than the information is worth.

## Scoring elevation

Four terms score what an organism did with its height, all defaulting to zero.

```toml
[fitness]
climb_bonus = 10.0                # per metre ended above the settled start
descent_penalty = 4.0             # per metre ended below it
cumulative_climb_bonus = 0.0      # per metre of total ascent
cumulative_descent_penalty = 0.0  # per metre of total descent
climb_deadband = 0.05             # metres of movement before either registers
fall_penalty = 8.0                # per metre lost while out of contact with the ground
```

The first pair is **net**, clamped per trial and then averaged, and cannot be farmed. The cumulative pair pays per unit of vertical movement, which invites bobbing on the spot; `climb_deadband` is a hysteresis band, and `Config::validate` refuses a cumulative term with no band.

`fall_penalty` charges only for height given away while no attached part touches the ground: the part of a descent the organism did not choose. Walking down a slope keeps contact and costs nothing. It exists because `descent_penalty` on its own makes standing still the safest strategy, which a 150-generation run confirmed.

**Calibrate weights against what is reachable.** Across 300 generations of the shipped fractal experiment, not one organism ended higher than it started, so `climb_bonus` changes no ranking there at any value. `evo rescore` shows the distribution on a finished run in seconds.

## Evolution and recording

```toml
[evolution]
population_size = 100
generations = 100
elite_count = 2          # copied unchanged
tournament_size = 4      # larger = stronger selection
crossover_rate = 0.7
immigrant_rate = 0.02    # fresh random genomes per generation; 0.12 kept a sensing run from converging

[recording]
top_n = 1                # champions recorded per recorded generation
random_samples = 0       # plus this many uniformly chosen
record_hz = 30.0
every_generations = 10   # 1 records every generation, which the viewer flipbook wants
store_genomes = true

[checkpoint]
every_generations = 25
on_finish = true
```

## Re-scoring and moving populations

`evo rescore` re-weights a finished run without re-simulating. `evo evaluate --founders` and `evo run --founders` score or carry a population into a configuration it did not evolve under. Both are described in [[Moving Populations Between Environments]].

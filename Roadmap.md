# Roadmap

A direction, not a schedule. Each phase names a seam that already exists in the code and says what has to change at it. The full text with the reasoning is [ROADMAP.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/docs/ROADMAP.md).

```text
evolved locomotion  ->  richer evaluation  ->  varied environments and tasks
                                                          |
                                                          v
   bodies, controllers and environments together  <-  sensors
```

The only thing that changes across this roadmap is **what an organism is scored on, and what it can perceive while doing it.** Distance was criterion number one because it is the simplest thing that distinguishes a body that does something from one that does nothing, not because distance is what the project is about.

**This roadmap contains no work whose purpose is to prevent unexpected behaviour.** Three strategies currently in the repository, none a problem: flat ground evolves small vibrating machines; sine ground evolves slightly larger bodies with less vibration; the terraced fractal evolves large bodies, some of which move just far enough to fall off something. If we want controlled descent rather than a well-aimed fall, the objective has to be able to tell them apart. That is Phase 2, not a penalty term.

## Phase 0: where we are

**Complete.** Evolved locomotion works end to end and is reproducible bit for bit. Everything listed on [[Home]] under "implemented today" is Phase 0, including elevation metrics, the range sensor, `evo rescore`, and populations moving between environments.

Carried forward: the terrain A/B has been run to 300 generations on one seed and its ordering is established, but replication across seeds is still wanted. Discrete obstacles were deferred and remain the only proposed feature producing a discontinuity taller than a wheel's radius.

## Phase 1: evaluation as a first-class concept

The seam is `steer`. A trial draws a commanded heading, hands it to the controller, and scores displacement along it. That is the general shape of a task: a per-trial parameter of the world, an input the organism can act on, and a metric that says how well it did. The boundary that must survive: `fitness::score` reads `Metrics` and nothing else.

Done:
- `Metrics` widened with `net_gain`, `net_loss`, `climb`, `descent`, `fall_distance`, read by five fitness terms.
- `evo rescore`: re-weight a finished run without re-simulating.

Open:
- **Name the task.** Record what a trial asked for in the trace and in `organisms.jsonl`, so a result is self-describing.
- **Multiple tasks per experiment, sequentially.** Different trials pose different tasks; still one scalar per organism.
- **Distance to a target** in `Metrics`, for when beacons exist.

Exit test: a task can be added without touching the physics, the genome, or the breeding loop.

## Phase 2: environments and tasks

- **Uphill and downhill.** The cheapest new tasks: the fractal landscape already has 5–6 m of relief. Posing it properly means placing the organism deliberately relative to the local gradient. Downhill is included on purpose: an organism that can only fall and one that descends under control both score on distance, and the point is to build the measurement that separates them.
- **Beacons.** A target position; the metric is closest approach or whether it was touched. **A beacon needs a sensor that can detect it** and should wait for one rather than being handed to the controller as a free input. A beacon is made detectable by being tall, so visibility is a physical fact about where the organism stands. Beacons need no collision.
- **Multiple beacons.** The first task where an organism must do something, finish, and then do something different.
- **Discrete obstacles.** A height field is single-valued and smooth. Seeded static bodies are the only proposal that produces a step taller than a wheel's radius. Most machinery exists; the care is keeping obstacles out of everything that assumes a body belongs to the organism.
- **Scheduling difficulty within a run.** Ramping terrain sharpness so a gait is established before the cheap fall-off-something answer becomes available. Proposed in `CURRICULUM_PLAN.md`; see [[Lab Notes]].

Standing gates for this phase: the corpse gate (motors off, under 2 m in eight seconds), the energy gate (peak mechanical energy under 1.1× start), and the crossability gate (at least 85% of the plane under 40°).

## Phase 3: sensors

**Anything an organism knows about the world outside its own body must arrive through a sensor that has a position and an orientation on that body.** An organism given the answer directly is executing a policy over a coordinate something else computed, and its fitness curve looks exactly like one that found it.

Two rules of thumb: if it changes as the organism moves, it is perception and needs an organ. If it is fixed for the whole trial, it is an instruction and may be given, as the commanded heading is.

An audit of the existing inputs: bias and clocks are a pacemaker; orientation is vestibular; joint angle, contact and health are proprioception; the command is an instruction; world-frame velocity is arguable; and **`HEIGHT`, absolute altitude, fails the rule.** It is left as is for now because changing it moves every golden constant, so it is a versioned decision rather than a tidy-up.

The constraint that shapes all of it: input count sets the weight-vector length, so sensors need a per-experiment budget, and an experiment that declares no sensors must draw the identical random stream it drew before sensors existed.

Done:
- **Lidar-like range sensor**, a fan of rays from a mounted part against the analytic terrain. `sensor_probability = 0` is exact. `sensing-climbers.toml` ships the best settings found.

Open:
- **Beacon signature channel** on the range ray, so one organ perceives both ground and target.
- **Recording sensor readings** in replays, so what a sensing organism perceived can be verified.
- **The `HEIGHT` audit.** Replace with clearance above the ground beneath, or delete and let a sensor supply it.
- **Camera-like** and **hearing-like** senses, deferred until a task needs them.

Cost discipline: a sensor is per-step work in the innermost loop. Each kind gets measured against the throughput it displaces.

## Phase 4: everything under selection together

What happens when body, controller and sensing are all under selection at once. Deliberately sketched rather than specified; the evidence that decides it has not been gathered.

## Not on the roadmap

No AWS, Kubernetes, Terraform or object storage until the simulator is fast and measured. No GPU path. No rendering inside the simulator. Evolved network topology breaks the uniform weight vector that makes crossover trivial and needs a different alignment scheme first.

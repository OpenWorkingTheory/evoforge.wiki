# Results

Findings from actual runs. All figures come from the experiments and probes named; rerun them before trusting specific numbers. Everything here comes from one seed, `20260906`, unless stated. The full account with every table is [RESULTS.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/docs/RESULTS.md).

## Unexpected behaviour is the point

An organism that discovers an unanticipated way to score well while staying inside the rules has done what it was asked. That is a result, not a defect. A simulation fault demands a bug fix and a standing test; a measurement fault demands repairing the instrument; a strategy demands nothing, and if we wanted something else we should have asked a different question. See [[Diagnostic Probes]] for the tools that make the distinction decidable.

## Terrain A/B: what each ground selects for

Three arms of `animals.toml`, identical but for `[environment]`, 300 generations of 100. Readings at generation 29 / 99 / 299:

| arm | best | median | mean parts | distinct structures |
|---|---|---|---|---|
| flat | 9.18 / 12.45 / 12.75 | 8.94 / 11.62 / 10.80 | 2.12 / 4.09 / 4.12 | 21 / 40 / 54 |
| rough | 7.53 / 8.92 / 9.20 | 4.98 / 7.42 / 7.35 | 3.14 / 2.97 / 3.06 | 46 / 35 / 34 |
| fractal | 3.97 / 6.71 / 7.53 | 2.53 / 3.84 / 3.53 | 7.82 / 7.92 / 7.85 | 97 / 90 / 86 |

- **Scores fall monotonically with difficulty** at every depth. On the pre-0.3.0 solver the fractal run scored more than twice the sine field's, which was the bug.
- **All three plateau, not at the same time.** Flat and rough are finished by about generation 150; fractal keeps improving until about 210. Harder ground buys a longer runway, not an open-ended one. No arm gains more than +0.03 after generation 250.
- **Flat selects small vibrating machines, at first.** Two parts, buzzing, for forty generations; then body size climbs back in discrete steps while fitness keeps rising. That is a selective sweep, not a collapse, and the earlier "flat collapses to small bodies" reading was an artefact of stopping at 30.
- **Rough selects visibly less vibration.** A 13 cm ripple is enough.
- **Fractal selects large bodies**, near the eight-part maximum, immediately and permanently. At generation 20 about half the recorded organisms move just enough to fall off a nearby drop and stop. That strategy dissolves on its own by generation 120.
- **The corpse gate passes on every arm** at 30, 100 and 300 generations (motors off, under 2 m in eight seconds), against 97% of a champion's travel being free before the split-impulse fix.
- **Part count is not free drift.** `drift_probe` shows going from four parts to eight buys 0.07 m of free ride on fractal against a spread of about 1.5 m that selection is working on.
- **Cost.** At equal body size the terrain alone costs 5.6× from flat to fractal. Bigger bodies cost more to simulate, so the arms differed 11× in wall clock end to end.

## A long run on the fractal field

| | gen 29 | gen 149 | gen 299 |
|---|---|---|---|
| best fitness | 3.97 | 7.24 | 7.53 |
| median travel, recorded organisms | 1.31 m | 6.58 m | 7.22 m |
| fall-and-stop share of recorded | 3 of 7 | 0–1 of 7 | 0 of 7 |
| corpse gate | 22% | 13% | 13% |

The crude fall-and-stop strategy dissolved without intervention. A subtler bias entrenched instead: by generation 149 every organism ends lower than it started, and fitness correlates with elevation change at −0.60, deepening to −0.75 by generation 299, ninety generations after best fitness stopped moving. Distance on sloped ground pays for descent. That is a specification finding, which the elevation terms exist to address.

## 300 generations with a sensor

Three arms on fractal terrain with `climb_bonus = 10`, `descent_penalty = 8`:

| arm | controller weights | median travel | best travel | distinct structures |
|---|---|---|---|---|
| blind | 632 | 1.63 m | 2.90 m | 49 |
| 1 ray | 728 | 3.47 m | 3.59 m | 19 |
| 1 ray, `immigrant_rate` 0.12 | 728 | **3.87 m** | **4.04 m** | 26 |

- **Sensing pays, but only if it is cheap.** An earlier three-ray arm cost 46% more weights than blind and lost on every measure. One ray costs 15% more and doubles median travel. The search space was the problem, not the information.
- **Premature convergence was the binding constraint.** The 1-ray arm gained nothing in 250 generations with 12 distinct structures left. Raising `immigrant_rate` from 0.02 to 0.12 kept 26–34 distinct and was still improving at 300. Both are now the shipped settings in `sensing-climbers.toml`.
- **Read behaviour, not fitness.** Under the weights as run, the blind arm scores highest because its champion gained 0.22 m of elevation. `evo rescore` under pure travel puts the sensing arms first.

## Calibrate weights to what is reachable

`climb_bonus = 10` was set so half a metre of climb would be worth a whole run. In 300 generations no organism climbed half a metre; the best managed 0.22 m. The weight was an order of magnitude above what was achievable and turned noise in elevation into the dominant term. `evo rescore` on a finished run shows the reachable distribution in seconds.

## The standing-still hazard and `fall_penalty`

Any `descent_penalty` has a side effect: an organism that never moves loses no elevation. At `descent_penalty = 8` over 150 generations a population converged on travelling a median of 0.20 m against 1.57 m under gentler scoring. `standing_still_does_not_beat_travelling` is the standing gate. `fall_penalty` charges only for height lost while out of ground contact, so "do not fall" is expressible without "do not go downhill".

## Positional correction and the low Baumgarte default

`simulation.baumgarte` defaults to 0.05. Correction is applied at the contact point, offset from the centre of mass, so it induces rotation, and an organism that penetrates the ground rhythmically converts it into travel. At 0.2, evolved champions covered 2.72 m of which refining the solver from 12 to 96 iterations removed 94%. At 0.05 they cover 0.36 m and refinement removes almost nothing. Lowering `baumgarte` costs 1.08×; 96 iterations costs 2.8×. Old runs carry their own `baumgarte` in `config.toml` and still resume, but their distances are upper bounds.

## Cross-environment transfer

Median fitness by population and ground, every cell a fresh `evo evaluate`:

| evolved on | in flat | in fractal | in rough |
|---|---|---|---|
| naive founders | 1.07 | 0.80 | — |
| flat | **11.80** | 3.32 | 1.49 |
| fractal | 4.86 | **3.73** | 4.69 |

Averaged over five checkpoints from generation 100 to 200, home advantage is 1.80× on flat and 1.57× on fractal, nearly symmetric. What holds is the fragility of the flat population and the breadth of the fractal one. One generation of pure crossover between the two yields outbreeding depression to the flat level even though most hybrids inherit a fractal body: the controller breaks. Whether hybrid genes persist depends on how populations meet: thrown together, flat ancestry is extinct by generation 5; passed through controlled crossover first, mixed lineages are 98% of every generation from 10 on and finish with the highest median and best. A population carried flat → fractal → rough → flat kept its four-part body throughout and came home scoring above where it left. Full account in [[Tutorials]].

## Proving a large refactor changed nothing

The golden tests cover sixty-four evaluations on flat ground and would not notice a terrain band quietly dropped in a 3,000-line file. The check that does: build the commit before the refactor on the same compiler, run identical configs through both binaries, diff the artefacts. Across roughly 6,600 organisms on three arms the only field that differed was `experiment_id`, which embeds the timestamp.

The general lesson: every recorded run is a fixture. `reproduce_probe` over the whole archive, 34 runs and 3,737 genomes, takes 79 seconds and splits cleanly on the version that recorded each run: every 0.3.0 run reproduces exactly, every earlier run differs downwards, which is the record of a bug that was fixed.

## Replication on new seeds

The three arms rerun at 300 generations on seed 20260919, plus flat on seed 20260920, with the landscape pinned so only founders and trials moved. Best / median at generation 299, reference seed in parentheses:

| arm | best | median | mean parts |
|---|---|---|---|
| flat, 20260919 | 6.48 (12.75) | 1.95 (10.80) | 5.98 (4.12) |
| flat, 20260920 | 9.83 | 5.87 | 3.94 |
| rough, 20260919 | 10.40 (9.20) | 5.66 (7.35) | 5.97 (3.06) |
| fractal, 20260919 | 4.09 (7.53) | 2.44 (3.53) | 7.02 (7.85) |

- **The flat arm on seed 20260919 never learned to walk**: median travel 0.48 m, eight-part bodies, no sweep. Not a ceiling: the rough population of the same seed scores 9.0 on flat, and the reference flat population scores 9.3 under this seed's trials. A search failure from these founders. Three seeds on the same plane read 12.75, 9.83, 6.48.
- **Rough beats flat** on seed 20260919, so "scores fall with difficulty" is not general. Fractal lowest and improving longest holds on both seeds.
- **The fractal downhill bias inverted**: fitness correlates with elevation change at +0.82 here against −0.75 on the reference. That bias belonged to one lineage, not the ground.
- **What held**: the corpse gate on every arm, fractal bodies larger than rough, the fractal population scoring better abroad than at home, the flat population keeping about a quarter of its score on fractal.

## Caveats

Everything in the sections above comes from seed 20260906. The replication shows magnitudes differing by a factor of two between seeds and one ordering inverting. Treat the corpse gate and the transfer shape as established, every number as one sample, and replicate across three seeds before calling anything a result.

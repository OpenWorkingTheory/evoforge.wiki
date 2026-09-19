# Run Directories

`evo run` writes a self-describing directory under `runs/` (gitignored), named `<experiment-name>-<unix-seconds>` and claimed atomically with `-1`, `-2` suffixes if needed.

```text
runs/first-walkers-1788654317/
  manifest.json        experiment id, seed, version, config digest
  config.toml          the fully resolved configuration
  stats.csv            per-generation statistics, ready to plot
  organisms.jsonl      every organism: id, generation, parents, fitness, metrics
  genomes.jsonl        genomes of recorded organisms
  founders.jsonl       only for runs founded with --founders: where each founder came from
  checkpoints/         full-population snapshots for resume
  replays/             recorded trajectories
```

## The files

**`config.toml`** is the resolved configuration with every defaulted field written explicitly, so a run stays reproducible even after the defaults change. Because evaluation is a pure function of genome and config, this file plus `genomes.jsonl` makes the directory a regression fixture: re-evaluating its genomes must reproduce the recorded numbers bit for bit.

**`stats.csv`** has one row per generation with these columns:

```text
generation, population, best, mean, median, worst, best_id, unique_structures,
mean_parts, diverged, eval_seconds, organisms_per_second, elapsed_seconds
```

Timing columns are the only non-deterministic ones.

**`organisms.jsonl`** holds one record per organism per generation: id, generation, two parent ids, fitness and the full `Metrics`. Lineage is not a separate file; it is reconstructed from the `parents` field, and across run boundaries from `founders.jsonl`. This file grows with population × generations. At 100 × 100 it is trivial; the viewer's server never sends it over the wire.

**`genomes.jsonl`** holds the genomes of recorded organisms only, unless `recording.store_genomes` is off. `evo evaluate` stores every genome.

**`founders.jsonl`** has one line per founder: `{id, source_run, source_id, source_generation}`. Its presence marks that generation 0 was imported rather than derived from the seed, and `evo inspect` reports it.

**`checkpoints/gen_NNNNNN.json`** holds a whole population: every genome, the next id, and the dynamics digest. Written every `checkpoint.every_generations` (default 25) and on finish.

**`replays/gen_NNNNNN_org_NNNNNNNN.json`** are recorded trajectories. A replay regenerated with different dynamics via `evo replay --duration` goes to a variant name carrying a config digest, so the run's own recording is never overwritten.

## Recording policy

Recording is a **second** evaluation of a few organisms, not a flag threaded through the hot loop. On a recording generation (every `recording.every_generations`), the top `recording.top_n` plus `recording.random_samples` uniformly chosen organisms are re-simulated with trajectory capture. Because evaluation is pure this costs a few evaluations per recorded generation and keeps the common path free of frame buffers it would throw away.

Only a generation's top few and a random sample are recorded, so a lineage chain in the viewer often stops early. The viewer says which ancestor it could not reach rather than joining across the gap.

## Checkpoints and resume

Checkpoints are written **after** breeding, so a snapshot holds a bred-but-unevaluated generation. This ordering is what makes resume idempotent: resuming never re-appends a generation that is already on disk, whether it lands on a periodic checkpoint or the on-finish one.

```bash
evo run experiments/first-walkers.toml --resume runs/first-walkers-<ts> --generations 200
```

Rules:

- Raising `generations` is allowed. That is how a finished run is extended.
- Anything that affects the dynamics is refused. The guard is the evolution digest, a versioned field-by-field byte stream over the config, which excludes only bookkeeping fields (`experiment.name`, `experiment.output_dir`, `evolution.generations`, and the whole `[recording]` and `[checkpoint]` sections). See [[Configuration Reference]] for what is in it.
- A checkpoint written by a different evoforge version is refused unless `--force-resume` is given. A checkpoint older than artifact format 2 is refused outright.
- There is deliberately no escape hatch for a changed fingerprint. Changed dynamics means a new experiment.

A checkpoint is also the portable population artefact that `--founders` imports. Note the offset: its organisms are one mutation step past the last generation the run scored and appear in none of its records. See [[Moving Populations Between Environments]].

## Durability

Checkpoints and replays are written to a temp file, fsynced, and renamed into place, with the directory flushed afterwards on Unix so the rename survives a kill. There is no delete-then-rename fallback: unlinking a good manifest before its replacement exists would turn a transient failure into permanent loss. The growing files are append-only text, and every reader of a `.jsonl` tolerates the truncated final line a kill mid-append leaves behind.

## Artifact format

`ARTIFACT_FORMAT` in `src/record.rs` is currently **10**; its doc comment carries the full version history. Reading a newer format than the binary knows is the only unconditional failure. Older artifacts load with fallback defaults for fields added since.

Runs from 0.2.x (format below 10, or recorded before the 0.3.0 solver fix) will not re-simulate to their recorded fitness. `evo inspect` and `evo rescore` still work on them and their stored metrics are valid, but treat their fitness as an upper bound and do not resume them. See [CHANGELOG.md](https://github.com/OpenWorkingTheory/evoforge/blob/main/CHANGELOG.md).

## Two ways to compare runs

- **`config_digest` in `manifest.json`** covers the whole config including `output_dir`, so two otherwise identical runs written with different `--out` differ here by construction. That is not a regression.
- **The digest stored in the checkpoint** is the one that gates resume and excludes bookkeeping. Compare that one.

`examples/reproduce_probe.rs` re-evaluates every stored genome in a run and compares against what the run recorded, checking only the fields that format actually claims. Point it at `runs/` after any change to the evaluation path.

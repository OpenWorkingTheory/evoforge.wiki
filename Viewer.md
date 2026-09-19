# Viewer

`viewer/` is a standalone browser player for recorded replays: plain HTML and JavaScript with Three.js from a CDN. No build step, no package manager. It never simulates; every pose shown came off disk.

## Serving it

```bash
# Windows (PowerShell)
python viewer/serve.py

# Unix
python3 viewer/serve.py
```

Open <http://localhost:8000>. `serve.py` is standard library only and adds a read-only view of `runs/`: it serves the viewer files plus each run's `manifest.json` and `replays/*.json` with HTTP Range support, and nothing else. The multi-gigabyte `organisms.jsonl` never crosses the wire.

| Flag | Default | Meaning |
|---|---|---|
| `--host` | `0.0.0.0` | Bind address. Use `127.0.0.1` to keep it to this machine. |
| `--port` | `8000` | Port. |
| `--runs` | `<repo>/runs` | Directory to list. |
| `--quiet` | | Less logging. |

The older `python -m http.server 8000 --directory viewer` still works for local files. Only the server run list needs `serve.py`.

## Loading a run

- **Browse server runs…** lists every run under `runs/` and opens it.
- **Load sample** opens the checked-in two-part replay.
- Drag and drop any file from `runs/<run>/replays/`.
- **Open run folder…** on the run directory itself (desktop browsers).

The library reads only the first 64 KB of each replay, which holds everything but the trajectory, so a run with hundreds of replays lists quickly. The list is sortable and groupable by fitness, speed, actuation, joints lost, part count, generation, net elevation, total ascent and descent, caution, and more.

## Three buttons

- **Best in run** — the highest-scoring organism that was recorded.
- **Champions** — the best of each recorded generation, oldest first. With ▶ and **auto** on, this plays as a flipbook of the whole run: the clearest single view of evolution happening.
- **Lineage** — the ancestors of whatever is on screen, oldest first. Only a generation's top few and a random sample are recorded, so a chain often stops early; the viewer says which ancestor it could not reach rather than quietly joining across the gap.

The full sortable list stays underneath all three, and clicking any row leaves the sequence and hands back manual control.

## From a phone

The same server works from a phone on the same Wi-Fi. It prints the address to type, something like `http://192.168.1.20:8000`, and the layout folds up to fit. Three things get in the way:

1. **Windows firewall.** Windows asks whether to let Python through the first time; allow it on private networks. If that prompt was ever cancelled, the rule it left blocks the phone until removed under *Allow an app through Windows Firewall*.
2. **Public network profile.** A Wi-Fi connection Windows classes as *Public* refuses incoming connections regardless. Switch it to *Private*.
3. **CDN.** The phone still needs the internet for Three.js.

The server is read-only and serves only `manifest.json` and `replays/` from each run, but it has no password. Use it on networks you trust or bind `--host 127.0.0.1`.

## Terrain rendering

The viewer mirrors the simulator's height field in JavaScript so replays carry no sampled ground. Every non-flat trace records the physics' own height at sixteen points and the viewer checks itself against them on load. The integer parts of the noise (hash, gradient choice) must agree exactly with the Rust; double-versus-f32 drift is tolerated at about seven significant figures.

## Checks

Three browser-free checks, all run in CI. They need Node (the version in `.node-version`, anything from 18 up works) and Python 3.7 or later.

```bash
cargo run --release --example terrain_samples > samples.json
node viewer/terrain_check.mjs samples.json   # viewer/terrain.js agrees with the simulator
node viewer/library_check.mjs                # the guided sequences in viewer/library.js
python viewer/serve_check.py                 # serve.py, without a browser
```

`terrain_check.mjs` can also be pointed at every replay under `runs/`. `serve_check.py` builds a throwaway `runs/`, starts the server on a free port, and asserts the index, Range handling, and that nothing outside `manifest.json` and `replays/*.json` can be fetched.

## Cache busting

`VIEWER_VERSION` in `viewer/main.js` and the `?v=` query on module imports in `viewer/index.html` must be bumped together when the viewer changes, or browsers keep the old modules.

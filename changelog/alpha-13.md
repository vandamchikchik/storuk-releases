---
version: alpha-13
prev: alpha-12
date: 2026-12-28
commit: fdfc4e7b7b9e4cbe9b2af9fb89b83c2753d12901
range: v12..fdfc4e7b7
breaking: yes
---
## breaking
- [engine] `[engine] version` of a project must equal `alpha-13`; an alpha-12 project is refused; migrate: `storuk engine set alpha-13` in the project folder, or set `version = "alpha-13"` under `[engine]` in `storuk.toml`; re-bake by running the project (`storuk run`)
- [stream] the word `--workers` is gone, with `StreamSettings::workers`: the delivery uses the threads the state of the game gives its group; migrate: remove the word from `[run] args` of `storuk.toml` (a start with it is refused), give the threads in `in/game.settings`
- [physics] the shapes of one body with a different `category` or `mask` are an error of the bake (the body kept those of its first shape, or none at all); migrate: write the same two on every shape of the body, or give the shape a body of its own
- [physics] `ColliderError::HullFailed` is only for points with no volume; a hull over the limits is `box3d::Error::HullTooComplex { vertices, edges, faces }` (in `ColliderError::Box3d` from `hull_collider`); migrate: a `match` on these errors

## added
- [threads] states of the game: `in/game.settings` says for every moment of the game (`loading`, `game`, as many as it wants) how many threads each group has at least and at most, in threads or parts of the machine, the groups of the engine included; `max = 0` switches a group off. One call switches all at once: `threads_state(name("game"))` in a script, `storuk::threads::global().enter_state("game")` in Rust. Measured with the preset `loading` (28 threads, NVMe): 1.2 GB of meshes in 1024 assets and 1024 calculations of the game are ready in 0.39 s in the state `loading` and in 1.4 s in the state `game`. Page `game-settings.md`
- [settings] `in/game.settings` is the file of all settings of a running game (`[time]`, `[physics]`, `[ui]`, `[animation]`, `[input]`, `[render_gpu]`, `[swiftwing]`): an asset, read before the services and the scripts, a chain may have its own; a word of the start is over it. A start takes the file as it is on the disk at that moment; a file with a mistake is said in the log and the game starts with the last good one; a section or a key the engine does not know is refused. An edit of the states takes at once, any other value asks to start the game again. A project from before the file: take `in/game.settings` of a new project and add `[GameSettingsBake]` to `converters/sequences/glb.toml` (end of `game-settings.md`); without it the game runs as before and the log reminds of it
- [settings] the log says, until it is mended, what of the file is out of date: a group no state speaks of (with the line to add), a row of a group that is not there, no file
- [preset] `storuk new --preset loading`: a loading screen over content and calculations, the times of both states on the screen, buttons to load again in either; every new project and every preset has the file and switches its state
- [stream] `stream_waiting()` in scripts: how many requests of the game are neither loaded nor failed
- [docs] the thread pool of the engine for the Rust code of a project: page `threads.md` with an example, every item in `reference/rust-api/threads.md`
- [docs] background tasks of scripts (`task`, `spawn`, `on done`, channels, `shared`): page `language-tasks.md` with an example
- [docs] who meets whom: `category` and `mask` in `physics.md`

## changed
- [threads] a group of the pool grows while anything waits in its queue, one thread at a time up to its `max`; before, a group with the default `NeedConfig` grew only over 64 waiting jobs, so a few long jobs stayed on one thread
- [stream] assets are unpacked and shaders built on all threads their groups have (two at a time before)
- [physics] `physics_workers` is 4 by default (was 1): the step of a world is split between the threads of the frame, the result is the same to the bit; 8192 bodies: 4.1 ms to 1.4 ms a step
- [docs] the limits of a hull are written down: 128 vertices, 128 edges, 128 faces. The engine does not simplify a hull and no longer says it does: the project chooses the number of vertices, `ColliderImage::from_hull(Hull::from_points(&points, n)?)`

## fixed
- [input] a key or a mouse button held while the window lost the focus stayed down until it was pressed again; a window opened without the focus never took input. The devices are released with the focus and read again when it returns; a gamepad is silent while the window is not active
- [physics] a body of a single shape that is a mesh or a compound beside the body, and a static body of one compound collider, baked and were refused when the game started
- [physics] a shape that names a compound collider keeps the materials of the compound when it writes none
- [physics] `category` and `mask` of `PhysShape` were lost on a body of several shapes
- [physics] a hull with a small face down (a thin plate on a foot) sank through another hull, in a compound or alone: Box3D used the contact face of the step before though its points no longer showed the overlap; the engine's copy of Box3D now looks again (`third_party/box3d/CHANGES.md`)

## known
- [crash] a game that ends itself by an abort or a fail-fast (0xC0000409) may leave no dump ("the process did not ask for one"); seen on Windows build 26300
- [physics] a thin part may come to rest up to 4 cm in the floor: Box3D uses the old contact points until the body moved 5 cm; `contact_recycle_distance = 0` for the world or `enable_contact_recycling: false` for the body
- [physics] a mesh given to `ShapeDef` has one material; for several, split it (a GLB is split by its materials already) or make a compound of a static body

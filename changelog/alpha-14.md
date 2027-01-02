---
version: alpha-14
prev: alpha-13
date: 2027-01-02
commit: 0a735386c76fc76b44d470902fd647b5bc2149af
range: v13..0a735386c
breaking: yes
---
## breaking
- [engine] `[engine] version` of a project must equal `alpha-14`; an alpha-13 project is refused; migrate: `storuk engine set alpha-14` in the project folder, or set `version = "alpha-14"` under `[engine]` in `storuk.toml`; re-bake by running the project (`storuk run`)
- [chain] another `[engine] version` moves main alone, every chain stays on the version and the files it is pinned on; alpha-13 cannot serve a project beside another version, so a chain it made does not run under alpha-14 as it is; migrate: `storuk chain pull <name>` for each chain
- [chain] `storuk chain merge` and `base.chain.merge` keep the chain (its folder went with the merge before); the entry answers rows `path, left, told`; migrate: `storuk chain remove <name>` after the merge of a chain that is not wanted any more
- [physics] script calls `physics_body_create`, `physics_body_destroy`, `physics_body_set_type`, `physics_body_spawn`, `physics_shape_box`, `physics_shape_capsule`, `physics_shape_sphere` are gone; migrate: `spawn Transform(..), PhysicsBody(body_type = BodyType.Dynamic), PhysicsShape(collider = physics_collider_make_box(..))`; remove the component or despawn the entity to destroy the body; write `body_type` to change its kind
- [physics] fields of `PhysicsBody` have types of their own: `body_type` is `BodyType`, `motion_locks` is `MotionLocks`, `has_mass` is `bool`, vectors are `vec3`, and `flags` is the fields `enable_sleep`, `is_awake`, `is_bullet`, `allow_fast_rotation`, `enable_contact_recycling`, `is_enabled`; migrate: write these fields and types
- [physics] `PhysicsShape.layout` is gone, `category` and `mask` are in `filter: ShapeFilter`, `user_material_lo` and `user_material_hi` are `user_material_id`, a rotation is a `quat`; migrate: write these fields and types
- [physics] a step does not write velocities into `PhysicsBody`; migrate: read `PhysicsState`
- [physics] Rust: `Physics::create_body`, `attach_body`, `add_primitive`, `add_collider`, `add_compound`, `remove_shape`, `destroy_body`, `set_body_type`, the type `Primitive` and the modules of constants (`body_type`, `flag`, `lock`, layouts) are gone; migrate: spawn the components, make colliders by `Colliders::make_*`, take the `BodyRef` by `physics::body(world, entity)?`
- [script] `rgb(r, g, b[, a])` with 0..=255 is gone; migrate: `color(r, g, b[, a])` with 0..1, in values of the UI too: `rgb(90, 200, 140)` is `color(0.353, 0.784, 0.549)`
- [render] `MeshRender.mesh` and `MeshRender.material` are `Mesh` and `Material` (`MeshHandle` and `MaterialHandle` in Rust), not `u32`; `debug_mesh_draw` takes a `Mesh`; migrate: change the type of the variables and fields that hold them
- [render] Rust: `storuk::made_mesh` (`MadeMeshes`, `MeshPlan`, `build_meshes`) is gone; migrate: `storuk::code_mesh::CodeMeshes` (`build`, `send`, `make`)
- [rust] `StopAsk` is `storuk::CloseAsk`; `FunctionSpec` is gone; `Naming::ByHand` is gone; migrate: rename; declare a function by a `#[function]` row; use `Naming::Plain`
- [rust] the arena of a task: `List` is `ArenaList<'t, T>`, `Span<'t, T>` and `MeshWriter<'t>` carry the lifetime of the arena; migrate: add the lifetime; keep what lives between ticks in `Kept`, not in `Placed`
- [script] refused by the compiler: a second or a repeated `distinct` of a query, `as` over an enum, `previous` and `gate` on a resource, a `par for` reached from inside a `par for` through a function, a `par for` in a task, a task that calls a function making a `Temp` list; migrate: change the line the error names
- [names] a plain name that ends at a sign it cannot have (a blank, a comma, `#`) is an error in entity texts, values of the Engine API and settings; migrate: quote it, `"hero/walk#1"`, and put a blank before the `#` of a comment
- [glb] an animation name with a backslash or not in the NFC form is refused; migrate: rename it in the source file
- [run] words of the engine and of `storuk run` after `--` are refused; migrate: put words of `storuk run` before `--`, words of the client into `[run] args` of `storuk.toml` before its `--`
- [run] `--headless`, `--no-build`, `--instances`, `--engine-build`, `--background`, `--ready-timeout` in `[run] args` are refused; migrate: give them on the command line
- [api] answers have more columns: `base.chain.get` and `base.chain.list` `engine`, `base.failed.list` `last` and a first row with the state `working`, `base.task.list` `priority, always`, `trace.state.get` `name, port`, `api.entry.*` `beware`; migrate: read columns by name, not by position
- [cli] `storuk failed <chain>` lists each stopped task once, with its last failure; migrate: `storuk failed <chain> history` for all of them
- [project] a file or folder whose name begins with a dot is passed over in `in/`, `configs/`, `converters/`, `scripts/`, `src/`; migrate: rename one the build reads
- [chain] a name of a chain cannot begin with `-`; migrate: make the chain again under another name
- [rust] the built library lies in `.storuk/state/<version>/rust/<kind>/<chain>`, before `.storuk/rust/<kind>/<chain>`; migrate: change the path in tools that read it
- [trace] `storuk trace view` connects to a live traced process of the project and refuses, with their names, when there is none or several; migrate: `--client <name|pid>`
- [trace] zones are named `<project>.<file>.<n>.spawn`, `<project>.<file>.<n>.task` and `<subsystem>.<system>`, before `lang.spawn.<n>`, `lang.task.<n>` and `ecs.system.*`; migrate: change the names in saved filters
- [trace] the categories `threads_idle` and `ecs_executor` are off by default; migrate: `--trace categories=+threads_idle`
- [spawn] `spawn` of an asset with a place is refused when no root of it has a `Transform` (the place was ignored); migrate: spawn it with no place

## added
- [cells] a world streamed by distance: components `Cell`, `CellViewer`, `CellHold`, `CellOpen`, `CellContent`, events `CellOpened` and `CellClosed`, `cells_waiting()` in scripts, entries `cell.cell.list|get|stats` and `cell.viewer.list`; page `cells.md`; the preset `converters` streams its ground by it
- [render] meshes and materials made by code, in systems, in `par for` and in tasks: `render_mesh_make`, `render_mesh_state`, `render_material_load`, `render_material_state`; `storuk::code_mesh::CodeMeshes` and `storuk::material::Materials` in Rust; entries `render.code_mesh.get|list`, `render.material.list`; pages `code-meshes.md`, `code-meshes-rust.md`
- [render] a code mesh is changed in place: `render_mesh_make_room`, `render_mesh_change`, `render_mesh_change_vertices`, `render_mesh_change_triangles`, `render_mesh_cut_triangles`; page `code-meshes-change.md`
- [animation] skinned meshes made by code: `anim_mesh_make` with `BoneBind` and `BoneWeight`, `CodeSkins` in Rust
- [physics] colliders made by code, in systems, in `par for` and in tasks: `physics_collider_make_sphere|capsule|box|hull|mesh|set|compound`; a part of a set (`ColliderPart`) has its own filter, sensor flag and events
- [physics] a body is its components, from a script or from Rust; a changed field is applied to the living body; `PhysicsState` tells its velocities
- [physics] queries `physics_box_cast`, `physics_box_overlap`, `physics_capsule_cast`, `physics_capsule_overlap`, `physics_capsule_contacts`, `physics_collider_cast`, `physics_collider_overlap`, with filters of 64 bits (`category_high`, `mask_high`), also in `fn` and `par for`; page `physics-queries.md`
- [physics] a walking character: `physics_character_move`, `Physics::move_character` in Rust; preset `character`
- [preset] `storuk new --preset character` and `storuk new --preset code_meshes` (an endless land made by one script)
- [game] the game closes itself by `game_close()`, and every close has a last moment for its work, 5 s at most: `in Closing` in scripts, `Phase::Closing` and `CloseAsk` in Rust; page `closing.md`
- [game] `game_ready()` and `GameReady` say that the game can be played
- [game] the words after `--` reach the game: `game_args()`, `game_arg_count()`, `game_arg(i)` in scripts, `GameArgs` in Rust; `[run] args` may have a `--` with words of the game too
- [run] `storuk run --background [--ready-timeout <seconds>]` ends when the games are ready (120 s by default) and leaves them running
- [run] `--window-size`, `--window-title`, `--window-background`
- [cli] `storuk game list` and `storuk game close [--pid <pid>]`; entries `project.game.list|close`
- [cli] `storuk check [<chain>...] [seconds]` says whether scripts, assets and Rust hold: exit code 0 they do, 1 they do not, 2 not known
- [cli] `storuk cargo <chain> check|clippy|test|bench|build|doc` runs cargo over the Rust a chain sees
- [cli] `storuk build` takes names of chains
- [cli] `--help` after any word; a page of help for every word
- [log] `storuk log` takes plain words to look for, and the keys `game=last` and `since=last-game`
- [chain] a chain changes single Rust files: `storuk chain rust <name>` prints the folder with every Rust file the chain sees, a file copied to the same path of `chains/<name>/` replaces it; pull, merge and diff carry Rust file by file and merge its texts by lines; the build of a chain compiles the changed crates and those that depend on them
- [chain] chains of several engine versions in one project: `storuk chain add <name> engine <version>`, `storuk chain engine`, entries `base.chain_engine.add|set`, `base.chain_merge.get`, `base.chain_rust.get`; the merge of such a chain gives its parent the version, which is the way to move a game to another engine
- [chain] a chain whose pinned files are not on the machine is held: it does not run on the files of today, `storuk wait <name>` names the files and the way out
- [originals] pinned files are fetched again from where the project has them: `[originals] sources = ["git"]` and `patience_seconds` in `storuk.toml`; the source `git` reads commits, Git LFS and submodules; a project adds its own by `storuk::originals::OriginalSource` and `app.original_source`; `storuk chain originals`, `base.original.list`; new projects have it with `* -text` in `.gitattributes`, an old one adds both (`storuk help originals`)
- [git] folders of a project may be submodules; a merge names the files it wrote in one; `storuk help git`
- [api] the input of a running game: `input.control.press|hold|move|list`
- [api] the world of a running game: `world.entity.make`, `world.component.write`, `world.asset.place`, the word `has:<Component>` in the choice of entities
- [api] `storuk api steps <file>` gives a file of calls one after another; `stream.worker.get`; `trace.*` also with `--editor`
- [threads] `Pool::spawn_frame`
- [docs] pages by task (`do-check.md`, `do-play.md`, `do-find.md`, `do-chain.md`, `do-fallen.md`) and `run.md`, `git.md`, `originals.md`, `player-files.md`, `language-errors.md`, `ui.md`, `physics-tuning.md`; the reference has the mathematics and the moments of scripts, and `beware`, `example`, `prints` of an entry

## changed
- [run] a game that loses the worker: ended and started again -> goes on, and follows the worker when it is back
- [run] commands given while the worker comes up wait for it
- [scripts] errors: the first one -> every error of every script and converter module at once
- [scripts] the result of a task started again for the same entity by `spawn .. for e` does not come any more; a result no `on done` reads is dropped
- [scripts] a changed `Startup` or a conflict of systems is refused at a reload while the program goes on
- [scripts] a Rust struct with a default takes the fields a script leaves out from it; so do components in entity texts
- [api] `render.frame.capture` answers: at once -> when the file is whole
- [threads] the priority of the threads of the frame: `Normal` -> `AboveNormal`
- [render] the transfer queue has two copy submissions at most, and a resource is handed over when its copy is done: no frames of 17 to 26 ms while a tile streams
- [text] an edit of a paragraph, with spans and boxes too, costs the change and not the paragraph; only a paragraph that can reorder is shaped again whole
- [stream] a loaded asset stays `ready` while a new copy takes its place; a font keeps its face until the new one is there
- [build] `storuk build` says for every chain what it did and why, with the first error and the whole output of the compiler
- [cli] `storuk wait` names every error and the files that wait, with the lines `pin-warning`, `settings-warning`, `fields-warning`
- [cli] `storuk restart` takes `[areas]` of `storuk.toml`
- [chain] `storuk chain remove` is refused while a game runs on the chain
- [project] `storuk project worker enable|disable` is for the workers of all engine versions of the project
- [trace] the port of Tracy: handed out by who starts the process -> taken by each traced process itself, the asked one when it is free, with a name of project, process and run; the title of the window and `trace.state.get` say both
- [log] format of the log files: 3; files of the older one are counted and deleted first

## fixed
- [stream] the priority of a request worked the wrong way round: 0 was the most urgent; a higher number loads first (0..255), as documented
- [material] a material renamed in a running game lost its slot before the new copy was there; one named by its old name was not drawn
- [project] the worker declared other components than the game when `[areas]` switched some off; a game with `animation`, `render`, `window` or `adb_service` off did not start
- [chain] a chain lost what it saw when its parent changed an asset; a layer that could not be written was not tried again; a pull or merge cut by a crash is ended by giving it again
- [converters] a call that changes a list inside an expression ran in another order than in scripts
- [convert] scratch folders of ended tools stayed on the disk
- [glb] a skeleton with more mask sets than bones was refused; an animation that scales a bone unevenly is refused with its own words; one that also moves another skeleton is warned of
- [physics] a kinematic body that came to rest was not where its entity is
- [physics] an oversized mesh or compound reached Box3D; it is refused with an error
- [scripts] texts, lists and handles of rows nobody took stayed in memory; commands queued by a failed run were applied
- [scripts] `par for` in a function with `distinct` did not build
- [memory] the first unload of a streamed scene kept heaps, pools and empty tables of the ECS
- [crash] a fall of the worker leaves a dump and is named in `ended` of `project.worker.get`
- [crash] a crash in the code of an unloaded library and one at the end of a thread left no dump
- [install] a refused install did not show what the program said; two builds of the newest version and a place that cannot be read are named
- [trace] a GPU zone could end in another Tracy connection than it began in
- [io] a refused read or write of Windows could repeat without end or be lost
- [normals] very short normals lost their direction

## internal
- [crates] new: `st_adb_layout_lib_b`, `st_adb_originals_lib_b`, `st_adb_originals_git_lib_b`, `st_adb_service_language_lib_b`, `st_adb_service_lib_l_b`, `st_adb_service_lib_eapi_r`, `st_cell_proto_a`, `st_cell_lib_r`, `st_cell_lib_eapi_r`, `st_language_syntax_lib_b`, `st_engine_api_testkit_a`, `st_time_testkit_a`
- [third_party] `minidumper` 0.11.0 is in the repo: a dump with the unloaded modules
- [third_party] `bevy_ecs`: zones of systems named by subsystem, `World::discard_commands`, empty tables freed
- [build] a project linked into the worker or a test program is gone: a built library is the one way

## known
- [crash] a game that ends itself by an abort or a fail-fast (0xC0000409) may leave no dump ("the process did not ask for one"); seen on Windows build 26300
- [physics] a thin part may come to rest up to 4 cm in the floor: Box3D uses the old contact points until the body moved 5 cm; `contact_recycle_distance = 0` for the world or `enable_contact_recycling = false` for the body

---
version: alpha-10
prev: alpha-9
date: 2026-12-24
commit: bc8b5a6b54772070b2382f2150427a35e2b7b2d1
range: v9..bc8b5a6b5
breaking: yes
---
## breaking
- [engine] `[engine] version` of a project must equal `alpha-10`; an alpha-9 project is refused; migrate: `storuk engine set alpha-10` in the project folder, or set `version = "alpha-10"` under `[engine]` in `storuk.toml`; re-bake by running the project (`storuk run`)
- [cli] `storuk run --engine <kind>` -> `--engine-build <kind>`; `--engine` is no word of `run`; migrate: rename the word in scripts and `.bat` files
- [cli] without the word `run` takes the `profile` kind (the development engine, with the trace bus), was `release`; `release` is the optimised engine without the bus, in `engine-release/`; migrate: pass `--engine-build release` where a run must have no bus
- [project] Rust libraries `.storuk/rust/<chain>` -> `.storuk/rust/<kind>/<chain>`; migrate: take the library path from the new folder
- [project] key `library` of `chains/<chain>/base.toml` is refused as an unknown setting; migrate: delete the line
- [project] `[output]` in `storuk.toml` is an unknown setting; migrate: delete the table
- [project] `[asset_tags]`: the word `marked` and the bit 30 are reserved by the engine and refused; migrate: rename the word, take a free bit from 0 to 29
- [animation] words `--anim-max-slots`, `--anim-max-ops`, `--anim-scratch`, `--anim-tasks`, `--anim-writes`, `--anim-kernel-params`, `--anim-write-slots`, `--anim-write-transforms`, `--pose-matrices`, `--palette-matrices` and render word `--objects` are gone (the tables grow); migrate: remove them from `[run]` args and launch scripts
- [stream] words `--chunk-mib`, `--chunk-max-mib`, `--chunk-step-mib`, `--max-types`, `--max-pages`, `--max-blocks` are refused (the memory follows the machine, the tables grow); migrate: remove them from `[run]` args and launch scripts
- [convert] removed `mesh_add_lod`, `mesh_clear_lods`, `mesh_clear_skin`, `mesh_set_mode`, `mesh_set_influences`, `mesh_set_skin`; migrate: declare with `mesh_begin`/`mesh_begin_fan`/`mesh_begin_strip`, `mesh_begin_normals`/`_tangents`/`_uv0`/`_uv1`/`_skin`/`_lod`, then fill each declared channel whole (`mesh_set_*`, `mesh_set_lod`, `mesh_set_inverse_binds`, `mesh_set_joints`, `mesh_set_weights`)
- [convert] mesh setters and readers take and give tuples (positions and normals `vec3`, tangents and weights `f32x4`, uv `f32x2`, joints `u32x4`); inverse binds are 16 numbers per bone, was 12; migrate: build lists of those types; to keep a source normal-less do not declare normals
- [convert] `mesh_emit` refuses a declared channel left unfilled and leaves the builder empty; `mesh_read` gives the channels of a baked mesh, not an editable builder; migrate: fill every declared channel; to edit a mesh, begin a new one and copy
- [rust] converters: `MeshBuild`, `MeshStreams` -> `MeshShape` + `MeshWriter` / `MeshChannels`; `MeshOutput` is filled in place; migrate: `begin(shape)`, then fill `channels()`
- [rust] converters: removed `Context::{emit, input_version, depend}`, `Share`; `BaseRun::run_id` -> `run_stamp`, `FileSum` -> `Sum`; migrate: `new_output`, then `emit`/`emit_shared`
- [script] `physics_ray_cast`, `physics_sphere_cast`, `physics_sphere_overlap` take a `ShapeFilter{category, mask}` and return a list (empty: no hit; overlap returns all, no index argument); migrate: pass the filter and loop `for hit in physics_ray_cast(..)`
- [script] `ROOT_OFF`, `ROOT_ON`, `ROOT_EXTERNAL` -> `ROOT_MOTION_OFF`, `ROOT_MOTION_ON`, `ROOT_MOTION_EXTERNAL`; migrate: rename
- [script] `AnimRig.ready` is gone; migrate: query rigs `with AnimPosed`
- [script] `bone_read` is an error without a pose or for an unknown bone, `anim_root_read` for an entity that is no rig (both gave nothing); migrate: call them on rigs with `AnimPosed` and on known bones
- [script] refused: `batch` out of range or 0, a parameter keyed by an unregistered asset type, `par for` over a struct list of a read resource, a list struct aligned above 16, `Bits` constructor without exactly one argument, `world.event.trigger` on a world with no program; migrate: fix the script at the reported line
- [rust] `command!`, `CommandSpec`, `world!`, `CommandArg` and `lang_api::messages` are gone; `storuk::prelude` drops `Asset`, `CommandArg`, `Number`, `Path`, `Rotation`; migrate: write each script call as a `#[function]` row (`&mut World` row = control call, key `control`)
- [rust] script rows: a function returns no `Option`, rows with `self` or pattern params do not compile, `#[function(check = ..)]` and `MethodFlags.check` are gone; migrate: return a list or `Err`; register a method check with `Registry::add_method_check`
- [rust] `trace::frames()` -> `trace::frame_due(every)`; `ring::{summary, events, plot_values, zone_ns}` return `Result<_, TraceError>` (`NotBuilt`, `NoRing`); migrate: use `frame_due(16)` for `frames() % 16 == 0`, handle the errors
- [stream] swiftwing answer `Full` -> `NoIds`; `Rail::read_body` returns `Result<_, Unread>`; `Request::set_priority` takes only the priority; a part the asset has not: `NotFound` -> `NoSuchPart` (script `Request.reason()` 22); migrate: update the matches and calls; a full lane or pool is no answer any more
- [rust] animation: `AnimSettings` keeps only `anim_max_bones`, `anim_max_frames`, `anim_max_mask_sets`, `check` returns `SettingsError`; `RuntimeSettings` keeps `max_bones`, `max_layers`; migrate: drop the other fields
- [rust] `World::create_sphere` / `create_capsule` of `st_physics_box3d_lib_a` take plain numbers (center, radius / two points, radius); migrate: pass the values instead of `b3Sphere` / `b3Capsule`
- [convert] GLB refused: a scene naming a node that has a parent, a node name or animation name that is no string, a node with both matrix and TRS, an accessor without `count`, a reference below zero, normals of nothing; migrate: fix the file in the exporting tool
- [physics] refused: a compound child or box transform with a non-unit rotation, a compound capsule child with coinciding ends, NaN damping or sleep threshold; bad skin data and a cone cutoff outside 0..1 are refused; migrate: fix the asset or the value
- [input] an empty asset key word is refused everywhere; migrate: give the key
- [log] log filter `chain=<id>` -> `chain=<name>`; migrate: give the name of the chain (`chain=main`, was `chain=0`)

## added
- [cli] `storuk build [--engine-build <kind>]`: builds the project libraries as `run` does, starts nothing, says which library each chain runs
- [cli] `storuk crash resolve <dump> --symbols <dir>`: the crash and its stack with engine function names
- [run] a crash of a game run by `storuk run` writes `<project>/.storuk/crashes/<stamp>-<pid>/crash-<n>.dmp`, also on heap corruption and abort
- [build] `storuk release --symbols <store>`: engine PDBs go to a symbol store (default `<out>/symbols`)
- [convert] parallel sections in a converter task: `Context::parallel()`, `st_core_lib_a::parallel::{map, ranges, pieces_mut}`, `MeshChannels::parts`
- [render] meshes made at run time by game code: `storuk::made_mesh` (`MadeMeshes::make`/`unmake`), in force through Swiftwing, drawn by `MeshRender` like baked ones
- [convert] GLB node extras `storuk.collider` = `Mesh` gives the mesh a mesh collider; `ColliderMark`; an unknown value or a mark on a node without a mesh is refused
- [convert] sequence key `from_tags`: the converter runs only on inputs that have all the named asset tags (empty or absent: every input)
- [script] component `AnimPosed`: the rig has its bones readable
- [script] list-returning rows (`for x in row(..)`, `let xs = row(..)`, not in a task); Rust `#[repr(u8)]` unit enums are script enums; bool-field records are flag sets
- [rust] function rows take a described record and `&[T]` lists; `prelude` adds `Clocks`
- [engine-api] `base.task_summary.list <chain>` (script `base_task_summary_list`): tasks, time, peak memory, outputs per converter of a chain
- [engine-api] `log.entry` rows gain `time` (local, with zone); `project.worker.get` rows gain `engine`, `ended`
- [log] category `base.task`: one record per finished converter task (ticks, waits per reason, outputs, duration, peak memory)
- [gfx] word `--no-memory-budget`: do not use `VK_EXT_memory_budget`

## changed
- [run] the worker of a project is always the development engine of its version, started and watched by the host of that version; an ended worker is started again, 3 ends in 10 minutes leave it ended until `storuk project worker enable`
- [run] one host per version; a project kept on by another engine version is refused
- [threads] `[loops] threads` applies on `restart` of running loops
- [cli] `storuk tasks` adds memory, busy loops of all loops and a per-converter summary; times of failed tasks are local with offset
- [build] engine folders ship no engine PDBs
- [render] object table, pose and palette pools grow on demand; `ObjectsFull`, `PosePoolFull`, `PalettePoolFull` only at the device ceiling
- [gfx] video memory budget follows the driver (`VK_EXT_memory_budget`), plot `gpu.mem.budget` shows it
- [stream] content tables, request ids, rings and pools grow; CPU destination memory follows the machine (`NoMemory` waits, more than physical memory is `TooLarge`)
- [stream] a long list is told in pieces when the event ring is short; a released request is told nothing more
- [service] a waiter for an asset ends once a later run of its task ended otherwise; after a worker death each found task runs alone and only a death in its own turn fails it
- [service] a layer write is read whole or not at all; layers of another format version are dropped at install
- [service] a converter run refused memory, or refused a read by the disk, is stopped and repeats at the next start
- [ui] a style change that only repaints does not lay out again; a `Classes.toggle` on a template class has no effect
- [script] a reload that changes no declaration: a rebuild of the whole table of functions Rust calls -> the table is kept, its addresses are swapped
- [project] template of a new project: a collider for every GLB mesh -> only for meshes marked with `storuk.collider`

## removed
- [rust] `lang_api::messages`, world lists and the Rust command rail (see breaking)
- [rust] `ThreadedWorld::step`, `step_in_task`, fiber waits; `PassHost::depth_format`; `AllocError` gains `Os{code}`
- [project] `dalaran.toml` is not looked for: such a folder is no project

## fixed
- [engine] crash at start with a very large manifest (heap corruption in the engine allocator)
- [script] a value moved in `if`/`match` branches and assigned again in every one is usable again; `q.empty()`; a Rust function can grow a list in place; an element of a list inside a record of a row component is readable and writable; a disabled list element written again is enabled
- [script] a command row (`&mut World`) reads its `TextArg` text and takes `rgb(..)`; its texts and those of a refused `spawn`, `insert` or batch go back to the store
- [script] a Rust function with `u8`, `i8`, `u16`, `i16` parameters or result is callable: the script gives and gets whole numbers, one that does not fit fails the frame
- [script] checker panic on a `Bits` constructor; a registered type of the same name must have its record fields at the same offsets
- [physics] a body of several shapes no longer stays without a collider; `revolute_joint_angle` on another joint kind says so
- [service] a file watch ended by the system is started again; `service stop` waits for the worker to end; `storuk stop` / `project worker disable` no 30 s hang; a refused install or reload sets no hook; a stopped task is told stopped
- [engine] closing the console window calls `on_stop`; `Service::stop` no longer hangs
- [convert] changing `disk` on the line of a Rust converter repeats its tasks
- [project] a project on a network share keeps the path `\\server\share`; an old `UNC\...` registry entry must be removed and added again; a folder without a readable project file is listed `unreadable: ...`
- [input] a bogus Forward button from the translator; lost surrogates are told
- [render] the engine shader in use stays until the new one is ready
- [gfx] Vulkan with the validation layer: destroying a descriptor set layout or a shader module no longer deadlocks with a pipeline destroyed on another thread
- [diagnostics] silent failures are told: GLB parts left out (textures with no image, other attributes, morph targets, unserved `extensionsRequired`, material extensions), meshes with no room, lists longer than the machine, a dead streaming thread, an unread manifest, chains that cannot be listed, a zero rotation in a task, input queue overflow, NaN or negative input settings, a task with no memory to begin, a shader compiler ended by the system

## internal
- [build] unsafe sites carry debug checks; the dev profile optimizes the compressor; a release holds the lock of its target folder
- [crates] new crates for the mesh writer (`st_render_lib_a`), sequence words (`st_adb_service_sequence_proto_a`) and crash capture
- [gfx] `Device::create_gate`, `FrameRing::submit_gated`: hold a submission on the GPU, for tests
- [release] a release runs no code audit

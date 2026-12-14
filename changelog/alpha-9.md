---
version: alpha-9
prev: alpha-8
date: 2026-12-14
commit: bf9c66806d92c27dacffa11e175d824c601057eb
range: e51aa68..bf9c668
breaking: yes
---
## breaking
- [engine] `[engine] version` of a project must equal `alpha-9`; an alpha-8 project is refused; migrate: `storuk engine set alpha-9` in the project folder, or set `version = "alpha-9"` under `[engine]` in `storuk.toml`; re-bake by running the project (`storuk run`)
- [project] project state folder `.dalaran/` -> `.storuk/` (base `.storuk/<version>-<kind>`, logs `.storuk/logs`, log settings `.storuk/log.toml`, Rust chains `.storuk/rust/<chain>`); migrate: move `.dalaran/log.toml` to `.storuk/log.toml`; `.gitignore`: `.dalaran/` -> `.storuk/`
- [script] script code cache `FORMAT` 37 -> 43; migrate: none, the cache is rebuilt by `storuk run`
- [rust] entry contract `ABI_VERSION` 11 -> 12 (identity + library rows); migrate: rebuild the project's Rust crates against alpha-9
- [script] schedules `Startup`, `Input`, `Simulation`, `PostSimulation`, `Last`, `Fixed`, `Present` -> `Startup`, `Begin`, `Fixed`, `Frame`, `Late`, `Present`; migrate: `in Simulation` -> `in Frame`; other systems to a schedule of the new set (`lang.schedule.list`)
- [render] no default camera: a world with no `Camera` entity is drawn from identity; migrate: spawn one in `Startup`: `spawn Camera, CameraFrame, Transform(position = vec3(0.0, 0.0, 0.0))`
- [script] physics game API `body_*` -> `physics_body_*` (apply_force, apply_impulse, create, destroy, set_angular_velocity, set_type, set_velocity, spawn, teleport), `joint_*` -> `physics_joint_*` (destroy, distance, prismatic, revolute, spherical, weld, wheel), `shape_box|capsule|sphere` -> `physics_shape_*`; migrate: add the `physics_` prefix
- [script] queries `ray_cast(key, ..)`, `sphere_cast(key, ..)`, `sphere_overlap(key, ..)` + components `CastHit`, `OverlapHit` -> functions returning a read reference `physics_ray_cast(world, origin, translation, category, mask)`, `physics_sphere_cast(world, origin, radius, translation, category, mask)`, `physics_sphere_overlap(world, center, radius, category, mask, index)`; migrate: drop the key, read the result from the returned reference
- [script] `anim_root_read(key, e)` -> `anim_root_read(e)`, `bone_read(key, e, path, space)` -> `bone_read(e, path, space)`, both return a read reference; components `RootRead`, `BoneRead` removed; migrate: drop the key, read the returned reference
- [script] `anim_play`/`anim_layer_play` take an `Asset` (clip) instead of `Clip`; migrate: pass `clip("model/anim")`
- [script] `ContactBegin`, `ContactEnd`, `ContactHit`, `JointOverload`, `SensorBegin`, `SensorEnd`: message -> event raised on the body entity with field `other`; fields `a`, `b`, `a_known`, `b_known`, `sensor_known`, `visitor_known` removed; `ContactHit` `material_*_lo/hi` -> `material: Name`, `other_material: Name`; migrate: handle the event on the body, read `other`
- [script] `request_open/ready/failed/reason/set_priority` -> `request(x[, priority[, part]])` + methods `Request.ready/failed/reason/set_priority`; migrate: hold the `Request[Asset[T]]` in a component field
- [ui] `Classes.add|has|remove|toggle`, `Style.clear|get|number|set` and UI fields `name`, `tag`, `id`, `keys`, `add`: `u32` -> `Name`; migrate: `name("x")`
- [input] input field type `PathKey` -> `Path`; migrate: `path("a/b")`
- [convert] `entity_text_mesh`, `entity_text_material`, `entity_text_renderable`, `entity_text_append_renderable`, `entity_text_include_renderable`, `entity_text_element_renderable` removed; `entity_text_asset`/`entity_text_element_asset` take an asset type (declared asset or `clip`); migrate: `entity_text_asset(.., type, ..)` with the asset type
- [convert] `range(n)` parameter `n` -> `to`; Rust `AnimSettings` -> `AnimBakeSettings`; migrate: rename
- [project] `[archive]` table in `storuk.toml` is refused ("the archive is off"); `base.task.list` kinds `archive.pack`/`archive.extract` removed; migrate: remove `[archive]`
- [rust] `fn entry(registrar: &mut Registrar)` + `storuk::project!(entry)` -> `#[storuk::package] fn install(app: &mut App) -> Result<(), InstallError>` + `storuk::project!()`; with a rows crate `pub use x::__storuk_rows; storuk::project!(x);`; `Registrar::log_category`/`log_sink` -> `App` traits; migrate: `registrar.extension(ArchetypeDecl(..))` -> `app.input_archetype(..)?`
- [rust] prelude removes `Clip`, `Extension`, `PrefabField`, `Refusal`, `RustConverter`, `ServiceDecl`, `Group`; facade aliases `assets`, `assets_3d`, `body_bake`, `box3d`, `camera`, `collider`, `gfx`, `lang_cache`, `lang_compile`, `lang_install`, `lang_runtime`, `physics`, `prefab`, `render_contract`, `rgraph`, `rgraph_compile` removed; migrate: `storuk::st_<zone>_<kind>...` paths or the new `App*` traits
- [service] `storuk run` and `storuk api --editor` never start the worker; migrate: `storuk project worker enable` once per project
- [cli] `storuk_release` -> `storuk release`; `storuk_game --physics-workers n` removed; migrate: `storuk release`; drop the flag
## added
- [cli] `storuk project registry list | add [<folder>] | remove [<folder>]`; `storuk new` adds the project to the registry (one machine file under `STORUK_DATA` or `LOCALAPPDATA`)
- [cli] `storuk project worker enable|disable|get [<folder>]`: `storuk_worker.exe` kept on, started by the host at logon, takes rebuilt libraries from `.storuk/rust/` itself
- [cli] `storuk names <key>...` (texts of keys), `storuk docs [<dir>]` (writes the reference), `storuk api --host`
- [engine-api] `base.asset_ref.list <chain> <asset>` (kind `dependency`/`soft`, owner, path), `base.key.get <asset_type> <text>`, `base.name.get <key>`
- [engine-api] `camera.view.get` (entity, rig `frame`/`none`, fov_y_degrees, near, far), `stream.request.list`, `world.resource.list`, `world.resource.get`
- [engine-api] side `host`: `project.registry.add|list|remove`, `project.worker.enable|disable|get`
- [script] values `Asset[T]`, `Clip`, `Path` (1-5 levels), `Name` (64-bit); asset/clip key 128-bit; literals `asset("path")`, `asset("mesh:p")`, `clip("model/anim")`, `path("a/b")`, `name("x")`, `css(..)`, `html(..)`, `sound_clip(..)`; run-time keys `asset(T, t)`, `clip(t)`, `path(t)`, `name(t)`
- [script] key text collisions refused at build with both texts; a literal missing from the manifest: one log line, request fails with reason 1
- [script] `Str` type and component `Str` fields; `format("template", ...)` (`{}`, `{0}`, `{name}`, `{:.2}`, time specs, <= 16 values, 1000-byte cut); `Text.set_str`, `Text.append_str`, `Text.set_arg_str(u32, Str)`
- [script] casts `f32(x)`, `i32(x)`, `u32(x)`, `floor`; `Request.body_u32|body_i32|body_f32(name("field.path"))` read fields of a loaded asset body
- [script] soft refs: fields `Asset[T]` and `List[Asset[T]|Path|Name, Persistent]` bake from entity text as soft keys; table-of-contents streaming
- [script] components `CameraFrame { look: vec3 }` (auto-framing rig), `PhysicsBody`, `PhysicsJoint`, `PhysicsShape`, `PhysicsWorld { id: u8 }`, `BoneOf { set, bone }`, `SoundEmitter { clip: Asset[sound_clip], gain, looping, playing }`, `SoundListener { gain }`, UI `ClassSet`, `Look`, `TextRun`
- [convert] `entity_text_append`, `entity_text_include`, `format(..)` (numbers, bools), `output_alias(type, local, former)`; Rust `st_adb_converter_lib_b::output_alias`: old keys keep working with warning `game.alias`; alias clash refused
- [sound] converters `SoundBakeWav`, `SoundBakeOgg` (wav/ogg -> `sound_clip`); firewheel mixer runs offline with no device (system `sound.mix`)
- [project] `storuk.toml` `[journal] buffer_mb` (64), `patience_seconds` (60); `[areas] off = [...]`, `backend` ("vulkan"), `[areas.contracts] <area> = "<package>"` (physics = "st_physics_box3d_lib_r")
- [rust] prelude `App`, `Fault`, `InstallError`, `Phase`, traits `AppLogCategory`, `AppLogSink`, `AppStreamed`, `AppRemap`, `AppConverter`, `AppRows`, `AppLanguage`, `AppPrefab`, `AppInputArchetype`, `AppInputDriver`, `AppInputStage`, `Key`, `KeyList`, `AssetWord`, `EntityWord`, `MeshWord`, `ClipWord`, `PathList`, `LinkField`, `Rotation`, `KeySlots`, `RemapError`
- [rust] every engine crate as `storuk::st_<zone>_<kind>...`; aliases `stream_wants` (`Request`), `alias_format`, `swiftwing_remap`, `package`, `contract`, `implement`, `walker`, `layout`, `project`, `project_identity`, `convert_function`, `threads`, `trace_boot`; `storuk::trace::Book`, `Name::of_site`, `Name::site`
- [preset] `loot_table` (streamed game type, script reads `body_u32`/`body_f32`), `rust_parity` (Rust gameplay over generated `ScriptData` + script twin); template and presets spawn a `CameraFrame` camera
## changed
- [engine-api] `base.asset.get`: + column `aliases`; `log.*` side `any` -> `project`; `world.asset.add <asset>` takes `type:path` or `path`, refuses a non-entity type
- [script] narrow integer fields (u8/u16/i8/i16) read as u32/i32; overflowing write fails with "narrow integer field"
- [animation] domain `anim` -> `animation`; `DrawnPose` -> transform domain
- [collider] collider `FORMAT_VERSION` 2 -> `COLLIDER_MAKER` in the claim key; re-baked by `storuk run`
- [preset] `converters` streams by table of contents (`ChunkCell`, camera rings)
- [window] window on its own thread `storuk.window`; frame thread opts out of power throttling
## fixed
- [stream] unload gives memory back: budgeted destruction (256 objects / 32 MiB a frame), heap trimmed, device memory freed on a gfx worker
- [stream] Swiftwing rows, parts, chunk buffers and waiters grow live; a refused swap keeps the old manifest; cache reader reads assets larger than its slots
- [gfx] Vulkan/D3D12 assets larger than the upload buffer load through their own mapped buffer instead of `TooLarge`; bindless texture array grows up to the device limit
- [engine-api] `machine.service.list` refuses an unreadable discovery file
- [script] a failed script run leaves no tool process
- [service] a chain waiting for an asset stays waiting after an unchanged setup pass
- [build] a second `storuk run` of an unchanged project with no `Cargo.lock` reuses its library
- [run] `storuk run` waits out a script held for a moment by another process (scanner, indexer) instead of failing with os error 32
- [service] `chain add` and a restart pin chains on the files as they are, not on what the watcher has told so far; `chain list` skips a chain closing meanwhile
- [cli] `storuk project worker enable` waits for a live worker however long its first start takes; fails at once when it ends with an error; plain refusal reads `refused: <text>` (was `refused refused: <text>`)
- [gfx] Vulkan GPU waits (device idle, release, swapchain acquire) are bounded: a device that does not answer is `Timeout` naming what was waited for, never a hang
- [threads] the real-time group keeps its period under load: a blocking wait spins the last 5 ms before its deadline
## internal
- [crates] crates renamed to `st_<zone>_<kind>_<os>_<side>`; `storuk_abi` deleted; areas on rails (`areas.toml`)
- [rust] the facade is generated; bins link only the facade
- [build] validators in `checks/arch`; `storuk engine facade` (checkout only)

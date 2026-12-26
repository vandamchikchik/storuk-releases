---
version: alpha-12
prev: alpha-11
date: 2026-12-26
commit: 1ac63b54192c6a8f54f02448fefb58f3bb948458
range: v11..1ac63b541
breaking: yes
---
## breaking
- [engine] `[engine] version` of a project must equal `alpha-12`; an alpha-11 project is refused; migrate: `storuk engine set alpha-12` in the project folder, or set `version = "alpha-12"` under `[engine]` in `storuk.toml`; re-bake by running the project (`storuk run`)
- [project] `storuk::project!` takes the declarations of the root crate and of every crate it names; migrate: delete `pub use <crate>::__storuk_rows;` from `src/lib.rs`, name every crate that declares something: `storuk::project!(first, second);`
- [rust] a `vec3`, `quat`, `color`, matrix argument or result of a script function called from Rust, and such a field of a script kind, is `Vec3`, `Quat`, `Color { r, g, b, a }`, .. in Rust (was an array of numbers in calls); migrate: pass the type
- [rust] `BodyDef` has `safety_factor`, `allow_fast_rotation`, `enable_contact_recycling`, `is_enabled`; `ShapeDef` has `explosion_scale`, `enable_custom_filtering`, `enable_pre_solve_events`, `invoke_contact_creation`, `enable_speculative_contact`; migrate: end the literal with `..BodyDef::new(kind, at)` / `..ShapeDef::default()`
- [rust] component `PhysicsBody` has a field `safety_factor` (0 = default); migrate: write it, re-bake
- [rust] `Worlds::set_sleeping` is gone; migrate: `sleeping` of `Physics::world_settings` / `set_world_settings`
- [input] `input.control.set` on a virtual device counts every call: two equal steps of `mouse/scroll` or `mouse/delta` add up (the second was lost); migrate: do not repeat a step to be sure of it
- [language] a number format on a bool or a text in `format` / `log` of a script is a compile error (it did nothing); migrate: remove the format
- [animation] a weight outside 0 to 1 and a call for an entity nothing poses are refused; migrate: clamp the weight, call when the rig is there
- [api] `world.component.get` and `world.resource.get` refuse a field whose text is gone (it read as empty)
- [convert] a reference of a GLB to a texture without its index is refused; migrate: repair the file

## added
- [physics] settings of a world: `Physics::{world_settings, set_world_settings}` with `WorldSettings` (gravity, sleeping, continuous, warm starting, `contact_recycle_distance`, contact stiffness, damping and push speed, bounce, hit threshold, speed limit, gyroscopic tolerance), `set_world_substeps`
- [physics] options of a body: `safety_factor`, `allow_fast_rotation`, `enable_contact_recycling`, `is_enabled`, in `BodyDef`, by setters while the game runs, and as options of `PhysBody` (`safety_factor`, `fast_rotation`, `no_contact_recycling`, `disabled`)
- [physics] functions of the project the step asks: `World::{set_material_mix, set_custom_filter, set_pre_solve}`; `Physics::explode`
- [language] `elif let x = ..:`
- [language] `exp(x)`, `ln(x)`, `pow(x, y)`, on vectors per lane, in game scripts and converters (`log` stays the journal)
- [language] `==` and `!=` of enums, structs and keys (refused for a value with a text or a list in it)
- [language] `range(n)` in game scripts, as in converters
- [log] the game says which of its scripts do not compile, with the text of the compiler and what runs in their place, and when all compile again
- [docs] manual pages `physics.md` (bodies, queries, settings from Rust; a body that rocks; the 5 mm over a mesh) and `rust-crates.md` (a project of several crates); `language-values.md`: comparison, mathematics, components of Rust in scripts

## changed
- [log] `process.crash` names the module and the offset of the fault: `crashed: <kind> (<code>) at <module>+0x<offset>`
- [language] a kind of a script that holds a component or struct of Rust gets no Rust type, with a warning
- [convert] everything a GLB asks for and the engine leaves out is counted and warned about
- [adb] a `wait` that runs out names the files and folders that hold it

## fixed
- [physics] a hull that rocks on a few points and never sleeps: `contact_recycle_distance = 0` for the world or `enable_contact_recycling: false` for the body
- [physics] `Hull::from_points` and the collider converter never returned for points that lie almost in one plane: they give a hull or an error
- [physics] `Physics::overlap_shape`, `World::{cast_ray, overlap_aabb, overlap_shape, cast_shape, cast_mover_filtered}` did not link from the crate of a project
- [project] the worker fell when it took a rebuilt `game.dll`: the engine kept references into the library that was gone
- [project] declarations of two crates of one project (`storuk_rows!()` in both) collided
- [language] `after` naming a system of another script failed the build
- [language] a vector left of an operator was read after the right side was computed: `o.at * shift(o)`, where `shift` writes `o.at`, took the new value
- [language] a function of a script could not take a component declared in the Rust of the project
- [language] `vec3`, `color`, `Path`, `Asset` fields in a component of a script did not compile in the generated Rust
- [convert] a script refused for a name of Rust is compiled again when a build declares it
- [adb] `wait` no longer hangs behind a pass over the files that does not end, nor a restart of the worker behind the thread of the files
- [adb] a script that waits for a missing import is told as broken
- [adb] an unreadable holder file starts no second worker

## internal
- [check] `generic_ffi`: a function a project compiles itself does not call C code the engine keeps inside

## known
- [crash] a game that ends itself by an abort or a fail-fast (0xC0000409) may leave no dump ("the process did not ask for one"); seen on Windows build 26300, an abort does the same in alpha-10
- [physics] materials of single triangles of a mesh cannot be set from a project

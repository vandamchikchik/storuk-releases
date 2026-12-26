---
version: alpha-11
prev: alpha-10
date: 2026-12-26
commit: 1c24669cb1918dcacf05957bcb26ee91d7153dc6
range: v10..1c24669cb
breaking: yes
---
## breaking
- [engine] `[engine] version` of a project must equal `alpha-11`; an alpha-10 project is refused; migrate: `storuk engine set alpha-11` in the project folder, or set `version = "alpha-11"` under `[engine]` in `storuk.toml`; re-bake by running the project (`storuk run`)
- [convert] a project converter named as a converter of the engine is refused (was left out in silence); migrate: give it another name
- [convert] a shader that includes a file outside the asset base fails, naming the file; migrate: put the shared code into `in/` as a file whose first line is `// storuk:module` and `import` it
- [rust] the device and the display open after every `install`; `RenderOpened` is gone, what is declared after the installs is refused; migrate: declare in `install`, take the device from the resource `RenderDevice` in a system
- [rust] `Device::{new_ext, with_instance_ext}`, `ExtraExtensions` -> `Device::with_needs(desc, &GpuNeeds)`; migrate: a project declares by `app.gpu_needs(..)`
- [rust] `Create<C>`, `renderer_primitive_vulkan::create` are gone, `Render::set_renderer` takes the name of the renderer first, `Display::open` the needs and the renderer; migrate: a project declares its renderer by `app.renderer(RendererDecl { .. })` in `install`
- [rust] `Passes::add` returns a `Result`, `Passes::{iter, take}` and `Render::add_declared` give and take `DeclaredPass`, `Render::remove_pass` gives no pass back; migrate: declare by `app.pass(..)` or `app.direct_pass(..)`, handle the refusal
- [rust] `SwapchainMode` -> `OutputMode`, `PresentMode` moved to `st_render_gpu_proto_a`, `Swapchain::set_present_mode` -> `switch`; migrate: a project asks the resource `Output`
- [rust] `image_desc` of the graph takes the `TexDesc`; migrate: pass the description of the graph image
- [rust] `Built::run_envs` takes no list of environments, the binder carries them; the environment type of a pass and of a renderer must be unique; migrate: `env()` returns `self`
- [rust] `PipelineConfig` has a field `compile`; migrate: `compile: DEFAULT_COMPILE`

## added
- [gfx] `app.gpu_needs(|needs| ..)`: any Vulkan feature, extension or limit, required or preferred, and queues of the project; asked afterwards by `device.granted(..)`, `device.limits()`, `device.properties::<P>()`
- [gfx] `GpuQueue::submit`: long computing of the project beside the frames, from its own thread, on the device of the engine; `device.frame_waits(ticket)` orders a frame after it on the GPU
- [render] `app.renderer(RendererDecl { .. })`: a project puts its own renderer in the place of the engine's; streaming, camera, animation, physics, UI, debug lines and captures stay the engine's
- [render] `app.direct_pass(DirectDecl { .. })`: a pass on the graph of the frame itself: compute, storage images, mips, layers, cube maps, images kept between frames
- [render] sample counts of graph images, `resolve` and `resolve_depth`
- [render] the view of a frame tells place, look, view and projection of the camera beside `view_projection`
- [render] `geometry_of(resident)`: where the streams, indices and skin of a delivered mesh lie
- [render] resource `Output`: present mode and output mode switched while the game runs, what the window offers, why a mode was refused; `OutputMode::Scrgb`
- [engine-api] `render.output.get`, `render.output.set`
- [convert] modules of shaders: first line `// storuk:module`, taken by `import`; an edit converts every shader that imports it
- [convert] `PipelineConfig.compile`: `profile`, `capabilities`, `macros`, `args` of the shader compiler
- [project] preset `renderer`: own renderer with 4 samples, lamp with shadow, solver on its own queue, pass with a cube map kept between frames
- [docs] manual page `rendering.md`: drawing from the Rust code of a project
- [rust] `storuk::bytemuck`; `ToolProcess::args`

## changed
- [gfx] a required feature the GPU has not refuses the start, naming the need and the package
- [convert] the converters of the engine are made after the installs of the project
- [gfx] the device ends after the last of the display and the stream; one still held after the stop is told in the log (`render.device.end`)

## fixed
- [convert] a shader declared by `app.consumer_shader` in a project failed with "the source asks for a pipeline config the converter does not know"
- [rust] types in the signatures of the pass contract could not be named through the facade `storuk`
- [gfx] Vulkan validation messages told while the device ends were not counted in the verdict of the run
- [gfx] a recording that failed could free buffers a queue still used

## internal
- [build] the generated facade refuses a type of a hidden crate in a public signature unless the crate is marked `internal`

## known
- [crash] a game that ends itself by an abort or a fail-fast (0xC0000409) may leave no dump ("the process did not ask for one"); seen on Windows build 26300, an abort does the same in alpha-10
- [physics] `Physics::overlap_shape` and `World::{cast_ray, overlap_aabb, overlap_shape, cast_shape, cast_mover_filtered}` (the ones that take a closure) do not link from the crate of a project (LNK2019)
- [physics] `Hull::from_points` never returns for points that lie almost in one plane; drop such points before the call
- [language] `after` naming a system of another script fails the build; put the system in another phase
- [convert] a script that failed is not compiled again after the Rust library changed; `storuk retry <chain> ScriptHeader all`, or edit the script
- [physics] a resting hull may rock without end: contact recycling of Box3D cannot be switched off from a project
- [project] the worker may fall when it takes a rebuilt `game.dll`; `storuk project worker enable`
- [language] a `vec3` field in a component of a script does not compile in the generated Rust; declare the component in Rust

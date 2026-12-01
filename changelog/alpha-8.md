---
version: alpha-8
prev: alpha-7
date: 2026-12-01
commit: e51aa68a74d7ead45494acf4b0dfd4f2f19bbbe2
range: 1b1f179..e51aa68
breaking: yes
---
## breaking
- [engine] `[engine] version` of a project must equal `alpha-8`; an alpha-7 project is refused, the launcher `storuk.exe` hands a project to the install of its version; the base moves to `.dalaran/alpha-8-<kind>/`; migrate: `storuk engine set alpha-8` in the project folder, or set `version = "alpha-8"` under `[engine]` in `storuk.toml`; re-bake by running the project (`storuk run`)
- [script] script code cache `FORMAT` 36 -> 37 (slot and level codes of `log`); migrate: none, the cache is rebuilt by `storuk run`
- [convert] converter script `warn(text)` -> `warn(["category", ]"template"[, value ...])`: the template is a literal with `{}` slots, values are numbers, keys or texts (`input_name()`, `output_name(..)`, a `List[u8]`); `warn("no normals in " + input_name())` is refused; migrate: `warn("no normals in {}", input_name())`
- [trace] script construct `trace_message("text"[, n])` and Rust `storuk::trace::message!` / `message` removed; messages are records of the log rail (the Profile bus has none); migrate: `log("category", "text {}", n)` in scripts, `storuk::log::log!("category", "text {}", n)` in Rust
- [rust] `storuk::trace::{name_thread, spawn}` -> `storuk::thread::{name_thread, spawn}`; migrate: change the path
- [engine-api] `base.chain.retry` removed; `base.failed.retry <chain> <converter> <asset>` runs again the tasks of `base.failed.list` (`all` for converter or asset); `base.failed.list` columns: `waiting` dropped, `run` (u64) added; migrate: `base.chain.retry <chain>` -> `base.failed.retry <chain> all all`
- [engine-api] `trace.plot.conflict` trace message of a plot used with two units -> `warn` record of the log rail; migrate: read it with `log.entry.list`
## added
- [log] one log rail for the engine, the service, game scripts, converter scripts and Rust of a project: records of place + binary values, text made when read; levels `log`, `warn`, `error`; dot-separated categories with thresholds; 100 records a second a place, `suppressed` counted
- [log] files in `<project>/.dalaran/logs` (roles `service`, `game`, `cli`): segments, rotation, lz4 packing, one disk budget; `.dalaran/log.toml` (`[rotation]`, `[levels]`, `[profiles.<name>]`, unknown keys refused)
- [log] `storuk log tail [<n>] [<filter>]...`, `storuk log follow`, `storuk log export text|json [--to <file>]`; `storuk run --log <profile>|<category>=<level>` (repeated)
- [engine-api] domain `log`: `log.entry.list`, `log.entry.wait` (editor side, waits up to 300 s), `log.category.list|set`, `log.profile.list|set`, `log.level.reset`, `log.state.get`, `log.sink.list`
- [script] game constructs `log`, `warn`, `error` (`("category", )"template"[, value ...]`, values evaluated only when the record passes); converter scripts `log`, `error`; converter tool stderr lines are records of category `convert.tool`
- [rust] `storuk::log`: `log!`, `warn!`, `error!`, `scope!`, typed kinds (`Kind`, `Arg`, `Format`), `Registrar::log_category`, `Registrar::log_sink`; `storuk::thread`
- [engine-kind] engine kind `shipping` (`storuk run --engine shipping`): no log rail, no trace bus; a converter `warn` keeps its text for the failure text
- [profiling] Tracy is a sink of the log rail; trace bus messages are records
- [base] queue decides alone: memory rule (`[memory] limit_mb`), class `always` on a sequence (`always = true`, in `converters/sequences/*.toml`), a task waiting for a process or a deadline leaves the run queue and is woken by the exit; each run counts the heap, read streams and external processes it holds
- [engine-api] `base.task.list <chain>|all <state>|all` (kind, chain, converter, asset, state, since, ticks, waits, run, reason, held), `storuk tasks`; `base.memory.get` (limit, used, over); `chain.wait` lists running runs
- [base] a failure carries the reason the converter said before it (`warn` text) in `base.failed.list`, notes and problems; run scope `base.run` (chain, converter, input, run stamp); `[loops] run_warn_ms` (default 30000): a run older than this warns once
- [script] schedule `present` (after the frame group's propagation); component `DrawnPose` (world pose drawn this frame, read-only)
- [preset] `converters` preset opens through `storuk new --preset converters`
## changed
- [base] `storuk failed` / `base.failed.list`: lists tasks that are stopped and can run again; one retry verb with filters
- [engine-api] `lang.schedule.list`: three schedules -> four (`startup`, `fixed`, `frame`, `present`)
- [project] a pin (`base.toml`) of a chain folder that is going never makes the folder again
- [install] the user's list of installs is created when the machine has none, so `install.ps1` puts a fresh install on the launcher's list
- [build] `storuk.exe` of an engine host links `storuk_engine.dll` only (25 MB -> 3 MB); a host that imports no engine DLL is refused by the engine build
## fixed
- [convert] the end of a tool's error stream no longer wakes a waiting tool task; a missing folder has no files
- [service] an idle worker no longer wakes without a deadline; a real tool exit wakes a parked task before its deadline
- [base] `held_requests` plot moves with the stream's answers while requests wait
## internal
- [crates] new `storuk_log`, `storuk_log_api`, `storuk_log_boot`, `storuk_format`, `storuk_record`, `storuk_service_tests` (engine-path tests), `storuk_trace_testkit`, `storuk_tracy_pin`
- [guard] hosts derived from cargo metadata: a host links no engine crate of its own; raw `std::thread::spawn` in shipped code refused
- [agent] pipeline: skills `quests`, `accept`, `engine-review`; git pre-commit comment law; knowledge page `engine/logs.md`, references `engine-api/log.md`, `language/log.md`, `rust-api/log.md`, `rust-api/thread.md`

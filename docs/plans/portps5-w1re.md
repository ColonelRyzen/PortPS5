# Plan: portps5-w1re — wire runtime telemetry call sites

Bean: `portps5-w1re` (parent `portps5-r8mh`, M1). Queue Q2.

## Context

The telemetry core (`libc/src/Telemetry.cpp` + `Telemetry.hpp`/`TelemetryRuntime.hpp`, PR #78)
exists and is fully unit-tested (`telemetry_core_tests`, `telemetry_runtime_tests`), but no
production code calls it: `Start`/`Shutdown` are called by nobody, the presenter does not report
presents or latency, no guest-thread site reports progress, and the event/diagnostics-hook
producers are unwired. Until this lands, `tools/regress.py run` finds no telemetry log and the
M2 gate metrics (PRD F7/F9) cannot be produced.

Facts from `main` (verified 2026-12-11, worktree `../PortPS5-w1re`):

- `AudioMixer::Initialize` (`libSceAudioOut/src/AudioMixer.cpp:274`) already calls
  `PortPS5_Telemetry_SetAudioSource_nid_no_patch` — the established cross-prx pattern
  (verbatim `_nid_no_patch` C symbol, callee module links `libc`; `prx_cross_import_check`
  enforces it — `docs/spec/build-toolchain.md`).
- `ConfigStartup.cpp` is inside libc, so it may call the telemetry exports directly (same
  module); at that point it knows `installDir` and the resolved config.
- `ResolvedConfig` carries `installDir`/`titleId` but no pixel resolution; the window size is
  decided by the presenter (`DisplayWindow.cpp`, 60% of the display × `window_percent`), so
  the caller of `Start` that can pass a real resolution is the presenter after SDL display
  init, and warm/cold is known by the driver once the disk cache loads (M2 `portps5-8gdr`).
- The presenter's actual present site is `VulkanDevice.cpp:728` (`vkQueuePresentKHR`, already
  bracketed by `timing.Mark("queue_submit")`/`timing.Mark("queue_present")` — `PerformanceTimer.hpp`).
- Recompiler miss path: `Recompiler.cpp` `RecompileImpl` — `result.cacheHit` is false on a real
  compile. Pipeline creation: `GraphicsPipelineCache.cpp` (real `vkCreate*Pipelines` only on a
  cache miss). No disk cache / warm-up phase exists yet (M2 `portps5-8gdr`).
- Guest-thread per-tid bookkeeping lives in `libkernel/Pthread` (`GuestTid.cpp` tid
  allocation/free list). `docs/spec/threading.md` assigns the watchdog's guest-progress
  signal to "a per-tid heartbeat counter kept here."
- MsgDialog (`libSceMsgDialog/Export.cpp`) runs the NONE→INITIALIZED→RUNNING state machine;
  verification.md §4.3 notes dialogs "log text only and do not emit" — `dialog.open` is the
  numeric event that closes that gap (kind as number, no guest text).
- Telemetry exports are safe to call before `Start` (no-ops), so all per-frame/per-event sites
  may be wired regardless of startup order. `SetAudioSource`/`SetDiagnosticsHook` registrations
  made before `Start` are kept by design (`Telemetry.cpp:54-57`), so mixer/dialog/queue wiring
  may land before the Start call.

## Design decisions (rev 2 — incorporates the unraid design review + local citation checks)

0. **Ordering constraint (the crux, from the unraid review).** Events emitted before `Start` are
   dropped by design (every export is a no-op until `Start` — TelemetryRuntime.hpp header
   comment), and the presenter's `DisplayWindow::create` only runs inside the first
   `processFlip`/flip path — i.e. the first flip, and therefore the window, come AFTER warm-up
   blocks the first flip (`pipeline-cache.md`: "Before the first guest submission … blocks the
   title's first flip until they finish"). So a `Start` that runs at first window init loses
   boot-time `pipeline.create`/`spirv.compile` events, and a `Start` that runs before warm-up
   cannot know the window size. Resolution: the driver takes the `Start` call at its init point
   (below), and the presenter path is NOT the `Start` owner.
1. **Start**: called once at the **end of driver device construction** (`VulkanDevice.cpp`
   constructor, after the pipeline-cache creation — desktop review: at the `vkGetDeviceQueue`
   line warmCache is not yet knowable; the cache ctor is what makes it real). Via the verbatim
   import. `Start` is already idempotent (`Telemetry.cpp:97` returns early on a second call), so
   re-construction can never write a second `run.start`. Its
   five parameters, each genuinely knowable there:
   - `installDir`: from `Config::Loader::Get()` (verbatim export, configuration.md:101 — the
     loader already carries it: `ResolvedConfig::installDir`).
   - `width/height`: the window's real drawable size when a window is attached at construction
     (`getDrawableSize` — the constructor already requires it non-zero on that path, desktop
     review); when the first construction happens without a window (first-submission path),
     fall back to SDL display bounds × `config.display.windowPercent` (DisplayWindow.cpp's own
     sizing formula; the window is deterministic until resize).
   - `warmCache`: whether the driver's pipeline cache loaded persisted records (0 today — no
     disk cache until `portps5-8gdr`; the parameter is real the moment that bean lands).
   - `audioDevice`: "wasapi-default" — configuration.md's schema has NO `[audio]` key (only
     `[display]/[input]/[workarounds]/[debug]`), so the value is the fixed host default; the
     mixer opens wasapi (`SDL_setenv("SDL_AUDIODRIVER", "wasapi", 0)`); "none" stays reserved
     for a disabled-audio mechanism that does not exist yet.
2. **NotePresent + SetVideoLatencyMs**: in the driver's present path, at `VulkanDevice.cpp`
   after the actual `vkQueuePresentKHR` returns (its own present loop = "the presenter" — it
   owns the SDL window per input.md §260). Latency = submit→present return plus in-flight
   images (the existing `PerformanceTimer` marks). Cross-prx via verbatim imports.
3. **NoteGuestProgress**: at the futex-core wake side (`FutexCore::WakeSingle`/`WakeAll` — the
   single wait/wake core every guest sync mechanism loops on, threading.md "Futex core"): a wake
   is the smallest defensible "guest-visible forward step", and it is the only site that fires
   repeatedly in a healthy run. Tid allocation alone would arm the watchdog once and then
   false-trip `GuestStall` 30 s later (a created-then-idle 60 s thread must NOT softlock —
   unraid review Q3). Cross-prx libkernel→libc, verbatim import; `libkernel` links `libc`
   (CMake:56). Cost: an atomic store per wake (Telemetry.hpp: "Watchdog counters are atomics so
   guest threads never block on it").
   Accepted residual risk (desktop review, both passes): a wake with zero waiters is a
   sync-publish moment, not proof a guest thread advanced — it can only under-report stalls,
   never invent one; and a title that syncs once at boot then goes quiet for >30 s trips
   `GuestStall` per the letter of the disjunctive spec (verification.md:168), which the desktop
   review judged spec-correct ("the code matches the spec exactly"). Accepted, documented here.
4. **Events**: `pipeline.create` at the four real vk-creation sites (misses): `Pipeline.cpp:165`,
   `GpuColorTransfer.cpp:38`, `TextureDetiler.cpp:112`, `VulkanDevice.cpp:869`.
   `spirv.compile` is emitted **driver-side** at the two `ShaderRecompiler::Recompile` call sites
   (`Driver.cpp:370/:499`) when `result.cacheHit == false` — semantically identical to
   "compileVariant actually ran" (a hit returns without compiling) but keeps the recompiler core
   free of telemetry imports (core purity; the core lib's own test binaries then stay untouched).
   `warmup.end` where the disk-cache warm phase will end (M2 `portps5-8gdr) — the call site is
   created now, firing only when a warm phase exists; `dialog.open` at `sceMsgDialogOpen`'s
   transition to RUNNING (Export.cpp:300→320) with numeric `kind` — NOT at
   `sceMsgDialogInitialize` (library init, no dialog). Other dialog modules stay with
   `portps5-7qon`.
5. **Diagnostics hook**: the driver's queue setup (`vkGetDeviceQueue`, `VulkanDevice.cpp:461`)
   registers the process-wide hook via `SetDiagnosticsHook`; the hook writes per-queue state
   (queue id, pending submits) through `Event`. `SetDiagnosticsHook` keeps a pre-`Start`
   registration, so this is order-safe. Hook signature is `void (*)()` — it captures queue
   state itself.

## Acceptance Criteria

- [x] `Start` called once at start-up after config load, with resolution, cache state and audio device
- [x] Presenter calls `NotePresent` and `SetVideoLatencyMs` per present
- [x] A guest thread progress site calls `NoteGuestProgress`
- [ ] `pipeline.create`, `spirv.compile`, `warmup.end` and `dialog.open` events emitted at their sites
      (all wired except `warmup.end`, whose warm phase is M2 `portps5-8gdr`)
- [x] A queue registers the diagnostics hook
- [x] `prx_cross_import_check` passes; no APS5_VABI changes (no host export gains a guest caller)
- [x] Telemetry unit tests extended for the new wiring paths where host-testable

## Out of Scope

- Results JSON schema changes.
- Disk pipeline cache + warm-up phase itself (`portps5-8gdr`); display key wiring (`portps5-dtwf`).
- `crash` producer (`portps5-yhj7`), frame breakdown (`portps5-hfiw`), `perf.violation` (`portps5-aifo`).

## Worker usage

- **unraid** (56B Q4_K_M, 131K, via HTTP bridge): DONE — design cross-check against the pasted
  evidence, saved at `/tmp/w1re-review-unraid.md`. It found three real issues, all folded into
  rev 2: (a) tid-allocation `NoteGuestProgress` arms-then-false-trips (→ wake-side site);
  (b) MsgDialog INITIALIZED-vs-OPEN site error (→ Open transition);
  (c) events before `Start` drop, so the Start site must precede warm-up (→ Start moved to
  driver init, with every parameter knowable there). Its test plan is adopted below.
- **desktop** (Qwen4-35B via strata): DONE — Start-site re-check (its verdict: `Start` must sit
  at END of device construction, after the pipeline-cache ctor, and use the real drawable size
  the windowed path already requires — folded into rev 2/decision 1) and the wake-side
  confirmation (delivered wake = valid forward step; the boot-sync-once-then-quiet false-trip is
  the literal disjunctive spec behaviour — documented under decision 3).
- **t5810**: DEAD (no route to host).

## Implementation cards (workers author code as `git apply`-clean diffs; integrator verifies
and applies — worker-input-integrity rule)

- **unraid card 1** (driver-side, running): Start at end of device construction; diagnostics-hook
  registration; NotePresent + SetVideoLatencyMs at the vkQueuePresentKHR return site;
  `pipeline.create` at the four vk-creation sites; `spirv.compile` driver-side at the two
  recompile call sites on `!cacheHit` (recompiler core untouched). Prompt: `/tmp/w1re-prompt-unraid-impl.txt`.
- **futex+dialog+test card** (queued for unraid after card 1 — single stream): FutexCore wake-side
  `NoteGuestProgress`; `dialog.open` at the MsgDialog RUNNING transition; the dialog end-to-end
  test. Prompt: `/tmp/w1re-card-desktop-tests.txt`. (Was destined for desktop; desktop and t5810
  both down.)
- **Integrator (me)**: verify every diff against the real files before applying (worker quotes
  are untrusted until checked), apply, build native, run the gtest suites (this machine runs the
  native toolchain; MinGW is CI), write the driver-side falsifying tests, then send the full
  diff back to unraid for the pre-PR review.

## Tests (per unraid review, adopted; GTest via `portps5_add_gtest`)

Existing coverage to not regress: `telemetry_core_tests` (record schema, first-present baseline,
30 s boundary, latch, present check gated on first present, run.end finality, synthetic stalled
thread, underrun deltas, A/V offset) and `telemetry_runtime_tests` (Start/Shutdown lifecycle on
disk, nothing after run.end, audio source registered pre-Start is sampled).

New falsifying tests, one per wiring decision:
1. Start: `run.start` is the first record and carries the real resolution/cache-state/device
   values (`telemetry_runtime_tests`).
2. NotePresent: a synthetic present writes a `frame` record and arms the present half
   (`telemetry_core_tests`; end-to-end flip test where the harness can run — lavapipe).
3. NoteGuestProgress: a thread created then idle 60 s with no further progress must NOT emit
   `softlock` reason 2 (`telemetry_core_tests` — synthetic clock already supports this shape).
4. Events: a recompiler/pipeline-cache miss emits `spirv.compile`/`pipeline.create`; a hit emits
   neither (`recompiler_golden_tests`/`agc_driver_graphics_tests` or their nearest existing suite).
5. Hook: a hook registered before `Start` is invoked on a watchdog trip (`telemetry_runtime_tests`).
6. dialog.open: `sceMsgDialogOpen` emits `dialog.open` with numeric kind; `sceMsgDialogInitialize`
   does not (MsgDialog suite).

## Summary of Changes

TBD — fill when implementation lands.

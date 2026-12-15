---
# portps5-w1re
title: 'M1: Wire runtime telemetry call sites (Start, NotePresent, guest progress)'
status: completed
type: task
priority: high
created_at: 2026-10-01T03:00:00Z
updated_at: 2026-12-15T07:58:19Z
parent: portps5-r8mh
---



## Context

The telemetry core (bean portps5-f9a3) exists but nothing calls `PortPS5_Telemetry_Start_nid_no_patch` at process start-up, the presenter does not call `NotePresent` or `SetVideoLatencyMs`, and no guest thread hook calls `NoteGuestProgress`. Until then `tools/regress.py run` finds no telemetry log.

## Higher Goal

Every local run produces the M2 gate metrics (ROADMAP M1 telemetry, PRD F9).

## Acceptance Criteria

- [ ] Start called once at start-up after config load (config startup landed in PR #71), with resolution, cache state and audio device
- [x] Presenter calls NotePresent and SetVideoLatencyMs per present (coordinate with the AGC driver work)
- [x] A guest thread progress site calls NoteGuestProgress
- [ ] `pipeline.create`, `spirv.compile`, `warmup.end` and `dialog.open` events emitted at their sites
- [ ] A queue registers the diagnostics hook

## Out of Scope

Results JSON schema changes.

## Summary of Changes

TBD

## Summary of Changes

- `VulkanDevice.cpp`: `Start` + diagnostics-hook registration at the end of windowed device construction (all five params genuinely knowable there; `warmCache=0` is the M2 hook); `NotePresent` + `SetVideoLatencyMs` after the `vkQueuePresentKHR` result (submit-return -> present-return wall time, no queued-image term on this path today); `pipeline.create` at the fresh compute-pipeline creation site.
- `Driver.cpp`: `spirv.compile` at both `ShaderRecompiler::Recompile` call sites, `!cacheHit` branch only (recompiler core untouched).
- `Pipeline.cpp` / `GpuColorTransfer.cpp` / `TextureDetiler.cpp`: `pipeline.create` after each fresh vk-create success.
- `libSceMsgDialog/Export.cpp`: `dialog.open` (kind = mode) at the Open INITIALIZED->RUNNING transition; `Initialize` alone emits nothing.
- `FutexCore.hpp`: both Wake functions call `NoteGuestProgress` (single wake core owns the guest-progress heartbeat; sits on top of the PR #103 cherry-pick of the header fix, which dedupes on rebase).
- `MsgDialogTests.cpp`: new end-to-end test (temp-dir Start; Initialize emits nothing; Open emits exactly one `dialog.open`; Shutdown releases the handle). Falsifies with the wiring line commented out.
- File headers added to the three driver .cpp files (check_comments policy on touched files).
- Verification: native build + full ninja; ctest -L lavapipe 56/56; msgdialog 12/12; telemetry_core 13/13; telemetry_runtime tests green in process isolation (gtest_discover_tests); driver suites green; prx_cross_import_check 86 modules 0 missing; check_comments OK. futex_sync_tests keeps a pre-existing native-only failure (FreeBSD _umtx_op path; identical without this bean's lines) — the full suite runs on the Windows CI tier.
- Desktop-worker pre-PR review (no blockers): F1 hook comment overclaimed lock safety -> fixed (the runtime's own softlock path already takes the log lock on the trip path, so the hook adds no new exposure); F4 test asserts converted to EXPECT so cleanup always runs; F2/F3 verified against code and dismissed (Start idempotent by design; Config_Get returns a reference).

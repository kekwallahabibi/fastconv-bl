---
name: blood-architecture
description: Use when designing new Blood packages, domain types, effect boundaries, CPU/GPU pipeline backends, or larger refactorings in fastconv-bl.
---

# Blood architecture (domain-first, effect-typed & lazy)

Run this checklist in order before writing implementation code. Also keep [`.agents/skills/blood/SKILL.md`](../blood/SKILL.md) handy for exact Blood syntax and `std` signatures.

## 1. Domain types first (`pkg/domain`)
1. Model data, states, invariants, and error types completely in `pkg/domain` (`package.blood` with `caps: []`) — **zero `needs`**, zero I/O, zero FFmpeg, zero OS or GPU dependencies.
2. **Make illegal states unrepresentable:**
   - Replace combinable booleans and `Option` chains with narrow `@derive(Copy)` enums (keep `Copy <= 64 B`) and validated constructors (`from_*` / `new` over `priv` struct fields).
   - E.g. `ExecutionPlan.GpuZeroCopy` must statically reject CPU filters and audio at compile time.
   - Use `linear struct` for resources that MUST be explicitly committed, closed, or released (staging files, encoder sessions, GPU contexts) — never rely on callers remembering cleanup.
   - Use `Option<T>` instead of sentinel values (`0`, `MAX`, `""`).
3. Define closed, explicit error enums/types for every forbidden state (`fails { DomainError }`); no silent fallback as a substitute for a clean error type.

## 2. Get the type & effect design approved
Before writing boundary or pipeline code, show the user:
- the proposed domain types, `priv`-field invariants, and `linear` resources;
- which illegal states become compile-time impossible;
- the exact `needs { ... }` and `fails { ... }` signatures at package boundaries;
- which package owns which responsibility (`workspace.blood` / `package.blood` `caps`).

Start implementation only after approval.

## 3. Isolate the system boundary (`pkg/probe`)
1. Parse and validate external input (CLI args, paths, filesystem metadata, media headers, hardware capabilities, driver flags) **exactly once** in `pkg/probe`.
2. Declare explicit granular effects (`needs { std.sys.Fs, std.sys.Env }`) — never widen `Host` or use `std.os.Libc` where `std.sys.*` exists. This makes `pkg/probe` 100% unit-testable with `provide { std.sys.MemFs }` and `provide { std.sys.Env.Test }`.
3. Convert raw external input straight into validated `fastconv.domain` types at the boundary.
4. No repeated defensive validation or path reopening in `pkg/pipeline`.

## 4. Concrete backends, no speculative traits (`pkg/pipeline`)
1. Implement concrete modules first (`cpu`, `gpu.nvenc`, `gpu.vaapi`, `gpu.videotoolbox`, `gpu.mediacodec`) with an explicit exhaustive `match` on `ExecutionPlan` (no `_ =>` wildcard hiding new variants).
2. **Laziness protocol:** no `trait`, generic abstraction, factory, or wrapper layer for a single caller. Introduce a shared abstraction only when multiple concrete backends genuinely require it.
3. **Structured concurrency:** use `std.tasks` (`par_for_chunks_mut`, `par_map_dynamic`, scoped tasks, `race`) with deterministic test coverage via `provide { std.tasks.Tasks.Deterministic }`.
4. **No silent CPU fallback:** a failing GPU path fails with a clear, root-cause `PipelineError`.

## 5. Thin orchestration (`pkg/cli` / `pkg/fx-cli`) & boundary check
1. `pkg/cli` and `pkg/fx-cli` only parse invocations, `provide` concrete host layers at `main()`, wire `probe` → `domain` → (`filters` →) `pipeline`, and map errors to exit status (`pub fn main() -> u8`).
2. Check package boundaries against `AGENTS.md`:
   - `pkg/domain`, `pkg/filters`, and `pkg/deps/fc-*` have `caps: []`, zero `needs`, and zero external side effects.
   - `pkg/probe` and `pkg/pipeline` depend only on `fastconv.domain` + `fc.*` leaves, never on each other.
   - **Zero `unsafe` in `.blood`.** Native C/GPU bindings require an explicit `ffi: Ffi { symbols: [...] }` manifest allowlist in an isolated GPU/FFI package and an `AGENTS.md`-level policy entry; default CPU builds never depend on `ffi` or `std.Unsafe`.
3. Visibility & docs discipline:
   - Write explicit `pub` on exported items/fields and `priv` on hidden items/fields (never leave new helpers bare).
   - Keep `///` doc comments accurate and verifiable via `blood map --docs` / `blood show --docs`.
   - Comment only the *why* of real driver/codec/OS quirks — never restate obvious code.

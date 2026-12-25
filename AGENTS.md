# fastconv-bl — engineering rules

`fastconv-bl` is a 100% **Blood** (Anomaly) CPU/GPU media converter. Keep the architecture flat, explicit, effect-typed, and provably correct.

> **Blood toolchain note:** Blood (`anomalyco/blood`) is early pre-alpha (`0.x`, currently targeting `v0.0.23+`) with no backward-compatibility guarantees before 1.0. Follow the official Blood agent guide in [`.agents/skills/blood/SKILL.md`](.agents/skills/blood/SKILL.md) (and `blood guide <topic>`) for live syntax, `std` signatures, and compiler idioms. Never write Rust, Python, or shell glue where Blood belongs.

## Package routing & allowed workspace deps

All members are declared in `workspace.blood`, each with its own `package.blood` and explicit least-privilege `caps`.

| Package | Path | `caps` | Role | Allowed workspace deps |
| :--- | :--- | :--- | :--- | :--- |
| `fastconv.domain` | `pkg/domain` | `[]` | Pure data models, invariants, narrow enums, validating constructors, error types (zero `needs`, zero I/O, zero GPU, zero FFmpeg) | none |
| `fastconv.probe` | `pkg/probe` | `[.Fs, .Env]` | System boundary: parse and validate external input once (CLI args, filesystem, media headers, HW detection) via explicit `needs`/`fails` | `fastconv.domain`, `fc.*` leaf foundations |
| `fastconv.pipeline` | `pkg/pipeline` | `[.Fs, .Scheduler]` (GPU sub-pkg: scoped `ffi`) | Concrete CPU/GPU backends for validated `ExecutionPlan`s (`std.tasks` structured concurrency, SIMD, zero silent CPU fallback) | `fastconv.domain`, `fc.*` leaf foundations |
| `fastconv.filters` | `pkg/filters` | `[]` | Pure spatial/temporal/audio filter chains & pixel/sample transforms (zero `needs`) | `fastconv.domain`, `fc.*` leaf foundations |
| `fastconv.cli` (`fastconv-bl`) | `pkg/cli` | `[.Fs, .Env, .Stdio, .Tty, .Clock, .Scheduler]` | Thin binary orchestrating `probe` → `domain` → `pipeline` | `fastconv.domain`, `fastconv.probe`, `fastconv.pipeline` |
| `fastconv.fx` (`fastconv-bl-fx`) | `pkg/fx-cli` | `[.Fs, .Env, .Stdio, .Tty, .Clock, .Scheduler]` | Filter-extended CLI binary (`probe` → `domain` → `filters` → `pipeline`) | `fastconv.domain`, `fastconv.probe`, `fastconv.pipeline`, `fastconv.filters`, `fc.*` leaf foundations |
| `fastconv.ffi` | `pkg/ffi` | `[.Fs, .Scheduler]` (`@export`, `abi.C`) | C ABI bridge (`--emit cdylib/staticlib --emit-header`) for external/mobile callers | `fastconv.domain`, `fastconv.probe`, `fastconv.pipeline`, `fastconv.filters`, `fc.*` leaf foundations |
| `fc.*` leaf packages | `pkg/deps/fc-<slug>` | `[]` | Zero-external-dependency, zero-`needs` pure Blood foundations (e.g. `fc.wav`, `fc.png`, `fc.jpeg_dec`) | only lower `fc.*` foundations; never `fastconv.*`, `ffi`, `apps`, or `tools` |
| `apps/*` | `apps/desktop`, `apps/mobile` | minimal explicit `caps` | Native GPU desktop UI (Blood `ui` package) and optional mobile frontends | `fastconv.domain`, `fastconv.probe`, `fastconv.pipeline`, `fastconv.filters` (or `fastconv.ffi`) |
| `tools/*` | `tools/verify`, `tools/bench`, `tools/fixtures` | `[.Fs, .Process, .Env, .Stdio, .Clock, .Scheduler]` | Local Blood automation (verify gate, fixture generation, fair `ffmpeg` head-to-head benchmarks) | `fastconv.domain`, `fastconv.probe`, `fc.*` leaf foundations |

## Hard invariants

1. **100% Blood, not an FFmpeg wrapper.** Write every package, codec, CLI, UI, and repo tool in Blood (or data-in-Blood manifests `workspace.blood` / `package.blood`). Never spawn `ffmpeg`/`ffprobe` in `pkg/` or `apps/`. `ffmpeg` is allowed only in `tools/bench` and `tools/fixtures` as an external benchmark opponent and synthetic video fixture generator — to measure the baseline our native Blood CPU/GPU path must beat. Keep GitHub Actions YAML thin; no new `.sh`, `.py`, or Rust code in the repo.
2. **Make illegal states unrepresentable.** Use narrow `@derive(Copy)` enums (keep `Copy <= 64 B`), `priv` struct fields with validating `from_*`/`new` constructors, `linear struct` for must-close/must-commit handles, and `Option<T>` instead of stacked booleans or sentinels (e.g. `ExecutionPlan.GpuZeroCopy` must statically reject CPU filters and audio). Enforce pure packages via `caps: []` in `package.blood` and zero `needs` on signatures.
3. **Boundary discipline.** Parse and validate external input (CLI args, filesystem, media headers, driver/system APIs) exactly once in `pkg/probe`, declaring exact `needs { ... }` and `fails { ... }`. From `pkg/domain` onward only valid domain types exist. Keep `pkg/domain`, `pkg/filters`, and `pkg/deps/fc-*` strictly effect-free (`caps: []`, no `needs`).
4. **Laziness protocol & Blood idioms.** No `trait`, wrapper, or abstraction layer for a single caller; no speculative hooks, no `@deprecated` compat layers, no legacy shims. Use explicit `pub` on exported items/fields and `priv` on hidden items/fields (never leave new helpers bare). Comment only the *why* of real driver/codec/OS quirks; keep `///` doc comments live and queryable via `blood map --docs` / `blood show --docs`.
5. **Prove it works.** A task is done only when the full Blood verification gate is green: `blood check`, `blood lint`, `blood test` (including property tests / `verify` models where applicable), and `blood build` for affected binaries. Conversions and optimizations also need real throughput (FPS / MB/s), target format verification, and the actual hardware path demonstrated on `fixtures/` (plus `blood profile --alloc --heap-live` for hot paths).
6. **Fix root causes.** No silent fallbacks (especially no silent CPU fallback on failed GPU setup), no swallowed errors (`catch { _ => ... }` / discarded `?`), no workarounds masking driver/parser bugs. Always handle explicit failure types (`fails { ... }`) and let callers see the root cause.
7. **Zero `unsafe`, strict FFI & lint policy.** Blood enforces compile-time memory ownership with **zero `unsafe` blocks** in `.blood`.
   - Default CPU builds and all `pkg/domain`, `pkg/probe`, `pkg/filters`, and `pkg/deps/fc-*` packages must have **no `ffi` block**, **no `std.Unsafe`**, and **no `allow_ffi: true`**.
   - Native GPU/driver bindings (e.g. NVENC/NVDEC, VAAPI, MediaCodec) and the `pkg/ffi` C ABI bridge must live in isolated packages with explicit `ffi: Ffi { symbols: [...] }` manifests (exact symbol allowlists, never unrestricted wildcards), explicit `allow_ffi: true` / `Grant` entries, and `std.Unsafe` (for `std.ffi.Ptr`/`MutPtr` raw reads/writes) strictly confined to the narrowest possible C-boundary module — documented in this file whenever added.
   - Workspace lint config lives in [`blood-lint.json`](blood-lint.json). All checks must pass `blood check` and `blood lint` with zero warnings/errors. Never leave `dbg(...)` in production code. Keep `@overflow(trap)` (Blood's default); `@overflow(wrap)` is allowed only on isolated wrapping hash/CRC/ring math.
8. **License policy (default build).** `fastconv-bl` is **AGPL-3.0-only** ([`LICENSE`](LICENSE)). External Blood packages pinned in `package.lock` (including official `.Blood` packages from `anomalyco/blood`, which are MIT) must use permissive licenses (MIT, Apache-2.0, BSD-2/3-Clause, Zlib, ISC, Unlicense, CC0, MPL-2.0) or AGPL-compatible copyleft (AGPL-3.0, GPL-3.0, LGPL-3.0, including dual licenses like `AGPL-3.0-only OR Commercial`). Forbidden: missing/unknown licenses, purely proprietary or non-commercial-without-AGPL licenses, and incompatible copyleft (e.g. `GPL-2.0-only`). Every `package.lock` addition must be license-audited before merge.
9. **Fair benchmarks (no preset cheating).** Do not win by dropping compression or quality while `ffmpeg` runs its slow default. Compare the same compression class for lossless formats (both Deflate, or both uncompressed/PackBits). For lossy formats (AVIF, JXL, WebP, JPEG, audio), keep file size and PSNR/SNR in a comparable range — no 5–10× larger output just to make the bar faster. Cap worker concurrency (`BLOOD_THREADS` / `ResourceBudget`) for memory-hungry 4K codecs so peak RAM stays disciplined. Note that Blood release builds keep integer overflow checks by default (`@overflow(trap)`).
10. **Help text & docs track implementation.** Every CLI command, flag, format, codec, and backend has `--help` text and `///` doc comments matching what is actually implemented. Add or remove a feature, update every help string and doc comment mentioning it in the same commit. `--help` never advertises an unimplemented or removed format or flag. Each command gets its own help entry; none falls back to generic usage.
11. **Placement & labelling.** Every verify/bench claim names its host, `blood --version`, `ffmpeg -version`, `BLOOD_CPU`, and build profile/target. Canonical `STATE.md` numbers come only from a SCHWARZBAER2-class host (i7-6700 + RTX 2060, ffmpeg n9.1); laptop numbers (no NVIDIA) are local-dev evidence for PR bodies only, never the canonical table. Blood build caches (`.blood/`, `~/.cache/blood`, `BLOOD_PKG_CACHE`) must live on local disk, **never on CIFS/NAS**; the NAS holds only shared clones, shared fixtures, Noteboards, and evidence dumps.

## Blood inner-loop & finish workflow

```sh
blood load .                                       # bind checkout once (.blood/store or $BLOOD_DB)
blood test -k 'name' pkg/domain/plan_tests.blood   # fast incremental inner loop (auto-syncs edits)
blood check && blood lint                          # mandatory finish gate (covers untested code)
blood test --all-reaching                          # full test suite (+ --seeds / --guard as needed)
blood build fastconv.cli.main -o fastconv-bl       # verify native binary builds cleanly
blood map pkg/domain --docs                        # inspect live signatures & docs
blood show --docs fastconv.domain.ExecutionPlan    # inspect one definition
```

## Subsystem & Review-Prevention Rules

Before editing any subsystem and again before PR handoff, read the matching `R-*` sections in [`RULES.md`](RULES.md) (via its Quick Lookup table). `RULES.md` distills recurring defects caught across 120+ `fastconv` PRs (CodeRabbit, Macroscope, agent OCR, and Phase-B Behavioral Verifiers) and translates every guardrail to 100% Blood so `fastconv-bl` avoids those defects from day 1. Every issue confirmed during `$babysit` must also be folded back into `RULES.md` before handback, per `R-PROC-01`.

## Git workflow

No direct changes or commits on `main`. Before and after every task:
1. **Check the branch:** `git branch --show-current` before any edit.
2. **Create a branch:** if on `main`, first `git checkout -b feat/<short-name>` or `fix/<short-name>`.
3. **Verify & PR:** merge every feature and fix via PR only after green `blood check`, `blood lint`, `blood test`, and `blood build`. Use the project skills in `.agents/skills/` (`blood`, `blood-architecture`, `prove-it-works`) and global skills in `~/.agents/skills/` (`orchestrate`, `benchmark`, `babysit`, `cleanuptree`, `queue-features`, `rebenchmark-main`).
4. **Clean up after merge:** `git checkout main`, `git pull`, `git branch -d <branch>`.

Note: a local `.git/hooks/pre-commit` hook (template in `.githooks/pre-commit`) blocks accidental commits on `main`.

## Model & delegation discipline

- **Decisions vs loops:** use expensive/limited models for decisions, architecture, deep performance audits, and final diff reviews (1–2 turns). Cheap/unlimited models do the loops: coding, compiling, `blood check`/`blood lint` sweeps, tests, fixtures, benchmarks, rebases, merge conflicts, and PR babysitting.
- **Hardware topology & placement:** botop1-HP (coordinator, UI builds, pipeline-heavy work) and botop2-MD (light-package/research/verify slots; 5.7 GiB RAM) are the 24/7 hosts; SCHWARZBAER2 (`8e349479-3951-48fa-94ad-4465ab2f3241`) is the canonical-bench/NVENC host; Diskstation0 (`~/NASDaten/Bo/Code/`) holds shared fixtures, Noteboards, and evidence dumps. Keep `~/.cache/blood`, `.blood/`, and `BLOOD_PKG_CACHE` strictly local on each host (never on CIFS). Pin `BLOOD_JOBS=2` per worker on laptop hosts; use `BLOOD_CPU=generic` only when targeting pre-Haswell/non-AVX2 CPUs (default is `x86-64-v3`).
- **Architect → worker → reviewer:** the expensive model designs the Blood types, effects (`needs`/`fails`), and package boundaries and delegates implementation to a cheap model in an isolated worktree (`isolation: worktree`) with exact paths, package APIs, and edge cases. The cheap model runs `blood check && blood lint && blood test` (never parallel benchmarks across worktrees). The expensive model reviews the resulting diff before merge.
- **Benchmark handoff → separate worker:** performance, codec, or conversion changes get a dedicated serial benchmark pass (fair head-to-head against `ffmpeg` → validated numbers in `STATE.md`) before the `$babysit` PR thread. Run the two threads serially, never concurrently. Only `perf_impact: no` changes are exempt (unwired scaffolds, bit-identical ABI/UI plumbing, docs-only updates). Always measure a clean committed SHA before recording `STATE.md` numbers.
- **PR hygiene (mandatory):** never merge while GitHub CI or CodeRabbit is still running; resolve every CodeRabbit thread before merge (`0 unresolved`); only after green CI and finished CodeRabbit, squash-merge, update `main`, and delete the local branch/worktree.
- **Pre-PR hardening (especially cheap models):** apply [`RULES.md`](RULES.md) for all touched subsystems — cap allocations before growing buffers (`Vec.with_capacity`, `reserve`, `@budget`), use exclusive atomic staging with `linear` rollback handles (`defer`/`errdefer`), reject path aliases in `pkg/probe`, never swallow decode errors, buffer file I/O, keep `package.lock` and `workspace.blood` in sync, and run `blood check && blood lint && blood test --all-reaching` across every workspace member.
- **Babysitting is never a subagent:** `$babysit` (and any PR watch) runs in a top-level thread of the executing model — delegated children cannot hold PR watches.
- **Read-only spelunking:** use `blood map --sig`, `blood show --docs`, and `blood guide` (or delegate a read-only researcher) instead of guessing `std` or `pkg/` APIs.

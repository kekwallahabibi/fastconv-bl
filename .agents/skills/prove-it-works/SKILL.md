---
name: prove-it-works
description: Use before completing any feature, bugfix, or performance tuning in fastconv-bl to objectively prove correctness, throughput, memory discipline, and hardware execution in Blood.
---

# Prove it works

No task is complete until every relevant proof is backed by real terminal output.

## 1. Static, lint & test verification (mandatory)
From the repo root, run the full Blood finish gate. Every step must be green:

```sh
blood check
blood lint
blood test --all-reaching
blood build fastconv.cli.main -o /tmp/fastconv-bl-check   # (and any other affected entrypoints)
~/.local/share/agent-config/bin/check-fastconv-rules-sync --repo . --base origin/main
```

**Attack the premise:** if 2+ fixes sharing the same assumption fail the same test, gate, or oracle, stop patching — state the premise, run one direct falsifying check against spec bytes or an external oracle (`ffmpeg`/`ffprobe`/`djpeg`/`flac -t`/`libwebp`), and fix the root cause (encoding the lesson in structure/tests first per `R-PROC-01`).

For parser, codec, arithmetic, or concurrency changes, also run targeted high-assurance checks:
- **Property & fuzz testing:** `blood test --seeds 0:64 <target>` (or `--fuzz 5s`) and `verify.property` / `verify.compare` differential checks against reference models.
- **Model checking:** `verify` finite-state `Model<S, A>` explorations (`explore`, `conform`, `linearizable`) for state machines, schedulers, and streaming writers.
- **Sanitizers & overflow/alloc budgets:**
  - `blood test --guard <target>` (and `--asan` / `--tsan` on C-FFI or multi-threaded pipeline paths);
  - `@budget(max_heap_allocs: 0)` / `@budget(max_buffer_copies: 0)` test wrappers on zero-allocation hot loops;
  - `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1` when testing allocator/buffer-reuse invariants.

### Desktop / UI verification (when `apps/` exists)
For native Blood `ui` desktop changes (`apps/desktop`) or mobile changes (`apps/mobile`), build and test the frontend packages (`blood check apps/desktop && blood lint apps/desktop && blood test apps/desktop`) and capture/verify real, non-blank UI frames in a graphical session (`DISPLAY`/`WAYLAND_DISPLAY`) before claiming UI correctness.

**Host labelling (fleet rule):** every verify/bench claim in PR bodies and `STATE.md` names the host, `blood --version`, `ffmpeg -version`, `BLOOD_CPU`, and target/feature set that actually ran. Shared bench inputs may come from the NAS fixtures path (`~/NASDaten/Bo/Code/fastconv-fixtures/`); canonical `STATE.md` tables update only from SCHWARZBAER2-class runs (`AGENTS.md` invariant #11).

## 2. Real conversion against `fixtures/`
When conversion, probe, filter, or pipeline logic changed:
1. Run the compiled `fastconv-bl` release binary on at least one real `fixtures/` input; write output to a temporary, ignored path.
2. Verify the output objectively: exists, non-empty, container, codec, resolution/sample rate, duration, streams, and pixel/PCM fidelity (PSNR/SNR or bit-exact match via external oracle `ffprobe`/`ffmpeg` or reference decoder).
3. Exercise error paths explicitly: missing source, identical/aliased source and target path, malformed/truncated input, incompatible backend/flags.

## 3. Throughput hillclimb & allocation profiling vs baseline
For perf tuning or new backends:
1. Measure a reproducible baseline on the same `fixtures/` before the change:
   - Microbenchmarks: `blood bench --save before` → change → `blood bench --compare before`
   - End-to-end / rival comparison: `blood profile <entry> --alloc --heap-live --against "<ffmpeg cmd>"` (and `tools/bench` head-to-head harness once present).
2. Compare runtime (ms/s), throughput (MB/s), processing rate (FPS), peak RAM, `heap_allocs()`, and `buffer_copies()`.
3. Remember Blood release builds keep integer overflow checks (`@overflow(trap)`) by default — note build flags (`--opt 3`, `--lto thin`, `BLOOD_CPU`).
4. No measurable gain, or clarity/safety lost without a real speedup → discard the optimization.

## 4. Prove no silent CPU fallback
For every GPU conversion:
1. Record the chosen `ExecutionPlan` (`ExecutionPlan.GpuZeroCopy` with a concrete `GpuBackend`).
2. Check runtime evidence (driver/encoder telemetry, `nvidia-smi`/VAAPI/VideoToolbox/MediaCodec metrics, or explicit encoder logs).
3. If the requested GPU is unavailable locally, the run must fail cleanly with a root-cause error — never silently switch to CPU.

## 5. Final evidence
Document in the reply (and later the PR):
- exact commands run;
- `blood --version`, host name, `BLOOD_CPU`, and `blood check` / `blood lint` / `blood test` / `blood build` results;
- measured before/after values (FPS, MB/s, runtime, allocations) and target-format validation;
- any hardware checks that could not run locally for lack of a GPU (never claim hardware acceleration without runtime evidence).

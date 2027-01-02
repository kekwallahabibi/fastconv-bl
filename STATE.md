# fastconv-bl — Benchmark State

Single snapshot combining **#25 merged numbers** (`origin/main` `bb355a7`, streaming Paeth/Deflate inflate in `fc-deflate`/`fc-png`, preserved in the Before/After table) and **Perf Wave 2** (SIMD wrapping `i32x8` + AAN scaled FDCT in `fc-jpeg-enc`, 4:2:0 chroma-from-2x2-sums in `fc-yuv`, wrapping IDCT in `fc-jpeg-dec`, `BitWriter` bounded-step growth + coexistence clamp, precomputed-const `standard_tables`, stack headers; measured on `c71d8e89` + working-tree diff, rebased onto `bb355a7` for merge). The 3-way table below is the Wave 2 run (pre-#25 base, so `png-to-jpg` RSS does not yet include #25's streaming-decode benefit); the controlled A/B deltas isolate Wave 2. Combined post-merge numbers are **not authoritative** until `$rebenchmark-main` re-measures merged `origin/main`.

> Updated: `2027-01-02`

## Provenance & Environment

| Field | Value |
| :--- | :--- |
| **Measured commit** | Wave 2: `c71d8e89f7265b64941f5853423b6c5d2aceab4c` + working-tree diff `sha256:9329a9f7ac57c9c9d4cbe7059a05aab8a641352e63678729b392fe2dbc33d6cc` (9 files under `pkg/deps/fc-jpeg-enc`, `pkg/deps/fc-yuv`, `pkg/deps/fc-jpeg-dec`), rebased onto `bb355a7` (#25) for merge. #25 before-column: `c71d8e89` + diff `sha256:320f557e7a93d3d7554ccc14e4a64ec331381a83997e1a1cc0c67970203d6c47` (`fc-deflate`/`fc-png`, 7 modified + 2 untracked test files at measurement time) |
| **Baseline snapshot (before Wave 2)** | `STATE.md` at `bb355a7` — #25 merged numbers on Phase 1 baseline `9b8d5f4` (3-way, 5 reps, identical harness/flags); preserved in Before/After table below |
| **Opponent SHA (Rust `fastconv`)** | `0ae596e07697d3d754811eb8088fdacfad6ec56e` (clean checkout `/home/booderso/fastconv`, default features `all-codecs`; 4 commits beyond baseline `4a2a23f5` touching unrelated AV1/HEVC/JXL deps) |
| **Host (`/etc/hostname`)** | `SCHWARBAER2` |
| **Canonical check (`fastconv-bench`)** | `CANONICAL: no` *(literal hostname `SCHWARBAER2` ≠ canonical `SCHWARZBAER2`; hardware class matches — see Caveats)* |
| **CPU / RAM / GPU** | `Intel(R) Core(TM) i7-6700 CPU @ 3.40GHz` (4 physical cores / 8 threads), `31 GiB` RAM, RTX 2060 |
| **OS / Kernel** | `Linux SCHWARBAER2 7.4.0-6-cachyos #1 SMP PREEMPT_DYNAMIC x86_64` |
| **Blood toolchain** | `blood 0.0.23 (#304e45c1, store vintage #ce5d0f30)` |
| **Rust toolchain** | `rustc 1.100.0 (0ef1bc386 2026-11-09)` |
| **Opponent `ffmpeg`** | `ffmpeg version n9.1 Copyright (c) 2000-2026 the FFmpeg developers` |
| **Blood build flags / env** | `--release --opt 3 --lto thin`, `BLOOD_CPU: default (x86-64-v3)`, `BLOOD_THREADS: default (auto)` |
| **Rust build flags** | `cargo build --release -p fastconv-cli --bin fastconv` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`, `strip = true`) |
| **Filesystems** | Main suite `--work-dir`: `tmpfs` (`/tmp`) · Separate WAV check `--work-dir`: `btrfs` NVMe (`/dev/nvme0n1p1`, `/home`) |
| **Repetitions & RSS** | `--reps 5` (+1 untimed warmup per side), pure-Blood `/proc/<pid>/status` `VmHWM` polled every 1 ms |
| **Validation** | All 5 reps per case/side probed via `fastconv.probe`, decoded via `ffmpeg -v error -xerror -f null -`, and checked for exact pixel/PCM match or RGB PSNR; `fastconv-bench` exited `1` solely because `png-to-jpg-q90` triggers the pre-existing 2.00 dB PSNR parity gate on **both** Blood (3.04 dB) and Rust (3.38 dB) (see Caveats). Wave 2 verification green on the measured tree and re-verified after rebase onto `bb355a7`: `blood check`, `blood lint` (0 errors/warnings; pre-existing advice on untouched `fc-wav`/`fc-deflate`), `blood test --all-reaching` (506/506 on rebased tree), `fastconv.verify` (121 `.blood` files, 20 manifests, 0 violations, `check-fastconv-rules-sync` passed 47/47). Audio (`wav-to-wav`) is untouched by Wave 2 and re-measured only as a no-regression control. |

## Exact Commands

```sh
# Blood binaries (built into /tmp/fc-rebench-wave2, removed after run)
blood load .
blood build fastconv.cli.main --release --opt 3 --lto thin -o /tmp/fc-rebench-wave2/fastconv-bl
blood build fastconv.fixtures.main --release --opt 3 --lto thin -o /tmp/fc-rebench-wave2/fastconv-fixtures
blood build fastconv.bench.main --release --opt 3 --lto thin -o /tmp/fc-rebench-wave2/fastconv-bench
blood build fastconv.verify.main -o /tmp/fc-rebench-wave2/fastconv-verify
/tmp/fc-rebench-wave2/fastconv-verify

# Rust binary (clean /home/booderso/fastconv @ 0ae596e0)
CARGO_TARGET_DIR=/tmp/fc-rebench-wave2/rust-target cargo build --manifest-path /home/booderso/fastconv/Cargo.toml --release -p fastconv-cli --bin fastconv

# Fixtures (3840x2160 testsrc2, 256x256 PNG, 60 s 48 kHz stereo PCM WAV, 20x 4K PNG batch)
/tmp/fc-rebench-wave2/fastconv-fixtures generate --out /tmp/fc-rebench-wave2/fixtures

# Main 3-way suite (tmpfs /tmp/fc-rebench-wave2/work)
/tmp/fc-rebench-wave2/fastconv-bench run \
  --fastconv-bin /tmp/fc-rebench-wave2/fastconv-bl \
  --rust-bin /tmp/fc-rebench-wave2/rust-target/release/fastconv \
  --fixtures /tmp/fc-rebench-wave2/fixtures \
  --work-dir /tmp/fc-rebench-wave2/work \
  --build-flags "--release --opt 3 --lto thin" \
  --reps 5 \
  --cases bmp-to-png,jpg-to-png,png-to-jpg-q80,png-to-jpg-q90,png-to-pnm,png-to-ico,wav-to-wav,batch-png-to-jpg-q80

# Separate btrfs NVMe WAV check (/home/booderso/.cache/fc-rebench-tmp)
/tmp/fc-rebench-wave2/fastconv-bench run \
  --fastconv-bin /tmp/fc-rebench-wave2/fastconv-bl \
  --rust-bin /tmp/fc-rebench-wave2/rust-target/release/fastconv \
  --fixtures /tmp/fc-rebench-wave2/fixtures \
  --work-dir /home/booderso/.cache/fc-rebench-tmp \
  --build-flags "--release --opt 3 --lto thin" \
  --reps 5 \
  --cases wav-to-wav

# Controlled A/B baseline (`git archive HEAD` @ c71d8e89, same fixtures/opponent/flags)
# reps=8 on png-to-jpg-q80,png-to-jpg-q90,batch-png-to-jpg-q80;
# reps=10 x2 alternating on jpg-to-png (baseline binary vs Wave 2 binary).
```

All scratch directories (`/tmp/fc-rebench-wave2` and `/home/booderso/.cache/fc-rebench-tmp` run dir) were removed after measurement; no build artifacts or fixtures were left in either repository.

### Fixture Input Sizes

- `sample.png`: `800,201` B (`3840x2160` lossless PNG, `-compression_level 6`, `testsrc2`)
- `sample.jpg`: `418,486` B (`3840x2160` JPEG, `-q:v 2`, `testsrc2`)
- `sample_256.png`: `9,590` B (`256x256` lossless PNG, `testsrc2`)
- `sample.wav`: `11,520,044` B (`60 s`, `48,000 Hz`, 2 ch, 16-bit PCM, `2,880,000` samples)
- `batch_png/img_01..20.png`: `15,972,611` B total (`20x 3840x2160` PNG frames)

## 3-Way Head-to-Head Results (Blood vs Rust vs ffmpeg, `tmpfs`)

| Case | Side | Median ms | Raw ms | MB/s | Peak RSS | Output B | Quality | vs ffmpeg | Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `bmp-to-png` | Blood | 107.60 ms | [82.43, 111.08, 115.81, 97.45, 107.60] ms | 231.26 MB/s | 51.25 MiB | 785048 | exact | 1.40x | ok |
| `bmp-to-png` | Rust | 394.82 ms | [394.82, 459.95, 345.76, 354.32, 397.65] ms | 63.02 MB/s | 101.75 MiB | 784847 | exact | 0.38x | ok |
| `bmp-to-png` | ffmpeg | 150.24 ms | [154.54, 150.24, 148.77, 150.83, 148.17] ms | 165.62 MB/s | 158.03 MiB | 800201 | exact | 1.00x | ok |
| `jpg-to-png` | Blood | 107.55 ms | [117.43, 87.85, 86.20, 107.55, 123.74] ms | 3.89 MB/s | 39.79 MiB | 1227289 | 58.86 dB | 1.36x | ok |
| `jpg-to-png` | Rust | 702.21 ms | [700.17, 699.82, 726.37, 702.21, 722.57] ms | 0.60 MB/s | 87.65 MiB | 1226461 | 58.86 dB | 0.21x | ok |
| `jpg-to-png` | ffmpeg | 145.97 ms | [145.88, 154.44, 145.97, 148.37, 143.99] ms | 2.87 MB/s | 108.39 MiB | 1217306 | exact | 1.00x | ok |
| `png-to-jpg-q80` | Blood | 117.29 ms | [122.62, 117.29, 115.81, 119.46, 116.03] ms | 6.82 MB/s | 52.70 MiB | 324733 | 37.61 dB | 1.68x | ok |
| `png-to-jpg-q80` | Rust | 385.55 ms | [382.16, 411.57, 385.55, 384.77, 389.70] ms | 2.08 MB/s | 60.78 MiB | 326548 | 37.51 dB | 0.51x | ok |
| `png-to-jpg-q80` | ffmpeg | 197.11 ms | [223.18, 197.11, 201.55, 195.20, 194.37] ms | 4.06 MB/s | 127.92 MiB | 229585 | 37.16 dB | 1.00x | ok |
| `png-to-jpg-q90` | Blood | 127.48 ms | [127.48, 131.68, 126.91, 126.13, 148.63] ms | 6.28 MB/s | 52.69 MiB | 669952 | 45.31 dB | 1.70x | parity-fail: rep 1: blood vs ffmpeg PSNR delta 3.04 dB exceeds 2.00 dB (45.31 vs 48.35 dB) |
| `png-to-jpg-q90` | Rust | 481.13 ms | [487.36, 481.13, 477.88, 477.62, 491.46] ms | 1.66 MB/s | 59.27 MiB | 672358 | 44.97 dB | 0.45x | parity-fail: rep 1: rust vs ffmpeg PSNR delta 3.38 dB exceeds 2.00 dB (44.97 vs 48.35 dB) |
| `png-to-jpg-q90` | ffmpeg | 217.29 ms | [217.13, 219.50, 216.29, 218.49, 217.29] ms | 3.68 MB/s | 153.15 MiB | 675795 | 48.35 dB | 1.00x | ok |
| `png-to-pnm` | Blood | 104.81 ms | [109.76, 100.79, 104.82, 104.81, 102.14] ms | 7.63 MB/s | 52.72 MiB | 24883217 | exact | 1.42x | ok |
| `png-to-pnm` | Rust | 243.00 ms | [238.17, 239.10, 244.53, 295.60, 243.00] ms | 3.29 MB/s | 56.39 MiB | 24883217 | exact | 0.61x | ok |
| `png-to-pnm` | ffmpeg | 148.57 ms | [145.16, 145.05, 155.10, 153.52, 148.57] ms | 5.39 MB/s | 102.48 MiB | 24883217 | exact | 1.00x | ok |
| `png-to-ico` | Blood | 7.60 ms | [7.50, 8.28, 7.60, 7.41, 7.66] ms | 1.26 MB/s | 4.55 MiB | 9975 | exact | 8.42x | ok |
| `png-to-ico` | Rust | 12.54 ms | [13.81, 12.54, 12.44, 12.45, 13.12] ms | 0.76 MB/s | 6.89 MiB | 9927 | exact | 5.10x | ok |
| `png-to-ico` | ffmpeg | 63.93 ms | [63.93, 63.26, 62.49, 83.41, 87.10] ms | 0.15 MB/s | 58.80 MiB | 10282 | exact | 1.00x | ok |
| `wav-to-wav` | Blood | 5.52 ms | [5.26, 5.16, 5.83, 5.52, 6.74] ms | 2086.91 MB/s | 3.80 MiB | 11520044 | exact | 16.68x | ok |
| `wav-to-wav` | Rust | 14.89 ms | [14.89, 14.73, 14.16, 15.33, 16.82] ms | 773.49 MB/s | 16.79 MiB | 11520044 | exact | 6.18x | ok |
| `wav-to-wav` | ffmpeg | 92.07 ms | [98.06, 92.07, 89.74, 91.64, 94.61] ms | 125.12 MB/s | 53.32 MiB | 11520078 | exact | 1.00x | ok |
| `batch-png-to-jpg-q80` | Blood | 791.17 ms | [886.02, 791.17, 722.63, 748.06, 1011.72] ms | 20.19 MB/s | 206.66 MiB | 6635436 | 37.50 dB (3/20) | 0.88x | ok |
| `batch-png-to-jpg-q80` | Rust | 1940.49 ms | [1963.45, 1940.49, 1938.25, 1917.81, 1944.70] ms | 8.23 MB/s | 596.44 MiB | 6671572 | 37.41 dB (3/20) | 0.36x | ok |
| `batch-png-to-jpg-q80` | ffmpeg | 695.51 ms | [695.51, 625.26, 729.24, 613.42, 716.38] ms | 22.97 MB/s | 736.05 MiB | 4740276 | 37.00 dB (3/20) | 1.00x | ok |

### `wav-to-wav` on `btrfs` NVMe (`/dev/nvme0n1p1`)

| Case | Side | Median ms | Raw ms | MB/s | Peak RSS | Output B | Quality | vs ffmpeg | Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `wav-to-wav` | Blood | 4.90 ms | [4.18, 4.34, 6.21, 4.90, 5.96] ms | 2352.76 MB/s | 3.80 MiB | 11520044 | exact | 27.48x | ok |
| `wav-to-wav` | Rust | 20.95 ms | [17.82, 19.40, 20.99, 21.68, 20.95] ms | 549.81 MB/s | 16.88 MiB | 11520044 | exact | 6.42x | ok |
| `wav-to-wav` | ffmpeg | 134.56 ms | [139.82, 134.56, 94.87, 101.59, 159.42] ms | 85.61 MB/s | 53.25 MiB | 11520078 | exact | 1.00x | ok |

## Blood Speedup Summary (Blood vs Rust & vs ffmpeg)

- **`bmp-to-png`**: Blood is **3.67× faster than Rust** and **1.40× faster than ffmpeg** (Peak RSS: 51.25 vs 101.75 vs 158.03 MiB).
- **`jpg-to-png`**: Blood is **6.53× faster than Rust** and **1.36× faster than ffmpeg** (Peak RSS: 39.79 vs 87.65 vs 108.39 MiB).
- **`png-to-jpg-q80`**: Blood is **3.29× faster than Rust** and **1.68× faster than ffmpeg** (Peak RSS: 52.70 vs 60.78 vs 127.92 MiB).
- **`png-to-jpg-q90`**: Blood is **3.77× faster than Rust** and **1.70× faster than ffmpeg** (Peak RSS: 52.69 vs 59.27 vs 153.15 MiB).
- **`png-to-pnm`**: Blood is **2.32× faster than Rust** and **1.42× faster than ffmpeg** (Peak RSS: 52.72 vs 56.39 vs 102.48 MiB).
- **`png-to-ico`**: Blood is **1.65× faster than Rust** and **8.42× faster than ffmpeg** (Peak RSS: 4.55 vs 6.89 vs 58.80 MiB).
- **`wav-to-wav` (`tmpfs`)**: Blood is **2.70× faster than Rust** and **16.68× faster than ffmpeg** (Peak RSS: 3.80 vs 16.79 vs 53.32 MiB).
- **`wav-to-wav` (`btrfs` NVMe)**: Blood is **4.28× faster than Rust** and **27.48× faster than ffmpeg** (Peak RSS: 3.80 vs 16.88 vs 53.25 MiB).
- **`batch-png-to-jpg-q80`**: Blood is **2.45× faster than Rust** and **0.88× of ffmpeg** — while using **2.89× lower Peak RSS than Rust** (206.66 vs 596.44 MiB) and **3.56× lower Peak RSS than ffmpeg** (206.66 vs 736.05 MiB).

## Before (Phase 1 → #25 merged) vs After (Wave 2) — Zero Regressions

Phase 1 baseline is the `9b8d5f4` snapshot at `c71d8e89`; #25 column is the merged `bb355a7` snapshot (streaming Paeth/Deflate inflate, pre-fix snapshot — not authoritative until `$rebenchmark-main`). Because system-wide variance shifted some untouched sides (baseline `ffmpeg` `bmp-to-png` `208.63 → 150.24 ms`), Wave 2 additionally ran a **controlled A/B** rebuilt from `git archive HEAD` (`c71d8e89`) vs the Wave 2 binary on the same host, fixtures, opponent, and flags:

| Workload | Phase 1 (`9b8d5f4`) | #25 merged (`bb355a7`) | #25 speedup / RSS | Wave 2 controlled A/B (base `c71d8e89` → Wave 2) | A/B speedup | Quality / Size delta (A/B) | A/B Peak RSS |
| :--- | :---: | :---: | :--- | :---: | :---: | :--- | :--- |
| `bmp-to-png` (4K) | 104.98 ms | 79.83 ms | **1.32×** / 51.21 → 51.28 MiB | untouched by Wave 2 | — | exact, unchanged | — |
| `jpg-to-png` (4K) | 94.14 ms | 88.18 ms | **1.07×** / 39.68 → 39.83 MiB | 100.95 → 95.76 ms (10 reps ×2 alternating) | **1.05×** | bit-identical: 1,227,289 B / 58.86 dB | 39.79 → 39.79 MiB |
| `png-to-jpg-q80` (4K) | 144.16 ms | 135.91 ms | **1.06×** / 52.73 → 29.88 MiB (**1.76× lower**) | 123.24 → 115.69 ms (8 reps) | **1.07×** | 37.63 → 37.61 dB (−0.02 dB), 326,157 → 324,733 B (−0.44%) | 52.72 → 52.72 MiB (pre-#25 base) |
| `png-to-jpg-q90` (4K 4:4:4) | 160.18 ms | 149.77 ms | **1.07×** / 52.73 → 29.95 MiB (**1.76× lower**) | 142.59 → 125.13 ms (8 reps) | **1.14×** | 45.34 → 45.31 dB (−0.03 dB), 672,726 → 669,952 B (−0.41%) | 52.73 → 52.72 MiB (pre-#25 base) |
| `png-to-pnm` (4K) | 134.11 ms | 117.70 ms | **1.14×** / 52.73 → 51.20 MiB | untouched by Wave 2 | — | exact, unchanged | — |
| `png-to-ico` (256²) | 7.64 ms | 7.06 ms | **1.08×** / 4.55 → 4.60 MiB | untouched by Wave 2 | — | exact, unchanged | — |
| `wav-to-wav` (60 s, `tmpfs`) | 5.73 ms | 5.81 ms | 0.99× (noise) / 3.80 → 3.81 MiB | untouched by Wave 2 | — | exact, unchanged | — |
| `wav-to-wav` (60 s, `btrfs` NVMe) | 4.59 ms | 4.32 ms | **1.06×** / 3.81 → 3.81 MiB | untouched by Wave 2 | — | exact, unchanged | — |
| `batch-png-to-jpg-q80` (20× 4K) | 836.33 ms | 872.13 ms | 0.96× (noise; clean 7-rep repeat 858.04 ms) / 206.67 → 112.65 MiB (**1.83× lower**) | 810.47 → 739.44 ms (8 reps) | **1.10×** | 37.52 → 37.50 dB (−0.02 dB), 6,663,793 → 6,635,436 B (−0.43%) | 229.41 → 206.66 MiB (−9.9%, pre-#25 base) |

Wave 2's own 5-rep run (table above) measured `png-to-jpg-q80` 117.29 ms / `png-to-jpg-q90` 127.48 ms / `batch-png-to-jpg-q80` 791.17 ms on the pre-#25 base; do not read those RSS values (52.70 / 52.69 / 206.66 MiB) as combined post-rebase numbers — #25 streaming PNG decode lowers `png-to-jpg` RSS independently (see #25 column).

Untouched controls (`bmp-to-png`, `png-to-pnm`, `png-to-ico`, `wav-to-wav`) show no quality/size change (throughput for these cases was not A/B-measured for Wave 2 — the 5-rep table above is the only evidence and is subject to the variance noted below); `wav-to-wav` is exact and byte-identical. Wave 2's quality stays within the 1.50× size and 2.00 dB PSNR parity guardrails on every passing case; the `png-to-jpg-q90` parity gate failure is unchanged from the baseline (see Caveat 3).

## Honest Caveats

1. **Hostname spelling (`CANONICAL: no`):** the literal `/etc/hostname` on this i7-6700 / RTX 2060 / `ffmpeg n9.1` host is `SCHWARBAER2` (missing `Z`), while `AGENTS.md` invariant #11 and `tools/bench` (`is_canonical_host`) check for `SCHWARZBAER2`; `fastconv-bench` therefore printed `CANONICAL: no`. Hardware and `ffmpeg n9.1` match the canonical class, but these numbers are labelled non-canonical until re-measured on a host whose hostname matches exactly.
2. **Pre-rebase measurement, rebased for merge:** Wave 2 was measured as an uncommitted working tree on `c71d8e89` (`git diff | sha256sum = 9329a9f7ac57c9c9d4cbe7059a05aab8a641352e63678729b392fe2dbc33d6cc`) and rebased onto `bb355a7` (#25) unchanged in code; #25's `fc-png` streaming decode feeds the `png-to-jpg` paths, so combined post-merge numbers require a `$rebenchmark-main` refresh. If review changes hot paths, re-benchmark before recording canonical post-merge numbers. The #25 column likewise predates its pre-PR self-review fixes and is not authoritative until that refresh. Post-measurement review also restored R-MEM-02 bounded-step `BitWriter` growth (doubling `< 1 MiB`, fixed 1 MiB steps above; coexistence clamp retained), so Wave 2 timings for large outputs are stale in that one path (`BENCHMARK_DRIFT: post-review-stale`) until the same `$rebenchmark-main` refresh.
3. **`png-to-jpg-q90` parity failure (pre-existing, both Blood and Rust):** `fastconv-bl` and Rust `fastconv` both default to `4:4:4` at `Q90+`. Against `ffmpeg -c:v mjpeg -pix_fmt yuvj444p -q:v 2`, output sizes match closely (`669,952 B` Blood / `0.99×`, `672,358 B` Rust / `0.99×`, `675,795 B` ffmpeg), but PSNR trails by `3.04 dB` (Blood: `45.31 dB` vs ffmpeg `48.35 dB`, baseline `3.01 dB`) and `3.38 dB` (Rust: `44.97 dB` vs `48.35 dB`), exceeding the harness's `2.00 dB` parity threshold and causing `fastconv-bench` to exit `1`. Blood edges Rust by `+0.34 dB` at virtually identical size; both share the same quantization/color-transform gap against `ffmpeg`'s `yuvj444p -q:v 2` encoder. Note that `tools/bench` still prints the pre-#21 note text (`PR 6 adds --chroma`).
4. **`png-to-jpg-q80` / `batch-png-to-jpg-q80` size vs PSNR:** Against `ffmpeg -c:v mjpeg -pix_fmt yuvj420p -q:v 6`, both Blood and Rust stay within the `1.50×` size parity guardrail (`1.41×` single-image: `324,733 B` / `326,548 B` vs `229,585 B`; `1.40×` batch: `6,635,436 B` / `6,671,572 B` vs `4,740,276 B`) with slightly higher PSNR (`+0.45 dB` Blood / `+0.35 dB` Rust single; `+0.50 dB` Blood / `+0.41 dB` Rust batch).
5. **`batch-png-to-jpg-q80` concurrency & RSS:** `fastconv-bl` batch mode defaults to physical cores (`4` workers on i7-6700, bounded by `ResourceBudget`, inner `max_workers = 1` per worker) and completes in `791.17 ms` at `206.66 MiB` Peak RSS. `ffmpeg` uses more threads and `736.05 MiB` Peak RSS (`3.56×` higher) for `695.51 ms`; Rust uses `596.44 MiB` Peak RSS (`2.89×` higher) for `1,940.49 ms`.
6. **Binary size scope:** `fastconv-bl` currently builds only Phase 1 codecs, whereas Rust `fastconv` (`17M`) builds `all-codecs` (including video, AV1/HEIC/JXL/WebP, and audio codecs not yet implemented in Blood).
7. **`tmpfs` vs `btrfs` NVMe:** The main suite used `--work-dir /tmp/fc-rebench-wave2/work` (`tmpfs`). `wav-to-wav` was additionally re-measured on `--work-dir /home/booderso/.cache/fc-rebench-tmp` (`btrfs` NVMe), where Blood reached `4.90 ms` (`2,352.76 MB/s`, `27.48×` vs `ffmpeg`).
8. **Opponent SHA drift:** the Rust opponent was built at `0ae596e0` (4 commits after baseline `4a2a23f5`); those commits add AV1/HEVC/JXL decoder/encoder dependencies and do not touch JPEG/YUV/PNG/WAV paths, so the 3-way comparison remains fair.

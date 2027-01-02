# fastconv-bl — Benchmark State

Single authoritative snapshot for **Perf #3** (mmap/non-append staged I/O, two-level batch scheduling, `encode_into`): measured on `origin/main` `8855467` (#25 streaming Paeth/Deflate inflate + #26 SIMD wrapping AAN FDCT / 2×2 chroma / wrapping IDCT already merged) plus the uncommitted 6-file #3 diff (`sha256:8690c50d…`, pre-PR, pre-review; STATE.md edit stays uncommitted for `$babysit`). The 3-way table below is the clean 5-rep run of that tree; the Before/After table preserves the Phase 1 (`9b8d5f4`), #25 (`bb355a7`), and Wave 2 baselines and adds a **controlled 8-rep A/B** of the #3 diff against clean `origin/main` `8855467` on the same host, fixtures, opponent, and flags.

> Updated: `2027-01-02`

## Provenance & Environment

| Field | Value |
| :--- | :--- |
| **Measured commit (`fastconv-bl`)** | `8855467dc74ca85015440d7d2270c4a1c18b1eb4` (`origin/main`, HEAD) + uncommitted working-tree diff `sha256:8690c50d6c99a18d282a73b19837c8b6a749cfff7affa5731aeffc78a69ce9ee` (6 modified files: `pkg/pipeline/{error,image,pipeline,runtime_tests,staging}.blood`, `pkg/probe/media.blood`) |
| **Controlled A/B base** | clean `git archive origin/main` @ `8855467dc74ca85015440d7d2270c4a1c18b1eb4`, built with identical `--release --opt 3 --lto thin` flags (8 reps on `png-to-jpg-q80`, `png-to-jpg-q90`, `png-to-pnm`, `wav-to-wav`, `batch-png-to-jpg-q80`) |
| **Preserved baseline snapshots** | Phase 1 `9b8d5f4` (as recorded at `c71d8e89` in commit `c71d8e8`), #25 merged `bb355a7` (streaming Paeth/Deflate inflate), Wave 2 (`c71d8e89` + diff `sha256:9329a9f7ac57c9c9d4cbe7059a05aab8a641352e63678729b392fe2dbc33d6cc`, #26 `8855467`) — all retained in the Before/After table below |
| **Opponent SHA (Rust `fastconv`)** | `0ae596e07697d3d754811eb8088fdacfad6ec56e` (clean checkout `/home/booderso/fastconv`, default features `all-codecs`; 4 commits beyond baseline `4a2a23f5` touching unrelated AV1/HEVC/JXL deps) |
| **Host (`/etc/hostname`)** | `SCHWARBAER2` *(note: missing `Z` vs `AGENTS.md`'s `SCHWARZBAER2` — see Caveats)* |
| **Canonical check (`fastconv-bench`)** | `CANONICAL: no` *(strict hostname match expects `SCHWARZBAER2`; hardware and `ffmpeg n9.1` match the canonical class — see Caveats)* |
| **CPU / RAM / GPU** | `Intel(R) Core(TM) i7-6700 CPU @ 3.40GHz` (4 physical cores / 8 threads), `31 GiB` RAM, RTX 2060 |
| **OS / Kernel** | `Linux SCHWARBAER2 7.4.0-6-cachyos #1 SMP PREEMPT_DYNAMIC x86_64` |
| **Blood toolchain (local bench)** | `blood 0.0.23 (#304e45c1, store vintage #ce5d0f30)` |
| **Blood toolchain (GitHub CI)** | `blood 0.0.26 (#9278c48e, store vintage #33f2e756)` *(Phase 1 run `52543417734` on `9b8d5f4`, x86_64 & ARM64 green)* |
| **Rust toolchain** | `rustc 1.100.0 (0ef1bc386 2026-11-09)` |
| **Opponent `ffmpeg`** | `ffmpeg version n9.1 Copyright (c) 2000-2026 the FFmpeg developers` |
| **Blood build flags / env** | `--release --opt 3 --lto thin`, `BLOOD_CPU: default (x86-64-v3)`, `BLOOD_THREADS: default (auto)` |
| **Rust build flags** | `cargo build --release -p fastconv-cli --bin fastconv` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`, `strip = true`) |
| **Filesystems** | Main suite `--work-dir`: `tmpfs` (`/tmp/opencode/f3-bench/work`) · Separate WAV check `--work-dir`: `btrfs` NVMe (`/dev/nvme0n1p1`, `/home/booderso/.cache/fc-rebench-tmp`) |
| **Repetitions & RSS** | `--reps 5` (+1 untimed warmup per side) for 3-way; `--reps 8` (+1 warmup) for controlled A/B; pure-Blood `/proc/<pid>/status` `VmHWM` polled every 1 ms |
| **Verification on measured tree** | `blood check` ok, `blood lint` (0 errors/warnings; pre-existing advice only on untouched `fc-wav`/`fc-deflate`), `blood test --all-reaching` 507/507 passed (0 failed), `blood build fastconv.verify.main` ok, `fastconv-verify` (121 `.blood` files, 20 manifests, 0 violations, `check-fastconv-rules-sync` passed) |
| **Validation** | All 5 reps per case/side probed via `fastconv.probe`, decoded via `ffmpeg -v error -xerror -f null -`, and checked for exact pixel/PCM match or RGB PSNR; `fastconv-bench` exited `1` solely because `png-to-jpg-q90` triggers the pre-existing 2.00 dB PSNR parity gate on **both** Blood (3.04 dB) and Rust (3.38 dB) (see Caveats). No contention from `cargo`/`rustc`/`ffmpeg`/`fastconv` before any run; serial only. |

## Exact Commands

```sh
# Blood binaries (built into /tmp/opencode/f3-bench, scratch-only)
blood load .
blood check && blood lint && blood test --all-reaching
blood build fastconv.cli.main --release --opt 3 --lto thin -o /tmp/opencode/f3-bench/fastconv-bl
blood build fastconv.bench.main --release --opt 3 --lto thin -o /tmp/opencode/f3-bench/fastconv-bench
blood build fastconv.verify.main --release --opt 3 --lto thin -o /tmp/opencode/f3-bench/fastconv-verify
/tmp/opencode/f3-bench/fastconv-verify

# Controlled A/B base (clean origin/main @ 8855467)
mkdir -p /tmp/opencode/f3-bench/base
git archive origin/main | tar -x -C /tmp/opencode/f3-bench/base
(cd /tmp/opencode/f3-bench/base && blood load . && \
  blood build fastconv.cli.main --release --opt 3 --lto thin -o /tmp/opencode/f3-bench/fastconv-bl-base)

# Rust binary (clean /home/booderso/fastconv @ 0ae596e0)
CARGO_TARGET_DIR=/tmp/opencode/fc-bench-f1/rust-target cargo build --manifest-path /home/booderso/fastconv/Cargo.toml --release -p fastconv-cli --bin fastconv

# Fixtures (shared-read from /tmp/opencode/fc-bench-f1/fixtures: 3840x2160 testsrc2,
# 256x256 PNG, 60 s 48 kHz stereo PCM WAV, 20x 4K PNG batch)

# Main 3-way suite (tmpfs /tmp/opencode/f3-bench/work)
/tmp/opencode/f3-bench/fastconv-bench run \
  --fastconv-bin /tmp/opencode/f3-bench/fastconv-bl \
  --rust-bin /tmp/opencode/fc-bench-f1/rust-target/release/fastconv \
  --fixtures /tmp/opencode/fc-bench-f1/fixtures \
  --work-dir /tmp/opencode/f3-bench/work \
  --build-flags "--release --opt 3 --lto thin" \
  --reps 5 \
  --cases bmp-to-png,jpg-to-png,png-to-jpg-q80,png-to-jpg-q90,png-to-pnm,png-to-ico,wav-to-wav,batch-png-to-jpg-q80

# Separate btrfs NVMe WAV check (/home/booderso/.cache/fc-rebench-tmp)
/tmp/opencode/f3-bench/fastconv-bench run \
  --fastconv-bin /tmp/opencode/f3-bench/fastconv-bl \
  --rust-bin /tmp/opencode/fc-bench-f1/rust-target/release/fastconv \
  --fixtures /tmp/opencode/fc-bench-f1/fixtures \
  --work-dir /home/booderso/.cache/fc-rebench-tmp \
  --build-flags "--release --opt 3 --lto thin" \
  --reps 5 \
  --cases wav-to-wav

# Controlled A/B: clean origin/main baseline vs #3 binary (identical flags, fixtures, ffmpeg)
/tmp/opencode/f3-bench/fastconv-bench run \
  --fastconv-bin /tmp/opencode/f3-bench/fastconv-bl-base \
  --fixtures /tmp/opencode/fc-bench-f1/fixtures \
  --work-dir /tmp/opencode/f3-bench/work \
  --build-flags "--release --opt 3 --lto thin" \
  --reps 8 \
  --cases png-to-jpg-q80,png-to-jpg-q90,png-to-pnm,wav-to-wav,batch-png-to-jpg-q80
# (same command with --fastconv-bin /tmp/opencode/f3-bench/fastconv-bl for the #3 side)
```

All scratch directories live in `/tmp/opencode` only; no build artifacts or fixtures were left in either repository.

### Fixture Input Sizes

- `sample.png`: `800,201` B (`3840x2160` lossless PNG, `-compression_level 6`, `testsrc2`)
- `sample.jpg`: `418,486` B (`3840x2160` JPEG, `-q:v 2`, `testsrc2`)
- `sample_256.png`: `9,590` B (`256x256` lossless PNG, `testsrc2`)
- `sample.wav`: `11,520,044` B (`60 s`, `48,000 Hz`, 2 ch, 16-bit PCM, `2,880,000` samples)
- `batch_png/img_01..20.png`: `15,972,611` B total (`20x 3840x2160` PNG frames)

## 3-Way Head-to-Head Results (Blood vs Rust vs ffmpeg, `tmpfs`)

| Case | Side | Median ms | Raw ms | MB/s | Peak RSS | Output B | Quality | vs ffmpeg | Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `bmp-to-png` | Blood | 73.62 ms | [77.51, 73.62, 65.50, 66.06, 80.50] ms | 338.01 MB/s | 51.36 MiB | 785048 | exact | 2.04x | ok |
| `bmp-to-png` | Rust | 311.92 ms | [321.03, 310.11, 312.29, 308.27, 311.92] ms | 79.77 MB/s | 101.79 MiB | 784847 | exact | 0.48x | ok |
| `bmp-to-png` | ffmpeg | 150.37 ms | [151.33, 153.17, 149.32, 149.74, 150.37] ms | 165.48 MB/s | 154.60 MiB | 800201 | exact | 1.00x | ok |
| `jpg-to-png` | Blood | 100.94 ms | [110.52, 98.11, 100.94, 87.29, 105.23] ms | 4.15 MB/s | 39.71 MiB | 1227289 | 58.86 dB | 1.44x | ok |
| `jpg-to-png` | Rust | 694.11 ms | [712.20, 694.11, 685.49, 691.81, 697.24] ms | 0.60 MB/s | 84.66 MiB | 1226461 | 58.86 dB | 0.21x | ok |
| `jpg-to-png` | ffmpeg | 145.82 ms | [150.11, 144.54, 145.02, 153.06, 145.82] ms | 2.87 MB/s | 108.39 MiB | 1217306 | exact | 1.00x | ok |
| `png-to-jpg-q80` | Blood | 126.66 ms | [126.66, 133.46, 131.94, 125.42, 125.37] ms | 6.32 MB/s | 29.19 MiB | 324733 | 37.61 dB | 1.53x | ok |
| `png-to-jpg-q80` | Rust | 383.88 ms | [388.36, 381.60, 383.88, 386.91, 383.29] ms | 2.08 MB/s | 60.83 MiB | 326548 | 37.51 dB | 0.51x | ok |
| `png-to-jpg-q80` | ffmpeg | 193.97 ms | [194.54, 199.65, 192.26, 192.37, 193.97] ms | 4.13 MB/s | 128.13 MiB | 229585 | 37.16 dB | 1.00x | ok |
| `png-to-jpg-q90` | Blood | 135.95 ms | [137.68, 135.37, 136.12, 126.12, 135.95] ms | 5.89 MB/s | 29.18 MiB | 669952 | 45.31 dB | 1.60x | parity-fail: rep 1: blood vs ffmpeg PSNR delta 3.04 dB exceeds 2.00 dB (45.31 vs 48.35 dB) |
| `png-to-jpg-q90` | Rust | 470.46 ms | [461.69, 470.44, 476.09, 470.46, 473.35] ms | 1.70 MB/s | 59.33 MiB | 672358 | 44.97 dB | 0.46x | parity-fail: rep 1: rust vs ffmpeg PSNR delta 3.38 dB exceeds 2.00 dB (44.97 vs 48.35 dB) |
| `png-to-jpg-q90` | ffmpeg | 217.50 ms | [216.59, 218.08, 217.92, 215.45, 217.50] ms | 3.68 MB/s | 153.12 MiB | 675795 | 48.35 dB | 1.00x | ok |
| `png-to-pnm` | Blood | 112.75 ms | [111.41, 114.72, 117.37, 109.16, 112.75] ms | 7.10 MB/s | 51.20 MiB | 24883217 | exact | 1.28x | ok |
| `png-to-pnm` | Rust | 235.97 ms | [235.97, 245.98, 234.80, 243.19, 233.24] ms | 3.39 MB/s | 56.44 MiB | 24883217 | exact | 0.61x | ok |
| `png-to-pnm` | ffmpeg | 144.27 ms | [144.33, 143.68, 143.01, 144.27, 146.48] ms | 5.55 MB/s | 102.79 MiB | 24883217 | exact | 1.00x | ok |
| `png-to-ico` | Blood | 6.73 ms | [6.70, 7.93, 6.73, 6.91, 6.73] ms | 1.43 MB/s | 4.57 MiB | 9975 | exact | 9.23x | ok |
| `png-to-ico` | Rust | 12.22 ms | [12.16, 12.97, 12.14, 12.55, 12.22] ms | 0.78 MB/s | 6.96 MiB | 9927 | exact | 5.08x | ok |
| `png-to-ico` | ffmpeg | 62.12 ms | [63.26, 62.12, 61.97, 62.44, 61.12] ms | 0.15 MB/s | 58.85 MiB | 10282 | exact | 1.00x | ok |
| `wav-to-wav` | Blood | 5.54 ms | [5.54, 5.63, 5.53, 5.59, 5.46] ms | 2080.32 MB/s | 3.86 MiB | 11520044 | exact | 16.96x | ok |
| `wav-to-wav` | Rust | 15.24 ms | [15.18, 15.24, 15.73, 14.35, 16.44] ms | 756.13 MB/s | 16.80 MiB | 11520044 | exact | 6.16x | ok |
| `wav-to-wav` | ffmpeg | 93.89 ms | [96.04, 93.89, 91.41, 94.75, 91.07] ms | 122.69 MB/s | 53.98 MiB | 11520078 | exact | 1.00x | ok |
| `batch-png-to-jpg-q80` | Blood | 743.08 ms | [779.65, 739.75, 742.65, 743.08, 765.01] ms | 21.50 MB/s | 111.59 MiB | 6635718 | 37.50 dB (3/20) | 0.72x | ok |
| `batch-png-to-jpg-q80` | Rust | 1886.01 ms | [1886.01, 1840.89, 1850.81, 2003.77, 1909.60] ms | 8.47 MB/s | 597.32 MiB | 6671572 | 37.41 dB (3/20) | 0.28x | ok |
| `batch-png-to-jpg-q80` | ffmpeg | 533.05 ms | [534.98, 531.96, 542.69, 533.05, 530.25] ms | 29.96 MB/s | 746.13 MiB | 4740276 | 37.00 dB (3/20) | 1.00x | ok |

### `wav-to-wav` on `btrfs` NVMe (`/dev/nvme0n1p1`)

| Case | Side | Median ms | Raw ms | MB/s | Peak RSS | Output B | Quality | vs ffmpeg | Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `wav-to-wav` | Blood | 4.23 ms | [4.23, 4.34, 4.30, 4.10, 4.12] ms | 2724.51 MB/s | 3.79 MiB | 11520044 | exact | 21.19x | ok |
| `wav-to-wav` | Rust | 14.47 ms | [14.66, 13.48, 14.47, 14.48, 13.13] ms | 796.29 MB/s | 16.83 MiB | 11520044 | exact | 6.19x | ok |
| `wav-to-wav` | ffmpeg | 89.59 ms | [89.59, 88.48, 91.49, 90.53, 88.77] ms | 128.58 MB/s | 53.50 MiB | 11520078 | exact | 1.00x | ok |

## Blood Speedup Summary (Blood vs Rust & vs ffmpeg)

- **`bmp-to-png`**: Blood is **4.24× faster than Rust** and **2.04× faster than ffmpeg** (Peak RSS: 51.36 vs 101.79 vs 154.60 MiB).
- **`jpg-to-png`**: Blood is **6.88× faster than Rust** and **1.44× faster than ffmpeg** (Peak RSS: 39.71 vs 84.66 vs 108.39 MiB).
- **`png-to-jpg-q80`**: Blood is **3.03× faster than Rust** and **1.53× faster than ffmpeg** (Peak RSS: 29.19 vs 60.83 vs 128.13 MiB).
- **`png-to-jpg-q90`**: Blood is **3.46× faster than Rust** and **1.60× faster than ffmpeg** (Peak RSS: 29.18 vs 59.33 vs 153.12 MiB).
- **`png-to-pnm`**: Blood is **2.09× faster than Rust** and **1.28× faster than ffmpeg** (Peak RSS: 51.20 vs 56.44 vs 102.79 MiB).
- **`png-to-ico`**: Blood is **1.82× faster than Rust** and **9.23× faster than ffmpeg** (Peak RSS: 4.57 vs 6.96 vs 58.85 MiB).
- **`wav-to-wav` (`tmpfs`)**: Blood is **2.75× faster than Rust** and **16.96× faster than ffmpeg** (Peak RSS: 3.86 vs 16.80 vs 53.98 MiB).
- **`wav-to-wav` (`btrfs` NVMe)**: Blood is **3.42× faster than Rust** and **21.19× faster than ffmpeg** (Peak RSS: 3.79 vs 16.83 vs 53.50 MiB).
- **`batch-png-to-jpg-q80`**: Blood is **2.54× faster than Rust** and **0.72× of ffmpeg** — while using **5.35× lower Peak RSS than Rust** (111.59 vs 597.32 MiB) and **6.69× lower Peak RSS than ffmpeg** (111.59 vs 746.13 MiB).

## Before / After Progression — Zero Regressions

The Phase 1, #25, and Wave 2 columns preserve the canonical progression; the rightmost two columns isolate **#3** via a controlled A/B (8 reps, clean `origin/main` `8855467` binary vs #3 binary, identical host/fixtures/ffmpeg/flags). Streaming PNG→strip→JPEG was **not** implemented (no public strip API in `fc-png`), so the #3 delta is the mmap/non-append staged I/O, two-level batch, and `encode_into` work only.

| Workload | Phase 1 (`9b8d5f4`) | #25 merged (`bb355a7`) | #25 speedup / RSS | Wave 2 controlled A/B (`c71d8e89` → Wave 2) | A/B speedup | #3 controlled A/B (`8855467` → #3, 8 reps) | #3 speedup / RSS | #3 Quality / Size delta |
| :--- | :---: | :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| `bmp-to-png` (4K) | 104.98 ms | 79.83 ms | **1.32×** / 51.21 → 51.28 MiB | untouched | — | not A/B-measured (5-rep 3-way: 73.62 ms / 51.36 MiB) | — | exact, unchanged |
| `jpg-to-png` (4K) | 94.14 ms | 88.18 ms | **1.07×** / 39.68 → 39.83 MiB | 100.95 → 95.76 ms (10 reps ×2 alternating) | **1.05×** | not A/B-measured (5-rep 3-way: 100.94 ms / 39.71 MiB) | — | bit-identical: 1,227,289 B / 58.86 dB |
| `png-to-jpg-q80` (4K) | 144.16 ms | 135.91 ms | **1.06×** / 52.73 → 29.88 MiB (**1.76× lower**) | 123.24 → 115.69 ms (8 reps) | **1.07×** | 131.63 → 126.49 ms | **1.04×** / 29.17 → 29.16 MiB | bit-identical: 324,733 B / 37.61 dB |
| `png-to-jpg-q90` (4K 4:4:4) | 160.18 ms | 149.77 ms | **1.07×** / 52.73 → 29.95 MiB (**1.76× lower**) | 142.59 → 125.13 ms (8 reps) | **1.14×** | 137.84 → 136.28 ms | 1.01× (noise) / 29.21 → 29.19 MiB | bit-identical: 669,952 B / 45.31 dB |
| `png-to-pnm` (4K) | 134.11 ms | 117.70 ms | **1.14×** / 52.73 → 51.20 MiB | untouched | — | 115.77 → 112.97 ms | **1.02×** / 51.21 → 51.21 MiB | exact, bit-identical: 24,883,217 B |
| `png-to-ico` (256²) | 7.64 ms | 7.06 ms | **1.08×** / 4.55 → 4.60 MiB | untouched | — | not A/B-measured (5-rep 3-way: 6.73 ms / 4.57 MiB) | — | exact, unchanged |
| `wav-to-wav` (60 s, `tmpfs`) | 5.73 ms | 5.81 ms | 0.99× (noise) / 3.80 → 3.81 MiB | untouched | — | 5.63 → 5.64 ms | 1.00× (noise) / 3.81 → 3.81 MiB | exact, bit-identical: 11,520,044 B |
| `wav-to-wav` (60 s, `btrfs` NVMe) | 4.59 ms | 4.32 ms | **1.06×** / 3.81 → 3.81 MiB | untouched | — | 5-rep 3-way: 4.23 ms / 3.79 MiB | — | exact, bit-identical |
| `batch-png-to-jpg-q80` (20× 4K) | 836.33 ms | 872.13 ms | 0.96× (noise; clean 7-rep repeat 858.04 ms) / 206.67 → 112.65 MiB (**1.83× lower**) | 810.47 → 739.44 ms (8 reps) | **1.10×** | 777.40 → 751.71 ms | **1.03×** / 109.29 → 111.03 MiB (+1.6%) | 37.50 dB unchanged (3/20); 6,635,436 → 6,635,718 B (+0.004%) |

Merged `origin/main` (`8855467`, #25 + #26) already carries the low-RSS streaming/JPEG paths (~29 MiB on `png-to-jpg`, ~109 MiB on batch), which is why the #3 RSS delta is flat rather than another step-change; the remaining #3 gains are small but real on the I/O- and batch-heavy workloads (`png-to-jpg-q80` **1.04×**, `png-to-pnm` **1.02×**, `batch-png-to-jpg-q80` **1.03×**, `png-to-jpg-q90` and `wav-to-wav` within noise) with zero quality/size regression.

## Honest Caveats

1. **Hostname spelling (`CANONICAL: no`):** `/etc/hostname` on this i7-6700 / RTX 2060 / `ffmpeg n9.1` host is `SCHWARBAER2` (missing `Z`), while `AGENTS.md` invariant #11 and `tools/bench/bench.blood` (`is_canonical_host`) check for `SCHWARZBAER2`. Consequently `fastconv-bench` printed `CANONICAL: no`. Hardware and `ffmpeg n9.1` match the canonical class.
2. **Pre-merge measurement:** #3 was measured as an uncommitted working tree on `origin/main` `8855467` (`git diff | sha256sum = 8690c50d6c99a18d282a73b19837c8b6a749cfff7affa5731aeffc78a69ce9ee`); if `$babysit` review changes hot paths, re-benchmark before recording canonical post-merge numbers.
3. **Local vs CI Blood version:** Local benchmarks were built and run with `blood 0.0.23 (#304e45c1, store vintage #ce5d0f30)`; GitHub Actions CI runs `blood 0.0.26 (#9278c48e, store vintage #33f2e756)`.
4. **`png-to-jpg-q90` parity failure (pre-existing, both Blood and Rust):** `fastconv-bl` and Rust `fastconv` both default to `4:4:4` at `Q90+`. Against `ffmpeg -c:v mjpeg -pix_fmt yuvj444p -q:v 2`, output sizes match closely (`669,952 B` Blood / `0.99×`, `672,358 B` Rust / `0.99×`, `675,795 B` ffmpeg), but PSNR trails by `3.04 dB` (Blood: `45.31 dB` vs ffmpeg `48.35 dB`) and `3.38 dB` (Rust: `44.97 dB` vs `48.35 dB`), exceeding the harness's `2.00 dB` parity threshold and causing `fastconv-bench` to exit `1`. Blood edges Rust by `+0.34 dB` at virtually identical size; both share the same quantization/color-transform gap against `ffmpeg`'s `yuvj444p -q:v 2` encoder. `tools/bench` still prints the pre-#21 note text (`PR 6 adds --chroma`).
5. **`png-to-jpg-q80` / `batch-png-to-jpg-q80` size vs PSNR:** Against `ffmpeg -c:v mjpeg -pix_fmt yuvj420p -q:v 6`, both Blood and Rust stay within the `1.50×` size parity guardrail (`1.41×` single-image: `324,733 B` / `326,548 B` vs `229,585 B`; `1.40×` batch: `6,635,718 B` / `6,671,572 B` vs `4,740,276 B`) with slightly higher PSNR (`+0.45 dB` Blood / `+0.35 dB` Rust single; `+0.50 dB` Blood / `+0.41 dB` Rust batch). The #3 batch output differs from the `origin/main` baseline by only `+282 B` across 20 frames (`+0.004%`) with identical `37.50 dB` mean PSNR; on the measured tree this came from inner strip parallelism adding `DRI`/`RSTn` restart markers, and post-review fixes bounded inner fan-out by the outer budget (see Caveat 2 — re-benchmark after merge).
6. **`batch-png-to-jpg-q80` concurrency & RSS:** `fastconv-bl` batch mode defaults to physical cores (`4` outer workers on i7-6700, bounded by `ResourceBudget`; inner strip workers derive from the outer budget per `R-MEM-06`, so total concurrent tasks never exceed the authorized worker count) and completes in `743.08 ms` at `111.59 MiB` Peak RSS. `ffmpeg` uses more threads and `746.13 MiB` Peak RSS (`6.69×` higher) for `533.05 ms`; Rust uses `597.32 MiB` Peak RSS (`5.35×` higher) for `1,886.01 ms`. Controlled A/B shows #3 at `111.03 MiB` vs `109.29 MiB` on `origin/main` (+1.6%, within run-to-run variance).
7. **Binary size scope:** `fastconv-bl` currently builds only Phase 1 codecs, whereas Rust `fastconv` (`17M`) builds `all-codecs` (including video, AV1/HEIC/JXL/WebP, and audio codecs not yet implemented in Blood).
8. **`tmpfs` vs `btrfs` NVMe:** The main suite used `--work-dir /tmp/opencode/f3-bench/work` (`tmpfs`). `wav-to-wav` was additionally re-measured on `--work-dir /home/booderso/.cache/fc-rebench-tmp` (`btrfs` NVMe), where Blood reached `4.23 ms` (`2,724.51 MB/s`, `21.19×` vs `ffmpeg`).
9. **Opponent SHA drift:** the Rust opponent was built at `0ae596e0` (4 commits after baseline `4a2a23f5`); those commits add AV1/HEVC/JXL decoder/encoder dependencies and do not touch JPEG/YUV/PNG/WAV paths, so the 3-way comparison remains fair.

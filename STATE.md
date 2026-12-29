# fastconv-bl — Phase 1 Benchmark State

Single authoritative post-merge snapshot for **Phase 1 Performance Closure** (PRs #16–#21 merged on `origin/main`).

> Updated: `2026-12-29`

## Provenance & Environment

| Field | Value |
| :--- | :--- |
| **Measured SHA (`fastconv-bl`)** | `9b8d5f4296d93f0cbb24c502ce426af597e748ad` (clean `origin/main`, PRs #16–#21) |
| **Opponent SHA (Rust `fastconv`)** | `4a2a23f5` (clean checkout `/home/booderso/fastconv`, default features `all-codecs`) |
| **Host (`/etc/hostname`)** | `SCHWARBAER2` *(note: missing `Z` vs `AGENTS.md`'s `SCHWARZBAER2` — see Caveats)* |
| **Canonical check (`fastconv-bench`)** | `CANONICAL: no` *(strict hostname match expects `SCHWARZBAER2`)* |
| **CPU / RAM** | `Intel(R) Core(TM) i7-6700 CPU @ 3.40GHz` (4 physical cores / 8 threads), `31 GiB` RAM |
| **OS / Kernel** | `Linux SCHWARBAER2 7.4.0-6-cachyos #1 SMP PREEMPT_DYNAMIC x86_64` |
| **Blood toolchain (local bench)** | `blood 0.0.23 (#304e45c1, store vintage #ce5d0f30)` |
| **Blood toolchain (GitHub CI)** | `blood 0.0.26 (#9278c48e, store vintage #33f2e756)` *(run `52543417734` on `9b8d5f4`, x86_64 & ARM64 green)* |
| **Rust toolchain** | `rustc 1.100.0 (0ef1bc386 2026-11-09)` |
| **Opponent `ffmpeg`** | `ffmpeg version n9.1 Copyright (c) 2000-2026 the FFmpeg developers` |
| **Blood build flags / env** | `--release --opt 3 --lto thin`, `BLOOD_CPU: default (x86-64-v3)`, `BLOOD_THREADS: default (auto)` |
| **Rust build flags** | `cargo build --release -p fastconv-cli --bin fastconv` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`, `strip = true`) |
| **Binary sizes** | `fastconv-bl`: `1.4M` (Phase 1 codecs) · `fastconv-bench`: `802K` · `fastconv-fixtures`: `654K` · Rust `fastconv`: `17M` (`all-codecs`) |
| **Filesystems** | Main suite `--work-dir`: `tmpfs` (`/tmp`) · Separate WAV check `--work-dir`: `btrfs` NVMe (`/dev/nvme0n1p1`, `/home`) |
| **Repetitions & RSS** | `--reps 5` (+1 untimed warmup per side), pure-Blood `/proc/<pid>/status` `VmHWM` polled every 1 ms |
| **Validation** | All outputs probed via `fastconv.probe`, decoded via `ffmpeg -v error -xerror -f null -`, and checked for exact pixel/PCM match or RGB PSNR; `fastconv-bench` exited `1` solely because `png-to-jpg-q90` triggered the 2.00 dB PSNR parity gate on both Blood and Rust (see Caveats) |

## Exact Commands

```sh
# Blood binaries (built into /tmp/fc-rebench, removed after run)
blood load .
blood build fastconv.cli.main --release --opt 3 --lto thin -o /tmp/fc-rebench/fastconv-bl
blood build fastconv.fixtures.main --release --opt 3 --lto thin -o /tmp/fc-rebench/fastconv-fixtures
blood build fastconv.bench.main --release --opt 3 --lto thin -o /tmp/fc-rebench/fastconv-bench

# Rust binary (clean /home/booderso/fastconv @ 4a2a23f5)
CARGO_TARGET_DIR=/tmp/fc-rebench/rust-target cargo build --manifest-path /home/booderso/fastconv/Cargo.toml --release -p fastconv-cli --bin fastconv

# Fixtures (3840x2160 testsrc2, 256x256 PNG, 60 s 48 kHz stereo PCM WAV, 20x 4K PNG batch)
/tmp/fc-rebench/fastconv-fixtures generate --out /tmp/fc-rebench/fixtures

# Main 3-way suite (tmpfs /tmp/fc-rebench/work)
/tmp/fc-rebench/fastconv-bench run \
  --fastconv-bin /tmp/fc-rebench/fastconv-bl \
  --rust-bin /tmp/fc-rebench/rust-target/release/fastconv \
  --fixtures /tmp/fc-rebench/fixtures \
  --work-dir /tmp/fc-rebench/work \
  --build-flags "--release --opt 3 --lto thin" \
  --reps 5 \
  --cases bmp-to-png,jpg-to-png,png-to-jpg-q80,png-to-jpg-q90,png-to-pnm,png-to-ico,wav-to-wav,batch-png-to-jpg-q80

# Separate btrfs NVMe WAV check (/home/booderso/.cache/fc-rebench-tmp)
/tmp/fc-rebench/fastconv-bench run \
  --fastconv-bin /tmp/fc-rebench/fastconv-bl \
  --rust-bin /tmp/fc-rebench/rust-target/release/fastconv \
  --fixtures /tmp/fc-rebench/fixtures \
  --work-dir /home/booderso/.cache/fc-rebench-tmp \
  --build-flags "--release --opt 3 --lto thin" \
  --reps 5 \
  --cases wav-to-wav
```

All scratch directories (`/tmp/fc-rebench` and `/home/booderso/.cache/fc-rebench-tmp`) were removed after measurement; no build artifacts or fixtures were left in either repository.

### Fixture Input Sizes

- `sample.png`: `800,201` B (`3840x2160` lossless PNG, `-compression_level 6`, `testsrc2`)
- `sample.jpg`: `418,486` B (`3840x2160` JPEG, `-q:v 2`, `testsrc2`)
- `sample_256.png`: `9,590` B (`256x256` lossless PNG, `testsrc2`)
- `sample.wav`: `11,520,044` B (`60 s`, `48,000 Hz`, 2 ch, 16-bit PCM, `2,880,000` samples)
- `batch_png/img_01..20.png`: `15,972,611` B total (`20x 3840x2160` PNG frames)

## 3-Way Head-to-Head Results (Blood vs Rust vs ffmpeg, `tmpfs`)

| Case | Side | Median ms | Raw ms | MB/s | Peak RSS | Output B | Quality | vs ffmpeg | Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `bmp-to-png` | Blood | 104.98 ms | [98.65, 107.44, 109.84, 104.98, 98.79] ms | 237.02 MB/s | 51.21 MiB | 785048 | exact | 1.99x | ok |
| `bmp-to-png` | Rust | 355.15 ms | [356.60, 350.71, 355.15, 355.78, 354.53] ms | 70.06 MB/s | 102.23 MiB | 784847 | exact | 0.59x | ok |
| `bmp-to-png` | ffmpeg | 208.63 ms | [206.81, 211.77, 208.63, 207.38, 209.56] ms | 119.27 MB/s | 156.32 MiB | 800201 | exact | 1.00x | ok |
| `jpg-to-png` | Blood | 94.14 ms | [94.14, 93.27, 117.83, 103.18, 93.71] ms | 4.45 MB/s | 39.68 MiB | 1227289 | 58.86 dB | 1.85x | ok |
| `jpg-to-png` | Rust | 750.96 ms | [790.81, 767.42, 742.29, 744.27, 750.96] ms | 0.56 MB/s | 83.79 MiB | 1226461 | 58.86 dB | 0.23x | ok |
| `jpg-to-png` | ffmpeg | 174.59 ms | [174.59, 175.24, 170.16, 178.04, 173.76] ms | 2.40 MB/s | 108.21 MiB | 1217306 | exact | 1.00x | ok |
| `png-to-jpg-q80` | Blood | 144.16 ms | [143.24, 143.62, 144.55, 144.16, 145.41] ms | 5.55 MB/s | 52.73 MiB | 326157 | 37.63 dB | 1.61x | ok |
| `png-to-jpg-q80` | Rust | 386.96 ms | [387.30, 386.96, 384.28, 381.68, 389.65] ms | 2.07 MB/s | 57.07 MiB | 326548 | 37.51 dB | 0.60x | ok |
| `png-to-jpg-q80` | ffmpeg | 232.02 ms | [241.68, 232.02, 245.96, 229.80, 231.50] ms | 3.45 MB/s | 124.57 MiB | 229585 | 37.16 dB | 1.00x | ok |
| `png-to-jpg-q90` | Blood | 160.18 ms | [166.75, 160.18, 156.82, 153.34, 161.02] ms | 5.00 MB/s | 52.73 MiB | 672726 | 45.34 dB | 1.62x | parity-fail: rep 1: blood vs ffmpeg PSNR delta 3.01 dB exceeds 2.00 dB (45.34 vs 48.35 dB) |
| `png-to-jpg-q90` | Rust | 484.07 ms | [484.81, 482.59, 487.38, 484.07, 481.29] ms | 1.65 MB/s | 55.75 MiB | 672358 | 44.97 dB | 0.53x | parity-fail: rep 1: rust vs ffmpeg PSNR delta 3.38 dB exceeds 2.00 dB (44.97 vs 48.35 dB) |
| `png-to-jpg-q90` | ffmpeg | 258.70 ms | [258.70, 257.02, 260.94, 263.32, 257.81] ms | 3.09 MB/s | 151.53 MiB | 675795 | 48.35 dB | 1.00x | ok |
| `png-to-pnm` | Blood | 134.11 ms | [133.84, 134.11, 136.72, 133.92, 137.05] ms | 5.97 MB/s | 52.73 MiB | 24883217 | exact | 1.35x | ok |
| `png-to-pnm` | Rust | 247.77 ms | [245.43, 247.77, 248.27, 246.52, 257.15] ms | 3.23 MB/s | 55.08 MiB | 24883217 | exact | 0.73x | ok |
| `png-to-pnm` | ffmpeg | 180.91 ms | [174.81, 180.91, 182.17, 181.02, 177.58] ms | 4.42 MB/s | 100.46 MiB | 24883217 | exact | 1.00x | ok |
| `png-to-ico` | Blood | 7.64 ms | [8.65, 7.54, 7.60, 7.73, 7.64] ms | 1.26 MB/s | 4.55 MiB | 9975 | exact | 8.63x | ok |
| `png-to-ico` | Rust | 12.48 ms | [13.15, 12.42, 12.48, 13.17, 12.35] ms | 0.77 MB/s | 7.35 MiB | 9927 | exact | 5.28x | ok |
| `png-to-ico` | ffmpeg | 65.89 ms | [65.02, 65.89, 66.06, 66.76, 65.66] ms | 0.15 MB/s | 57.21 MiB | 10282 | exact | 1.00x | ok |
| `wav-to-wav` | Blood | 5.73 ms | [5.71, 5.89, 5.69, 5.95, 5.73] ms | 2009.31 MB/s | 3.80 MiB | 11520044 | exact | 16.75x | ok |
| `wav-to-wav` | Rust | 19.74 ms | [19.74, 20.61, 19.48, 20.34, 19.57] ms | 583.54 MB/s | 17.19 MiB | 11520044 | exact | 4.86x | ok |
| `wav-to-wav` | ffmpeg | 96.04 ms | [96.04, 96.75, 95.20, 94.53, 96.61] ms | 119.96 MB/s | 54.94 MiB | 11520078 | exact | 1.00x | ok |
| `batch-png-to-jpg-q80` | Blood | 836.33 ms | [951.58, 836.33, 860.21, 829.84, 831.73] ms | 19.10 MB/s | 206.67 MiB | 6663793 | 37.52 dB (3/20) | 0.79x | ok |
| `batch-png-to-jpg-q80` | Rust | 1900.11 ms | [1900.11, 2027.04, 1875.85, 2237.89, 1885.70] ms | 8.41 MB/s | 582.30 MiB | 6671572 | 37.41 dB (3/20) | 0.35x | ok |
| `batch-png-to-jpg-q80` | ffmpeg | 661.18 ms | [650.15, 652.60, 661.18, 663.41, 718.76] ms | 24.16 MB/s | 745.83 MiB | 4740276 | 37.00 dB (3/20) | 1.00x | ok |

### `wav-to-wav` on `btrfs` NVMe (`/dev/nvme0n1p1`)

| Case | Side | Median ms | Raw ms | MB/s | Peak RSS | Output B | Quality | vs ffmpeg | Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `wav-to-wav` | Blood | 4.59 ms | [4.59, 4.69, 4.53, 4.59, 4.51] ms | 2510.67 MB/s | 3.81 MiB | 11520044 | exact | 20.40x | ok |
| `wav-to-wav` | Rust | 18.13 ms | [22.55, 18.44, 18.13, 17.07, 16.26] ms | 635.24 MB/s | 17.26 MiB | 11520044 | exact | 5.16x | ok |
| `wav-to-wav` | ffmpeg | 93.60 ms | [90.10, 89.34, 94.64, 95.06, 93.60] ms | 123.08 MB/s | 54.41 MiB | 11520078 | exact | 1.00x | ok |

## Blood Speedup Summary (Blood vs Rust & vs ffmpeg)

- **`bmp-to-png`**: Blood is **3.38× faster than Rust** and **1.99× faster than ffmpeg** (Peak RSS: 51.21 vs 102.23 vs 156.32 MiB).
- **`jpg-to-png`**: Blood is **7.98× faster than Rust** and **1.85× faster than ffmpeg** (Peak RSS: 39.68 vs 83.79 vs 108.21 MiB).
- **`png-to-jpg-q80`**: Blood is **2.68× faster than Rust** and **1.61× faster than ffmpeg** (Peak RSS: 52.73 vs 57.07 vs 124.57 MiB).
- **`png-to-jpg-q90`**: Blood is **3.02× faster than Rust** and **1.62× faster than ffmpeg** (Peak RSS: 52.73 vs 55.75 vs 151.53 MiB).
- **`png-to-pnm`**: Blood is **1.85× faster than Rust** and **1.35× faster than ffmpeg** (Peak RSS: 52.73 vs 55.08 vs 100.46 MiB).
- **`png-to-ico`**: Blood is **1.63× faster than Rust** and **8.63× faster than ffmpeg** (Peak RSS: 4.55 vs 7.35 vs 57.21 MiB).
- **`wav-to-wav` (`tmpfs`)**: Blood is **3.45× faster than Rust** and **16.75× faster than ffmpeg** (Peak RSS: 3.80 vs 17.19 vs 54.94 MiB).
- **`wav-to-wav` (`btrfs` NVMe)**: Blood is **3.95× faster than Rust** and **20.40× faster than ffmpeg** (Peak RSS: 3.81 vs 17.26 vs 54.41 MiB).
- **`batch-png-to-jpg-q80`**: Blood is **2.27× faster than Rust** and **0.79× of ffmpeg** — while using **2.82× lower Peak RSS than Rust** (206.67 vs 582.30 MiB) and **3.61× lower Peak RSS than ffmpeg** (206.67 vs 745.83 MiB).

## Before (`a5b4d30`) vs After (`9b8d5f4`) — Blood Phase 1 Closure

| Workload | Before (`a5b4d30`) | After (`9b8d5f4`) | Speedup | Peak RSS (Before → After) |
| :--- | :---: | :---: | :---: | :---: |
| `bmp-to-png` (4K) | 596.8 ms | 104.98 ms | **5.68×** | 52.9 MiB → 51.21 MiB |
| `jpg-to-png` (4K) | 798.0 ms | 94.14 ms | **8.48×** | 59.3 MiB → 39.68 MiB |
| `png-to-jpg-q80` (4K) | 325.9 ms | 144.16 ms | **2.26×** | — → 52.73 MiB |
| `png-to-jpg-q90` (4K 4:4:4) | 430.3 ms | 160.18 ms | **2.69×** | — → 52.73 MiB |
| `wav-to-wav` (60 s, `tmpfs`) | 74.5 ms | 5.73 ms | **13.00×** | 26.6 MiB → 3.80 MiB |
| `wav-to-wav` (60 s, `btrfs` NVMe) | 74.5 ms | 4.59 ms | **16.23×** | 26.6 MiB → 3.81 MiB |
| `batch-png-to-jpg-q80` (20× 4K) | 6,602.6 ms (seq) | 836.33 ms | **7.89×** | 75.6 MiB (seq) → 206.67 MiB |

## PR #16–#21 Summary

- **#16** (`3667b00`) — `feat(bench): add fair comparison harness, Peak RSS, and new fixture cases`
- **#17** (`2b9070c`) — `perf(io,wav): 256 KiB staging, --durable opt-in, and streaming WAV passthrough`
- **#18** (`deac001`) — `feat(cli,pipeline,probe,domain): batch CLI and bounded work-stealing workers`
- **#19** (`692080a`) — `perf(deflate,png,pipeline,cli): SIMD Deflate/PNG, L2 u16 matcher, and parallel 4-strip encode`
- **#20** (`87a21b4`) — `perf(jpeg-dec,yuv,pipeline): SIMD Loeffler IDCT, streaming baseline decode, SWAR BitReader, and parallel row-band YUV`
- **#21** (`9b8d5f4`) — `perf(jpeg-enc,yuv,domain,pipeline,cli): --chroma, SIMD FDCT/Q15 strip YCbCr, u64 SWAR BitWriter, and DRI/RSTn parallel strips`

## Honest Caveats

1. **Hostname spelling (`CANONICAL: no`):** `/etc/hostname` on this i7-6700 / RTX 2060 / `ffmpeg n9.1` host is `SCHWARBAER2` (missing `Z`), while `AGENTS.md` and `tools/bench/bench.blood` (`is_canonical_host`) check for `SCHWARZBAER2`. Consequently `fastconv-bench` printed `CANONICAL: no`. Hardware and `ffmpeg n9.1` match the canonical class.
2. **Local vs CI Blood version:** Local benchmarks were built and run with `blood 0.0.23 (#304e45c1, store vintage #ce5d0f30)`; GitHub Actions CI (run `52543417734` on `9b8d5f4`, both x86_64 and ARM64 green) runs `blood 0.0.26 (#9278c48e, store vintage #33f2e756)`.
3. **`png-to-jpg-q90` parity failure (both Blood and Rust):** `fastconv-bl` and Rust `fastconv` both default to `4:4:4` at `Q90+` (`--chroma <420|444>` landed in #21, keeping `444` as default at Q90+). Against `ffmpeg -c:v mjpeg -pix_fmt yuvj444p -q:v 2`, output sizes match closely (`672,726 B` Blood / `1.00×`, `672,358 B` Rust / `0.99×`, `675,795 B` ffmpeg), but PSNR trails by `3.01 dB` (Blood: `45.34 dB` vs ffmpeg `48.35 dB`) and `3.38 dB` (Rust: `44.97 dB` vs ffmpeg `48.35 dB`), exceeding the harness's `2.00 dB` parity threshold and causing `fastconv-bench` to exit `1`. Blood edges Rust by **`+0.37 dB`** at virtually identical size; both share the same quantization/color-transform gap against `ffmpeg`'s `yuvj444p -q:v 2` encoder. Note that `tools/bench` still prints the pre-#21 note text (`PR 6 adds --chroma`).
4. **`png-to-jpg-q80` / `batch-png-to-jpg-q80` size vs PSNR:** Against `ffmpeg -c:v mjpeg -pix_fmt yuvj420p -q:v 6`, both Blood and Rust stay within the `1.50×` size parity guardrail (`1.42×` single-image: `326,157 B` / `326,548 B` vs `229,585 B`; `1.41×` batch: `6,663,793 B` / `6,671,572 B` vs `4,740,276 B`) with slightly higher PSNR (`+0.47 dB` Blood / `+0.35 dB` Rust single; `+0.52 dB` Blood / `+0.41 dB` Rust batch).
5. **`batch-png-to-jpg-q80` concurrency & RSS:** `fastconv-bl` batch mode defaults to physical cores (`4` workers on i7-6700, bounded by `ResourceBudget`, inner `max_workers = 1` per worker to prevent nested oversubscription) and completes in `836.33 ms` at `206.67 MiB` Peak RSS. `ffmpeg` uses more threads and `745.83 MiB` Peak RSS (`3.61×` higher) for `661.18 ms`; Rust uses `582.30 MiB` Peak RSS (`2.82×` higher) for `1,900.11 ms`.
6. **Binary size scope:** `fastconv-bl` (`1.4M`) currently builds only Phase 1 codecs, whereas Rust `fastconv` (`17M`) builds `all-codecs` (including video, AV1/HEIC/JXL/WebP, and audio codecs not yet implemented in Blood).
7. **`tmpfs` vs `btrfs` NVMe:** The main suite used `--work-dir /tmp/fc-rebench/work` (`tmpfs`). `wav-to-wav` was additionally re-measured on `--work-dir /home/booderso/.cache/fc-rebench-tmp` (`btrfs` NVMe), where Blood reached `4.59 ms` (`2,510.67 MB/s`, `20.40×` vs `ffmpeg`).

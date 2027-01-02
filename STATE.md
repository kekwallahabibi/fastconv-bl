# fastconv-bl — Benchmark State

Historical (stale, pre-fix) snapshot for **streaming Paeth/Deflate inflate** (`perf/png-paeth-inflate-and-streaming`, measured on `c71d8e8` + working-tree diff `sha256:320f557e…`, rebased onto `c4c3238` (#24) for merge — #23/#24 touch only `fc-gif`/`fc-ogg`, so the measured diff is unchanged). These numbers predate the pre-PR self-review fixes and are **not authoritative for canonical use** until `$rebenchmark-main` re-measures the merged `origin/main`. Phase 1 Performance Closure baseline (`9b8d5f4`, PRs #16–#21) is the "Before" column below.

> Updated: `2027-01-02`

## Provenance & Environment

| Field | Value |
| :--- | :--- |
| **Measured commit (`fastconv-bl`)** | `c71d8e89f7265b64941f5853423b6c5d2aceab4c` (HEAD, clean base) + uncommitted working-tree diff `sha256:320f557e7a93d3d7554ccc14e4a64ec331381a83997e1a1cc0c67970203d6c47` (7 modified files in `pkg/deps/fc-deflate` and `pkg/deps/fc-png`; untracked `pkg/deps/fc-deflate/stream_tests.blood`, `pkg/deps/fc-png/filter_tests.blood`) |
| **Opponent SHA (Rust `fastconv`)** | `0ae596e07697d3d754811eb8088fdacfad6ec56e` (clean checkout `/home/booderso/fastconv`, default features `all-codecs`) |
| **Host (`/etc/hostname`)** | `SCHWARBAER2` *(note: missing `Z` vs `AGENTS.md`'s `SCHWARZBAER2` — see Caveats)* |
| **Canonical check (`fastconv-bench`)** | `CANONICAL: no` *(strict hostname match expects `SCHWARZBAER2`)* |
| **CPU / RAM** | `Intel(R) Core(TM) i7-6700 CPU @ 3.40GHz` (4 physical cores / 8 threads), `31 GiB` RAM |
| **OS / Kernel** | `Linux SCHWARBAER2 7.4.0-6-cachyos #1 SMP PREEMPT_DYNAMIC x86_64` |
| **Blood toolchain (local bench)** | `blood 0.0.23 (#304e45c1, store vintage #ce5d0f30)` |
| **Blood toolchain (GitHub CI)** | `blood 0.0.26 (#9278c48e, store vintage #33f2e756)` *(Phase 1 run `52543417734` on `9b8d5f4`, x86_64 & ARM64 green)* |
| **Rust toolchain** | `rustc 1.100.0 (0ef1bc386 2026-11-09)` |
| **Opponent `ffmpeg`** | `ffmpeg version n9.1 Copyright (c) 2000-2026 the FFmpeg developers` |
| **Blood build flags / env** | `--release --opt 3 --lto thin`, `BLOOD_CPU: default (x86-64-v3)`, `BLOOD_THREADS: default (auto)` |
| **Rust build flags** | `cargo build --release -p fastconv-cli --bin fastconv` (`opt-level = 3`, `lto = "fat"`, `codegen-units = 1`, `strip = true`) |
| **Binary sizes** | `fastconv-bl`: `1.4M` (Phase 1 codecs) · `fastconv-bench`: `802K` · `fastconv-fixtures`: `654K` · `fastconv-verify`: `518K` · Rust `fastconv`: `13M` (`all-codecs`) |
| **Filesystems** | Main suite `--work-dir`: `tmpfs` (`/tmp`) · Separate WAV check `--work-dir`: `btrfs` NVMe (`/dev/nvme0n1p1`, `/home`) |
| **Repetitions & RSS** | `--reps 5` (+1 untimed warmup per side), pure-Blood `/proc/<pid>/status` `VmHWM` polled every 1 ms |
| **Verification on measured tree** | `blood check` ok, `blood lint` (advice-only), `blood test --all-reaching` 398/398 passed (0 failed) on the measured (`c71d8e8`+diff) tree — the post-fix PR tree reports 501/501 separately; not a claim about the merged tree, `blood build fastconv.verify.main` ok, `check-fastconv-rules-sync --base origin/main` OK (47/47) |
| **Validation** | All outputs probed via `fastconv.probe`, decoded via `ffmpeg -v error -xerror -f null -`, and checked for exact pixel/PCM match or RGB PSNR; `fastconv-bench` exited `1` solely because `png-to-jpg-q90` triggered the 2.00 dB PSNR parity gate on both Blood and Rust (see Caveats) |

## Exact Commands

```sh
# Blood binaries (built into /tmp/opencode/fc-bench-f1, scratch-only)
blood load .
blood check && blood lint && blood test --all-reaching
blood build fastconv.verify.main --release --opt 3 --lto thin -o /tmp/opencode/fc-bench-f1/fastconv-verify
blood build fastconv.cli.main --release --opt 3 --lto thin -o /tmp/opencode/fc-bench-f1/fastconv-bl
blood build fastconv.fixtures.main --release --opt 3 --lto thin -o /tmp/opencode/fc-bench-f1/fastconv-fixtures
blood build fastconv.bench.main --release --opt 3 --lto thin -o /tmp/opencode/fc-bench-f1/fastconv-bench
~/.local/share/agent-config/bin/check-fastconv-rules-sync --repo . --base origin/main

# Rust binary (clean /home/booderso/fastconv @ 0ae596e0)
CARGO_TARGET_DIR=/tmp/opencode/fc-bench-f1/rust-target cargo build --manifest-path /home/booderso/fastconv/Cargo.toml --release -p fastconv-cli --bin fastconv

# Fixtures (3840x2160 testsrc2, 256x256 PNG, 60 s 48 kHz stereo PCM WAV, 20x 4K PNG batch)
/tmp/opencode/fc-bench-f1/fastconv-fixtures generate --out /tmp/opencode/fc-bench-f1/fixtures

# Main 3-way suite (tmpfs /tmp/opencode/fc-bench-f1/work)
/tmp/opencode/fc-bench-f1/fastconv-bench run \
  --fastconv-bin /tmp/opencode/fc-bench-f1/fastconv-bl \
  --rust-bin /tmp/opencode/fc-bench-f1/rust-target/release/fastconv \
  --fixtures /tmp/opencode/fc-bench-f1/fixtures \
  --work-dir /tmp/opencode/fc-bench-f1/work \
  --build-flags "--release --opt 3 --lto thin" \
  --reps 5 \
  --cases bmp-to-png,jpg-to-png,png-to-jpg-q80,png-to-jpg-q90,png-to-pnm,png-to-ico,wav-to-wav,batch-png-to-jpg-q80

# Separate btrfs NVMe WAV check (/home/booderso/.cache/fc-rebench-tmp)
/tmp/opencode/fc-bench-f1/fastconv-bench run \
  --fastconv-bin /tmp/opencode/fc-bench-f1/fastconv-bl \
  --rust-bin /tmp/opencode/fc-bench-f1/rust-target/release/fastconv \
  --fixtures /tmp/opencode/fc-bench-f1/fixtures \
  --work-dir /home/booderso/.cache/fc-rebench-tmp \
  --build-flags "--release --opt 3 --lto thin" \
  --reps 5 \
  --cases wav-to-wav
```

Two earlier measurement runs were discarded: one overlapped PR #24's `cargo test` on the same host, and one showed a transient batch-case outlier (`1164.37 ms`) later confirmed as noise by a clean 7-rep batch repeat (`858.04 ms`, `[937.41, 861.62, 856.65, 888.90, 855.48, 855.64, 858.04] ms`). The tables below come from the final clean serial `--reps 5` runs with zero competing CPU-heavy processes.

### Fixture Input Sizes

- `sample.png`: `800,201` B (`3840x2160` lossless PNG, `-compression_level 6`, `testsrc2`)
- `sample.jpg`: `418,486` B (`3840x2160` JPEG, `-q:v 2`, `testsrc2`)
- `sample_256.png`: `9,590` B (`256x256` lossless PNG, `testsrc2`)
- `sample.wav`: `11,520,044` B (`60 s`, `48,000 Hz`, 2 ch, 16-bit PCM, `2,880,000` samples)
- `batch_png/img_01..20.png`: `15,972,611` B total (`20x 3840x2160` PNG frames)

## 3-Way Head-to-Head Results (Blood vs Rust vs ffmpeg, `tmpfs`)

| Case | Side | Median ms | Raw ms | MB/s | Peak RSS | Output B | Quality | vs ffmpeg | Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `bmp-to-png` | Blood | 79.83 ms | [79.83, 101.26, 98.45, 79.44, 78.43] ms | 311.69 MB/s | 51.28 MiB | 785048 | exact | 1.99x | ok |
| `bmp-to-png` | Rust | 314.74 ms | [312.27, 318.09, 314.82, 314.74, 310.30] ms | 79.06 MB/s | 101.76 MiB | 784847 | exact | 0.50x | ok |
| `bmp-to-png` | ffmpeg | 158.88 ms | [164.75, 149.86, 173.41, 147.23, 158.88] ms | 156.62 MB/s | 153.56 MiB | 800201 | exact | 1.00x | ok |
| `jpg-to-png` | Blood | 88.18 ms | [107.85, 87.54, 86.65, 88.18, 96.71] ms | 4.75 MB/s | 39.83 MiB | 1227289 | 58.86 dB | 1.66x | ok |
| `jpg-to-png` | Rust | 701.84 ms | [714.27, 701.84, 701.07, 715.70, 697.39] ms | 0.60 MB/s | 84.55 MiB | 1226461 | 58.86 dB | 0.21x | ok |
| `jpg-to-png` | ffmpeg | 146.14 ms | [143.80, 147.80, 146.14, 163.26, 142.78] ms | 2.86 MB/s | 108.26 MiB | 1217306 | exact | 1.00x | ok |
| `png-to-jpg-q80` | Blood | 135.91 ms | [134.41, 137.30, 137.74, 135.91, 135.77] ms | 5.89 MB/s | 29.88 MiB | 326157 | 37.63 dB | 1.46x | ok |
| `png-to-jpg-q80` | Rust | 383.97 ms | [385.04, 383.97, 380.21, 378.52, 387.79] ms | 2.08 MB/s | 60.62 MiB | 326548 | 37.51 dB | 0.52x | ok |
| `png-to-jpg-q80` | ffmpeg | 198.68 ms | [191.86, 193.35, 203.33, 209.17, 198.68] ms | 4.03 MB/s | 127.62 MiB | 229585 | 37.16 dB | 1.00x | ok |
| `png-to-jpg-q90` | Blood | 149.77 ms | [158.54, 149.77, 157.51, 146.22, 149.25] ms | 5.34 MB/s | 29.95 MiB | 672726 | 45.34 dB | 1.44x | parity-fail: rep 1: blood vs ffmpeg PSNR delta 3.01 dB exceeds 2.00 dB (45.34 vs 48.35 dB) |
| `png-to-jpg-q90` | Rust | 477.32 ms | [491.43, 477.32, 470.57, 470.75, 490.61] ms | 1.68 MB/s | 59.27 MiB | 672358 | 44.97 dB | 0.45x | parity-fail: rep 1: rust vs ffmpeg PSNR delta 3.38 dB exceeds 2.00 dB (44.97 vs 48.35 dB) |
| `png-to-jpg-q90` | ffmpeg | 215.72 ms | [215.72, 218.05, 215.41, 216.80, 213.65] ms | 3.71 MB/s | 153.14 MiB | 675795 | 48.35 dB | 1.00x | ok |
| `png-to-pnm` | Blood | 117.70 ms | [117.94, 117.07, 117.70, 123.63, 117.27] ms | 6.80 MB/s | 51.20 MiB | 24883217 | exact | 1.25x | ok |
| `png-to-pnm` | Rust | 238.39 ms | [238.39, 236.83, 240.79, 236.01, 249.60] ms | 3.36 MB/s | 56.38 MiB | 24883217 | exact | 0.62x | ok |
| `png-to-pnm` | ffmpeg | 146.67 ms | [146.96, 148.09, 143.81, 145.96, 146.67] ms | 5.46 MB/s | 100.98 MiB | 24883217 | exact | 1.00x | ok |
| `png-to-ico` | Blood | 7.06 ms | [6.63, 7.72, 7.06, 6.82, 8.66] ms | 1.36 MB/s | 4.60 MiB | 9975 | exact | 9.41x | ok |
| `png-to-ico` | Rust | 12.59 ms | [13.19, 12.41, 12.47, 12.59, 13.14] ms | 0.76 MB/s | 7.16 MiB | 9927 | exact | 5.28x | ok |
| `png-to-ico` | ffmpeg | 66.43 ms | [62.22, 66.43, 65.41, 87.94, 78.49] ms | 0.14 MB/s | 56.81 MiB | 10282 | exact | 1.00x | ok |
| `wav-to-wav` | Blood | 5.81 ms | [6.71, 5.44, 5.81, 5.84, 5.52] ms | 1981.67 MB/s | 3.81 MiB | 11520044 | exact | 15.96x | ok |
| `wav-to-wav` | Rust | 15.35 ms | [17.10, 14.93, 15.29, 15.52, 15.35] ms | 750.41 MB/s | 16.81 MiB | 11520044 | exact | 6.04x | ok |
| `wav-to-wav` | ffmpeg | 92.77 ms | [104.91, 90.98, 91.46, 98.30, 92.77] ms | 124.18 MB/s | 53.40 MiB | 11520078 | exact | 1.00x | ok |
| `batch-png-to-jpg-q80` | Blood | 872.13 ms | [863.70, 885.51, 872.13, 990.27, 867.69] ms | 18.31 MB/s | 112.65 MiB | 6663793 | 37.52 dB (3/20) | 0.62x | ok |
| `batch-png-to-jpg-q80` | Rust | 1882.21 ms | [1877.00, 1875.85, 1940.64, 1939.44, 1882.21] ms | 8.49 MB/s | 595.91 MiB | 6671572 | 37.41 dB (3/20) | 0.29x | ok |
| `batch-png-to-jpg-q80` | ffmpeg | 539.52 ms | [539.52, 538.61, 542.80, 532.75, 542.02] ms | 29.61 MB/s | 749.14 MiB | 4740276 | 37.00 dB (3/20) | 1.00x | ok |

### `wav-to-wav` on `btrfs` NVMe (`/dev/nvme0n1p1`)

| Case | Side | Median ms | Raw ms | MB/s | Peak RSS | Output B | Quality | vs ffmpeg | Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `wav-to-wav` | Blood | 4.32 ms | [4.36, 4.18, 4.44, 4.02, 4.32] ms | 2663.67 MB/s | 3.81 MiB | 11520044 | exact | 20.57x | ok |
| `wav-to-wav` | Rust | 14.17 ms | [14.17, 14.12, 13.41, 14.29, 14.45] ms | 813.06 MB/s | 16.91 MiB | 11520044 | exact | 6.28x | ok |
| `wav-to-wav` | ffmpeg | 88.95 ms | [91.38, 88.95, 91.70, 88.41, 88.15] ms | 129.51 MB/s | 54.70 MiB | 11520078 | exact | 1.00x | ok |

## Blood Speedup Summary (Blood vs Rust & vs ffmpeg)

- **`bmp-to-png`**: Blood is **3.94× faster than Rust** and **1.99× faster than ffmpeg** (Peak RSS: 51.28 vs 101.76 vs 153.56 MiB).
- **`jpg-to-png`**: Blood is **7.96× faster than Rust** and **1.66× faster than ffmpeg** (Peak RSS: 39.83 vs 84.55 vs 108.26 MiB).
- **`png-to-jpg-q80`**: Blood is **2.83× faster than Rust** and **1.46× faster than ffmpeg** (Peak RSS: 29.88 vs 60.62 vs 127.62 MiB).
- **`png-to-jpg-q90`**: Blood is **3.19× faster than Rust** and **1.44× faster than ffmpeg** (Peak RSS: 29.95 vs 59.27 vs 153.14 MiB).
- **`png-to-pnm`**: Blood is **2.03× faster than Rust** and **1.25× faster than ffmpeg** (Peak RSS: 51.20 vs 56.38 vs 100.98 MiB).
- **`png-to-ico`**: Blood is **1.78× faster than Rust** and **9.41× faster than ffmpeg** (Peak RSS: 4.60 vs 7.16 vs 56.81 MiB).
- **`wav-to-wav` (`tmpfs`)**: Blood is **2.64× faster than Rust** and **15.96× faster than ffmpeg** (Peak RSS: 3.81 vs 16.81 vs 53.40 MiB).
- **`wav-to-wav` (`btrfs` NVMe)**: Blood is **3.28× faster than Rust** and **20.57× faster than ffmpeg** (Peak RSS: 3.81 vs 16.91 vs 54.70 MiB).
- **`batch-png-to-jpg-q80`**: Blood is **2.16× faster than Rust** and **0.62× of ffmpeg** — while using **5.29× lower Peak RSS than Rust** (112.65 vs 595.91 MiB) and **6.65× lower Peak RSS than ffmpeg** (112.65 vs 749.14 MiB).

## Before (`c71d8e8` + Phase 1 snapshot `9b8d5f4`) vs After (streaming Paeth/Deflate inflate)

| Workload | Before Blood | After Blood | Speedup | Before → After Peak RSS |
| :--- | :---: | :---: | :---: | :--- |
| `bmp-to-png` (4K) | 104.98 ms | 79.83 ms | **1.32×** | 51.21 → 51.28 MiB |
| `jpg-to-png` (4K) | 94.14 ms | 88.18 ms | **1.07×** | 39.68 → 39.83 MiB |
| `png-to-jpg-q80` (4K) | 144.16 ms | 135.91 ms | **1.06×** | 52.73 → 29.88 MiB (**1.76× lower**) |
| `png-to-jpg-q90` (4K 4:4:4) | 160.18 ms | 149.77 ms | **1.07×** | 52.73 → 29.95 MiB (**1.76× lower**) |
| `png-to-pnm` (4K) | 134.11 ms | 117.70 ms | **1.14×** | 52.73 → 51.20 MiB |
| `png-to-ico` (256²) | 7.64 ms | 7.06 ms | **1.08×** | 4.55 → 4.60 MiB |
| `wav-to-wav` (60 s, `tmpfs`) | 5.73 ms | 5.81 ms | 0.99× (noise) | 3.80 → 3.81 MiB |
| `wav-to-wav` (60 s, `btrfs` NVMe) | 4.59 ms | 4.32 ms | **1.06×** | 3.81 → 3.81 MiB |
| `batch-png-to-jpg-q80` (20× 4K) | 836.33 ms | 872.13 ms | 0.96× (noise; clean 7-rep repeat 858.04 ms) | 206.67 → 112.65 MiB (**1.83× lower**) |

## Honest Caveats

1. **Hostname spelling (`CANONICAL: no`):** `/etc/hostname` on this i7-6700 / RTX 2060 / `ffmpeg n9.1` host is `SCHWARBAER2` (missing `Z`), while `AGENTS.md` and `tools/bench/bench.blood` (`is_canonical_host`) check for `SCHWARZBAER2`. Consequently `fastconv-bench` printed `CANONICAL: no`. Hardware and `ffmpeg n9.1` match the canonical class.
2. **Local vs CI Blood version:** Local benchmarks were built and run with `blood 0.0.23 (#304e45c1, store vintage #ce5d0f30)`; GitHub Actions CI (run `52543417734` on `9b8d5f4`, both x86_64 and ARM64 green) runs `blood 0.0.26 (#9278c48e, store vintage #33f2e756)`.
3. **`png-to-jpg-q90` parity failure (both Blood and Rust):** `fastconv-bl` and Rust `fastconv` both default to `4:4:4` at `Q90+` (`--chroma <420|444>` landed in #21, keeping `444` as default at Q90+). Against `ffmpeg -c:v mjpeg -pix_fmt yuvj444p -q:v 2`, output sizes match closely (`672,726 B` Blood / `1.00×`, `672,358 B` Rust / `0.99×`, `675,795 B` ffmpeg), but PSNR trails by `3.01 dB` (Blood: `45.34 dB` vs ffmpeg `48.35 dB`) and `3.38 dB` (Rust: `44.97 dB` vs ffmpeg `48.35 dB`), exceeding the harness's `2.00 dB` parity threshold and causing `fastconv-bench` to exit `1`. Blood edges Rust by **`+0.37 dB`** at virtually identical size; both share the same quantization/color-transform gap against `ffmpeg`'s `yuvj444p -q:v 2` encoder. Note that `tools/bench` still prints the pre-#21 note text (`PR 6 adds --chroma`).
4. **`png-to-jpg-q80` / `batch-png-to-jpg-q80` size vs PSNR:** Against `ffmpeg -c:v mjpeg -pix_fmt yuvj420p -q:v 6`, both Blood and Rust stay within the `1.50×` size parity guardrail (`1.42×` single-image: `326,157 B` / `326,548 B` vs `229,585 B`; `1.41×` batch: `6,663,793 B` / `6,671,572 B` vs `4,740,276 B`) with slightly higher PSNR (`+0.47 dB` Blood / `+0.35 dB` Rust single; `+0.52 dB` Blood / `+0.41 dB` Rust batch).
5. **`batch-png-to-jpg-q80` concurrency & RSS:** `fastconv-bl` batch mode defaults to physical cores (`4` workers on i7-6700, bounded by `ResourceBudget`, inner `max_workers = 1` per worker to prevent nested oversubscription) and completes in `872.13 ms` at `112.65 MiB` Peak RSS (`1.83×` lower than the `206.67 MiB` Phase 1 snapshot). `ffmpeg` uses more threads and `749.14 MiB` Peak RSS (`6.65×` higher) for `539.52 ms`; Rust uses `595.91 MiB` Peak RSS (`5.29×` higher) for `1,882.21 ms`. Batch median varies ±4% run-to-run on this host due to work-stealing/scheduling; a clean 7-rep batch-only repeat yielded `858.04 ms`.
6. **Binary size scope:** `fastconv-bl` (`1.4M`) currently builds only Phase 1 codecs, whereas Rust `fastconv` (`13M`) builds `all-codecs` (including video, AV1/HEIC/JXL/WebP, and audio codecs not yet implemented in Blood).
7. **`tmpfs` vs `btrfs` NVMe:** The main suite used `--work-dir /tmp/opencode/fc-bench-f1/work` (`tmpfs`). `wav-to-wav` was additionally re-measured on `--work-dir /home/booderso/.cache/fc-rebench-tmp` (`btrfs` NVMe), where Blood reached `4.32 ms` (`2,663.67 MB/s`, `20.57×` vs `ffmpeg`).

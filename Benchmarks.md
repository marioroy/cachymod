# CachyMod 7.4-rc7 Benchmarks & Scheduler Tuning

Tested out of the box (default boot settings, zero post-boot tuning) on an **AMD Ryzen Threadripper 9960X (24C / 48T, 4 CCDs, Zen 5)** comparing upstream **CachyOS 7.4-rc7 (ThinLTO + AutoFDO)** against **CachyMod 7.4-rc7 (ThinLTO + AutoFDO)** and **CachyMod 7.4-rc7 (Full-LTO + AutoFDO)**.

---

## Key Highlights

* **-23.5% L1 I-Cache MPKI (`8.87` vs. `11.59`)** and **-7.5% kernel instructions executed (`36.25 B` vs. `39.21 B`)** on Full-LTO + AutoFDO.
* **Up to 13.0% faster IPC & scheduler throughput** (`Hackbench`: `2.863 s` vs. `3.291 s`), **7.2% lower socket ping latency** (`Lagscope`), and **5.8%–9.5% faster filesystem operations** (`Ext4`, `Btrfs`, `XFS`).
* **-10.0% faster multi-threaded unpinned compute** (`algorithm3.pl --threads=20`: `12.612 s` vs. `14.008 s`) out of the box via SMT-aware ITMT core ranking and cache-hot wakeup retention.
* **ThinLTO vs. Full-LTO Guidance:** **CachyMod-Thin** delivers ~95%+ of the user-space encoding and compute gains with much faster compile times, while **CachyMod-Full** unlocks peak kernel-space IPC, networking, database, and filesystem performance.

---

## Scheduler Patch Trio & Runtime Knobs

CachyMod includes a three-patch scheduler series in [`linux-cachymod-7.4/`](linux-cachymod-7.4/) paired with helper utilities in [`sched-smt/`](sched-smt/):

1. **[`0270-deprioritize-smt-itmt.patch`](linux-cachymod-7.4/0270-deprioritize-smt-itmt.patch)** — Lowers ITMT priority rankings for secondary SMT siblings (`-50` on AMD CPPC, `-42` on Intel HWP/CPPC) so unpinned tasks fill primary physical cores first while keeping top-CCD SMT siblings above baseline CCDs to preserve L3 locality.
2. **[`0280-prefer-idle-core.patch`](linux-cachymod-7.4/0280-prefer-idle-core.patch)** — Retains cache-hot `prev_cpu` on `WF_TTWU` wakeups when idle and returns idle targets early before scanning the LLC. Adds `kernel.sched_idlecore_enabled` (`0` by default) to optionally require full physical-core idleness on SMT systems.
3. **[`0290-relax-asym-active-balance.patch`](linux-cachymod-7.4/0290-relax-asym-active-balance.patch)** — Automatically skips non-SMT asymmetric active load balancing for affinity-restricted (`taskset` / `sched_setaffinity` / `WINE_CPU_TOPOLOGY`) tasks. Adds `kernel.sched_relax_asym_enabled` (`0` by default) to optionally skip cross-core/cross-CCD asymmetric active pulls for all tasks.

### Optional Runtime Sysctl Controls (`static_branch_unlikely`, zero overhead when disabled)

| Sysctl Knob | Default | Purpose |
| :--- | :---: | :--- |
| `kernel.sched_idlecore_enabled` | `0` | Set to `1` (or launch via [`sched-smt/`](sched-smt/) `taskmod -d`) to require all SMT siblings on a physical core to be idle before `prev_cpu` retention or asymmetric active pulls. |
| `kernel.sched_relax_asym_enabled` | `0` | Set to `1` to skip cross-core and cross-CCD asymmetric active migrations for all tasks while preserving SMT sibling to primary core rescue. |

---

## Kernel Frontend Summary (`perf bench sched messaging -g 10 -l 2000`)

| Metric | CachyOS (ThinLTO) | CachyMod (ThinLTO) | CachyMod (Full-LTO) |
| :--- | :---: | :---: | :---: |
| **Kernel Instructions** | 39.21 B | 37.74 B (-3.7%) | **36.25 B (-7.5%)** |
| **L1 I-Cache MPKI** | 11.59 | 9.92 (-14.4%) | **8.87 (-23.5%)** |
| **Kernel IPC** | 0.671 | 0.642 | 0.632 |
| **Branch Miss Rate** | 0.611% | 0.622% | 0.653% |
| **Branch MPKI** | 1.17 | 1.21 | 1.25 |

---

## IPC, Networking & In-Memory Stores

| Benchmark | Unit | CachyOS (ThinLTO) | CachyMod (ThinLTO) | CachyMod (Full-LTO) | Full vs. CachyOS |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Hackbench** | seconds (lower is better) | 3.291 | 3.196 | **2.863** | **+13.0% faster** |
| **Lagscope (4M pings)** | seconds (lower is better) | 3.773 | 3.635 | **3.502** | **+7.2% faster** |
| **Stress-ng Socket (24T)** | bogo ops/s (higher is better) | 70,288.00 | 73,495.26 | **75,131.51** | **+6.9%** |
| **Pogocache** | ops/s (higher is better) | 11,635,375.52 | 12,143,523.70 | **12,392,486.84** | **+6.5%** |
| **Valkey** | rps (higher is better) | 2,148,781.75 | 2,149,058.75 | **2,172,401.75** | **+1.1%** |
| **Chameneos** | seconds (lower is better) | 2.610 | **2.605** | 2.615 | -0.2% |
| **mcesort (dualsort)** | seconds (lower is better) | 9.311 | **9.302** | 9.305 | +0.1% |

---

## Filesystems & Storage

| Benchmark | Unit | CachyOS (ThinLTO) | CachyMod (ThinLTO) | CachyMod (Full-LTO) | Full vs. CachyOS |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **FS Ext4** | seconds (lower is better) | 12.229 | 11.885 | **11.068** | **+9.5% faster** |
| **FS Btrfs** | seconds (lower is better) | 16.846 | 16.477 | **15.799** | **+6.2% faster** |
| **FS XFS** | seconds (lower is better) | 12.922 | 12.565 | **12.169** | **+5.8% faster** |
| **FS Sync** | seconds (lower is better) | 26.846 | 26.474 | **26.279** | **+2.1% faster** |

---

## Media Encoding & Multi-Threaded Compute

| Benchmark | Unit | CachyOS (ThinLTO) | CachyMod (ThinLTO) | CachyMod (Full-LTO) | Best vs. CachyOS |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **HandBrakeCLI** | seconds (lower is better) | 27.950 | **26.740** | 27.040 | **+4.3% faster** |
| **FFmpeg** | seconds (lower is better) | 18.430 | **17.850** | 17.920 | **+3.1% faster** |
| **Dav1d** | seconds (lower is better) | 8.656 | 8.391 | **8.388** | **+3.1% faster** |
| **SVT-AV1** | fps (higher is better) | 403.027 | **410.368** | 408.901 | **+1.8%** |
| **OpenAPV** | fps (higher is better) | 217.496 | 219.619 | **220.588** | **+1.4%** |
| **x265** | seconds (lower is better) | 9.960 | **9.850** | 9.860 | **+1.1% faster** |
| **algorithm3.pl (20T)** | seconds (lower is better) | 14.008 | **12.612** | 12.650 | **+10.0% faster** |
| **algorithm3.pl (30T)** | seconds (lower is better) | 10.461 | **10.128** | 10.183 | **+3.2% faster** |
| **algorithm3.pl (40T)** | seconds (lower is better) | 9.342 | 9.317 | **9.312** | **+0.3% faster** |


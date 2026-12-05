# CachyMod Hybrid-RT Benchmarks

This document compares the **CachyMod Hybrid-RT** variant (`PREEMPT_RT` with Transparent Huge Pages and `TTWU_QUEUE` remote wakeup queueing enabled via `0110-rt-lift-thp-restriction.patch`, plus the `0260`–`0290` multi-CCD EEVDF/ITMT scheduler stack) against standard `PREEMPT` and stock `PREEMPT_RT` kernels.

### Test Environment
* **CPU:** AMD Ryzen Threadripper 9960X (24 Cores / 48 Threads, 4 CCDs)
* **CPUIdle Governor:** `teo`
* **Frequency Scaling:** Minimum CPU frequency `3.625 GHz`
* **Build Configuration:** CachyMod kernels built with Full-LTO + AutoFDO

---

## Hard Real-Time Latency Under Saturation (`cyclictest` + `hackbench`)

Running `cyclictest` (`SCHED_FIFO` priority 99, 200 µs base interval across all 48 threads) concurrently with a continuous 480-thread `hackbench` pipe oversubscription storm (`10×` CPU saturation):

```bash
sudo bash -c '
  while [ $SECONDS -lt 35 ]; do
    hackbench -p -T -g 12 -f 20 -l 2000 >/dev/null 2>&1
  done &
  HB_PID=$!
  trap "kill $HB_PID 2>/dev/null; pkill -x hackbench 2>/dev/null" EXIT
  cyclictest -S -p 99 -m -i 200 -D 30s -q
'
```

| Kernel Variant | `THP` / `TTWU_QUEUE` | `Avg` Latency (48T) | Worst-Case `Max` (48T) | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **CachyOS `7.4-rc5` (`PREEMPT`)** | `always` / `ON` | `1 – 2 µs` | `316 µs` | Frequent non-preemptible spinlock spikes (`200–316 µs`) |
| **CachyMod `7.4-rc5` (`PREEMPT`)** | `always` / `ON` | `1 – 2 µs` | `331 µs` | Similar non-RT spinlock preemption ceiling |
| **CachyOS `7.3.7` (`PREEMPT_RT`)** | `disabled` / `OFF` | `3 µs` | **`47 µs`** | Hard RT bound, but higher `Avg` wakeup delay and no THP |
| **CachyMod `7.4-rc5` Hybrid-RT (`PREEMPT_RT`)** | **`always` / `ON`** | **`1 – 2 µs`** | **`55 µs`** | **~5.7× lower `Max` spikes than non-RT** while keeping `1–2 µs` averages and full THP |

---

## Scheduler Wakeup & Message Throughput (`schbench` 4× Saturation)

Evaluated under `4×` CPU oversubscription (`4` message threads waking `192` workers across `48` logical CPUs):

```bash
schbench -L -m 4 -t $(($(nproc)*4)) -n 0 -r 15 -M 0,1,4,5
```

| Kernel Variant | Wakeup 50th / 99.0th | Request 50th / 99.0th | Average RPS | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **CachyOS `7.3.7` (`PREEMPT_RT`)** | `178 µs` / `356 µs` | `144 µs` / `163 µs` | `1,567,977` | Baseline `PREEMPT_RT` (`TTWU_QUEUE=0`) |
| **CachyOS `7.4-rc5` (`PREEMPT`)** | — / `72 µs` | — / `160 µs` | `3,951,162` | ThinLTO (`PREEMPT`) |
| **CachyMod `7.4-rc5` Hybrid-RT (`PREEMPT_RT`)** | **`24 µs` / `62 µs`** | **`127 µs` / `147 µs`** | **`4,413,594`** | **+181.5% RPS vs. CachyOS RT** (`96.6%` of non-RT Full-LTO) |
| **CachyMod `7.4-rc5` (`PREEMPT`)** | **`22 µs` / `55 µs`** | **`126 µs` / `144 µs`** | **`4,567,878`** | Full-LTO + AutoFDO peak throughput |

Re-enabling `TTWU_QUEUE` on `PREEMPT_RT` eliminates remote runqueue `rt_mutex` lock contention under heavy wakeup storms—increasing message throughput by **2.81× over CachyOS RT** (`4.41M` vs. `1.57M` RPS) and **+11.7% over non-RT CachyOS**, while staying within **3.4%** of Full-LTO + AutoFDO non-RT CachyMod (`4.57M` RPS).

---

## Multi-Threaded Compute Throughput (`FFmpeg libx264`)

Tested using a 42-thread `libx264` 1080p medium encoding workload (`-threads 42`, unpinned):

| Kernel Variant | Elapsed Time | User Time | System Time | Minor Page Faults | Involuntary CS |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **CachyOS `7.3.7` (`PREEMPT_RT`)** | `21.10s` | `402.71s` | `4.85s` | `407,866` | `245,371` |
| **CachyOS `7.4-rc5` (`PREEMPT`)** | `18.48s` | `382.80s` | `2.12s` | `62,267` | `428,656` |
| **CachyMod `7.4-rc5` Hybrid-RT (`PREEMPT_RT`)** | **`18.14s`** | **`373.94s`** | `2.27s` | **`61,812`** | **`313,924`** |
| **CachyMod `7.4-rc5` (`PREEMPT`)** | **`18.06s`** | **`373.78s`** | **`1.67s`** | **`61,590`** | **`305,519`** |

Lifting the `!PREEMPT_RT` restriction on Transparent Huge Pages (`0110-rt-lift-thp-restriction.patch`) cuts minor page faults by **84.8%** (`407,866` → `61,812`) and halves kernel system time (`4.85s` → `2.27s`) compared to CachyOS RT—enabling CachyMod Hybrid-RT to finish **2.96s (-14.0%) faster than CachyOS RT** and **0.34s (-1.8%) faster than non-RT CachyOS**, within `0.08s` (`0.4%`) of standard non-RT CachyMod.


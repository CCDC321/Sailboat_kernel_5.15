# ABK 5.15 LTS Backport

> [中文](README.md)

## 2026-12-21: CoCo r4 (v0.88.0 baseline) flash-verified on both boot slots

- Release: `coco-5.15.227-r4-mglru-20261221` (Android13-5.15-LTS, 5.15.227; `uname -r=5.15.227-CoCo-20261221-r4-mglru`).
- Build: `CCDC321/ABK` `abk` workflow run `50699802507` (workflow commit `832d8f0`) with the three verified module-set children from this repository at `bdb2702` (`stable_backport_core`, `stable_perf_backport`, `stable_display_fix`, module version v0.88.0, merged upstream `329dc04`); AOSP common `android13-5.15-lts` at `cb2c70971551f1ab832c72a3ad5c22e50aaad6c8`.
- Config: `CONFIG_USER_NS=y`, `CONFIG_IP6_NF_NAT=y`, `CONFIG_IP6_NF_TARGET_MASQUERADE=y`, `CONFIG_MACVLAN=y`, `CONFIG_LRU_GEN_ENABLED=y`; `use_zram=true`, `zram_full_algo=true`, `use_ntsync=true`, `virtualization_support=678`; `use_bbg=false`, `use_ddk=false`, `use_networking=false`, `kernelsu_variant=None`, `enable_susfs=false`.
- Assets: `boot.img` 67,108,864 B SHA256 `32429b7bb96a9a8ba5b1b436706ccf8803838ec82d2b1ade54c773e366762fda`; `Image` 42,736,128 B SHA256 `4a04fa1e1ee04ed15655cbb9e32ba3c1dde61fbcc415a0daefaa39b62daa43b3`; `CoCo_5.15.227-r4-mglru-AnyKernel3.zip` 23,023,878 B SHA256 `1b628273b4ba3e0deba2db1bdc3a1d12b5ae051c14b85e11ab3a57bb4fa4e616`.
- On-device verification (2026-12-21, MIX Fold 3 / babylon, CoCoV62 ROM): both `boot_a` and `boot_b` flashed, active slot `a`, boot completed in 25.2 s, kernel r4, both boot-slot prefix hashes match the image, MGLRU `0x0003`, root/Alpha, `yizhi_foldd`, MIUI Notes 2.3.5.1, Soter processes, `/sdcard` 18 entries and marker hash preserved; `unshare -Ur id` succeeds; Wi-Fi/ping works; ~2 min uptime soak (including 30 s recheck) stable with no reboot, no new crash entries and empty strict dmesg fatal matches. Evidence and limits: [`docs/r4_babylon_verification_20261221.md`](docs/r4_babylon_verification_20261221.md).
- Scope/limit: short soak only (~2 min uptime); camera/Bluetooth/long high-load/folding-panel long tests were not repeated. The only crash-buffer entry (boot 9.8 s, vendor oneshot `poweroffm64` SIGABRT, no tombstone, not kernel/SystemUI/zygote) is recorded as-is.

## Features

### Memory and swap

| Feature | Description |
|---|---|
| **zram recompression** | Pages idle past a threshold are recompressed with zstd, so the same RAM holds more apps |
| **Compressor lock** | The primary/secondary algorithms are pinned to the measured pair and made **read-only**, so the ROM cannot later switch them |
| **zram writeback** | Upstream fixes landed after the 5.15 branch froze this code: reset no longer walks past the table, the scan bound is derived under the lock, and the write budget is page-aligned |
| **Proactive reclaim** | `memory.reclaim` gets decaying batch sizes, a `swappiness=` argument, and no longer blocks system suspend |
| **kcompressd offload** | Compress-and-swap-out moves off kswapd onto a per-node kthread, so reclaim latency excludes compression cost |
| **Low-memory fast fail** | Under pressure, THP-class high-order allocations fall back to their caller after one try instead of blocking in direct reclaim |
| **HyperOS dynamic readahead (opt-in)** | Shrinks background readahead under pressure and restores the stock `fault_around` UID interface |
| **MGLRU** | Aging feedback, refault detection and workingset cleanup at the upstream v6.14 versions; the reclaim loop and dirty/writeback handling at the upstream v7.2 rewrite |
| **Page alloc / cgroup / fault paths** | Cpuset insane-config bail-out, lock-free percpu freelist reads, per-memcg proactive reclaim, hugepage fault fast path |

### Scheduler and responsiveness

- **EEVDF scheduler** — the fair scheduler 5.15 natively lacks, with wakeup
  preemption and `PREEMPT_SHORT`;
- **NOHZ idle balance / RT scan optimizations / steal-time accounting**;
- **PSI extensions** — IRQ pressure tracking and a per-cgroup pressure switch;
- **schedutil smart-freq** — holds a frequency floor under burst load, with an
  optional ceiling clamp (off by default);
- **blk-mq async depth**, plus locking, semaphore and socket-release
  simplifications.

### Files and processes

- Hot paths for fd-table allocation, `close_range`, slab alloc/free and fault
  allocation;
- the erofs read path requests its temporary bounce pages with `GFP_NOWAIT`, so a
  readahead shot no longer enters direct reclaim, and the readmore prefetch walk
  stops at EOF so a read at a large page offset cannot spin through the whole
  file's page count;
- arm64 LSE percpu atomics, batched TLB flushes, batched page-cache shadow
  eviction, and FUSE's write-path prefault moved out of the critical path.

### Display fix

`stable_display_fix` removes the `drm: Add valid clones check` added in 5.15.185
— that check makes every vendor `msm_drm` atomic commit fail with `-EINVAL`.

---

## Children

| child id | content | groups |
|---|---|---:|
| `stable_backport_core` | memory / reclaim / zram / fs-mm hot paths | 77 |
| `stable_perf_backport` | scheduler / PSI / block / DVFS policy | 24 |
| `stable_display_fix` | the drm black-screen fix | 1 |

**102 graft groups** in total (core 77 / perf 24 / display 1); one injection string covers `android13-5.15-lts`.

Supported baseline: **`android13-5.15-lts`** (rolling branch, verified Makefile
`SUBLEVEL`: 226). Batch 44
dropped the `5.15.167` / `.178` / `.194` release baselines. This registry never
version-gated anything -- it gates on text anchors only -- so the discard does
not change any group's shape.

---

## How to use

### 1. Injection

Put this into `custom_external_modules` (CI runs entries in input order, all at
`after_patch`):

```
set:https://github.com/fanziyun/Sailboat_kernel_5.15.git#stable_backport_core;after_patch|set:https://github.com/fanziyun/Sailboat_kernel_5.15.git#stable_perf_backport;after_patch|set:https://github.com/fanziyun/Sailboat_kernel_5.15.git#stable_display_fix;after_patch
```

Single child only:

```
set:https://github.com/fanziyun/Sailboat_kernel_5.15.git#stable_display_fix;after_patch
```

### 2. Optional

| variable | effect |
|---|---|
| `ABK_515_DEFCONFIG_ALIGN=1` | adds the 6.6-GKI config deltas (LRU_GEN, BBR, BLK_WBT, …) whose 5.15 code already exists |
| `SAIL_515_XR_ZRAM=0` | [XR grouped writeback, UMMS controls and SmartCache](docs/xr_zram.md) are built by default; `0` opts out. Activating XR on the primary swap still requires adapted ROM backing provisioning |
| `SAIL_515_DEFCONFIG_ROM=1` | Enables `CONFIG_ZRAM_WRITEBACK` independently when XR is disabled (legacy `ABK_515_DEFCONFIG_ROM` is used only if unset) |
| `ABK_515_DEFCONFIG_PSI=1` | per-cgroup PSI tier: drops `cgroup_disable=pressure` (off by default) |
| `ABK_515_KSU_MODULE=0` | skip packing the KernelSU module |

### 3. After flashing

When the build has an AnyKernel3 tree, the **KernelSU module installs itself
with the flash**: it holds the zram policy, drives the recompression sweeps and
toggles the pressure switches. Without an AK3 tree the step warns and continues;
the zip at `build/ksu/abk_runtime_tunables.zip` can also be flashed by hand.

Knobs:

- `/sys/module/page_alloc/parameters/abk_gfp_fastfail*` — high-order fast-fail
- `/sys/module/cpufreq_schedutil/parameters/abk_sf_*` / `abk_sc_*` — smart-freq
  floor and cap
- `/sys/module/dynamic_readahead/parameters/{enable,fault_around}` — stock switch and ROM-owned UID interface (default `SAIL_515_DYNAMIC_READAHEAD=y`; `m` is only for paired-kernel tests)
- `/proc/iorap_node/collect` — stock version and counters (`ABK_515_IORAP2` defaults to `y`; `n` disables it, and `m` is for matching-kernel module tests)
- `zram.abk_comp_algo` / `zram.abk_lock_algo` / `zram.abk_recomp_algo` — the
  compressor lock
- `vm.kcompressd` — the offload thread's soft limit

Full knob table:
[ksu/abk_runtime_tunables/README.md](ksu/abk_runtime_tunables/README.md).

---

## Verification

```bash
python3 -m py_compile scripts/*.py tests/*.py                  # syntax gate
bash -n setup.sh scripts/*.sh tests/*.sh tools/*.sh ksu/*/*.sh # shell syntax gate
python3 tests/stable_5_15_test.py                              # unit tests (no tree needed)
bash tests/fetch_sublevel_tree.sh android13-5.15-lts build/abk-trees/216  # fetch a reference tree
python3 tests/implementation_audit.py build/abk-trees/216      # content audit
python3 tests/step_audit.py build/abk-trees/216                # per-step anchor audit
bash tests/smoke.sh build/abk-trees/216                        # end-to-end + rollback
```

---

## Repository layout

| path | content |
|---|---|
| `scripts/` | **the graft logic itself**: anchor engine + the three children's group registry |
| `tests/` | unit tests, reference-tree fetcher |
| `docs/` | project documentation, attribution |
| `tools/` | 5 device-facing CLIs |
| `ksu/` | KernelSU module sources |
| `CHANGELOG.md` | per-batch reports + batch index/backlog (former `plan.md`, merged in) |
| `research/` | upstream patch archive and reference trees |

---

## Index

- measurements — [CHANGELOG.md](CHANGELOG.md)
- how a feature was surveyed and weighed — `docs/survey_*.md`
- grafting rules — [docs/porting_policy.md](docs/porting_policy.md)
- how to add a new graft group — [docs/group_recipe.md](docs/group_recipe.md)

---

## About

An independent, unofficial backport of upstream Linux commits, unaffiliated with
any vendor's or distribution's official kernel release.

This kernel integrates and adapts the work of the following developers and
projects (in no particular order):

| developer / project | contribution |
|---|---|
| Sergey Senozhatsky (Google) | zram recompression, the writeback series |
| Mel Gorman | the page_alloc series |
| Yu Zhao (Google) | the MGLRU series, batched page-cache shadow clearing |
| Minchan Kim | zram backing device, idle/huge-page writeback |
| Jiayuan Chen | memcg dying bail-outs (4) |
| Richard Chang (Google) | zram compressed writeback, proactive-reclaim suspend abort |
| K Prateek Nayak (AMD) | scheduler idle load balancing |
| Shakeel Butt | memcg stats and shadow optimization (3) |
| firelzrd | Kcompressd-Unofficial |
| Qualcomm Technologies / QuIC | WALT smart_freq |
| OPLUS | `mi_dynamic_readahead` |
| OPPO | the `android_vh_customize_alloc_gfp` vendor hook |

This project's own code is released under `GPL-2.0`.

Full copyright attribution, per-commit credits and the author list are in
[docs/attribution.md](docs/attribution.md).

This project makes use of AI-assisted development.

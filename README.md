# Sailboat Kernel 5.15 — MIX Fold 3 (babylon) 纯 5.15 内核研究

> 中文说明在上，英文说明在下。这是 `fanziyun/Sailboat_kernel_5.15` 的公开研究 fork，用于小米 MIX Fold 3（babylon）的纯 5.15 内核研究、更新跟踪与 ABK 回移模块验证。


## 2026-12-21：CoCo r4（v0.88.0 基线）实机双槽刷入验证通过

- 发布：`coco-5.15.227-r4-mglru-20261221`（Android13-5.15-LTS，5.15.227；`uname -r=5.15.227-CoCo-20261221-r4-mglru`）。
- 构建：`CCDC321/ABK` 的 `abk` 分支工作流（run `50699802507`，工作流提交 `832d8f0`）在 `after_patch` 注入本仓库 `bdb2702` 的三个已验证模块（`stable_backport_core`、`stable_perf_backport`、`stable_display_fix`，模块版本 v0.88.0，合并上游 `329dc04`）；源码基线为 AOSP common `android13-5.15-lts`（`cb2c70971551f1ab832c72a3ad5c22e50aaad6c8`）。
- 构建配置：`CONFIG_USER_NS=y`、`CONFIG_IP6_NF_NAT=y`、`CONFIG_IP6_NF_TARGET_MASQUERADE=y`、`CONFIG_MACVLAN=y`、`CONFIG_LRU_GEN_ENABLED=y`；`use_zram=true`、`zram_full_algo=true`、`use_ntsync=true`、`virtualization_support=678`；`use_bbg=false`、`use_ddk=false`、`use_networking=false`、`kernelsu_variant=None`、`enable_susfs=false`。
- 资产哈希：`boot.img`（67,108,864 B）SHA256 `32429b7bb96a9a8ba5b1b436706ccf8803838ec82d2b1ade54c773e366762fda`；`Image`（42,736,128 B）SHA256 `4a04fa1e1ee04ed15655cbb9e32ba3c1dde61fbcc415a0daefaa39b62daa43b3`；`CoCo_5.15.227-r4-mglru-AnyKernel3.zip`（23,023,878 B）SHA256 `1b628273b4ba3e0deba2db1bdc3a1d12b5ae051c14b85e11ab3a57bb4fa4e616`。
- 实机验证（2026-12-21，MIX Fold 3 / babylon，CoCoV62 系统）：`fastboot flash boot_a` 与 `boot_b` 双槽写入成功，激活槽 `a`；重启 25.2 s 进入系统（`sys.boot_completed=1`），`uname -r` 为 r4；双槽 boot 前缀 67,108,864 B 哈希均与镜像一致；MGLRU `/sys/kernel/mm/lru_gen/enabled=0x0003`；root/Alpha、`yizhi_foldd`、MIUI 笔记 2.3.5.1、Soter 进程、`/sdcard` 18 项与标记文件哈希均保持；`unshare -Ur id` 成功（`uid=0`）；Wi‑Fi 连接与联网 ping 正常；稳定期（约 2 分钟开机时长，含 30 s 复测）无重启、无新增 crash、严格 dmesg 致命关键字为空。详细证据与限制见 [`docs/r4_babylon_verification_20261221.md`](docs/r4_babylon_verification_20261221.md)。
- 说明：本次为短时 soak（约 2 分钟开机时长），相机/蓝牙/长时间高负载/折叠屏长测未单独复测；crash buffer 唯一开机 9.8 s 记录来自 vendor oneshot 服务 `poweroffm64` 的 SIGABRT（无 tombstone、非内核/非 SystemUI/zygote），已如实记录，不作“内核绝对无告警”的扩大解释。
- 回退：可刷回 r3 `5.15.227-CoCo-20261219-r3-mglru` 的 `boot.img`（SHA256 `2a82dcb0ee897d86f59ba2939b301cc4bfc9e02cc7b3e2b59ad11b4fff245a5b`）到 `boot_a`/`boot_b`。

## 2026-12-20：CoCo r3 MGLRU 已实机持久化验证（V61E）

- 发布：`coco-5.15.227-r3-mglru-20261219`（Android13-5.15-LTS，5.15.227；`uname -r=5.15.227-CoCo-20261219-r3-mglru`，boot.img SHA256 `2a82dcb0ee897d86f59ba2939b301cc4bfc9e02cc7b3e2b59ad11b4fff245a5b`）。
- MGLRU 在 MIX Fold 3 上“配置启用但不生效”的根因：ROM `/system/etc/init/hw/init.rc` 的 MIUI `Kernel_SmartCache` 在 `persist.sys.stability.SmartCacheEnable=true` 时写 `lru_gen/enabled 0`，只换内核会被覆盖。
- V61E 侧已在 ROM `init.rc` 写入 `write /sys/kernel/mm/lru_gen/enabled 3`（SmartCache 块 + `on boot` 各一次），实机验证全新开机与普通重启后 `/sys/kernel/mm/lru_gen/enabled=0x0003`，不依赖 KernelSU/Magisk 模块，有无 root 效果一致。
- 同时将 GPU 降压调频 4 档曲线（725/650/530/166 MHz，level 98/72(LOW_SVS_P1)/43/19）以“仅替换 vendor_boot part2 GPU SKU bin0 FDT”的方式无损移植到 babylon 基线 vendor_boot（新 SHA256 `623a5aacaafcb302396da6b2a8c2edc461b6aa69071d05f189509c38ee2ff02c`；原厂基线 `d1096289681e14adc11457094d1d0cecbcc345527118f0f14123c96f9b9a07b6` 作回退）。实机四档 WebGL 分档压测与 725MHz×180s 有效 soak 通过，无 GPU fault/重启；详见 [`docs/v61e_babylon_verification_20261220.md`](docs/v61e_babylon_verification_20261220.md)。
- 已知限制：GPU 电压较激进（725MHz level 98 vs 原厂 719MHz level 224），只完成约 5 分钟有效 WebGL 压测，未做数小时大型游戏长烤；异常时优先刷回原厂 vendor_boot 基线。SM8550 上 MGLRU 长时 thrash 风险仍参考上游 CHANGELOG。

## 这个仓库是干什么的

- **研究对象**：Android13-5.15-LTS（`android13-5.15-lts`）纯 5.15 内核，不跨到 6.1，不迁 vendor 驱动到 6.x。
- **上游基线**：`fanziyun/Sailboat_kernel_5.15`（ABK 5.15 LTS Backport，模块版本 v0.88.0）；原始稳定基线为 5.15.226，本 fork 已用 ABK 构建并实机验证 `5.15.227-Sailboat-20261219-r2`（v0.87.0 基线，105 个补丁步骤）。2026-12-20 已把上游 `main` 的 `329dc04` 合并进本分支（合并提交 `ec4b1fe`）；2026-12-21 已用 ABK 基于该 v0.88.0 三模块基线构建并完成 r4 双槽实机验证。
- **模块组成**：`stable_backport_core`（内存/回收/zram/fs-mm 热点，77 组）、`stable_perf_backport`（调度/PSI/块设备/调频，24 组）、`stable_display_fix`（5.15.185 起 `drm: Add valid clones check` 导致 vendor `msm_drm` atomic commit 返回 `-EINVAL` 的黑屏修复，1 组）。上游 329dc04 新增的 OnePlus UX 调度（`oplus_ux_sched`/`oplus_ux_walt`）源码已随合并进树，但上游脚本仍是占位且会替换小米 WALT，本 fork 的 `module.conf` 仍只暴露已验证的三个子模块，暂不启用。
- **主要特性**：zram 重压缩/writeback/算法锁、MGLRU、kcompressd、EEVDF 调度、PSI 增强、schedutil 智能调频、erofs/FUSE/arm64 热点优化等；详细清单见下方上游说明。
- **使用方式**：通过 ABK 工作流的 `custom_external_modules` 在 `after_patch` 阶段注入三个模块，或只注入单个模块；仓库本身是模块集合，但已验证的 ABK 构建会产出可直接 `fastboot boot` 的 `boot.img` 与 AnyKernel3 zip（参数见下方）。
- **MIX Fold 3 现状**：2026-12-19 已在测试机用 `fastboot boot` 验证 v0.87.0 r2 可正常开机（未写分区，测试后已回 226）：ADB 上线、外屏 1080×2520 正常、`iorapd`/动态预读/ZRAM `lz4kd`+`zstd` 正常；内核配置与 226 逐符号对比差异 0（无 XR/BBR，恢复 `USER_NS`/`MACVLAN`/IPv6 NAT-MASQUERADE），无新增报错。触摸、相机、充电、温控与折叠屏长测仍待补充，刷入前请备份 boot 分区。
- **研究文档**：[docs/babylon_5_15_research.md](docs/babylon_5_15_research.md)
- **欢迎参与**：欢迎提交 issue/PR，补充 babylon 设备配置、5.15 LTS 更新跟踪、模块适配、测试记录与回滚经验；上游原作者与贡献者见文末 `docs/attribution.md`。

### ABK 注入示例（本 fork）

```text
set:https://github.com/CCDC321/Sailboat_kernel_5.15.git#stable_backport_core;after_patch|set:https://github.com/CCDC321/Sailboat_kernel_5.15.git#stable_perf_backport;after_patch|set:https://github.com/CCDC321/Sailboat_kernel_5.15.git#stable_display_fix;after_patch
```

### babylon 已验证构建参数（2026-12-19，run 50462170952）

- 工作流：`CCDC321/ABK` 的 `abk` 分支 → `kernel-custom.yml`（单内核，避免触发多版本矩阵）
- `android13 / 5.15 / sub_level=X / os_patch_level=lts / revision=r11`
- `kernelsu_variant=None`、`cancel_susfs=true`、`use_zram=true`、`zram_full_algo=true`、`use_ntsync=true`、`use_networking=false`、`virtualization_support=678`、`use_bbg/ddk/kpm/rekernel/supp_op=false`
- `version=-Sailboat-20261219-r2`
- `custom_kernel_options`：
```text
CONFIG_USER_NS=y
CONFIG_IP6_NF_NAT=y
CONFIG_IP6_NF_TARGET_MASQUERADE=y
CONFIG_MACVLAN=y
```

> 原仓 `fanziyun/Sailboat_kernel_5.15` 的说明、版权与 GPL-2.0 归属保持不变；本仓库仅增加 MIX Fold 3 研究说明与验证记录。

---

## 上游说明（中文）

> 你说得对，但是[Sailboat Kenrel](https://github.com/fanziyun/ABK_5.15_BACKPORT)是由[FanZiyun](https://github.com/fanziyun)基于[Android Kenel](https://android.googlesource.com/kernel/common/+/refs/heads/android13-5.15-lts)的核心功能，使用[AnyBase Kernel](https://github.com/xingguangcuican6666/ABK)工作流并依赖AI幻觉构建的灵车内核 。内核运行在一个被称作[「安卓」](https://baike.baidu.com/item/android/60243)的系统，在这里，被系统选中的人将被授予「灵车」，导引灵车之力。你将扮演一位名为「小白」的神秘用户，在自由的使用中安装不同版本、各有千秋独特的系统，和它们一起运行，找出崩溃闪退的原因，同时逐步发掘「last_kmsg」的真相


### 内存与交换

| 功能 | 说明 |
|---|---|
| **zram 重压缩** | 闲置达标的页以 zstd 二次压缩，同等内存容纳更多应用 |
| **压缩算法锁** | 主/副压缩算法固定为实测组合且**只读**，ROM 后续无法改写 |
| **zram writeback** | 上游在 5.15 分支冻结后追加的修正移植：重置设备不越界、扫描边界在锁内推导、写入预算按页对齐 |
| **主动回收增强** | `memory.reclaim` 单次回收量衰减、支持 `swappiness=` 参数、休眠不被回收阻塞 |
| **kcompressd 卸载** | 压缩与换出移出 kswapd 至每节点独立线程，回收时延不含压缩耗时 |
| **低内存快速失败** | 内存压力下 THP 类高阶分配一次尝试即回退调用方，不阻塞 direct reclaim |
| **HyperOS 动态预读（可选）** | 后台低内存缩窗，并接回原厂 `fault_around` UID 策略 |
| **MGLRU** | 多代 LRU 的老化反馈、refault 判定与工作集清理采用上游 v6.14 版本，回收循环与 dirty 写回采用上游 v7.2 重写 |
| **页面分配 / cgroup / 缺页路径** | cpuset 异常配置提前退出、percpu freelist 无锁读、per-memcg 主动回收、巨页缺页快速路径等 |

### 调度与响应

- **EEVDF 调度器**——5.15 原生 CFS 不具备公平调度器，含唤醒抢占与 `PREEMPT_SHORT`；
- **NOHZ 空闲均衡 / RT 扫描优化 / steal time 统计** ；
- **PSI 增强**——IRQ 压力跟踪、按 cgroup 的压力账户开关；
- **schedutil 智能调频**——突发负载维持频率下限，可选钳制上限（默认关闭）；
- **blk-mq 异步深度**，以及锁、信号量与 socket 释放路径的精简。

### 文件系统与进程

- 文件描述符分配、`close_range`、slab 分配/释放、缺页分配的热点路径优化；
- erofs 读路径的临时 bounce 页改用 `GFP_NOWAIT`，预读不再进入直接回收；readmore
  预读循环在 EOF 处收口，大页偏移的小文件读不再空转整个文件的页数；
- arm64 LSE percpu 原子操作、TLB 刷新批量合并、页缓存影子项批量清理、FUSE 写路径
  预缺页移出关键路径。

`stable_display_fix` 移除 5.15.185 起 `drm: Add valid clones check`

---

## 子模块

| child id | 内容 | 组数 |
|---|---|---:|
| `stable_backport_core` | 内存 / 回收 / zram / fs-mm 热点路径 | 77 |
| `stable_perf_backport` | 调度 / PSI / 块设备 / 调频策略 | 24 |
| `stable_display_fix` | drm 黑屏修复 | 1 |

支持基线：**`android13-5.15-lts`（当前验证的 Makefile `SUBLEVEL` 为 226）**。

---

### 1. 注入

填入 `custom_external_modules`（CI 按输入顺序执行，均位于 `after_patch` 阶段）：

```
set:https://github.com/fanziyun/Sailboat_kernel_5.15.git#stable_backport_core;after_patch|set:https://github.com/fanziyun/Sailboat_kernel_5.15.git#stable_perf_backport;after_patch|set:https://github.com/fanziyun/Sailboat_kernel_5.15.git#stable_display_fix;after_patch
```

仅单模块：

```
set:https://github.com/fanziyun/Sailboat_kernel_5.15.git#stable_display_fix;after_patch
```
### 2. 可选

| 变量 | 作用 |
|---|---|
| `ABK_515_DEFCONFIG_ALIGN=1` | 追加 6.6-GKI config 差异（LRU_GEN、BBR、BLK_WBT 等，基线代码已具备） |
| `SAIL_515_XR_ZRAM=0` | 默认编入 [XR 分组回写、UMMS 接口和 SmartCache](docs/xr_zram.md)；`0` 退出 XR 档。实际启用主 swap 的 XR 仍需适配 ROM backing 初始化 |
| `SAIL_515_DEFCONFIG_ROM=1` | 关闭 XR 档后，可独立启用 `CONFIG_ZRAM_WRITEBACK`（新变量未设置时兼容旧 `ABK_515_DEFCONFIG_ROM`） |
| `ABK_515_DEFCONFIG_PSI=1` | per-cgroup PSI 档：移除 `cgroup_disable=pressure`（默认关） |
| `ABK_515_KSU_MODULE=0` | 跳过 KernelSU 模块打包 |

### 3. 刷入后

构建产物含 AnyKernel3 时，**KernelSU 模块随刷机自动安装**，也可手动刷入
`build/ksu/abk_runtime_tunables.zip`。

可调参数：

- `/sys/module/page_alloc/parameters/abk_gfp_fastfail*` —— 高阶分配快速失败
- `/sys/module/cpufreq_schedutil/parameters/abk_sf_*` / `abk_sc_*` —— 智能调频下限与上限
- `/sys/module/dynamic_readahead/parameters/{enable,fault_around}` —— 原厂动态预读开关和 ROM 的 UID 接口（默认 `SAIL_515_DYNAMIC_READAHEAD=y`；`m` 仅用于已配对内核的测试）
- `/proc/iorap_node/collect` —— 原厂版本和计数（`ABK_515_IORAP2` 默认 `y`，`n` 关闭，`m` 仅供匹配内核的测试模块）
- `zram.abk_comp_algo` / `zram.abk_lock_algo` / `zram.abk_recomp_algo` —— 算法锁
- `vm.kcompressd` —— 卸载线程软上限

完整 knob 表见 [ksu/abk_runtime_tunables/README.md](ksu/abk_runtime_tunables/README.md)。

---

## 验证

```bash
python3 -m py_compile scripts/*.py tests/*.py                  # 语法门禁
bash -n setup.sh scripts/*.sh tests/*.sh tools/*.sh ksu/*/*.sh # shell 语法门禁
python3 tests/stable_5_15_test.py                              # 单测（无需内核树）
bash tests/fetch_sublevel_tree.sh android13-5.15-lts build/abk-trees/216  # 拉取参考树
python3 tests/implementation_audit.py build/abk-trees/216      # 内容审计
python3 tests/step_audit.py build/abk-trees/216                # 逐步锚点审计
bash tests/smoke.sh build/abk-trees/216                        # 端到端 + 回滚
```
---

## 仓库结构

| 路径 | 内容                            |
|---|-------------------------------|
| `scripts/` | **移植本体**：锚点引擎 + 三个 child 的组注册表 |
| `tests/` | 单测、参考树抓取脚本                    |
| `docs/` | 项目文档、开源声明                     |
| `tools/` | 5 个设备侧 CLI                    |
| `ksu/` | KernelSU 模块源码                 |
| `CHANGELOG.md` | 各批次报告 + 批次索引/待办（原 `plan.md`，已并入） |
| `research/` | 上游 patch 归档与参考树|

---

## 索引

- 实测数据 —— [CHANGELOG.md](CHANGELOG.md)
- 某功能的调研与取舍过程 —— `docs/survey_*.md`
- 移植规则 —— [docs/porting_policy.md](docs/porting_policy.md)
- 新增移植组的方法 —— [docs/group_recipe.md](docs/group_recipe.md)

---

## 关于

上游 Linux 提交的独立、非官方移植，与任何厂商或发行版的官方内核发布无关。

本内核整合并适配了以下开发者与项目的工作（排名不分先后）：

| 开发者 / 项目 | 贡献 |
|---|---|
| Sergey Senozhatsky（Google） | zram 重压缩、writeback 系列 |
| Mel Gorman | page_alloc 系列 |
| Yu Zhao（Google） | MGLRU 系列、页缓存影子项清理 |
| Minchan Kim | zram 后备设备、idle/huge 页写回 |
| Jiayuan Chen | memcg dying 提前退出（4 项） |
| Richard Chang（Google） | zram 压缩写回、主动回收休眠中断 |
| K Prateek Nayak（AMD） | 调度 idle 负载均衡 |
| Shakeel Butt | memcg 统计与 shadow 优化（3 项） |
| firelzrd | Kcompressd-Unofficial |
| Qualcomm Technologies / QuIC | WALT smart_freq |
| OPLUS | `mi_dynamic_readahead` |
| OPPO | `android_vh_customize_alloc_gfp` vendor hook |

本项目自有代码以 `GPL-2.0` 发布


完整版权归属、逐 commit 署名与作者清单见 [docs/attribution.md](docs/attribution.md)

本项目使用了 AI 辅助开发。


---

# Sailboat Kernel 5.15 — Pure 5.15 Kernel Research for MIX Fold 3 (babylon)

> Chinese section first, English section below. This is a public research fork of `fanziyun/Sailboat_kernel_5.15` for the Xiaomi MIX Fold 3 (babylon): pure 5.15 kernel study, upstream update tracking and ABK backport-module validation.

## What this repository is for

- **Scope**: pure Android13-5.15-LTS kernel only. This is not a 5.15-to-6.1 port and does not move vendor drivers to 6.x.
- **Upstream baseline**: `fanziyun/Sailboat_kernel_5.15` (ABK 5.15 LTS Backport, module version v0.88.0); the original stable baseline is 5.15.226, and this fork has built and on-device validated `5.15.227-Sailboat-20261219-r2` (v0.87.0 baseline, 105 backport steps). On 2026-12-20 upstream `main` `329dc04` was merged into this fork (merge commit `ec4b1fe`), but **no v0.88.0 kernel has been rebuilt or device-tested yet**; `r2` remains the validated image.
- **Modules**: `stable_backport_core` (memory/reclaim/zram/fs-mm hot paths, 77 groups), `stable_perf_backport` (scheduler/PSI/block/DVFS, 24 groups), and `stable_display_fix` (fix for the `drm: Add valid clones check` added in 5.15.185 that makes vendor `msm_drm` atomic commits fail with `-EINVAL`, 1 group). The OnePlus UX scheduler payloads added by upstream 329dc04 (`oplus_ux_sched`/`oplus_ux_walt`) are present in the tree, but their dispatch script is still an upstream placeholder and the WALT variant replaces Xiaomi's WALT; this fork keeps `module.conf` on the three verified children and leaves them disabled for now.
- **Features**: zram recompression/writeback/compressor lock, MGLRU, kcompressd, EEVDF scheduler, PSI extensions, schedutil smart-freq, erofs/FUSE/arm64 hot-path optimizations, etc. See the upstream feature list below.
- **Usage**: inject the three modules through ABK `custom_external_modules` at `after_patch`, or inject a single module. The repository itself is a module set; the validated ABK build outputs a `boot.img` for `fastboot boot` plus an AnyKernel3 zip (recipe below).
- **MIX Fold 3 status**: on 2026-12-19, v0.87.0 r2 was verified on test device via `fastboot boot` (not written to the boot partition; rebooted back to 226 afterwards): ADB and boot completed, cover panel 1080x2520 worked, `iorapd`/dynamic_readahead/ZRAM `lz4kd`+`zstd` worked, and the `/proc/config.gz` diff against 226 was 0 symbols (XR/BBR off; `USER_NS`/`MACVLAN`/IPv6 NAT-MASQUERADE restored) with no new errors. Touch, camera, charging, thermal and folding-panel long-run tests remain open; back up boot before flashing.
- **Research doc**: [docs/babylon_5_15_research.md](docs/babylon_5_15_research.md)
- **Contributions welcome**: issues/PRs for babylon device configuration, 5.15 LTS update tracking, module adaptation, test records and rollback notes. Upstream authors and credits remain in `docs/attribution.md`.

### ABK injection example (this fork)

```text
set:https://github.com/CCDC321/Sailboat_kernel_5.15.git#stable_backport_core;after_patch|set:https://github.com/CCDC321/Sailboat_kernel_5.15.git#stable_perf_backport;after_patch|set:https://github.com/CCDC321/Sailboat_kernel_5.15.git#stable_display_fix;after_patch
```

### Verified babylon build recipe (2026-12-19, run 50462170952)

- Workflow: `CCDC321/ABK`, branch `abk`, `kernel-custom.yml` (single kernel; do not use the multi-version matrix for a one-off build).
- `android13 / 5.15 / sub_level=X / os_patch_level=lts / revision=r11`
- `kernelsu_variant=None`, `cancel_susfs=true`, `use_zram=true`, `zram_full_algo=true`, `use_ntsync=true`, `use_networking=false`, `virtualization_support=678`, `use_bbg/ddk/kpm/rekernel/supp_op=false`
- `version=-Sailboat-20261219-r2`
- `custom_kernel_options`:
```text
CONFIG_USER_NS=y
CONFIG_IP6_NF_NAT=y
CONFIG_IP6_NF_TARGET_MASQUERADE=y
CONFIG_MACVLAN=y
```

> Upstream documentation, copyright and GPL-2.0 attribution remain unchanged; this fork only adds MIX Fold 3 research notes and validation records.

---

## Upstream documentation (English)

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

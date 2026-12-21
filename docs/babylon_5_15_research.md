# MIX Fold 3 (babylon) 纯 5.15 内核研究说明

## 1. 定位与边界
- 本仓库研究对象是 **Android13-5.15-LTS 纯 5.15 内核**，不是 5.15→6.1 移植；目标是在 5.15 主版本内跟踪上游 5.15.y / AOSP android13-5.15-lts 的更新与 Sailboat/ABK 特性回移。
- 当前仓库主体是 `fanziyun/Sailboat_kernel_5.15` 的 fork（ABK 5.15 LTS Backport v0.87.0），是一个通过 ABK 工作流注入的模块集合，不是直接可刷的独立 boot 镜像。
- 6.1 跨版本移植研究在独立仓库 `CCDC321/Sailboat_5.15_to_6.1_Porting`，不与本仓库的纯 5.15 路线混用。

## 2. 已核实的上游基线
- 支持基线：`android13-5.15-lts`。设备当前稳定运行基线是 Author 的 `5.15.226-Sailboat-20261202`（MIX Fold 3 / babylon，槽 `_a`）。
- v0.87.0 三个子模块在 babylon 上实际构建命中的补丁步数（2026-12-19，run 50462170952）：
  - `stable_backport_core`：applied 71 + already_present 9 = 80 步，内存/回收/zram/fs-mm 热点。
  - `stable_perf_backport`：applied 16 + already_present 8 = 24 步，调度/PSI/块设备/调频策略。
  - `stable_display_fix`：applied 1 步，移除 5.15.185 起 `drm: Add valid clones check`（该检查会让 vendor `msm_drm` atomic commit 返回 `-EINVAL`）。
  - 合计 105 个补丁步骤，三个 child 均真实执行（非 0 补丁的伪回移）。
- 主要特性：zram 重压缩/writeback/算法锁、memory.reclaim 增强、kcompressd 卸载、MGLRU、EEVDF 调度、PSI IRQ 压力跟踪、schedutil 智能调频、erofs/FUSE/arm64 热点优化、iorap2 双预读等；详见根 README 与上游 CHANGELOG/docs。

## 3. 更新通道（纯 5.15）
- `gregkh/linux` 的 `linux-5.15.y`：上游 5.15.y LTS 修复/优化提交，可作为补丁来源与审计参考。
- AOSP `android13-5.15-lts`：Android GKI 5.15 滚动分支，Sailboat 模块的验证基线。
- `fanziyun/Sailboat_kernel_5.15`：关注其 `CHANGELOG.md`、`docs/survey_*.md`、`docs/porting_policy.md` 和批次更新。
- `fanziyun/ABK`：AnyBase Kernel 工作流，负责把模块注入目标 5.15 内核树并构建；本验证使用保留旧 `custom_external_modules` / `module_set` 协议的 `abk` 分支（及其 fork `CCDC321/ABK`）。
- 小米/高通厂商 5.15 内核源码与 babylon 设备配置：用于核对 MIX Fold 3 的 DTB、defconfig、vendor 模块与折叠双屏驱动边界（需后续逐项核实）。

## 4. 对 MIX Fold 3（babylon）的适配关注点
- 当前测试机为 MIX Fold 3（babylon），已运行的稳定基线为 `5.15.226-Sailboat-20261202`；纯 5.15 研究用于跟踪更新和验证回移模块，不应直接假定 vermeer/其他 SM8550 机型的验证结论等于 babylon。
- 重点核对：折叠双屏显示（panel0/DSI-1 内屏 2160×1916、panel1/DSI-2 外屏 1080×2520）、`fts-pri`/`fts-sec` 触摸、相机、充电/电池、KernelSU、厂商 vendor 模块加载、温控与功耗。
- `stable_display_fix` 与 vendor `msm_drm` 黑屏问题直接相关，应作为 babylon 上机验证的重点之一，但不能只凭该修复判断所有显示问题。
- 任何实机测试前先备份当前 `boot_a/b`（及必要的 vendor_boot/init_boot），确保可以回滚；不要在保数据主力机上直接试错。

## 5. 已验证的 babylon 构建与实机结果（2026-12-19）
### 5.1 构建链路
- 使用 `CCDC321/ABK` 的 `abk` 分支、`kernel-custom.yml` 单内核工作流，run `50462170952`（success，artifact `17300446262`，80,992,323 B，sha256 `ee35166a98661285027d8c4391f4cb07cb19b578fba6886e86a588ee160c2521`）。
- 输入：`android13 / 5.15 / sub_level=X / os_patch_level=lts / revision=r11`；`kernelsu_variant=None`；`cancel_susfs=true`；`use_zram=true`；`zram_full_algo=true`；`use_ntsync=true`；`use_networking=false`；`virtualization_support=678`；`use_bbg/ddk/kpm/rekernel/supp_op=false`；version suffix `-Sailboat-20261219-r2`。
- `custom_external_modules`：
  `set:https://github.com/CCDC321/Sailboat_kernel_5.15.git#stable_backport_core;after_patch|set:https://github.com/CCDC321/Sailboat_kernel_5.15.git#stable_perf_backport;after_patch|set:https://github.com/CCDC321/Sailboat_kernel_5.15.git#stable_display_fix;after_patch`
- `custom_kernel_options`（恢复 226 基线中热点共享/容器需要的 4 项，同时保持 `use_networking=false` 不引入 BBR）：
  ```text
  CONFIG_USER_NS=y
  CONFIG_IP6_NF_NAT=y
  CONFIG_IP6_NF_TARGET_MASQUERADE=y
  CONFIG_MACVLAN=y
  ```

### 5.2 必须保持的避坑项（根因 → 修复）
- **XR 默认必须真正关闭**：v0.87.0 的 `SAIL_515_XR_ZRAM` 默认 1，会在 `/proc/config.gz` 打开 `CONFIG_ZRAM_XR_GROUP`、`CONFIG_ZRAM_WRITEBACK`；仅写 `: "${SAIL_515_XR_ZRAM:=0}"` 没有 export 时 Python 侧仍读到默认 1，导致“半开”。已在 fork 的 `setup.sh` 中 `export SAIL_515_XR_ZRAM`（commit `71c5710d554a71bc85dec9b3ee9b67d22bafef01`）并验证运行时 `zgroup_enable`/`smart_cache` 节点不存在。
- **不启用 BBR**：`use_networking=true` 会顺带开 `CONFIG_TCP_CONG_BBR=y` 且 `DEFAULT_TCP_CONG="bbr"`，偏离 226 的 CUBIC 基线；因此保持 `use_networking=false`，单独用 `custom_kernel_options` 恢复 IPv6 NAT/MASQUERADE/MACVLAN/USER_NS。
- **companion 不得盲写 XR 属性**：AnyKernel3 内 `abk_runtime_tunables.zip` 的 `xr-extm-props.sh` 已加门控（仅当内核提供 `/sys/block/zram0/zgroup_enable` 或 `/sys/kernel/smart_cache/enable` 才写 `persist.sys.xring_extm.enable`、`persist.sys.umms*`、`persist.miui.extm.enable`），commit `592b933ce6d30c1ae689d796fb7a507c8f4b1392`。

### 5.3 实机验证（测试机 babylon，`fastboot boot` 临时启动，未写分区）
- 结果：开机成功，ADB 上线，`sys.boot_completed=1`；`uname -r = 5.15.227-Sailboat-20261219-r2`；`ro.product.device=babylon`；槽 `_a`；外屏显示 `1080x2520` 正常，`surfaceflinger` / `system_server` / `iorapd` 正常。
- 配置对比：从 227-r2 `/proc/config.gz` 与 226 基线逐符号解析差异，忽略版本横幅后 **差异数 = 0**。关键项：`CONFIG_USER_NS=y`、`CONFIG_MACVLAN=y`、`CONFIG_IP6_NF_NAT=y`、`CONFIG_IP6_NF_TARGET_MASQUERADE=y`、`# CONFIG_ZRAM_WRITEBACK is not set`、`CONFIG_ZRAM_DEF_COMP_LZ4KD=y`、`CONFIG_ZRAM_MULTI_COMP=y`、`CONFIG_SAILBOAT_IORAP2=y`、`CONFIG_SAIL_DYNAMIC_READAHEAD=y`、`CONFIG_DEFAULT_TCP_CONG="cubic"`；无 `CONFIG_ZRAM_XR_GROUP`、无 `CONFIG_TCP_CONG_BBR`。
- 运行期：`/sys/module/dynamic_readahead/parameters/enable=Y`；zram `comp_algorithm [lz4kd]`、`recomp_algorithm #1 [zstd]`；`iorapd` 运行且 fd 指向 `/dev/iorap_dev`，`/proc/iorap_node/collect` 输出 `iorap version: 3.0.0 / sailboat_iorap2`；无 iorapd/iorap_dev 报错噪声。
- 稳定性对照：227-r2 与 226 同样记录 `logcat -b crash` 3 条 `init SIGABRT` 与 dmesg `Call trace:` 5 次（属于系统原有基线，不是 227 新增回归）。
- 产物：Image 42,736,128 B（sha256 `e26c08002ba5a810414a50923424a8c7381d45a0a8a05e5d3ed68e4010949a66`）；boot.img 67,108,864 B（sha256 `480c512a7d2b46925475e26b06a01679409c36f2907ebb6931fa53cbd6ecaa12`）；AnyKernel3 zip（内置 companion v0.28.0 已门控）。

### 5.4 结论与后续
- **当前 babylon 纯 5.15 首选：5.15.227-Sailboat-20261219-r2**。它把 v0.87.0 的 105 个回移补丁步骤与 5.15.227 LTS 带到 babylon，同时保持与 226 完全一致的内核配置（无 XR、无 BBR、保留热点网络共享/USER_NS 能力），实测可正常开机且无新增报错。
- 相比 226 的收益是 LTS 与回移更新（iorap2、dynamic_readahead、kcompressd、MGLRU/EEVDF 等批次），没有发现额外的新增噪声；仍建议在明确需要时再写入 `boot` 分区，当前测试只做了 `fastboot boot`，测试后已 `adb reboot` 回 226。
- 未覆盖项：触摸、相机、充电曲线、温控、长时间功耗、折叠内屏与外屏切换、完整应用回归尚未系统化测试；若要刷入，务必保留 226 boot.img 回滚镜像。

## 6. 当前状态
- 已完成：fork 并公开仓库；双语 README；v0.87.0 在 babylon 上的 ABK 真机构建（run 50444442046 → clean 50448002753 → r2 50462170952）；修正 XR export/BBR/companion 门控；完成配置零差异核对与 `fastboot boot` 实机验证并回滚。
- 进行中/欢迎贡献：更长时间的真机稳定性与功能回归（触摸/相机/充电/温控/折叠屏）、新的 5.15.y LTS 与 Sailboat 批次跟踪、文档修正与测试脚本。

---

## English summary
This is a public research fork of `fanziyun/Sailboat_kernel_5.15` for Xiaomi MIX Fold 3 (`babylon`), focused strictly on the pure Android13-5.15-LTS branch. On 2026-12-19, v0.87.0 was built through the `CCDC321/ABK` (`abk` branch) `kernel-custom.yml` workflow (run `50462170952`) as `5.15.227-Sailboat-20261219-r2`, applying 105 backport steps (80 core, 24 perf, 1 display) and restoring the four 226-baseline config options (`CONFIG_USER_NS`, `CONFIG_IP6_NF_NAT`, `CONFIG_IP6_NF_TARGET_MASQUERADE`, `CONFIG_MACVLAN`) while keeping XR ZRAM and BBR disabled. It was verified on a test device (babylon) via `fastboot boot` (not written to the boot partition): ADB and boot completed, cover panel 1080x2520 working, iorapd attached to `/dev/iorap_dev`, dynamic_readahead enabled, zram lz4kd/zstd working, and a symbol-by-symbol `/proc/config.gz` diff against the 226 baseline returned 0 differences (ignoring the version banner). Crash/dmesg counters matched the existing 226 baseline. The device was rebooted back to 226 afterwards. Longer functional testing (touch, camera, charging, thermal, folding display) and future 5.15.y/Sailboat batch tracking remain welcome contributions.

## 7. 2026-12-20 上游同步与 ak3_XHigh 对照
- **上游更新**：`fanziyun/Sailboat_kernel_5.15` 的 `main` 已从共同祖先 `9d15d08` 前进到 `329dc04`（PR #72–#76，10 个提交，新增 OnePlus UX/WALT 调度模块与 `module.prop`）；本 fork `main` 已合并该基线（合并提交 `ec4b1fe`），并额外提交 `65b8a23` 把 `module.conf` 的 module-set 子模块收敛回已验证的 3 个。上游 `scripts/abk_oplus_ux.py` 当前只有一行 `PATCH_GROUPS = ()`，`setup.sh`/`scripts/stable_backport.sh` 也不接受 `oplus_ux_sched`/`oplus_ux_walt`，实测 `ABK_MODULE_CHILD_ID=oplus_ux_sched bash setup.sh` 报 `unknown child id ... (public children: stable_backport_core stable_perf_backport stable_display_fix)`；因此本 fork 不启用这两个新模块，等上游补齐后再评估。
- **已验证产物边界**：2026-12-21 已基于上游 329dc04 合并后的 v0.88.0 三模块源码（`bdb2702`）通过 ABK run `50699802507` 构建 r4（`5.15.227-CoCo-20261221-r4-mglru`），并完成双槽持久化刷入与实机验证，详见 [`docs/r4_babylon_verification_20261221.md`](r4_babylon_verification_20261221.md)。此前 r2（v0.87.0）为 `fastboot boot` 临时验证；r3 为 2026-12-19 持久化 boot_a 验证。
- **ak3_XHigh 参考结论**（`xuyi726/ak3_XHigh`，HEAD `948a3d0`，2026-12-20）：它是基于 AnyKernel3 的 GKI 自动构建/补丁仓库，不含 babylon 专用内核源码；其 5.15 工作流同样支持 `sub_level=X / os_patch_level=lts`（5.15.227 lts）。逐项对照如下：
  - **ZRAM/LZ4（已有，无需重复移植）**：`ak3_XHigh` 的 `use_zram=true` 会在内核树复制 `zram/lz4`、执行 `zram/apply_lz4_neon.sh` 并应用 `lz4kd.patch`/`lz4k_oplus.patch`，再追加 `CONFIG_CRYPTO_LZ4HC/LZ4K/LZ4KD/842/LZ4K_OPLUS=y`。我们构建用的 `CCDC321/ABK` 已内置同一套流程：`.github/scripts/kernel-operations/zram.sh` 同样执行 `apply_lz4_neon.sh`（与 ak3_XHigh 文件字节一致，3406 B SHA256 前缀 `87c8a648c51e50bf`）并打两枚 zram 补丁，`config/zram.config` 同样包含 `CONFIG_CRYPTO_LZ4K_OPLUS=y` 等 5 项；V61G r2 已验证 `lz4kd` 主压缩与 `zstd` 副压缩工作。因此 LZ4 NEON 解压加速已随 `use_zram=true` 进入当前内核，不需要在 Sailboat 模块中重复加补丁。
  - **BBG 基带保护（未启用，可选）**：`ak3_XHigh` 的 `use_bbg` 会拉取 `vc-teahouse/Baseband-guard` 改 SELinux/分区写保护；我们的构建参数为 `use_bbg=false`，且它会改动安全钩子，未做 babylon 真机验证前不启用到日常内核。
  - **网络增强 BBRv3/fq/cake/ipset（保持关闭）**：`ak3_XHigh` 的 `use_net_enhance` 会引入 BBRv3 等网络栈回移；我们的 babylon 基线要求与 226 配置零差异并保持 `CONFIG_DEFAULT_TCP_CONG="cubic"`，继续 `use_networking=false`，只通过 `custom_kernel_options` 恢复 IPv4/IPv6 NAT 与 MACVLAN/USER_NS。
  - **CVE-2026-43499 rtmutex 修复（待评估）**：`ak3_XHigh` 提供 5.10/5.15/6.1-6.6 helper 补丁与 `apply_cve_2026_43499.sh`；当前未在 babylon 构建中启用，也未验证 5.15.227 是否已含对应修复，列为后续候选，不在本轮无编译条件下盲改。
  - **结论**：`ak3_XHigh` 中对我们当前纯 5.15 babylon 真正可复用的 ZRAM/LZ4 优化已由 ABK 流程覆盖；其余项风险/适配成本高，未进入已验证基线。下一步如需继续优化，可在 r4（v0.88.0 三模块）基础上单独做 BBG/CVE 的 A/B 编译与实机验证后再决定是否开启；r4 已完成双槽持久化与短时稳定期验证。

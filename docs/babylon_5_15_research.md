# MIX Fold 3 (babylon) 纯 5.15 内核研究说明

## 1. 定位与边界
- 本仓库研究对象是 **Android13-5.15-LTS 纯 5.15 内核**，不是 5.15→6.1 移植；目标是在 5.15 主版本内跟踪上游 5.15.y / AOSP android13-5.15-lts 的更新与 Sailboat/ABK 特性回移。
- 当前仓库主体是 `fanziyun/Sailboat_kernel_5.15` 的 fork（ABK 5.15 LTS Backport v0.87.0），是一个通过 ABK 工作流注入的模块集合，不是直接可刷的独立 boot 镜像。

## 2. 已核实的上游基线
- 支持基线：`android13-5.15-lts`，当前验证的 Makefile SUBLEVEL 为 226。
- 三个子模块：
  - `stable_backport_core`：77 组，内存/回收/zram/fs-mm 热点。
  - `stable_perf_backport`：24 组，调度/PSI/块设备/调频策略。
  - `stable_display_fix`：1 组，移除 5.15.185 起 `drm: Add valid clones check`（该检查会让 vendor `msm_drm` atomic commit 返回 `-EINVAL`）。
- 主要特性：zram 重压缩/writeback/算法锁、memory.reclaim 增强、kcompressd 卸载、MGLRU、EEVDF 调度、PSI IRQ 压力跟踪、schedutil 智能调频、erofs/FUSE/arm64 热点优化等；详见根 README 与上游 CHANGELOG/docs。

## 3. 更新通道（纯 5.15）
- `gregkh/linux` 的 `linux-5.15.y`：上游 5.15.y LTS 修复/优化提交，可作为补丁来源与审计参考。
- AOSP `android13-5.15-lts`：Android GKI 5.15 滚动分支，Sailboat 模块的验证基线。
- `fanziyun/Sailboat_kernel_5.15`：关注其 `CHANGELOG.md`、`docs/survey_*.md`、`docs/porting_policy.md` 和批次更新。
- `fanziyun/ABK`：AnyBase Kernel 工作流，负责把模块注入目标 5.15 内核树并构建。
- 小米/高通厂商 5.15 内核源码与 babylon 设备配置：用于核对 MIX Fold 3 的 DTB、defconfig、vendor 模块与折叠双屏驱动边界（需后续逐项核实）。

## 4. 对 MIX Fold 3（babylon）的适配关注点
- 当前测试机 30c9d9fb 是 babylon，已运行的候选基线为 5.15.226 Sailboat；纯 5.15 研究用于跟踪更新和验证回移模块，不应直接假定 vermeer/其他 SM8550 机型的验证结论等于 babylon。
- 重点核对：折叠双屏显示（panel0/DSI-1 内屏 2160×1916、panel1/DSI-2 外屏 1080×2520）、`fts-pri`/`fts-sec` 触摸、相机、充电/电池、KernelSU、厂商 vendor 模块加载、温控与功耗。
- `stable_display_fix` 与 vendor `msm_drm` 黑屏问题直接相关，应作为 babylon 上机验证的重点之一，但不能只凭该修复判断所有显示问题。
- 任何实机测试前先备份当前 `boot_a/b`（及必要的 vendor_boot/init_boot），确保可以回滚；不要在保数据主力机上直接试错。

## 5. 后续验证计划（尚未执行）
1. 在本地/云主机拉取目标 5.15 内核对齐到 `android13-5.15-lts` 基线并核对 babylon 设备配置。
2. 用 ABK 注入本仓库三个模块，跑上游 `tests/stable_5_15_test.py`、`implementation_audit.py`、`step_audit.py`、`smoke.sh` 等离线审计。
3. 产出测试内核后先检查镜像/启动链完整性，再在 30c9d9fb 上刷入测试并抓取开机日志、`dmesg`、面板/触摸/相机/充电状态。
4. 记录每个批次/模块对 babylon 的收益与风险；失败则按备份回滚并留日志。

## 6. 当前状态
- 已完成：fork 仓库并公开、双语 README、本说明文档。
- 未完成：尚未在 babylon 上编译或刷入验证纯 5.15 模块组合；未宣称任何 babylon 真机收益结论。

---

## English summary
This is a public research fork of `fanziyun/Sailboat_kernel_5.15` for Xiaomi MIX Fold 3 (`babylon`), focused strictly on the pure Android13-5.15-LTS branch. It tracks upstream 5.15.y / AOSP android13-5.15-lts updates and documents the three ABK backport children (`stable_backport_core`, `stable_perf_backport`, `stable_display_fix`). No babylon build or on-device flash has been validated yet; dual-panel display/touch, camera, charging, KernelSU and vendor modules must be verified separately on test device 30c9d9fb with boot backups. Contributions and PRs are welcome.

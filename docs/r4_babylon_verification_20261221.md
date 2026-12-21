# MIX Fold 3 (babylon) CoCo r4（v0.88.0 基线）实机验证记录（2026-12-21）

> 对象：小米 MIX Fold 3（babylon），Android 13 / 5.15 内核，测试时系统为 CoCoV62（`4.0.100.1_By_CoCoV62.XEQCNXM`，slot `_a`）。以下为 2026-12-21 10:23–10:26（CST）实测结果，限制单列，不作扩大解释。

## 1. 发布物与源码对应
- 内核版本：`5.15.227-CoCo-20261221-r4-mglru`（`uname -v`: `#1 SMP PREEMPT Mon Dec 21 00:30:00 UTC 2026`）。
- 构建记录：`CCDC321/ABK` 工作流 `abk`（提交 `832d8f0edefefcf8bcaf69d717ca71e5649fa785`）run `50699802507`（job `156445811885`，结论 success）；`source_mode=aosp`，AOSP common `android13-5.15-lts` 提交 `cb2c70971551f1ab832c72a3ad5c22e50aaad6c8`。
- 回移模块：本仓库 `CCDC321/Sailboat_kernel_5.15` `main` `bdb2702245a93945523b2eafbd3eed2c7b47d836` 的三个已验证子模块 `stable_backport_core`、`stable_perf_backport`、`stable_display_fix`（合并上游 `329dc04`，`module.prop` version `0.88.0` / versionCode `8800`）。
- 构建输入：`android_version=android13`、`kernel_version=5.15`、`sub_level=X`、`os_patch_level=lts`、`version=-CoCo-20261221-r4-mglru`、`build_time=Mon Dec 21 00:30:00 UTC 2026`、`use_zram=true`、`zram_full_algo=true`、`use_ntsync=true`、`virtualization_support=678`、`use_bbg=false`、`use_ddk=false`、`use_networking=false`、`kernelsu_variant=None`、`enable_susfs=false`、`upload_aux_artifacts=true`；`custom_kernel_options` 为 `CONFIG_USER_NS=y`、`CONFIG_IP6_NF_NAT=y`、`CONFIG_IP6_NF_TARGET_MASQUERADE=y`、`CONFIG_MACVLAN=y`、`CONFIG_LRU_GEN_ENABLED=y`。
- 发布资产（Release `coco-5.15.227-r4-mglru-20261221`）：
  - `boot.img`：67,108,864 B，SHA256 `32429b7bb96a9a8ba5b1b436706ccf8803838ec82d2b1ade54c773e366762fda`
  - `Image`：42,736,128 B，SHA256 `4a04fa1e1ee04ed15655cbb9e32ba3c1dde61fbcc415a0daefaa39b62daa43b3`
  - `CoCo_5.15.227-r4-mglru-AnyKernel3.zip`：23,023,878 B，SHA256 `1b628273b4ba3e0deba2db1bdc3a1d12b5ae051c14b85e11ab3a57bb4fa4e616`
  - `SHA256SUMS.txt`：以上三项的 SHA256 校验清单。

## 2. 刷入过程
- 刷前：系统 CoCoV62，内核 `5.15.227-CoCo-20261219-r3-mglru`，`slot=_a`，电量 100% 且 USB 供电，`boot_completed=1`，root（Alpha）正常，`yizhi_foldd=running`，MGLRU `0x0003`，笔记 2.3.5.1，Soter 进程与 `/sdcard` 标记文件存在。
- 镜像本地 SHA256 校验通过后，经 `adb reboot bootloader` 进入 fastboot（约 9.3 s），`fastboot getvar product` 返回 `babylon`、`current-slot: a`。
- `fastboot flash boot_a` 成功（5.6 s，`Sending 'boot_a' (196608 KB) OKAY / Writing 'boot_a' OKAY`）；`fastboot flash boot_b` 成功（5.6 s，同格式 OKAY）。
- `fastboot set_active a` 成功，`fastboot reboot`。
- 重启后 25.2 s ADB 上线且 `sys.boot_completed=1`。

## 3. 刷后核验（全部通过）
- 内核与槽位：`uname -r=5.15.227-CoCo-20261221-r4-mglru`；`ro.boot.slot_suffix=_a`；`ro.product.device=babylon`；`ro.build.version.release=17`；系统版本串仍为 `4.0.100.1_By_CoCoV62.XEQCNXM`。
- 双槽内容：以 root 对 `/dev/block/by-name/boot_a` 与 `boot_b` 取前 67,108,864 B 计算 SHA256，均为 `32429b7bb96a9a8ba5b1b436706ccf8803838ec82d2b1ade54c773e366762fda`，与发布 `boot.img` 一致。
- 启动标识：`/proc/sys/kernel/random/boot_id` 刷前 `494283d5-b26f-4eeb-8b5f-15b3b6566cc2` → 刷后 `3028b536-90ee-45c2-9411-40cbdf93433b`，确认发生了真实冷重启。
- MGLRU：`/sys/kernel/mm/lru_gen/enabled=0x0003`（`CONFIG_LRU_GEN=y`、`CONFIG_LRU_GEN_ENABLED=y` 可从 `/proc/config.gz` 查到）。
- 内核配置实机可查：`CONFIG_USER_NS=y`、`CONFIG_IP6_NF_NAT=y`、`CONFIG_IP6_NF_TARGET_MASQUERADE=y`、`CONFIG_MACVLAN=y`、`CONFIG_LRU_GEN=y`、`CONFIG_LRU_GEN_ENABLED=y`、`CONFIG_FUSE_FS=y`、`CONFIG_OVERLAY_FS=y`；`/proc/kallsyms` 可见 `macvlan_*` 符号；root shell 执行 `unshare -Ur id` 返回 `uid=0(root) gid=0(root) ...`。
- root 与模块：`su -c id` 返回 `uid=0(root) ... context=u:r:magisk:s0`；Alpha 管理器 `io.github.vvb2060.magisk` versionName `0972f67d-alpha`；`/data/adb/modules` 仍为 `abk_fault_around_magisk`、`abk_runtime_tunables` 两个模块，刷前刷后一致。
- 关键功能面：`init.svc.yizhi_foldd=running`；`com.miui.notes` versionName `2.3.5.1`；Soter 相关进程仍为 `u:r:vendor_hal_soter_qti:s0 vendor.qti.hardware.soter@1.0-service` 与 `u:r:platform_app_36:s0 com.tencent.soter.soterserver`；`com.android.systemui` PID 存活（6708）；屏幕 `mWakefulness=Awake`。
- 数据保持：`/sdcard` 使用 `ls -A` 计数刷前刷后均为 18 项；`/sdcard/notes_check.png` SHA256 刷前/刷后/复测均为 `c44c0d41988e165d191d87616d702b0374170abefdaa1aaf3e8e53cb058e93a7`。
- 网络：Wi‑Fi 已启用并关联；`ping -c 3 -W 2 223.5.5.5` 3 发 3 收、0% loss，平均 53.9 ms。

## 4. 短时稳定期与日志核对
- 开机后检查：`uptime=28.25 s` 时完成首轮检查；随后在 uptime 96.19 s → 126.41 s 做 30 s 复测（整个验证窗口约 2 分钟开机时长）。
- 复测：ADB 在线，内核仍 r4，`boot_completed=1`，`boot_id` 未变，uptime 持续增加，`yizhi_foldd=running`，SystemUI PID 仍存活，`/sdcard` 18 项与 `notes_check.png` 哈希不变，Alpha 模块清单不变。
- 严格 dmesg 致命关键字（`Kernel panic - not syncing`、`Internal error: Oops`、`Unable to handle kernel`、`BUG: unable to handle`、`RCU Stall`、`hung_task: blocked tasks`、`blocked for more than N seconds`、`watchdog: BUG`）匹配为空。
- crash buffer：全窗口仅 2 条记录（另有 1 行缓冲区标题），均为开机约 9.8 s 时 `init` 服务 `poweroffm64`（定义见 `/vendor/etc/init/minidump.rc`，`service poweroffm64 /vendor/bin/poweroffm64`）自行收到 `SIGABRT`，随后 `crash_dump64` 因 SELinux `ptrace` 被拒未能转储；无新增 tombstone（最新 tombstone 仍为 2026-12-20 21:13），SystemUI/zygote 与系统持续正常。首轮脚本的宽泛关键字命中把 dmesg 模块枚举行里的 `hung_task_enh(E)` 误判为告警，复测已改用严格致命关键字并修正结论。
- 客观说明：该 `poweroffm64` 开机 SIGABRT 属 vendor oneshot 服务行为，不是内核 panic；本次未与 r3 做同口径 crash buffer 对照，因此只陈述“无内核致命告警、无新增崩溃、系统稳定”，不把该条记录解释成“完全无任何告警”。

## 5. 限制与未测项
- 本次验证窗口约 2 分钟，属于短时 smoke/soak，不等价于长时高负载、长时间待机或大游戏连续压测。
- 相机、蓝牙、充电温升、折叠屏内外屏切换长测、GPU 压测等未在 r4 上单独重跑；这些项目此前在 r3/V61E 基线上验证过，r4 本次只确认上述关键面不回退。
- 仅在 CoCoV62（Android 13 / 5.15）上验证；未覆盖其他 ROM 版本或清数据首启场景。
- BBG（`vc-teahouse/Baseband-guard`）与 DDK 均未启用（`use_bbg=false`、`use_ddk=false`），不在本发布物内；未将其表述为已具备或已验证。

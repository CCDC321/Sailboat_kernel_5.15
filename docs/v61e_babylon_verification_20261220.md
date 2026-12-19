# MIX Fold 3 (babylon) V61E / CoCo r3 MGLRU / GPU 曲线移植验证记录（2026-12-20）

> 对象：小米 MIX Fold 3（babylon）实机测试，Android 13 / 5.15 内核 + 小米 18 标准版（venice）系统底座。以下均为 2026-12-20 实机验证结果，未验证项已明确标注。

## 1. 内核 r3（5.15.227-CoCo-20261219-r3-mglru）
- 版本：`uname -r = 5.15.227-CoCo-20261219-r3-mglru`；以 Sailboat/ABK 5.15.227-r2 为基线启用 MGLRU（`CONFIG_LRU_GEN=y`、`CONFIG_LRU_GEN_ENABLED=y`）。
- 镜像：boot.img 67,108,864 B，SHA256 `2a82dcb0ee897d86f59ba2939b301cc4bfc9e02cc7b3e2b59ad11b4fff245a5b`；Release：`coco-5.15.227-r3-mglru-20261219`（提供 AnyKernel3.zip / Image / boot.img / SHA256SUMS.txt）。
- 实机持久化：刷入 `boot_a` 后多次冷启动，ADB、外屏、Wi‑Fi、触摸、相机、充电均正常；`iorapd` 使用 r3 提供的 `/dev/iorap_dev` 正常。

## 2. MGLRU 无 root 生效（ROM init.rc 固化）
- 根因：r3 配置已启用 MGLRU，但 MIUI 的 `/system/etc/init/hw/init.rc` 中 `Kernel_SmartCache` 在 `persist.sys.stability.SmartCacheEnable=true` 时会写 `/sys/kernel/mm/lru_gen/enabled 0`，覆盖内核默认值；只在 post-fs-data 写一次也会输给写序。
- 修复（V61E ROM 内）：将 SmartCache 块原 `write ... 0` 改为 `write ... 3`，并在其后增加 `on boot` 块再 `write ... 3`。最终 `init.rc` 两处均写 3（SHA256 `f84978e49243fa4684d6d3ef9f1a02467c9e0e7fc10385f23cb2c5e7144245ec`）。
- 实机验证：全新首启与普通重启后 `/sys/kernel/mm/lru_gen/enabled=0x0003`；`persist.sys.stability.SmartCacheEnable=true`；未手工写 sysfs、未安装任何 MGLRU 模块 → 有 root/无 root 效果一致。
- 辅助测试：15 次冷启动基准正常；6 GiB 页缓存写入/读取/删除压力下 `pgscan_kswapd`/`pgsteal_kswapd` 正常增长、无 direct reclaim、无 BUG/OOM/重启。
- 风险备注：Sailboat CHANGELOG 曾记录 SM8550 上 MGLRU 长时 thrash 风险；本次为短测/轻中度压力，长期匿名内存重载需继续观察。

## 3. GPU 降压/调频 4 档曲线（vendor_boot 移植）
- 用户提供的备份 `boot_backup_...img` 魔数为 `VNDRBOOT`，实为 vendor_boot v4，不是 boot.img。
- 与 babylon 基线 vendor_boot（SHA256 `d1096289681e14adc11457094d1d0cecbcc345527118f0f14123c96f9b9a07b6`）比对：ramdisk 字节一致；8 个拼接 FDT 中仅第 3 个（part2，GPU SKU bin0）的 `qcom,gpu-pwrlevels-0` 语义变化，其余 7 个 FDT 有布局差异 → 不能整包覆盖，仅以基线为底替换 part2 FDT repack。
- 新 vendor_boot：100,663,296 B，SHA256 `623a5aacaafcb302396da6b2a8c2edc461b6aa69071d05f189509c38ee2ff02c`；原厂基线作为回退保留（`d1096289...`）。
- 四档（`qcom,gpu-pwrlevels-0`，initial-pwrlevel=1）：
  - 725MHz：qcom,level=98，bus max7/min3/freq5，acd=0xc02a5ffd
  - 650MHz：qcom,level=72（LOW_SVS_P1），bus max5/min2/freq2，acd=0xc02a5ffd
  - 530MHz：qcom,level=43，bus max3/min1/freq1
  - 166MHz：qcom,level=19，bus max1/min1/freq1
  - `qcom,gpu-pwrlevels-1` 保持原厂 9 档；原厂 bin0 10 档被替换。电压明显低于原厂（725MHz level 98 vs 原厂 719MHz level 224），属激进降压。
- 实机验证：`gpu_model=Adreno740v2`；`available_frequencies=725000000 650000000 530000000 166000000`；空闲 650MHz；governor `msm-adreno-tz`。
  - 有效分档 WebGL 压测（XBrowser 前台）：725MHz×60s busy≈20%、GPU≈33.6–34.4℃；650MHz×20s busy≈22%；530MHz×20s busy≈26%；166MHz×20s busy≈78%；`trans_stat` 四档均有切换；无 kgsl/GPU/SMMU fault、无 hang/reset、无重启。
  - 普通重启持久化后 725MHz×180s 有效 soak：busy=20%，GPU 34.4–36.0℃，电池 23.6–24.7℃，`Total transition: 17`，无 fault、boot_id 不变。
  - 说明：曾有一次 180s 因锁屏 NotificationShade 挡住浏览器导致 GPU busy=0，属无效负载，已作废并更正，不计入结论。
- 回退：`fastboot flash vendor_boot_a <基线 vendor_boot>`（以及 `vendor_boot_b`）；不影响其他系统改动。
- 已知限制：仅约 5 分钟有效 WebGL 压测（含 180s 725MHz soak），未做数小时大型游戏长烤；若出现黑屏/异常重启/GPU fault 优先回退 vendor_boot。

## 4. V61E 系统包记录
- 系统底座：小米 18 标准版（venice，M261DB）OS 4.0.100.1.XEQCNXM 适配 MIX Fold 3；版本串 `4.0.100.1_By_CoCoV61E.XEQCNXM`（UI 显示 `.D03`）。
- 镜像：system.img 959,459,328 B SHA256 `88823f6064c37eb7bf3e8c6a9a2c4b480fbab0d5d5a099c90182f270548f6bd7`；product.img 3,867,602,944 B SHA256 `d80f9b3c1b10cda768bcf0cd02ff19c0d0c05b89fd283c0b4a68b277c7d0041e`；super.img 9,663,676,416 B SHA256 `e6f7372021debe302259262906ce4ea7112f951afb1d5d2feaef227f0efa2d13`。
- 成品 ZIP（本地，未上传 GitHub，原因是 9.2 GB 超出 GitHub 单资产/仓库限制）：9,233,881,782 B，73 文件，MD5 `864cc883d335911a617099dfdb804532`，SHA256 `5e53839cda85abd6e804bc80a1e24593e51f8dcd5b6ad6695b0609f17ea7bb67`。
- 继承 V61D：WMS 二分屏修复、Settings 去 AI 键、iorapd/iorap2、ODM 极致性能温控、清洗版 default_cloud、XBrowser 5.6.4、USB/开发者选项修复等。

## 5. 未纳入 / 未完成（如实记录）
- 未实现/未入包的 Niko 清单项：LTO Full（当前 Thin）、F2FS 上游/6.x backport/checkpoint RT、CPQ_IOSched、kshrink_lruvecd、moon_binder_prio、Smart CPU QoS V2、Chiruno FAS/Game FAS、SmartCPUFreq/sched_filo、RCU GP 提前 QS、launch_boost 联动等；相关公开仓库仅有模块骨架或无直接可用 5.15 补丁。
- SELinux AVC `cache_threshold=4096` 仅短测无显著收益，已恢复 1024，未固化。
- 仅刷入 slot a 的 boot/vendor_boot；slot b 未同步。
- 测试机夜间曾临时安装 `coco_usb_guard` 防掉线守护（仅 data，不在 ROM 包），用于重启后自动恢复 USB ADB + TCP 5555；不属于优化交付。

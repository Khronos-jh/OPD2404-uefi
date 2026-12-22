# caihong-uefi

OnePlus Pad Pro（内部代号 `caihong`，Qualcomm SM8650 / Pineapple）的**统一 UEFI 固件工程**：
以一份 UEFI 代码板支持 **Android / Linux / Windows / macOS** 多系统启动。

> 本仓库从 `caihong-woa` 私有调研仓库中拆出 UEFI 部分独立公开；
> 所有设备标识（序列号、AVB 密钥哈希、MAC、个人路径/用户名）已脱敏。

## 当前状态（2026-12）

- UEFI 可从 Android 引导链加载（`fastboot boot` 一次性启动，不动分区），UEFI Shell + GOP 显示可用
- **Windows ARM64 已推进到蓝屏阶段**：内核完整加载、UFS 驱动 IO 正常，当前卡
  `UNMOUNTABLE_BOOT_VOLUME (0xED)` / `STATUS_UNRECOGNIZED_VOLUME`，一致性路线已逐层排查
  （高段隐藏 → UFS 流保持 attach → SMMU S1 恒等页表 + ACPDCOHERENT），详见
  [docs/PROJECT-STATE.md](docs/PROJECT-STATE.md)
- Linux / macOS 路线处于方案与资源地图阶段（Gunyah 路线评估见 docs）
- 完整进度、判读表与项目铁律：**接续开发先读 [docs/PROJECT-STATE.md](docs/PROJECT-STATE.md)**

## 仓库结构

```text
uefi/                     板级包 caihongPkg（基于 Mu-Silicium）+ 构建编排 scripts/build.sh
  caihongPkg/               Sec / PlatformSecLib(SMMU 一致性配方) / Drivers(UFS HC、USB PHY、
                            SpmiKeys、FdtDxe) / Applications/CaiHongDiag(只读诊断) / AcpiTables
  Resources/Configs/        FD 布局配置 (caihong.toml)
acpi/                     ACPI 表源码：asl/（DSDT/SSDT）、tdl/（FADT/MADT/GTDT/MCFG）、资源地图
tools/acpi/               IORT/PPTT 生成器与 ACPI 审计脚本
tools/dtb/                caihong.dtb —— 从设备提取的 DTB（供 FdtDxe 运行时解析）
tools/menu/               simpleinit 启动菜单与 ESP 部署脚本
docs/                     进度交接（PROJECT-STATE）、总计划、上游审计、路线对比
.github/workflows/        CI：build-uefi / build-acpi / build-simpleinit
```

## 构建

**项目铁律：只在 GitHub Actions 构建**，不在本地/VM 编译。

1. Actions → `build-uefi.yml` → `workflow_dispatch`（target 选 `DEBUG`；RELEASE 镜像缺
   FrameBufferSerialPort 日志通道，无法真机判读）
2. 产物：`Mu-caihong-diagnostic-<sha>.fd` + SHA256 + BUILDLOG（artifact 保留 30 天）
3. `acpi/asl` 改动由 `build-acpi.yml` 编译为 `.aml`

## 真机操作安全边界

1. 不修改安卓分区，不刷写 `boot/vendor_boot/dtbo/uefi/vbmeta`；实验一律 `fastboot boot` 一次性加载
2. 不无人值守测试 UEFI/Windows；每次上电需有人值守并备好 9008 救砖路径
3. 首次引导 Windows 前必须完整备份 ESP/BCD；Windows 侧操作先经只读 PE 门控

## 上游与许可

本仓库整体以 **AGPL-3.0-only** 发布（见 [LICENSE](LICENSE)），原因与逐项归属见
[NOTICE](NOTICE)：核心包含从 UEFI-sheng（AGPL-3.0）移植的 SMMU 一致性配方；
其余板级骨架来自 Mu-Silicium / edk2（BSD-2-Clause-Patent），兼容合并。

`tools/dtb/caihong.dtb` 为从设备提取的厂商 DTB，仅作互操作研究用途；如权利人要求移除，请开 Issue 联系。

## 免责声明

本项目与 OnePlus / OPPO / Qualcomm 无关联。固件实验有变砖风险，自行操作前请确认具备
EDL(9008) 救砖条件与完整备份。

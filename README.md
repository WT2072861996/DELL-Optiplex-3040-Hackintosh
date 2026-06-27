# 🖥️ DELL Optiplex 3040 · OpenCore Hackintosh

**Intel Core i5-6600T · HD Graphics 530 · Skylake · H110 · macOS Monterey 12 · OpenCore 1.0.x**

<div align="center">

![CPU](https://img.shields.io/badge/CPU-i5_6600T_Skylake-0071C5?style=flat-square)
![GPU](https://img.shields.io/badge/GPU-HD_530-0071C5?style=flat-square)
![RAM](https://img.shields.io/badge/RAM-16_GB_DDR4-8B5CF6?style=flat-square)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.x-9cf?style=flat-square)
![Chipset](https://img.shields.io/badge/Chipset-H110-00A3E0?style=flat-square)
![macOS](https://img.shields.io/badge/macOS-Monterey_12-0071BC?style=flat-square)
![Status](https://img.shields.io/badge/Status-Working-brightgreen?style=flat-square)

**[🖥️ 硬件配置](#-硬件配置) · [⚙️ BIOS 设置](#%EF%B8%8F-bios-设置) · [✅ 驱动状态](#-驱动状态) · [📦 EFI 配置](#-efi-配置) · [🚀 快速开始](#-快速开始) · [📸 截图](#-截图)**

</div>

---

## 🖥️ 硬件配置

| 组件 | 型号 | 规格 | 驱动情况 |
|:-----|:-----|:-----|:--------:|
| **型号** | DELL Optiplex 3040 | Micro 迷你台式机 | ✅ |
| **主板** | DELL Optiplex 3040 | H110 (Skylake) | ✅ |
| **CPU** | Intel Core i5-6600T | 4C/4T @ 2.70-3.50 GHz | ✅ 睿频正常 |
| **核显** | Intel HD Graphics 530 | 8086-1912 | ✅ 硬件加速 |
| **内存** | DDR4 SO-DIMM | 16 GB | ✅ |
| **存储** | Transcend TS256GSSD340K | 256 GB SATA SSD | ✅ |
| **声卡** | Realtek ALC255 | HDA: 10EC-0255 | ✅ |
| **有线网卡** | Realtek RTL8168 | 10EC-8168 | ✅ |
| **Wi-Fi** | USB 无线网卡 | 148F-5372 (RT5372) | ⚠️ USB 外接 |
| **显示** | Philips 275E9 | 2560×1440 @ HDMI | ✅ |

---

## ✅ 驱动状态

| 功能 | 状态 | 功能 | 状态 |
|:-----|:---:|:-----|:---:|
| **HD 530 核显** | ✅ | **GPU 硬件加速** | ✅ |
| **Realtek ALC255 声卡** | ✅ | **Realtek RTL8168 有线网卡** | ✅ |
| **USB 2.0/3.0** | ✅ | **SATA SSD** | ✅ |
| **CPU 睿频** | ✅ | **XCPM 电源管理** | ✅ |
| **HDMI 2560×1440** | ✅ | **睡眠/唤醒** | ✅ |
| **NVRAM** | ✅ | **USB WiFi** | ⚠️ |

---

## ⚙️ BIOS 设置

| 设置 | 值 | 说明 |
|:-----|:---:|:-----|
| **SATA Operation** | AHCI | SSD 最优性能 |
| **Secure Boot** | Disabled | macOS 不支持 |
| **Fast Boot** | Disabled | 避免启动问题 |
| **VT-x** | Enabled | 虚拟机支持 |
| **VT-d** | Disabled | 或添加 `dart=0` |
| **UEFI Boot** | Enabled | |

> 进入 Optiplex 3040 BIOS 方法：开机按 F2
> 注意：DELL BIOS 可能需要先修改 DVMT 值（使用 setup_var 或 modGRUBShell）

---

## 📦 EFI 配置

### Kexts 清单

```
EFI/OC/Kexts/
├── Lilu.kext                   ✅ 内核补丁框架
├── VirtualSMC.kext             ✅ SMC 模拟
├── WhateverGreen.kext          ✅ GPU 补丁
├── AppleALC.kext               ✅ 声卡驱动
├── RealtekRTL8111.kext         ✅ 有线网卡驱动
├── USBPorts.kext               ✅ USB 定制映射
├── SMCProcessor.kext           ✅ CPU 传感器
├── SMCSuperIO.kext             ✅ 风扇/温度
└── RestrictEvents.kext         ✅ 事件限制
```

### SSDT 热补丁

```
EFI/OC/ACPI/
├── SSDT-PLUG.aml       ✅ CPU 电源管理 (XCPM)
├── SSDT-EC.aml         ✅ EC 仿冒 (Skylake 必需)
├── SSDT-PNLF.aml       ✅ 背光控制
├── SSDT-USBX.aml       ✅ USB 电源属性
├── SSDT-SBUS.aml       ✅ SMBus 支持
├── SSDT-MCHC.aml       ✅ MCHC 仿冒
├── SSDT-HPET.aml       ✅ HPET IRQ 修复
└── SSDT-DMAC.aml       ✅ DMA 控制器修复
```

---

## 🚀 快速开始

### 1️⃣ BIOS 配置

1. 开机按 F2 进入 BIOS
2. **SATA Operation** → AHCI
3. **Secure Boot** → Disabled
4. 保存退出

### 2️⃣ EFI 部署

```bash
# 挂载 USB 的 EFI 分区
diskutil list
sudo diskutil mount diskXs1

# 复制 EFI 文件夹
cp -R EFI /Volumes/EFI/
```

### 3️⃣ 生成三码（重要！）

使用 GenSMBIOS 或 OCAT 生成自己的 SMBIOS 序列号，不要直接使用本仓库的三码。

### 4️⃣ 安装 macOS Monterey 12

1. 制作 macOS Monterey 安装 U 盘
2. 替换 U 盘 EFI 分区中的 EFI 文件夹
3. 从 USB 启动 → 选择「Install macOS」
4. 按提示完成安装（约 2-3 次重启）
5. 安装完成后将 EFI 复制到硬盘 EFI 分区

---

## 📸 截图

| 系统信息 |
|:--------:|
| ![系统信息](https://cdn.jsdelivr.net/gh/WT2072861996/DELL-Optiplex-3040-Hackintosh@main/Screenshots/screenshot.png) |

---

## 🔧 注意事项

- **DELL Optiplex 3040** 是 Skylake 平台迷你台式机，H110 芯片组
- 部分 DELL BIOS 需要修改 DVMT 为 64MB，可使用 modGRUBShell 执行 `setup_var`
- Realtek ALC255 声卡 layout-id 已配置，如无声可尝试其他 layout-id
- 显示器通过 HDMI 连接，2560×1440 分辨率正常
- USB WiFi (RT5372) 可用但性能有限，建议更换博通网卡
- ⚠️ **自行生成三码后再使用，不要直接使用本仓库的序列号**

---

## 📄 许可证

MIT License — 仅供学习和研究

> ⚠️ 在非 Apple 硬件上安装 macOS 可能违反 EULA

---

<p align="center">
  <b>为 Hackintosh 社区贡献 ❤️</b><br/>
  <sub>DELL Optiplex 3040 · OpenCore 1.0.x · macOS Monterey 12</sub>
</p>

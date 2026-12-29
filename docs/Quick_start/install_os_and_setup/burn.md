---
title: "烧录步骤"
sidebar_position: 2
description: "RDK S100/S600 用 XBurn 烧录系统镜像的步骤"
---

```mdx-code-block
import DocScope from '@site/src/components/DocScope';
```

# 烧录步骤

烧录是把 RDK OS 系统镜像写入开发板存储介质的过程。

操作时按设备状态选择下载模式，再用 XBurn 将镜像写入开发板存储介质。设备出厂预装的固件为测试版，需重新烧录最新版本镜像方可正常使用；烧录完成后开发板上电进入 Ubuntu 桌面，可按 [系统状态查询](system_status.md) 确认版本与板卡型号。

## 前置条件

开始烧录前，请确认已完成：

- [ ] [烧录准备](./instruction.md)：下载镜像、安装 XBurn、连接 Type-C 数据线、完成环境准备。
- [ ] 已根据设备状态选好下载模式（见 [下载模式](#下载模式)）。

<DocScope products="RDK S100">

- [ ] 已将 SW3 拨至从板载 eMMC 启动；目前暂不支持从 M.2 NVMe 固态硬盘启动。

</DocScope>

<DocScope products="RDK S600">

- [ ] 已根据目标存储介质设置 **BOOT 拨码**（见 [烧录全镜像](#烧录全镜像) 的启动盘选择）。

</DocScope>

:::warning 警告
烧录会抹除板端系统，请先确认板内数据已备份。为避免断电导致烧录中断或损坏板载存储，烧录全程请勿断开开发板电源，也不要拔插 Type-C 数据线。
:::

## 操作步骤

步骤 2 与步骤 3 是进入下载模式的两种方式，按 [下载模式](#下载模式) 的选择**二选一**执行，随后执行步骤 4 烧录。

### 步骤 1：选择下载模式{#下载模式}

按设备状态选择下载模式，再进入对应模式执行烧录。

| 下载模式 | 适用场景 | 前置要求 |
| --- | -------- | -------- |
| DFU+Fastboot | 空板或系统损坏导致设备变砖 | 需拨码使设备进入 DFU 引导模式 |
| Fastboot | 非空板状态更新系统 | 要求非空板且系统能进入 U-Boot |

预期结果：已确定本次烧录使用的下载模式。

失败排查：进入对应模式后指示灯状态与预期不符时，见 [常见问题](#常见问题)。

### 步骤 2：进入 DFU+Fastboot 模式

适用于空板或系统损坏导致设备变砖的场景，需要通过 DFU 引导模式烧录。

<DocScope products="RDK S100">

1. 将 SW1 拨码至 ↑，关闭电源。
2. 将 SW2 拨码至 ↑，进入 Download 模式。
3. 将 SW1 拨码至 ↓，开启电源。
4. 检查 DOWNLOAD 指示灯：灯亮表示已进入 DFU 模式；若不亮，按下 K1 复位系统后重试。

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-dfu-overview.png" alt="RDK S100 进入 DFU 模式相关开关、按键与指示灯位置" style={{ width: '80%', maxWidth: '860px', height: 'auto', display: 'block', margin: '0 auto' }} />

**电源开关（SW1）与烧录模式开关（SW2）局部图**

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-sw1-sw2-switches.png" alt="RDK S100 烧录模式开关（SW2）与电源开关（SW1）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

**主板指示灯（POWER / DOWNLOAD / SYSTEM）局部图**

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/s100-leds.png" alt="RDK S100 主板指示灯（POWER / DOWNLOAD / SYSTEM）" style={{ width: '60%', maxWidth: '720px', height: 'auto', display: 'block', margin: '0 auto' }} />

预期结果：DOWNLOAD 指示灯点亮，表示已进入 DFU 模式。

失败排查：指示灯不亮时，按下 K1 复位系统后重试；仍无法进入时见 [常见问题](#常见问题)。

</DocScope>

<DocScope products="RDK S600">

进入 DFU 模式方式如下：

进入 DFU 模式要操作两个开关：板卡**正面**的 **Power 开关**（图中 22）和板卡**背面**的 **Flash 开关**（图中 35），位置见下图：

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/hardware_interface/rdk_s600_v1p0_main__20260928.png" alt="RDK S600 board front and back views: 22 Power switch, 35 Flash switch, 34 BOOT switch" style={{ width: '100%', maxWidth: '1100px', height: 'auto', display: 'block', margin: '0 auto' }} />

1. 将 **Power 开关**（图中 22）拨到 **OFF（下）**。
2. 将 **Flash 开关**（图中 35）拨到 **ON（上）**（系统正常启动时要把 **Flash 开关**拨回 **OFF（下）**）。
3. 将 **Power 开关**（图中 22）拨到 **ON（上）**。
4. 检查 **Flash LED 灯**（图中 20）。

**Power 开关、Flash LED 实物图**

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s600-dfu-power-switch.png" alt="RDK S600 PWR KEY switch and Flash LED" style={{ width: '70%', maxWidth: '520px', display: 'block', margin: '0 auto' }} />

**Flash 开关实物图**

<img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s600-dfu-flash-switch.png" alt="RDK S600 FLASH switch" style={{ width: '70%', maxWidth: '520px', display: 'block', margin: '0 auto' }} />

预期结果：Flash LED 灯常亮，表示已进入 DFU 模式。

失败排查：Flash LED 灯未常亮时，确认 **Power 开关在 ON（上）**、**Flash 开关在 ON（上）**，再断电重新上电；仍无法进入时见 [常见问题](#常见问题)。

</DocScope>

### 步骤 3：进入 Fastboot 模式

适用于非空板状态更新系统的场景，要求系统能进入 U-Boot。

<DocScope products="RDK S100">

1. 将 SW1 拨码至 ↑，关闭电源。
2. 将 SW2 拨码至 ↓，进入正常启动模式。
3. 将 SW1 拨码至 ↓，开启电源。

</DocScope>

<DocScope products="RDK S600">

开关位置见 [步骤 2](#步骤-2进入-dfufastboot-模式) 的主板图：板卡**正面**的 **Power 开关**（图中 22）、板卡**背面**的 **Flash 开关**（图中 35）。

1. 将 **Power 开关**（图中 22）拨到 **OFF（下）**。
2. 将 **Flash 开关**（图中 35）拨到 **OFF（下）**（正常启动模式）。
3. 将 **Power 开关**（图中 22）拨到 **ON（上）**。

</DocScope>

- **自动进入**：板端系统启动完成后自动启动 ADB 服务，XBurn 检测到 ADB 设备后下发命令，让板端进入 Fastboot。
- **手动进入**：上电后立刻长按空格键进入 U-Boot 命令行，输入 `fastboot 0` 进入 Fastboot。

预期结果：设备进入 Fastboot 模式，XBurn 可识别到设备。

失败排查：设备无法进入 U-Boot 时，改用 `DFU+Fastboot` 模式（见 [下载模式](#下载模式)）。

### 步骤 4：烧录全镜像{#烧录全镜像}

适用于首次烧录或系统恢复，烧录完整系统镜像包。平台相关的取值如下，请先在 XBurn 中按下表确认，再执行后续步骤。

<DocScope products="RDK S100">

| 配置项 | 取值 |
| --- | --- |
| **产品类型** | `RDK S100` |
| **存储介质** | `eMMC` |
| **固件类型** | `secure` |

烧录将覆盖板载 eMMC 与 NOR Flash 上的 `miniboot_flash`。

</DocScope>

<DocScope products="RDK S600">

| 配置项 | 取值 |
| --- | --- |
| **产品类型** | `RDK S600` |
| **存储介质** | `UFS`（板载）或 `NVMe`（扩展） |
| **固件类型** | `secure` |

:::warning 警告
启动盘由 BOOT 拨码（图中 34）决定，**烧录前**须按目标存储介质设置 BOOT 拨码，烧录后保持拨码位置不变：

- 从 **UFS** 启动：BOOT 拨码拨至 UFS 启动位（`D12=ON, D13=ON` 或 `D12=OFF, D13=OFF`）。
- 从 **NVMe** 启动：BOOT 拨码拨至 NVMe 启动位（`D12=OFF, D13=ON`）。

烧录 NVMe 需使用 NVMe 版本的镜像。默认提供的镜像面向 UFS，NVMe 镜像需自行编译，编译配置为 `RDK_DISK_MEDIUM="nvme"`；编译方法见 [构建系统开发指南 · eMMC/UFS/NVMe 镜像编译须知](/Advanced_development/environment_build/rdk_gen#emmcufsnvme-镜像编译须知)。
:::

</DocScope>

1. **产品类型** 按上表选择。
2. **连接类型** 选择 `USB`，**下载模式** 选择（`DFU+Fastboot` 或 `Fastboot`）。
3. **存储介质** 与 **固件类型** 按上表选择。
4. 在 **镜像所在目录** 右侧，单击 **浏览**，选择固件所在的 product 文件夹。

   <DocScope products="RDK S100">
   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/full-image-flash.jpg" alt="XBurn flashing the full image (RDK S100)" style={{ width: '100%' }} />
   </DocScope>

   <DocScope products="RDK S600">
   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s600-full-image-flash.jpg" alt="XBurn flashing the full image (RDK S600)" style={{ width: '100%' }} />
   </DocScope>

5. （可选）需同时烧录多台设备时，见 XBurn 手册 [批量烧录](https://developer.d-robotics.cc/xburn_doc/basics/batch-burn)。软件上限 8 台、推荐 ≤4 台；设备越多失败概率越高，稳定性取决于线材、hub、供电等硬件环境，软件不保证。批量时建议关闭下方 **烧录完成自动重启**，避免单台完成重启影响其他设备。
6. （可选）展开 **高级配置**，勾选 **烧录完成自动重启**，烧录完成后设备自动重启，省去手动断电、退出下载模式（拨回正常启动模式）、重新上电。详见 XBurn 手册 [烧录完成自动重启与启动检查](https://developer.d-robotics.cc/xburn_doc/basics/auto-reboot)。
7. 单击 **开始升级**，等待烧录进度完成（设备在步骤 2 或步骤 3 中已上电，无需再断电上电）。

   <DocScope products="RDK S100">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s100-xburn-burn-progress.png" alt="XBurn burn progress (RDK S100)" style={{ width: '100%' }} />

   </DocScope>

   <DocScope products="RDK S600">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/image-S600-xburn-burn_progress.png" alt="XBurn burn progress (RDK S600)" style={{ width: '100%' }} />

   </DocScope>

8. 升级完成后，退出当前下载模式并关闭电源。

   <DocScope products="RDK S100">
   DFU 模式下，需先将 **SW2 烧录开关** 拨至 ↓（正常启动模式），再关闭电源。
   </DocScope>

   <DocScope products="RDK S600">
   先关闭电源（**Power 开关**拨到 OFF），再把 **Flash 开关**（图中 35）拨回 **OFF（下）**（正常启动模式）。
   </DocScope>

9. 启动验证。先保持设备断电，通过 HDMI 线缆连接设备与显示器，再给设备上电。系统首次启动会进行默认环境配置，持续 45 秒左右，结束后在显示器输出 Ubuntu 系统桌面。

   :::tip 提示
   <DocScope products="RDK S100">
   上电后：**POWER**（绿色）常亮表示电源正常；**SYSTEM**（橙色）闪烁表示系统运行正常；**DOWNLOAD**（红色）熄灭表示正常启动。
   </DocScope>
   <DocScope products="RDK S600">
   上电后：**Power 灯（D60，绿色）** 常亮表示电源正常；**System 灯（D59，橙色）** 闪烁表示系统运行正常；**Flash 灯（D61，红色）** 熄灭表示正常启动。
   </DocScope>
   :::

   如果设备上电后长时间没有显示输出（2 分钟以上），说明启动异常，需要通过串口线调试。启动异常排查见 XBurn 手册 [启动异常](https://developer.d-robotics.cc/xburn_doc/troubleshooting/boot-issues)。

   <DocScope products="RDK S100">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s100-boot.png" alt="System booting into the Ubuntu desktop" style={{ width: '100%' }} />

   </DocScope>

   <DocScope products="RDK S600">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/01_Quick_start/image/install_os/s600-ubuntu-desktop.png" alt="RDK S600 Ubuntu desktop" style={{ width: '100%' }} />

   </DocScope>

预期结果：烧录完成，设备自动重启或按步骤 8 重新上电后，显示器输出 Ubuntu 系统桌面。

失败排查：设备无法进入下载模式、烧录过程中失败或上电后无显示输出时，见 [常见问题](#常见问题)。

## 进阶用法

适用于非首次烧录的特定场景。XBurn 除支持烧录全镜像外，还支持 **烧录指定区域**、**备份指定区域**、**烧录指定分区镜像** 功能。

### 烧录指定区域{#烧录指定区域}

按指定区域烧录，只烧录部分镜像，而非完整的全镜像包。

<DocScope products="RDK S100">

**存储介质** 选 `eMMC`，支持的区域如下：

| 区域 | 实际存储介质 | 固件内容 | 镜像 |
| --- | --- | -------- | ---- |
| miniboot_flash | NOR Flash | NOR Flash 上的基础启动镜像，包括 HSM/MCU0 等系统组件的镜像 | img_packages/disk/miniboot_flash.img |
| miniboot_emmc | eMMC | eMMC 上的基础启动镜像，包括 BL31/U-Boot 等系统组件的镜像 | img_packages/disk/miniboot_emmc.img |
| eMMC | eMMC | eMMC 完整镜像，已包含 miniboot_emmc | img_packages/disk/emmc_disk.simg |

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/specify-region-flash.jpg" alt="XBurn flashing selected regions (RDK S100)" style={{ width: '100%' }} />

</DocScope>

<DocScope products="RDK S600">

`miniboot_flash` 位于 NOR Flash，与所选介质无关，UFS/NVMe 均可勾选；其余区域按「实际存储介质」列与所选介质对应。

| 区域 | 实际存储介质 | 固件内容 | 镜像 |
| --- | --- | -------- | ---- |
| miniboot_flash | NOR Flash | NOR Flash 上的基础启动镜像，包括 HSM/MCU0 等系统组件的镜像 | img_packages/disk/miniboot_flash.img |
| miniboot_ufs | UFS | UFS 上的基础启动镜像，包括 BL31/U-Boot 等系统组件的镜像 | img_packages/disk/miniboot_ufs.img |
| ufs | UFS | UFS 完整镜像，已包含 miniboot_ufs | img_packages/disk/ufs_disk.simg |
| miniboot_nvme | NVMe | NVMe 上的基础启动镜像，包括 BL31/U-Boot 等系统组件的镜像 | img_packages/disk/miniboot_nvme.img |
| nvme | NVMe | NVMe 完整镜像，已包含 miniboot_nvme | img_packages/disk/nvme_disk.simg |

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s600-specify-region-flash.jpg" alt="XBurn flashing selected regions (RDK S600)" style={{ width: '100%' }} />

</DocScope>

在 [烧录全镜像](#烧录全镜像) 步骤基础上，展开 **高级配置**，勾选 **烧录指定区域**，勾选目标区域（区域名与对应介质见上表），完成烧录并启动验证。

### 备份指定区域

备份指定区域的镜像到 PC。

<DocScope products="RDK S100">

**存储介质** 选 `eMMC`，支持的备份区域如下：

| 区域 | 实际存储介质 | 固件内容 | 备份镜像 |
| --- | --- | -------- | ------------ |
| miniboot_flash | NOR Flash | NOR Flash 完整镜像 | img_packages/disk/miniboot_flash_backup.img |
| eMMC | eMMC | eMMC 完整镜像 | img_packages/disk/emmc_disk_backup.img |

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/specify-region-backup.jpg" alt="XBurn backing up selected regions (RDK S100)" style={{ width: '100%' }} />

</DocScope>

<DocScope products="RDK S600">

`miniboot_flash` 位于 NOR Flash，UFS/NVMe 均可备份；其余区域按「实际存储介质」列与所选介质对应。

| 区域 | 实际存储介质 | 固件内容 | 备份镜像 |
| --- | --- | -------- | ------------ |
| miniboot_flash | NOR Flash | NOR Flash 完整镜像 | img_packages/disk/miniboot_flash_backup.img |
| ufs | UFS | UFS 完整镜像 | img_packages/disk/ufs_disk_backup.img |
| nvme | NVMe | NVMe 完整镜像 | img_packages/disk/nvme_disk_backup.img |

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s600-specify-region-backup.jpg" alt="XBurn backing up selected regions (RDK S600)" style={{ width: '100%' }} />

</DocScope>

在 [烧录全镜像](#烧录全镜像) 步骤基础上，展开 **高级配置**，勾选 **备份指定区域**，勾选目标区域（区域名与对应介质见上表）。完成烧录后，打开 `img_packages/disk/`，查看备份镜像文件。

:::warning 警告
- 数据备份，耗时较长，请耐心等待。

<DocScope products="RDK S100">

- 备份镜像再用于烧录时，将文件名中的 `_backup` 去掉，改成与烧录指定区域相同的文件名（如 `emmc_disk_backup.img` → `emmc_disk.simg`）。

</DocScope>

<DocScope products="RDK S600">

- 备份镜像再用于烧录时，将文件名中的 `_backup` 去掉，改成与烧录指定区域相同的文件名（如 `ufs_disk_backup.img` → `ufs_disk.simg`）。

</DocScope>
:::

### 烧录指定分区镜像

按**单个系统组件分区**烧录，粒度比 [烧录指定区域](#烧录指定区域) 更细，是分区级（单个组件分区，如 `uboot`、`boot`、`system`）。

在 [烧录全镜像](#烧录全镜像) 步骤基础上，展开 **高级配置**，勾选 **烧录指定分区镜像**，勾选目标分区，完成烧录并启动验证。勾选后出现的分区选项如下：

<DocScope products="RDK S100">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s100-specify-partition-flash.jpg" alt="XBurn flashing specified partitions (RDK S100)" style={{ width: '100%' }} />

</DocScope>

<DocScope products="RDK S600">

   <img src="https://rdk-doc.oss-cn-beijing.aliyuncs.com/doc/img/xburn/s600-specify-partition-flash.jpg" alt="XBurn flashing specified partitions (RDK S600)" style={{ width: '100%' }} />

</DocScope>

## 验证结果

烧录完成并启动后，登录开发板确认：

| 检查项 | 命令 | 成功判据 |
| --- | --- | --- |
| 系统版本已更新 | `cat /etc/version` | 输出的版本号非空，且与预期镜像版本一致 |
| 板卡型号正确 | `sudo rdkos_info` | `[Hardware Model]` 与手中板卡一致 |
| 系统已启动到桌面 | 观察 HDMI 显示输出 | 上电后显示器输出 Ubuntu 系统桌面 |

失败排查：`cat /etc/version` 的版本与预期不一致时，说明烧录的镜像不对，按 [烧录全镜像](#烧录全镜像) 重新烧录。

失败排查：设备上电后长时间无显示输出时，见 [常见问题](#常见问题)。

详细的状态查询命令与输出示例见 [系统状态查询](system_status.md)。

## 常见问题

### 设备上电后长时间无显示输出

**原因**：启动异常，设备未正常进入系统。

**解决**：通过串口线调试，排查步骤见 XBurn 手册 [启动异常](https://developer.d-robotics.cc/xburn_doc/troubleshooting/boot-issues)。

### 指示灯未点亮，无法进入 DFU 模式

**原因**：拨码位置与 DFU 模式的要求不一致。

**解决**：按 [步骤 2](#步骤-2进入-dfufastboot-模式) 重新核对拨码位置与上电顺序。

<DocScope products="RDK S100">

DOWNLOAD 指示灯仍不亮时，按下 K1 复位系统后重试。

</DocScope>

### `cat /etc/version` 版本与预期不一致

**原因**：烧录的镜像不是预期版本。

**解决**：按 [烧录全镜像](#烧录全镜像) 重新烧录，并确认 **镜像所在目录** 选择的是目标镜像的 product 文件夹。

### 备份镜像无法用于烧录

**原因**：备份镜像的文件名带 `_backup`，与烧录指定区域要求的文件名不一致。

**解决**：将文件名中的 `_backup` 去掉，改成与烧录指定区域相同的文件名（如 `emmc_disk_backup.img` → `emmc_disk.simg`）。

<DocScope products="RDK S600">

### 烧录 NVMe 后无法启动

**原因**：BOOT 拨码位置与目标存储介质不一致，或使用了面向 UFS 的镜像。

**解决**：按 [烧录全镜像](#烧录全镜像) 的启动盘选择设置 BOOT 拨码并保持位置不变，并使用按 `RDK_DISK_MEDIUM="nvme"` 编译的 NVMe 镜像。

</DocScope>

# 知合 A210 资源总汇（SODIMM V2 / V3 · 算力棒）

[简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Español](README.es.md)

知合计算 A210（对外也叫「阿基米德 A210」）能公开找到的资源都收在这一页：官方文档与规格书、**可直接下载的官方镜像**、按板型分的烧录指南、硬件设计文件、上游内核与固件进展、GitHub 与 Gitee 项目，以及 B 站和 YouTube 上真的用了这块板子的视频。

本页不镜像任何固件与文档本体，只给出处。**记的是链接与事实，不是使用承诺** —— 刷机前请核对板卡版本、镜像说明与校验值。

> **先把名字对上，这块板子的叫法比一般开发板乱。**
>
> - **芯片**：知合计算 A210，产品系列名「阿基米德」（Archimedes A210），通推一体异构 AI SoC。
> - **板卡形态**：SODIMM 核心板 + 底板（**V1 / V2 / V3** 三代底板），另有 **A210 算力棒（Dongle）** 形态。
> - **「Melon Pi / MelonPi」是谁在叫**：知合官方文档与规格书里**没有**这个名字（官方只用「A210 SODIMM V1/V2/V3」）；它出现在上游 Linux 补丁的设备树文件名（`a210-melonpi-v1.dts` / `-v2.dts`）、玄铁在华秋开源硬件页的标题（「玄铁 MelonPi A210」）以及部分媒体报道里。看到 Melon Pi，指的是同一块板的内核/社区叫法。
> - **别和 A200 混**：知合还有 A200 平台，官方 Ubuntu 镜像只给 A200；A210 官方只出 Buildroot 与 Debian 桌面两套镜像。

---

## 1. 关键规格

| 项目 | 参数 |
| --- | --- |
| SoC | 知合计算 A210（通推一体异构 AI SoC） |
| CPU | 4× 达摩院玄铁 C920 + 4× 达摩院玄铁 C908，RV64GCV（带向量） |
| 频率 | 官方规格书写 1.9 GHz；CNX Software 报道写 C920 最高 2.3 GHz、C908 1.9 GHz（两处口径不一致，以你手上批次与规格书为准） |
| GPU | 支持 Vulkan 1.1/1.2/1.3、OpenCL 1.1/1.2/2.0、OpenGL ES 1.1/2.0/3.0/3.1/3.2（官方规格书未点名型号；「IMG BXM-4-64」出自 RuyiSDK 支持矩阵元数据） |
| NPU | 12 TOPS@INT8，支持 INT4/INT8/INT16/FP8/FP16/BF16 |
| 内存 | 4 / 8 / 16 GB 64-bit LPDDR4x，最高 4266 Mbps |
| 存储 | eMMC 5.1/5.0、NOR/NAND Flash、SD 3.0 |
| 网络 | 2× 10/100/1000 Mbps 千兆网口 |
| 显示 | 1× HDMI 2.0、1× 4-lane MIPI DSI、DP / eDP（受 USB 复用限制） |
| 摄像头 | 1× 4-lane + 1× 2-lane，或 3× 2-lane MIPI CSI |
| 扩展 | PCIe x4 / x2 + x1、x2 + 2× SATA、2× x1 + 2× SATA；2× SPI、1× QSPI、7× I²C、10× UART、3× 5ch PWM、2× 1ch ADC |
| USB | 1× USB 3.1（DP Alt）、2× USB 2.0 |
| 音频 | 3× 2ch I2S/PCM、1× TDM/PCM |
| 供电 / 温度 | 核心板 5V/5A（最低）；底板 12V DC 输入；-20 °C ~ 60 °C |
| 核心板尺寸 | 59.66 mm × 69.94 mm，260-pin SODIMM |
| 官方 OS | Linux（Debian 桌面 / Buildroot） |

**关于 RVA23 有两种说法**：OMG! Ubuntu 在 2025-07 的报道里说 A210 支持 RVA23 全部必选与可选扩展；CNX Software 随后在评论区与正文更正，认为 A210 属 RVA22、RVA23 是下一代的 A600。**这条没有权威结论，别拿它做选型依据。**

数据来源：官方「A210 产品规格书」与「核心板用户指南」，及[华秋开源硬件社区的产品页](https://p.eda.cn/d-1389550606774960128)（同一份规格表的转载）。

---

## 2. 官方文档（知合计算开发者文档中心）

官方文档站是 **developer.zhcomputing.com**，当前 **2.9.0**，另有 **2.8.1** 历史版本与 `/en/` 英文版。该站前端渲染，服务端渲染的正文可用 `curl -k` 取出；**2026-12-02 12:58 UTC 起该站证书已过期（CN=zhcomputing.com）**，浏览器会报证书错误、需等官方续期。**2026-12-15 复测：门户已恢复** —— 首页 301 到 `/zh/docs/intro/`，`/zh/docs/A210/`、`/zh/docs/category/sdk`、`/en/docs/A210/` 与 `/downloads/release/` 目录索引均返回 200（证书仍未续期，HTTPS 直连仍报证书错误，需 `curl -k` 或在浏览器放行；12-12 到 12-14 曾整站只剩 nginx 默认页、`/zh/docs/A210/` 与制品库 404、443 直接拒连）。版本仍是 2.9.0，A210 文档目录（规格书、按板型四册烧录指南、硬件平台）与 2.8.1 历史版本都在，没有新增页面或新板型；第 3 节的制品库也一并恢复。公司主站 `www.zhcomputing.com` 仍是 200，但首页不提供开发者门户入口。Wayback 只存到 2026-06-30 的[导航壳快照](https://web.archive.org/web/20260630114957/https://developer.zhcomputing.com/zh/docs/A210/)（正文靠前端自适应渲染、没进存档），临时查目录结构可以用它。

**总入口**

- [文档中心首页](https://developer.zhcomputing.com/zh/docs/intro) · [English](https://developer.zhcomputing.com/en/docs/intro/)
- [A210 文档目录](https://developer.zhcomputing.com/zh/docs/A210/) · [English](https://developer.zhcomputing.com/en/docs/A210/)
- [2.8.1 历史版本](https://developer.zhcomputing.com/zh/docs/2.8.1/category/sdk)

**规格书与烧录（按板型分册，选错会烧不进去）**

- [A210 产品规格书（HTML 全文）](https://developer.zhcomputing.com/zh/docs/A210/A210_Datasheet) —— 功能特性、封装、引脚定义与时序
- [镜像烧录指南（索引）](https://developer.zhcomputing.com/zh/docs/A210/A210_Burning_Instruction/)
- [SODIMM V1 烧录指南](https://developer.zhcomputing.com/zh/docs/A210/A210_Burning_Instruction/A210_SODIMM_V1_Burning_Instruction) —— 四份分册里最早的一代，只对 V1 底板有效
- [SODIMM V2 烧录指南](https://developer.zhcomputing.com/zh/docs/A210/A210_Burning_Instruction/A210_SODIMM_V2_Burning_Instruction) —— 12V DC 供电、TTL 115200 调试口、USB-A 烧录口；按住烧录键 + 复位进 USB 模式；Windows 用 platform-tools r34.0.5 + usb_driver r13，Linux 用 android-sdk-platform-tools
- [SODIMM V3 烧录指南](https://developer.zhcomputing.com/zh/docs/A210/A210_Burning_Instruction/A210_SODIMM_V3_Burning_Instruction)
- [算力棒（Dongle）烧录指南](https://developer.zhcomputing.com/zh/docs/A210/A210_Burning_Instruction/A210_Dongle_Burning_Instruction) —— 这个形态很容易被漏掉

**硬件平台**

- [核心板用户指南](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/核心板说明) —— 关键参数、尺寸、260-pin 引脚定义
- [SODIMM V2 底板用户指南](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/BaseBoard-Developer-Guide/A210_SODIMM_V2_baseboard_developer_guide) —— 接口、BOOT_SEL、PCIe RC/EP 切换、UART4 调试串口
- 另两代底板的用户指南：[SODIMM V1](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/BaseBoard-Developer-Guide/A210_SODIMM_V1_baseboard_developer_guide) · [SODIMM V3](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/BaseBoard-Developer-Guide/A210_SODIMM_V3_baseboard_developer_guide)
- 底板原理图（按板型四册）：[SODIMM V1](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/Baseboard-Board-diagram/Baseboard_Board_V1) · [SODIMM V2](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/Baseboard-Board-diagram/Baseboard_Board_V2) · [SODIMM V3](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/Baseboard-Board-diagram/Baseboard_Board_V3) · [算力棒](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/Baseboard-Board-diagram/Dongle)
- [硬件设计指南](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/Hardware-Design-Guide/) —— 自研载板前必读；正文分两册：[原理图设计建议](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/Hardware-Design-Guide/Schematic_Diagram_Design_Suggestions)（最小系统、24 MHz 与 32.768 kHz 时钟、复位与看门狗、BOOT_SEL 与 STRAP 上下拉、TEST_MODE/DEBUG_MODE 处理）· [PCB 设计建议](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/Hardware-Design-Guide/PCB_Design_Recommendations)
- [PINMUX](https://developer.zhcomputing.com/zh/docs/A210/Hardware-Platform/A210-PINMUX) · **直接下载表格**：[A210-PINMUX_20260119.xlsx](https://developer.zhcomputing.com/zh/docs/pdf/A210/Hardware-Platform/A210-PINMUX_20260119.xlsx)（约 39 KB，实测可下）

**SDK**

- [SDK 总览](https://developer.zhcomputing.com/zh/docs/category/sdk) · [快速上手（含镜像下载表）](https://developer.zhcomputing.com/zh/docs/SDK/Quick-start-guide/Basic_quick_start_guide) · [多媒体快速上手](https://developer.zhcomputing.com/zh/docs/SDK/Quick-start-guide/Multimedia_quick_start_guide) · [AI 快速上手](https://developer.zhcomputing.com/zh/docs/SDK/Quick-start-guide/AI_quick_start_guide)
- 开发环境：[Buildroot 开发指南](https://developer.zhcomputing.com/zh/docs/SDK/开发环境构建/Buildroot_developer_guide) —— 从 zdocker 环境到 `./build.sh -b buildroot a210`；[BSP 开发指南](https://developer.zhcomputing.com/zh/docs/SDK/开发环境构建/BSP_developer_guide) · [分区表介绍](https://developer.zhcomputing.com/zh/docs/SDK/开发环境构建/分区介绍)
- 多媒体：[MPI API 参考](https://developer.zhcomputing.com/zh/docs/SDK/多媒体/MPI_API_Reference/)
- [TORQ SDK 介绍](https://developer.zhcomputing.com/zh/docs/SDK/AI/TORQ%20SDK%E4%BB%8B%E7%BB%8D) —— 12 TOPS NPU 的上手入口，配套 TORQ-Toolkit 与 TORQ-LLM API；参考手册：[TORQ-Toolkit Python API](https://developer.zhcomputing.com/zh/docs/SDK/AI/TORQ-Toolkit%20API%E5%8F%82%E8%80%83) · [TORQ C API](https://developer.zhcomputing.com/zh/docs/SDK/AI/TORQ%20C%20API%E5%8F%82%E8%80%83) · [TORQ-LLM C API](https://developer.zhcomputing.com/zh/docs/SDK/AI/TORQ-LLM%20C%20API%E5%8F%82%E8%80%83) · [平台算子支持列表](https://developer.zhcomputing.com/zh/docs/SDK/AI/Platform_operators_support_list)
- 其它分类：[快速上手](https://developer.zhcomputing.com/zh/docs/category/快速上手) · [开发环境构建](https://developer.zhcomputing.com/zh/docs/category/开发环境构建) · [多媒体](https://developer.zhcomputing.com/zh/docs/category/多媒体) · [AI](https://developer.zhcomputing.com/zh/docs/category/ai)

**厂商与制品牌**

- [玄铁官网 A210 产品页](https://www.xrvm.cn/product/board/4565261785988403200)（前端渲染，抓不到正文）
- [玄铁官网首页](https://www.xrvm.cn/) · [达摩院玄铁 C920](https://www.xrvm.cn/product/xuantie/C920) · [C908](https://www.xrvm.cn/product/xuantie/C908)
- 知合计算主站 [www.zhcomputing.com](http://www.zhcomputing.com/) —— 2026-11-08 复测：**只能走 http**（`https://` 一律 504 且证书链不完整，直连与代理结果一致）；站上「阿基米德系列」只列 A200 / A300，新闻中心最新一条停在 2025-07，**没有 A210 页面**，英文站 `en.zhcomputing.com` 跳转后是「网站待上线」占位页 —— A210 的官方资料仍以文档中心为准；商务联系 business@zhcomputing.com

> 文档站页脚的「GitHub」链接是占位符（指向 `github.com/your-org`），不是真项目，不要引用。

---

## 3. 官方镜像（可直接下载）

只有两套：**Buildroot**（轻）与 **Debian 桌面**，统一以 `a210-evb` 命名，都走 fastboot 分区包。**没有官方 Ubuntu 镜像**（Ubuntu 只给 A200）。

| 镜像 | 版本 | 大小 | 下载 |
| --- | --- | --- | --- |
| Buildroot 预编译镜像 | v2.9.0（当前） | 179.4 MB | [br2image-v2.9.0-a210_evb.tar.gz](http://developer.zhcomputing.com/downloads/release/zhihesdk/v2.9.0/br2image-v2.9.0-a210_evb.tar.gz) |
| Debian 桌面镜像 | v2.9.0（当前） | 738.4 MB | [diskimage_v2.9.0_a210-evb-release_desktop_debian_public.tar.gz](http://developer.zhcomputing.com/downloads/release/zhihesdk/v2.9.0/diskimage_v2.9.0_a210-evb-release_desktop_debian_public.tar.gz) |
| Buildroot 预编译镜像 | v2.8.1（回滚用） | 175.9 MB | [br2image-v2.8.1-a210_evb.tar.gz](http://developer.zhcomputing.com/downloads/release/zhihesdk/v2.8.1/br2image-v2.8.1-a210_evb.tar.gz) |
| Debian 桌面镜像 | v2.8.1（回滚用） | 734.8 MB | [diskimage_v2.8.1_a210-evb-release_desktop_debian_public.tar.gz](http://developer.zhcomputing.com/downloads/release/zhihesdk/v2.8.1/diskimage_v2.8.1_a210-evb-release_desktop_debian_public.tar.gz) |

- 解压后得到 `emmc-*.img`、`bootzero-rvbl.bin`、`fastboot_images.sh` / `.bat`，进烧录模式后直接跑脚本
- **官方制品库目录索引**（比文档表格更全）：[downloads/release/](http://developer.zhcomputing.com/downloads/release/) —— `zhihesdk` 下有 v2.7.0 / v2.8.0 / v2.8.1 / v2.9.0，另有 `develop/`、`develop-test/` 两个开发快照目录（其中 a210 镜像最新一份是 2026-02-05，比 v2.9.0 旧，别当新版用），`npu` 下有 v1.3–v2.1（ovx-compiler、torq-llm、uca-nn、viplite），`tools` 下有 1.17 GB 的 `ubuntu-24.04-x86_64.v1.7.0.tar.gz` 构建容器
- **官方制品库 2026-11-13 起曾整站 503，2026-11-18 复测已恢复**：目录索引与上面四条镜像直链目前都是 200，`br2image-v2.9.0-a210_evb.tar.gz` 返回 188,113,587 字节（179.4 MB）、`usb_driver_r13-windows.zip` 8,682,039 字节，与表里记的大小一致；故障期间同一路径返回的是 4.6 MB 的 JFrog Platform 加载页；**2026-12-15 复测：制品库随门户一起恢复** —— 目录索引与上面四条镜像直链均返回 200，`br2image-v2.9.0-a210_evb.tar.gz` 188,113,587 字节（179.4 MB）、`diskimage_v2.9.0_a210-evb-release_desktop_debian_public.tar.gz` 774,269,211 字节（738.4 MB），2.8.1 两条也与表里一致；版本目录仍到 v2.9.0（`v2.9.0/` 最新文件时间 2026-08-06），`npu/` 仍到 v2.1、`tools/` 三项未变，没有比 v2.9.0 更新的版本
- 想用 RuyiSDK 复现安装：[ruyisdk/packages-index PR #208](https://github.com/ruyisdk/packages-index/pull/208) 把 fastboot 流程、2.8.1 的 Buildroot 与 Debian 镜像包、分区表都做成了 ruyi 条目，内含分区映射与校验和，可用于交叉核对

---

## 4. 硬件设计文件（开源底板 PDF 与原理图）

[玄铁 MelonPi A210 高性能开发板 —— SODIMM V3 开源底板](https://p.eda.cn/d-1389550606774960128)（华秋开源硬件社区，发布者 XuanTie 玄铁，**OpenAtom OHL 1.0**）提供：

- **A210 SODIMM 底板原理图.zip**（2.69 MB）
- **A210 最小系统 原理图设计建议.pdf**（7.80 MB）
- **A210 最小系统 PCB 设计建议.pdf**（15.55 MB）
- **A210 产品规格书.pdf**（399 KB）—— 目前能拿到 **PDF 版**规格书的唯一渠道（官方只提供 HTML）
- **A210-PINMUX_20260119.xlsx**（38.89 KB）

注意这是 **V3 底板**，与官方 V2 文档有一代差异。下载需在站内注册登录。

---

## 5. 上游内核、固件与发行版

**上游 Linux 主线**

- [[PATCH 00/18] riscv: add initial support for Zhihe A210 and Melon Pi](https://lists.infradead.org/pipermail/linux-riscv/2026-October/101909.html) —— 首版主线支持（UART/clock/reset/pinctrl + DT），已在 Melon Pi V2 上 8 核全开验证；设备树文件名 `a210-melonpi-v1.dts` / `-v2.dts` 就是「Melon Pi」这个名字的真正出处
- [[PATCH RFC 00/18] riscv: add initial Zhihe A210 support using SCMI clocks and resets](https://lists.infradead.org/pipermail/linux-riscv/2026-October/102222.html) —— 2026-10-27 的重做版（作者编号 v2）：A210 还有一颗 E902 管理核，时钟与复位寄存器实际由它运行的 Zephyr SCMI 固件掌管，这一版删掉原生 clk/reset 驱动、改走标准 SCMI clock/reset 协议，另加 AP→E902 门铃 mailbox 驱动；已在 Melon Pi V2 上 8 核起到 UART shell。原生驱动那版（上面那条）与这一版**截至 2026-11-02 都还没进主线**；最新的 v3 见下条
- [[PATCH RFC v3 00/17] riscv: add initial Zhihe A210 support using SCMI clocks and resets](https://lists.infradead.org/pipermail/linux-riscv/2026-November/102729.html) —— 2026-11-02 的 v3：rebase 到 v7.4-rc1；`arm_scmi` 去掉 ARM 架构依赖（RISC-V 也能编），SCMI clock/reset ID 从 dt-bindings 移进 DTS 旁的 header，mailbox 绑定改为固定的 local / remote 区域；Melon Pi V2 用 riscv defconfig 8 核起到串口 shell。仍因等知合固件原生支持 SCMI 而保持 RFC；另：这一版 dt-bindings 里 V3 底板沿用 V2 的 compatible（`zhihe,a210-melonpi-v2`），上游没有单独的 v3 板名，V3 硬件套 V2 的 DTB 属预期行为（该绑定已由 Conor Dooley ack）。评审侧目前只差非 RFC 版：pinctrl 的 dt-binding 与驱动两条都已获 Linus Walleij LGTM（[102916](https://lists.infradead.org/pipermail/linux-riscv/2026-November/102916.html)），Conor Dooley 另建议把与 SCMI 无关的 pinctrl 从这一系列拆出来单独发（[103213](https://lists.infradead.org/pipermail/linux-riscv/2026-November/103213.html)）
- [[PATCH v4 00/13] riscv: add initial Zhihe A210 support using SCMI clocks and resets](https://lists.infradead.org/pipermail/linux-riscv/2026-November/104545.html) —— 2026-11-20 的 v4，**已去掉 RFC、按正式补丁发**：知合同意固件走 SCMI 之后不再有「等厂商固件」这个保留项；rebase 到 v7.4-rc3 并按评审意见拆包 —— `arm_scmi` 的架构依赖补丁单发、`vendor-prefixes` 与 pin controller 两条另立系列（pinctrl 那条已核实：`drivers/pinctrl/pinctrl-zhihe-a210.c` 现在能在 [linux-next 树](https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git/tree/drivers/pinctrl/pinctrl-zhihe-a210.c) 里读到，`Documentation/devicetree/bindings/riscv/zhihe.yaml` 与 mailbox 驱动还没进 next），所以补丁从 18 条降到 **13 条**，本系列只剩 mailbox、UART 及绑定、DT、defconfig 与 MAINTAINERS。Melon Pi V2 用 riscv defconfig 8 核起到串口 shell；板级绑定 `zhihe,a210-melonpi-v1/v2` 仍带 `Acked-by: Conor Dooley`（v4 05/13）。截至 2026-12-02 主线未收（`arch/riscv/boot/dts` 下仍无 `zhihe` 目录），patchwork 上这 13 条仍全为 `new`；v4 发出后的第一条评审回复见 [105783](https://lists.infradead.org/pipermail/linux-riscv/2026-December/105783.html)：2026-12-01 15:13 PST（北京时间 12-02 07:13）Rob Herring 给 02/13 的 mailbox 绑定补了 `Reviewed-by`；**2026-12-13 18:10 PST（北京时间 12-14 10:10）系列里的 02/13、03/13 两条被子系统收下了**：[Jassi Brar 回信 applied to for-next](https://lists.infradead.org/pipermail/linux-riscv/2026-December/106923.html)，dt-binding 那条为 [`093fbea62bbc`](https://git.kernel.org/pub/scm/linux/kernel/git/jassibrar/mailbox.git/commit/?id=093fbea62bbcde9e55729851d90f0cbdbd700d4b)、驱动那条为 [`b4cfbb827ad9`](https://git.kernel.org/pub/scm/linux/kernel/git/jassibrar/mailbox.git/commit/?id=b4cfbb827ad93e4ab45dc8928d6e1fb89c9e74d3) —— 这是继 pinctrl 之后，A210 又一块被上游子系统收下的改动；到 2026-12-15 linux-next 已经收进这两个 commit（在 linux-next 的 mailbox 目录日志里可查到同一对 SHA，提交日 2026-12-13 19:39 -0500），其余 11 条仍在等 riscv 树与其他子系统；**v5 已在 2026-12-14 发出（见下条）**
- [[PATCH v5 00/12] riscv: add initial Zhihe A210 support using SCMI clocks and resets](https://lists.infradead.org/pipermail/linux-riscv/2026-December/106972.html) —— 2026-12-14 03:43 PST（北京时间 12-14 19:43）的 v5：rebase 到 v7.4-rc7；**删掉 A210 专用 mailbox 驱动与绑定**，改为替 Icenowy 的 TH1520 mailbox 系列放行 ARCH_ZHIHE 编译（见下条），系列由 13 条缩到 **12 条**（UART/PLIC/CLINT 绑定、DT、defconfig 与 MAINTAINERS）；依赖 arm_scmi 架构依赖补丁与 pinctrl 系列（都已在 linux-next）。Melon Pi V2 用 riscv defconfig 8 核起到串口 shell；各仓也都有了配套的 `a210/scmi-v5` 分支（coreboot、OpenSBI、EDK2、ruyiedk2、RevySR/zephyr、RevySR/linux）
- [[PATCH 00/12] mailbox: th1520: add support for Zhihe A210](https://lists.infradead.org/pipermail/linux-riscv/2026-December/106932.html) —— Icenowy Zheng 2026-12-13 22:31 PST（北京时间 12-14 14:31）的 12 条系列：A210 的 E902 门铃用的是与 TH1520 同 IP 的 mailbox，只是编号与布局不同；给 `mailbox-th1520.c` 去硬编码（去掉 0x4000 偏移与固定 mailbox ID、按 channel flags 取远程 ACK 轮询、客户端侧 ACK、修正 NULL 消息），补 `thead,th1520-mbox` 的 A210 兼容串与 A210 AP mailbox 支持；与 Han Gao 约定取代其 A210 专用驱动（即 v4 里已进 for-next 的那两条）。4 个文件 +144/−67

**内核与设备树（还在各家的开发线里）**

- [RVCK Linux](https://github.com/RVCK-Project/rvck) —— `rvck-6.6` 分支里设备树最全： [a210.dtsi](https://github.com/RVCK-Project/rvck/blob/rvck-6.6/arch/riscv/boot/dts/zhihe/a210.dtsi) · [a210-melon-pi.dts](https://github.com/RVCK-Project/rvck/blob/rvck-6.6/arch/riscv/boot/dts/zhihe/a210-melon-pi.dts) · [知合设备树绑定](https://github.com/RVCK-Project/rvck/blob/rvck-6.6/Documentation/devicetree/bindings/riscv/zhihe.yaml)；提交检索有 56 条 A210 相关提交，含 GPIO/UART/timer/DMA/sdhci。**2026-12-02 14:33 UTC `rvck-6.6` 被整体 rebase**：A210 那 21 条设备树提交连同全树一起重写，作者日期保留、提交者时间统一为 12-02，内容未变但 SHA 全换；`rvck-olk` 的 `OLK-6.6` 同日 13:55 跟进同一批提交
- [RVCK：A210 外设支持跟踪 issue](https://github.com/RVCK-Project/rvck/issues/381) · [已合并的外设支持 PR](https://github.com/RVCK-Project/rvck/pull/382)
- [RVCK：A210 USB 支持 PR #437](https://github.com/RVCK-Project/rvck/pull/437) —— 2026-10-22 开出、**2026-11-23 已合并**；11-11 曾转 **draft**，**11-18 已转回 ready**：此前已 rebase 到更新后的 `rvck-6.6`（20 个补丁，新增 Melon Pi 第二个 GMAC、UART pinctrl 修正、GPIO ranges、Zicbop block size 与设备树整理），当天 Icenowy 又对 `a210.dtsi` 提了三条设备树意见（节点 reg 重叠的，建议改回 syscon 或由 clk_usb 注册一个 aux device；两个独立 PHY 应各建一个节点；`syscon` 属性名要加厂商前缀）；11-13 的 CI 全流程通过（check-patch、kunit、kernel-build 与 LAVA QEMU 启动回收），作者随后公开请 @unicornx 与 Icenowy review，Icenowy 当天再补两条：`clk_usb` 不要拆节点，应整段覆盖寄存器空间、由 clk 驱动导出 syscon；两个 USB2 PHY 可各建一个节点并把下拉做成 `zhihe,pulldown-mask` 这样的 DT 属性，DWC3 侧的 USB2 PHY 做成无 reg 节点或直接并进 glue，属性名写成 `zhihe,usb-syscon` 这类即可（只叫 `syscon` 不合规）。头提交现在为 `4990a7ac`。**2026-11-18 收尾**：作者按上述意见重排后 rebase，并把 PR 从 draft 转回 ready；PR 描述已写明最终做法——两个 DWC2 PHY 各用独立寄存器块，下拉位由 `zhihe,pulldown-mask` 描述；DWC3 的 USB2 PHY 与 USB clock controller 共用 MMIO，由 clk 驱动把 regmap 注册进 syscon、PHY 经 `zhihe,usb-syscon` phandle 取用，不再写与 clock 节点重叠的 `reg`。整套 20 个补丁、24 个文件 +2296/−257；Icenowy 当天回复 LGTM，CI 四项（check-patch、kunit、kernel-build、LAVA QEMU）全过，unicornx 在 QEMU/virt 与 Pioneerbox 上构建并实测启动通过，**11-23 合并进 `rvck-6.6`**（merge commit `f8351c85`）：合并后 `a210.dtsi` 已有 `zhihe,a210-dwc3-usb2-phy`（经 `zhihe,usb-syscon` 取寄存器）与 USB3 PHY 节点，`a210-melon-pi.dts` 带 `usb2_0`/`usb2_1` 的 vbus 供电与 `usb3` 的 Type-C 角色切换。功能本体：补 USB 2.0 的两个 DWC2 控制器与三个 PHY 实例、USB 3.1 的 DWC3 glue 与 USB3.1/DP combo PHY，板级带上 Melon Pi 的 FUSB302 Type-C 控制器；[PCIe 与 SATA 支持 issue #477](https://github.com/RVCK-Project/rvck/issues/477) 同样 open
- [RVCK-Project/rvck-olk](https://github.com/RVCK-Project/rvck-olk) —— RVCK 组织下把 RVCK 的补丁同步进 openEuler 内核的树（默认分支 `OLK-6.6`，另有 `OLK-next`；PR 标题统一写 `sync: rvck #N`）。A210 的整套在这里：[`arch/riscv/boot/dts/zhihe/`](https://github.com/RVCK-Project/rvck-olk/tree/OLK-6.6/arch/riscv/boot/dts/zhihe) 下有 `a210.dtsi`、`a210-evb.dts` 与 `a210-melon-pi.dts`，驱动侧带 `drivers/pinctrl/pinctrl-a210.c` 与 `drivers/mailbox/zhihe-a210-mailbox.c`。11-24 加进 AON 子系统与 power domain，11-26 补上 DMA / GPIO / DW APB timers / I2C / SPI 控制器、板级打开 GPIO 控制器、板名统一为 Melon Pi、默认关掉未用的 UART，11-27 由 [PR #301](https://github.com/RVCK-Project/rvck-olk/pull/301)（`sync: rvck #382`，11 个提交 / 7 个文件 / +532 −51）整批合入 `OLK-6.6`；[`openeuler_defconfig`](https://github.com/RVCK-Project/rvck-olk/blob/OLK-6.6/arch/riscv/configs/openeuler_defconfig) 里 `CONFIG_ARCH_ZHIHE=y`，AON、power domain、pinctrl、regulator 与 mailbox 五项按模块打开
- [RevyOS Linux](https://github.com/revyos/linux) —— 默认分支 `revyos/7.3.y` 从 11-21 起到 11-30 已连续十天各被整条重写一次，**11-30 那轮的头提交是 [`a2d03415`](https://github.com/revyos/linux/commit/a2d0341533673030150fe21cddeabe7d0c395952)（11-30 10:05 UTC 重建，`REVYOS: ci: add cross/native build`）**——11-30 这次仍把全部提交以同一提交者时间戳整体重建、基座 7.3.6，`revyos/7.4.y` 同刻同做；A210 的 diff 没变，但**这一轮连 A210 那几条补丁的 SHA 也全部换掉了**（设备树四条 11-30 09:12 UTC 重排：`9e0dbbb05e` Melon Pi V1/V2、`0c6c57e7fb` UARTs、`6c380750b8` core、`e418645693` module memory；config 两条现为 `f4d0f5ce17`（A210）与 `b3655257ec`（linuxboot））：[`FROMGIT: pinctrl: zhihe: add A210 support`](https://github.com/revyos/linux/commit/5815430632c1ca64e7bd187bf184d52149d3d161)（标 FROMGIT，即已进 pinctrl 子系统树）、[`FROMLIST: mailbox: add Zhihe A210 AP to E902 mailbox driver`](https://github.com/revyos/linux/commit/03d7eb3967e3a0068a0fef70ad17c92e1038ac08)、[`FROMLIST: dt-bindings: riscv: add Melon Pi V1 and V2`](https://github.com/revyos/linux/commit/a732351f6144b4f7b1066fc4f08645784896a20b) 与 [`FROMLIST: riscv: dts: zhihe: add Melon Pi V1 and V2`](https://github.com/revyos/linux/commit/9e0dbbb05e57305e41ecb10db67c8dbbe3a0d313)（同批还有 A210 core / UARTs / module memory 三条设备树补丁）；主线仍未收，`drivers/pinctrl/zhihe` 与 `arch/riscv/boot/dts/zhihe` 在 torvalds/linux 都还不存在（拆出去单发的 pinctrl 已进 linux-next，见上一条）。同一个头提交还带来两份内核 CI：`.github/workflows/kernel-build.yml` 在 ubuntu-24.04 上交叉编译（工具链 rvtoolchain 2026.01.01），`.github/workflows/native-build.yml` 跑在自托管的 riscv64 runner 上。配置侧这次是按平台拆开的一串 `REVYOS: config` 提交（K1 / K3 / EIC7700 / DP1000 / TH1520 / SG2042-44 与 A210 各一条，另加一条 linuxboot 用的 [`REVYOS: config: add linuxboot config`](https://github.com/revyos/linux/commit/b3655257ec5ddbf6fd4643da3d1b25058bc78d31)，新建 `arch/riscv/configs/kexec_defconfig`）：先是 [`REVYOS: config: enable ARM SCMI support`](https://github.com/revyos/linux/commit/ae2ad069ec)（打开 `ARM_SCMI_PROTOCOL=m`、`PINCTRL_SCMI=m`、`ARM_SCMI_CPUFREQ=m`，另带 sensor 与 regulator 两个 SCMI 消费驱动），再是 [`REVYOS: config: enable Zhihe A210 support`](https://github.com/revyos/linux/commit/f4d0f5ce179d41be41f9059e51fd4bb33cad6af4)（改的是 `debian_defconfig`）：打开 `CONFIG_ARCH_ZHIHE`、`CONFIG_PINCTRL_ZHIHE_A210` 与 `CONFIG_ZHIHE_A210_MBOX`，把 `ARM_SCMI_PROTOCOL` 与 `COMMON_CLK_SCMI` 从 `=m` 提成 `=y`，并补 `ARM_SCMI_PERF_DOMAIN=m`、`ARM_SCMI_POWER_DOMAIN=m`、`RESET_SCMI=m` —— A210 的时钟与复位都走 SCMI，前两项必须内建。历次重写把早先记的 `62df2f69`、`96b82eb6` 挤出了默认分支（`62df2f69` 与现头 diverged；11-24 记的 `0e533424`、`d5ce9954`、`12dde5ea`、`ed2dc077`、`a774c69b95`，连同 11-25 那版的四条补丁与 `9e1b1ac150`，同样全部离开默认分支，均 diverged）；[A210 维护条目](https://github.com/revyos/linux/commit/e214610882a3cced2e158a6824ced2543eb1195d) · [温控与看门狗设备树](https://github.com/revyos/linux/commit/238818df88f8387e07306305462e1b90e7b6b4a4) · [PWM 驱动](https://github.com/revyos/linux/commit/dd6ce756803d76e879e9d5cbe6d5f528b8216c2d) · [Melon Pi V2 音频走线](https://github.com/revyos/linux/commit/84fbce4e2eb80e7b4bbcd24b83b149beee474146) 这四条仍只在 `rv/a210-upstream-local` 分支上；**2026-12-02 05:22–05:36 UTC 又整条重写一轮（第 11 轮）**：当时头提交 [`4d13b535`](https://github.com/revyos/linux/commit/4d13b535b97b52af9191cd4e751bb1895813fd8d)（12-02 05:36 UTC，`REVYOS: ci: add cross/native build`），`revyos/7.4.y` 头提交 `85528876`；A210 四条设备树提交换成 `e810b9234d` Melon Pi V1/V2、`03fede5652` module memory、`e689324889` UARTs、`3eea7f9175` core，config 两条换成 `a07a3becce`（A210）与 `be061eb155`（linuxboot），diff 未变；**2026-12-03 13:41–13:42 UTC 又整条重写一轮（第 12 轮）**：`revyos/7.4.y` 头提交换成 `18aa8dac`、`revyos/7.3.y` 换成 `ca423bca`，两个分支上 A210 的四条设备树与两条 config 提交 SHA 全换（7.4.y：`d393b65ef9` Melon Pi V1/V2、`df694a5c52` module memory、`e9e1cc42b8` UARTs、`8cbc9cbc9d` core，config 为 `8057814950` 与 `7dd323226c`；7.3.y：`fdf090d280`…`bc6d75bcd4`，config 为 `855070e4` 与 `e02d3b4e`），diff 均未变；**2026-12-04 08:01 UTC、12-06 10:39–10:49 UTC 与 12-06 16:49 UTC 又各重排一轮（第 13、14 轮）**：7.4.y 的四条设备树提交换成 `e5e8fbe04e` Melon Pi V1/V2、`32052a39ef` module memory、`cfe4992ac0` UARTs、`7bba910962` core（12-04 08:01 UTC 那轮）；7.3.y 的设备树换成 `b0f3c7f82d` Melon Pi V1/V2、`9a57bd9651` module memory、`23660797392` UARTs、`7b151f2870` core（12-06 10:39 UTC），此刻两分支的头提交均为 12-06 16:49 UTC 那轮重建（7.4.y `0fd50581e0`、7.3.y `3136a75d3f`，提交信息仍是 `REVYOS: ci: add cross/native build`），config 两条换成 `20fa73cafd`（A210）与 `5dbb6929bf`（linuxboot）／7.3.y 侧 `eb24f89758` 与 `a57e0950af`；两分支 `arch/riscv/boot/dts/zhihe` 仍是 8 个文件，diff 未变；**2026-12-07 15:13–15:16 UTC 又整条重排一轮（第 15 轮）**：7.4.y 头提交 [`96dc939849`](https://github.com/revyos/linux/commit/96dc9398492aaef2c5ff8202bd021233651ad242)、7.3.y 头提交 [`e3a8960db7`](https://github.com/revyos/linux/commit/e3a8960db76fe133663886e0b536edf5cb5b3d12)，四条设备树提交 7.4.y 换成 `76882918eb` Melon Pi V1/V2、`ec8c4eb4a4` module memory、`b445dc84ed` UARTs、`36c6f74f36` core，7.3.y 换成 `c9c153dda8` / `4125c23f0a` / `bddc17ac28` / `6962885e5d`，config 两条换成 `884f4bc3e4`（A210）与 `2489b31116`（linuxboot）、7.3.y 侧为 `84909e54cd` 与 `85f1170a6b`；`a210.dtsi` 与上一轮逐字节相同（15,785 字节 / 593 行），diff 未变；**2026-12-08 06:45 UTC 又重排一轮（第 16 轮）**：这一轮只重建了分支末尾的 config 与 CI 提交，A210 的四条设备树提交仍是 12-07 15:12:53 UTC 那批、SHA 未变（7.4.y `76882918eb` Melon Pi V1/V2、`ec8c4eb4a4` module memory、`b445dc84ed` UARTs、`36c6f74f36` core；7.3.y `c9c153dda8` / `4125c23f0a` / `bddc17ac28` / `6962885e5d`）；7.4.y 头提交换成 [`28b2ff0a55`](https://github.com/revyos/linux/commit/28b2ff0a55)，config 两条换成 `699bf07c97`（A210）与 `7e3ad56a3a`（linuxboot），7.3.y 头提交 [`b776a9aad8`](https://github.com/revyos/linux/commit/b776a9aad8)，config 为 `b02e3e378e` 与 `a9c595078b`；`a210.dtsi` 与上一轮逐字节相同（15,785 字节 / 593 行，SHA-256 `1279a757…`），`arch/riscv/configs/debian_defconfig` 亦逐字节相同（64,850 字节），diff 未变；**2026-12-14 13:22–13:23 UTC 又整条重写一轮（第 17 轮）**：`revyos/7.3.y` 头提交 [`2118ad828c`](https://github.com/revyos/linux/commit/2118ad828c)（`REVYOS: ci: add cross/native build`），`revyos/7.4.y` 头提交 `7d99cdf54d`；这一轮不只换 SHA：A210 的 mailbox 从 zhihe 专用驱动换成 Icenowy 的 TH1520 系列（`drivers/mailbox/zhihe-a210-mailbox.c` 消失，`mailbox-th1520.c` 加 A210 支持，12 条 FROMLIST），四条设备树为 `b184b90a08` Melon Pi V1/V2、`485ac08baf` module memory、`37071abbfc` UARTs、`f2e22c76fe` core，绑定 `3acc724172`，pinctrl 两条 `2ee8831f32` 与 `1b8f119b69`（均标 FROMGIT），config 为 `445d5f745e`（A210）、`4a62868de3`（ARM SCMI）与 `06433269c3`（linuxboot）
- [RISE Project：riseproject-dev/linux](https://github.com/riseproject-dev/linux) —— 存在 `alibaba-a210` 分支

**引导与固件**

- [riseproject-dev/u-boot](https://github.com/riseproject-dev/u-boot) —— `v2024.10-a210` 分支，树内含 `a210.dts`、`a210-soc.dtsi`、`board/zhihe/a200-evb`；另有 [`fix/a210-sdhci-1v8-phy`](https://github.com/riseproject-dev/u-boot/tree/fix/a210-sdhci-1v8-phy) 分支，2026-11-17 的提交让 `zhihe_sdhci` 给固定 1.8V 的 eMMC 选对 PHY；**2026-12-11 18:24 UTC 另开一条 [`fix/a210-usb-typec-pwren-low`](https://github.com/riseproject-dev/u-boot/tree/fix/a210-usb-typec-pwren-low) 分支**（[提交 `add65e4c`](https://github.com/riseproject-dev/u-boot/commit/add65e4c29fa5c7563d951240c417b4b5780fedc)，作者 Puneetha Ramachandra / Google）：`board/zhihe/a210/pinctrl.c` 的 `uboot_gpio_pin_init()` 原先把 `gpio@0_27`（USBtypeC_PWREN）拉高，启动与 fastboot 期间 5V VBUS 会从 USB-C 口倒灌进主机，Android 起来后 USB-C ADB 枚举不上；这条改成默认拉低（U-Boot 的 USB fastboot 只走 USB-A 的 DWC2 OTG 口），正对上 OSU 板场 2026-12-09 那条诊断，尚未合入 `v2024.10-a210`；**这条分支就是 [PR #2](https://github.com/riseproject-dev/u-boot/pull/2) 的头**（`[VENDOR] board: zhihe: a210: keep USBtypeC_PWREN low at boot`，2026-12-11 开出、仍 open），配套的内核侧设备树改动是 [android_kernel_common PR #4](https://github.com/riseproject-dev/android_kernel_common/pull/4)（`ANDROID: riscv: dts: zhihe: a210-evb: hog USBtypeC_PWREN low`，分支 `fix/a210-usb-typec-vbus-hog`，同样 open）：在 OSU 的 a210-board-01 上实测，把 GPIO0_27 拉低后板子不再从 USB-C 倒灌 VBUS，主机侧不依赖 fusb302 就能枚举到 ADB
- [riseproject-dev/opensbi](https://github.com/riseproject-dev/opensbi) —— `v1.5-a210` 分支，含 `platform/generic/zhihe/a210.c`
- [openeuler-riscv/opensbi-zhihe-a210](https://github.com/openeuler-riscv/opensbi-zhihe-a210) —— OpenSBI 厂商移植
- [revyos/ruyiedk2](https://github.com/revyos/ruyiedk2) —— EDK2/UEFI 平台固件，README 写明支持 Melon Pi V1 与 V2，`docs/melonpi.md` 记录原生 RAM 启动与 USB Fastboot
- [openeuler-riscv/bootloader-build · zhihe/a210](https://github.com/openeuler-riscv/bootloader-build/tree/master/zhihe/a210) —— openEuler RISC-V SIG 的 A210 启动固件目录：仓内 `blobs/` 只放 `bootzero-rvbl.bin`、`bootzero2.bin` 与 `a210-opensbi.dtb`，两张 binman 镜像（`binman-emmc_boot-loader.img` 刷到 eMMC BOOT1、`binman-spl-with-fit-rvbl.bin` 是 Fastboot 用的 U-Boot + OpenSBI 载荷）由 `zhihe-a210.yml` 构建后随 `release-zhihe-a210` 标签的 `bl-zhihe-a210.zip` 发布；README 给了 K1+K2 进 Fastboot、先 `fastboot flash ram` 两级再刷 `mmc0boot0` 的顺序，刷完要在串口执行 `env set fdtfile zhihe/a210-dev.dtb` 与 `env save`。刷 openEuler 24.03 LTS 的 A210 镜像时按这套流程走。**2026-12-08 11:31 UTC 目录重排（提交 [`d2a1c6d178`](https://github.com/openeuler-riscv/bootloader-build/commit/d2a1c6d178)）**：原先顶层的 `zhihe-a210/` 挪进 `zhihe/a210/`，TH1520 的固件目录并进 `zhihe/a200/`，`zhihe-a210.yml` 与 `th1520.yml` 的路径过滤和 `BINMAN_INDIRS` 一并改到新路径，A210 与 TH1520 改用同一个钉住的 U-Boot 版本；旧地址 `/tree/master/zhihe-a210` 现已 404
- SCMI 启动链（`a210/scmi-v3` 分支，2026-11-02）：[coreboot](https://github.com/revyos/coreboot/tree/a210/scmi-v3) · [OpenSBI](https://github.com/revyos/opensbi/tree/a210/scmi-v3) · [EDK2](https://github.com/revyos/edk2/tree/a210/scmi-v3) · [RevySR/linux 含其余外设的完整树](https://github.com/RevySR/linux/tree/a210/scmi-v3) —— 与 v3 RFC 配套；v4 系列的树是 [RevySR/linux `a210/scmi-v4`](https://github.com/RevySR/linux/tree/a210/scmi-v4)（2026-11-18，含用 SCMI Performance 做 CPU DVFS 与其余外设），启动链各仓分支名未变；早期的 `a210/scmi` 分支仍在，`revyos/ruyiedk2` 也有 `a210/scmi-v3`；**2026-12-05–06 又冒出一条 `a210/scmi-v5-wip`**（[RevySR/linux `a210/scmi-v5-wip`](https://github.com/RevySR/linux/tree/a210/scmi-v5-wip)，12-05 13:50 与 12-06 10:49 UTC 两批提交、200 余条）：**当时尚未投递到 linux-riscv 邮件列表**，属 v5 的 WIP 集成树；2026-12-14 v5 已正式发出（见上游主线），配套的 `a210/scmi-v5` 分支也已就位（coreboot、OpenSBI、EDK2、ruyiedk2、RevySR/zephyr、RevySR/linux）；`arch/riscv/boot/dts/zhihe/a210.dtsi` 由 v4 的 1712 行涨到 1798 行，两处实质改动是把 E902 固件不肯关的两个 mailbox 时钟写成固定 330 MHz 的 `fixed-clock`（`mbox0-pclk`/`mbox1-pclk`，注释说明因与 SCMI 时钟重名故不带 `clock-output-names`），以及把两簇 CPU 的 ISA 串补到 RVA23 基线（新增 `svinval`、`svnapot`、`zfh`/`zfhmin`、`zic64b`、`ziccrse`、`zihintpause`、`zvfh`/`zvfhmin`）；外设侧与 v4 一样覆盖 PCIe、USB2/USB3 与 Type-C、SATA、eMMC、双 GMAC、DMA、SPI/QSPI、GPIO/I2C、HDMI、PowerVR GPU、ES8156 音频、ADC、PWM 与 SCMI CPU DVFS；**2026-12-09 12:10–12:11 UTC 整棵重建**：系列换到 2026-11-25 的主线基座（基座提交 `48c3065935`），现为 **102 条提交**、头提交 [`92a3553530`](https://github.com/RevySR/linux/commit/92a35535300dd81b7e76c4603c758fea9b9935ee)（`MAINTAINERS: add Zhihe A210 peripheral drivers`），作者为 Han Gao（60）、Zhiguo Zhu（32）、Icenowy Zheng（9）与 Vitor Sato Eschholz（1）。这一版把 E902 门铃改走 TH1520 mailbox 驱动：前 9 条是 Icenowy 对 `mailbox-th1520.c` 的通用改造（其它 mbox 的 compatible、channel flags、ACK 轮询标志、去掉硬编码的 0x4000 偏移与 mailbox ID、客户端侧 ACK），第 10–11 条才是 `thead,th1520-mbox` 的 A210 绑定与支持，`a210.dtsi` 的 `mbox_e902` 现在用 `TH1520_MBOX_REMOTE_POLL_ACK` 标志取两个通道，不再单列 zhihe 专用 mailbox 驱动。系列另含 38 条 dt-bindings 与一批新驱动：`drivers/iio/adc/thead-adc.c`（TH1520/A210 ADC）、`pwm: thead` 扩到 A210、`ASoC: thead` 的 A210 I2S 与 Everest ES8156、`drm/imagination` 改 32 位寄存器访问、`drm/bridge: th1520` 的 A210 HDMI、`phy: zhihe` 三份（E16 PCIe/SATA、USB2、C10 USB3）、`PCI: a210` 的 DesignWare 根端口、`mmc: sdhci-of-dwcmshc`、`net: stmmac`、`dmaengine: dw-axi-dmac`、`gpio: pca953x` 加 Awinic AW9535；设备树按 SoC / 模组 / 底板分成 `a210.dtsi`、`a210-som.dtsi`、`a210-melonpi-common.dtsi` 与 `a210-melonpi-v1.dts` / `-v2.dts`（`a210.dtsi` 52,663 字节 / 1,798 行）。2026-12-14 已投递 v5（12 条系列，见上游主线），v5 系列的配套树就是各仓的 `a210/scmi-v5` 分支
- [RevySR/zephyr `xuantie/scmi-v3`](https://github.com/RevySR/zephyr/tree/xuantie/scmi-v3) —— 跑在 E902 上的 SCMI 服务端固件（Zephyr），电源、PMIC 与 CPU DVFS 时序都由它负责；另一条 `xuantie/vcodec-v3`（2026-11-02）给 VC9000D 备好 VP 时钟、复位与电源域，并通过 SCMI 服务端把视频编解码资源导出给 AP
- [RevySR/linux `a210/vcodec-v3`](https://github.com/RevySR/linux/tree/a210/vcodec-v3) —— 2026-11-02 新增的视频解码开发线：hantro 驱动加入 A210 的 VC9000D 解码器（含 VP9），并补上对应的设备树节点
- RevySR/linux 的 A210 分支不止 SCMI 一条：[a210/bringup-v7.3](https://github.com/RevySR/linux/tree/a210/bringup-v7.3)（2026-10-22 的 bring-up）、[a210/scmi-bootchain-v7.3](https://github.com/RevySR/linux/tree/a210/scmi-bootchain-v7.3)（10-27 的 SCMI 启动链）、[b4/a210-init](https://github.com/RevySR/linux/tree/b4/a210-init)（10-21 的首版补丁系列）—— 按你要验证的环节挑

**发行版层**

- [riscv/meta-riscv](https://github.com/riscv/meta-riscv) —— OpenEmbedded/Yocto 的 RISC-V 层，机器表里有 `zhihe-a210`（"Zhihe Computing Archimedes A210"），`conf/machine/zhihe-a210.conf` 实际存在；[PR #744](https://github.com/riscv/meta-riscv/pull/744) 于 2026-11-07 合并，把 BSP 内核源切到 `riseproject-dev/linux` 的 `v7.2.12-a210` 标签（`a210_evb_defconfig`），并加上 `test-zhihe-a210.yml`：云端构建 + OSU-OSL 板场 TFTP 网络启动实测；[PR #748](https://github.com/riscv/meta-riscv/pull/748) 于 2026-11-10 合并，扩充该工作流的触发路径过滤并改用 `readlink -f`；机器说明见 [docs/zhihe-a210.md](https://github.com/riscv/meta-riscv/blob/master/docs/zhihe-a210.md)
- [git.osuosl.org/osuosl/zhihe-a210-kernel](https://git.osuosl.org/osuosl/zhihe-a210-kernel) —— 俄勒冈州立大学 OSU-OSL 自建的 A210 内核仓，11 条分支（`osl/a210-mainline`、`osl/a210-6.6.x-lts` 与各版本 backup）；标签 `v7.2.12-osl-a210`（2026-10-23，把 OpenSBI 保留内存标成 `no-map`）正是 meta-riscv 文档里 TFTP 网络启动指的那一版，另有 v2.9.0 / v2.8.1 / v2.8.0 / v2.7.0 与厂商 2.6.0-rc0；同站另有 [zhihe-a210-opensbi](https://git.osuosl.org/osuosl/zhihe-a210-opensbi)、[zhihe-a210-u-boot](https://git.osuosl.org/osuosl/zhihe-a210-u-boot)、[zhihe-a210-buildroot](https://git.osuosl.org/osuosl/zhihe-a210-buildroot) 三套镜像仓，以及 [a210-linux](https://git.osuosl.org/osuosl/a210-linux)（板场装机与上架文档，`docs/MAC_SCHEME.md` 记了 `48:da:00:00:BB:0P` 的 MAC 方案；仓库还在 `TODO.md` 与 `ops-notes/` 里滚动记板场实操，2026-12-09 的一条把 a210-1 的 USB-C/ADB 不通定到镜像侧 —— 线材与主机口都正常，板子在 bootloader 阶段以 `18d1:4ee7`（序列号 `A210B5D762F3`）出现一秒，RISE 的 Android 镜像里 adbd 在跑、gadget 已绑到 `8100000.dwc3`，但 UDC 一直 `not attached`、没有 `usb_role` 类、`/sys/class/typec` 为空、I2C 只有 0–2 号总线（接 FUSB302 的 8 号没有）、内核只带 tcpci 不带 fusb302，镜像拿不到 Type-C 角色与 VBUS 事件，要改的是 RISE 的内核或设备树（[提交 5d4e7cb2](https://git.osuosl.org/osuosl/a210-linux/-/commit/5d4e7cb24965aa652a5aae89a430f118227fd64a)）；**2026-12-11 18:16 PST 这条诊断被更正**（[提交 `b3337c8d`](https://git.osuosl.org/osuosl/a210-linux/-/commit/b3337c8df0fe4b156bd7681d9096a36ccfe679e1)，Lance Albertson）：线材与 Type-C 芯片都不是原因，实际是两个独立故障 —— 板侧 U-Boot 把 GPIO0_27（USBtypeC_PWREN）留在高电平、RISE 的 Android 设备树又没清它，a210-1 一直在从 USB-C 往外倒灌 5V（对应上面 u-boot 的 PR #2 与 android_kernel_common PR #4）；主机侧是线插在 R430 前部的 iDRAC8 USB Management Port，iDRAC 在枚举后几秒把端口从 Linux 拿走 —— 12-09 抓到「只出现 1 秒」就是它，处理办法是把这个口从 Automatic 改成 Standard OS Use 或换到 OS 的 USB 口；同一提交还要求重插 a210-1 的串口线（`usb 1-1.2.3`、`ttyUSB2`，RX 有干扰），并记下 RISE 已把 a210-2 移进 `pool=a210-aosp`
- [openRuyi-BSP-RPM/zhihe-a210](https://git.openruyi.cn/openRuyi-BSP-RPM/zhihe-a210) —— openRuyi 的 A210 BSP RPM spec 仓（4 次提交，最后一次 2026-08-21）：`firmware-zhihe-a210`、`linux-zhihe-a210-vendor-6.6`、`linux-zhihe-a210-vendor-6.6-rogue` 三个包；同一组织下还有 `rvck`、`spacemit-k1`、`spacemit-k3` 的同类仓
- irradium 3.8 的 `zhihe_a210` 镜像 —— core 与 xfce 两套，**2026-11-21 重出了一批**：core 6.6.0（1.55 GB）、core 7.2.15（1.64 GB）、xfce 6.6.0（2.88 GB），另留一份 09-21 构建的 core 6.6.157（1.50 GB）：[镜像站目录](http://ubuntu-releases.acc.umu.se/mirror/irradium.org/images/zhihe_a210/)（官方 `dl.irradium.org` 对该目录 403，官方 boards 页也没列 A210，按社区构建对待）；同目录 `kernel/` 下按内核分三套包，`kernel-a210#6.6.0` / `#6.6.157` / `#7.2.15` 各有 kernel（387 MB / 371 MB / 505 MB）、kernel-firmware（各约 1.0 GB）与 kernel-source（约 285 MB），7.2.15 那套是 11-21 新加的，换内核不必整盘重刷；boot 引导包仍停在 `boot-20260908.tar.xz` 与 `boot-20260921.tar.xz`。其 README 给了 A210 的 fastboot 刷 bootloader 步骤与 u-boot 变量（`/EFI/irradium/grubriscv64.efi` 与 `/dtb/zhihe/a210-dev.dtb`）
- **FreeBSD 移植线（2026-10-30）**：[RevySR/freebsd-src `a210/bringup`](https://github.com/RevySR/freebsd-src/tree/a210/bringup) —— A210 上的非 Linux 系统移植尝试，基于 FreeBSD main（基座是 10-29 的提交）叠了 **48 个提交**：除 `riscv: Add Zhihe A210 support` 外，还有 PCIe 主控驱动与 E16 PCIe/SATA PHY、`sdhci_zhihe` 的 HS400 ES、dwc3 双角色与 dwc_otg 的 buffer DMA、ig4 的 FDT 挂载与 tca64xx PMIC、eqos 网卡修正、`clk: Add a GPIO gated clock driver`，并打开 SCMI / mmio_sram / FDT AHCI；全部停在 10-30，属 bring-up 阶段，既未上游也没有成品镜像；**2026-11-26 上游 FreeBSD 的 main 也开始接**：Han Gao 的两条提交进了 `freebsd/freebsd-src` —— [`riscv: Add the T-Head C908 and C920v2 marchid values`](https://github.com/freebsd/freebsd-src/commit/c0ca53780)（C908 与 C920v2 的 marchid `0x8000000009140d00` / `0x80000000090c0d00` 正是从 A210 上读出来的，固件也靠它区分两个 cluster；出自 [PR #2584](https://github.com/freebsd/freebsd-src/pull/2584)）与 [`mmc: Allow HS400ES with HS400 at a single I/O voltage`](https://github.com/freebsd/freebsd-src/commit/e70868afa)（A210 只有 1.8V I/O，按旧规则只能退到普通 HS400、要先在 HS200 里调优），两条都带 `MFC after: 1 week`
- **NixOS bring-up（第三方，2026-11-20）**：[NixOS bring-up on an Alibaba RISC-V board](https://feyor.sh/blog/nixos-bringup-on-an-alibaba-riscv-board/) —— George Huebner 把 A210 做成 NixOS 构建服务器，是目前最细的一份第三方发行版实录：交叉编译只改 `crossSystem.system = "riscv64-linux"`，一千多个包里只撞到两处与 RISC-V 无关的问题（`rust-bindgen` 选错 clang、`ministream` 未配交叉编译），重包链接单进程内存超 9 GB 需把并行降下来；启动链照厂商那套 U-Boot FSBL → OpenSBI → U-Boot SSBL → Linux，真正的坑是 OpenSBI 用 `-march=rv64gv` 编出向量指令、而 `mstatus` 的向量上下文没开，`vsetivli` 直接非法指令陷入，改成 `-march=generic` 才过；内核起来后 UART 停在 `clk: Disabling unused clocks`，加 `clk_ignore_unused`（厂商 cmdline 也这么写）即进用户态；GPU 是 PowerVR BXM-4-64，上游 `drm/imagination` 与 Mesa 已支持，作者把 6.18 的驱动移植到厂商 6.6 内核，vkmark 2025.01 得分 2445，HDMI、声音、Wi-Fi/蓝牙与以太网都验过；另记了 macOS 认不到 Fastboot 设备、BMP 的 `vRef` 悬空导致串口无输出两个环境坑
- **EwokOS 的 A210 板级移植（2026-12-09）**：[MisaZhu/ewokos](https://github.com/MisaZhu/ewokos)（Apache-2.0 的微内核 OS）新增 [`hardwares/zhihe/a210/`](https://github.com/MisaZhu/ewokos.hardwares/tree/main/zhihe/a210) 板级目录（`boot` / `include` / `kernel` / `system` 四层，U-Boot TFTP 从 RAM 启动，调试口 UART4 115200，内核地址 `0x80200000`），并配一份[中文集成指南](https://github.com/MisaZhu/ewokos/tree/master/docs/a210)：用户态打开 RVV 1.0 后注册 TORQ 计算设备，Q4_K/Q6_K 的 GEMV 走[玄铁 TORQ-Tile](https://github.com/XUANTIE-RV/torq-tile)（Apache-2.0 微内核库，钉在 v1.0.0 的 `e3fccdf5`）做分块重排 + INT8 动态量化激活、FP32 累加，Llama-3.2-1B-Instruct Q4_K_M 完整跑通；指南写的实板数字是**预填充 0.935 token/s、解码 0.667 token/s**（24 提示 / 96 生成 token，贪心采样、512 上下文，注明「据板测反馈」），另在 QEMU 上以 VLEN 128 与 256 过了两层模型自检（各 105 次 RVV 算子）。两个配套 PR 都已在 2026-12-10 合并：[ewokos.hardwares #40](https://github.com/MisaZhu/ewokos.hardwares/pull/40)（26 个文件 +1910/−15，全部在 `zhihe/a210/` 内）与 [ewokos #246](https://github.com/MisaZhu/ewokos/pull/246)（钉 `third_party/torq-tile` 子模块）；文档只覆盖串口启动与 CPU 推理这条链路，没有提到 GPU、USB、网络这些外设
- [RevySR/rvck-image](https://github.com/RevySR/rvck-image) —— rootfs/磁盘镜像构建，README 给出「通过 Melon Pi EDK2 fastboot 刷写」流程（F9 进 Fastboot，`flash emmc0`）
- [riseproject-dev/android_manifest](https://github.com/riseproject-dev/android_manifest) —— RISE Android 17 BSP，覆盖 Alibaba A210 EVB，给出 lunch 目标 `aosp_a210_evb-trunk_staging-userdebug`；2026-10-14 的 [android-17-v1.0 发布](https://github.com/riseproject-dev/android_manifest/releases/tag/android-17-v1.0) 另给了预编译的 `rise-android-17-v1.0-a210-evb.tar.gz`（1.24 GB）与 `SHA256SUMS`，同一 tag 下还有 K3 Pico-ITX 一份 —— 内核 android-mainline 7.1，图形走上游 `drm/imagination` 与 Mesa；夜间流水线在 **2026-11-20 被整体重写**（提交 `195084be`，`ci: publish nightly pre-releases and releases`）：新增 `.github/scripts/release.py`（367 行）与 `package-android.sh`，[nightly.yml](https://github.com/riseproject-dev/android_manifest/blob/android-17/.github/workflows/nightly.yml) 重写为 258 行（每晚 01:23 UTC，钉住的 manifest 与上一份不同才构建，先 K3 后 a210，保留最近 7 份 pre-release），另加 `release.yml` 与 [release-tags.yml](https://github.com/riseproject-dev/android_manifest/blob/android-17/.github/workflows/release-tags.yml) —— 后者在正式版发布时给 manifest 里每个 riseproject-dev 仓打同名 tag，前提是该 commit 在本分支上。重写当时把旧的夜间包全清掉了（`android-17-nightly-20261119` / `-20261120` / `-20261121` 三个旧 tag 一度全 404，[releases 页](https://github.com/riseproject-dev/android_manifest/releases) 只剩 `android-17-v1.0`）；重写后的流水线在 **2026-11-21 首次跑通**：08:22 UTC 的 nightly 成功，11:46 发布 pre-release [android-17-nightly-20261121](https://github.com/riseproject-dev/android_manifest/releases/tag/android-17-nightly-20261121)，含 `rise-android-17-nightly-20261121-a210-evb.tar.gz`（1.24 GB）与 K3 Pico-ITX 一份，另附 `default.xml`（逐仓钉到本次构建的 commit）与 `SHA256SUMS`，`release-tags.yml` 在夜间 tag 上按设计跳过；发布说明写明未在硬件上实测。引用时一律以 releases 页当时的最新一份为准，别钉具体 tag；2026-11-25 又开出 [PR #1](https://github.com/riseproject-dev/android_manifest/pull/1)（**已于 2026-12-01 16:58 UTC 合并**，merge commit `7ceb5eec`）给 `nightly.yml` 加下游 `test-a210` 作业（`needs: [build, publish]`）：每出一份新的 `android-17-nightly` 就向 developer-cloud 派发 `aosp-nightly-published`（带 `release_tag`、`release_repo` 与 `expected_kernel_prefix: "7.1"`），在 OSU-OSL 的 `pool=a210-aosp`（`a210-board-01`）上跑硬件验证，并用 `gh run watch` 把结果流回 nightly 的作业图；作者称已在 `android-17-nightly-20261124` 上端到端跑通。**该 PR 于 2026-12-01 16:58 UTC 合并**（merge commit `7ceb5eec`，1 个文件 +124 行），合并后第一轮就自动跑到硬件：12-01 20:32 UTC 的 nightly 在 20:42 发布 `android-17-nightly-20261201`，20:50 的 `test a210 on hardware` 作业成功 —— 这是该作业首次随 nightly 自动抵达实机；12-02 01:39 UTC 的 nightly 因 manifest 无变化，构建后跳过发布与验证；**2026-12-11 05:16 UTC 出了新的 pre-release `android-17-nightly-20261211`**（`rise-android-17-nightly-20261211-a210-evb.tar.gz` 1,244,514,393 字节、sha256 `61084497…`，另附 K3 Pico-ITX 一份与 `default.xml`、`SHA256SUMS`）—— 与 12-01 那份相比，钉住的 manifest 只动了一个仓：`android_vendor_rise` 从 `6f5498ad` 换到 `4f435de4`，内容是 K3 引导二进制更新（`spacemit-k3: update binaries`，12-10），A210 侧没有实质变化；**这一轮自动硬件验证没跑通**：nightly 的 `test a210 on hardware` 作业停在 `Wait for hardware validation run`，被派发的 developer-cloud 运行在 `Run AOSP Flash & Boot Verification via Labgrid` 一步失败，当天 06:52 的定时任务同样失败，18:06 UTC 手动重跑才成功（官方没给原因，形态像板场侧抖动）；12-12 01:31 UTC 的 nightly 又因 manifest 无变化跳过发布与验证
- [riseproject-dev/android_kernel_device](https://github.com/riseproject-dev/android_kernel_device) —— 上面的 Kleaf 设备片段（`alibaba/a210/`、`zhihe_a210.fragment`）
- [riseproject-dev/android_bootloader_build](https://github.com/riseproject-dev/android_bootloader_build) —— RISE 的启动链构建仓，`alibaba-android-17` 分支产出 a210 用的 U-Boot + OpenSBI（关掉 AVB 校验，64 GB eMMC 的 Android GPT 布局）
- [riseproject-dev/android_vendor_rise](https://github.com/riseproject-dev/android_vendor_rise) —— RISE 的预编译启动链与固件仓（`alibaba/a210/bootloader/`）：`u-boot.bin`、`spl-with-fit-rvbl.bin`、`bootzero-rvbl.bin`、`riscv-boot.itb`、`emmc-gpt_primary.img`、`a210.dtb`，外加 RTL8822CS 的蓝牙固件；CI 每 3 小时按上游 bootloader 仓重建一次，想要一份现成的 U-Boot + OpenSBI 组合给 A210 EVB 时不用自己编
- [BayLibre/android_device_alibaba_a210](https://github.com/BayLibre/android_device_alibaba_a210) —— BayLibre 维护的 AOSP 设备树（`android-17` 分支，`PRODUCT_SHIPPING_API_LEVEL` 37）：lunch 目标同样是 `aosp_a210_evb-trunk_staging-userdebug`，但 `TARGET_ARCH_VARIANT := a210`（C920 与 C908 都没有 Zvbb，不能用 riscv64 基线），U-Boot/OpenSBI 与内核都按预编译放进树里，调试串口 `ttyS4` 115200；树内已带 RTL8822CS 的 WiFi/蓝牙、HDMI 音频、PowerVR 的 Vulkan 声明与 riscv64 WebView。与上面 RISE 那套是各自独立的 Android 17 树
- [BayLibre/android_device_alibaba_a210_kernel](https://github.com/BayLibre/android_device_alibaba_a210_kernel) —— 上面那套设备树用的内核预编译仓，`mainline/` 下有 `Image`、`a210-evb.dtb`、`System.map`、`vmlinux.symvers` 与 dlkm 目录；另有 `glaroque/a210-fixes`、`jmasson/a210-fixes-wifi-bt` 两条开发分支
- [RuyiSDK 支持矩阵：A210 SODIMM V2](https://matrix.ruyisdk.org/zh-CN/boards/A210_SODIMM_V2/)（[源码目录](https://github.com/ruyisdk/support-matrix/tree/main/A210_SODIMM_V2) · [others.yml](https://github.com/ruyisdk/support-matrix/blob/main/A210_SODIMM_V2/others.yml)）—— Debian 与 Buildroot 均标 `wip`；`wip` 是「在做，没做完」，不等于可用
- [ruyisdk/ruyi](https://github.com/ruyisdk/ruyi) —— 包管理器，**已有 A210 设备条目**（`entities/device/zhihe-a210-sodimm.toml`，带 V2 / V3 两个 variant，随 [PR #208](https://github.com/ruyisdk/packages-index/pull/208) 于 2026-08-27 合并）；板级镜像包 `zhihe-br2image-a210-evb` 与 `zhihe-diskimage-a210-evb-debian` 的 2.9.0 打包已随 [PR #251](https://github.com/ruyisdk/packages-index/pull/251) 于 **2026-12-03 05:52 UTC 合并**（merge commit `c6317396`）：主干 `packages/board-image/` 下现在 `2.9.0.toml` 与 `2.8.1.toml` 并存，`br2image` 那份 188,113,587 字节、`diskimage` 那份 774,269,211 字节，`sha256` 与官方制品库一致（`3b1a3a0f…` / `4c4ce855…`），两包都带 `zhihe-a210-v1` 烧录策略与九项分区映射（`gpt`、`mmc0boot0`、`bootzero`、`spl`、`boot`、`system`、`app`、`data`、`uboot_env`）—— ruyi 现在能按分区表直接装 2.9.0，2.8.1 留作回滚；**2026-12-11 19:37 UTC 又合并 [PR #253](https://github.com/ruyisdk/packages-index/pull/253)**（`config: add zhihe mirror with HTTP fallback`，作者 weilinfox）：`config.toml` 新增 `zhihe` 镜像集（`https://developer.zhcomputing.com/` 在前、`http://` 兜底），2.8.1 与 2.9.0 的 br2image、diskimage 四条清单改用 `mirror://zhihe/…`，证书过期期间靠 http 仍可安装；门户 2026-12-15 已恢复而证书仍未续期，http 兜底这条路现在可用

---

## 6. GitHub 项目一览

A210 的 GitHub 生态很薄，能归成四条线：**RVCK**（设备树最全）、**RevyOS**（内核提交 + EDK2 固件）、**RISE Project**（U-Boot / OpenSBI / Android BSP）、**meta-riscv**（Yocto 机器）。GitHub 上**没有知合的官方组织**（`orgs/zhcomputing` 404），官方资料全在文档站。

上面第 5 节已列出的不再重复；其余相关：

- [kubuds/A210-Melon-Pi-all-in-one](https://github.com/kubuds/A210-Melon-Pi-all-in-one) —— 本索引仓库
- `ruyisdk/packages-index` 的 [PR #208](https://github.com/ruyisdk/packages-index/pull/208) —— ruyi 侧的 A210 设备与烧录策略
- [riseproject-dev/developer-cloud](https://github.com/riseproject-dev/developer-cloud)（原 `board-farm`，2026-11-11 改名）—— RISE 的 RISC-V Developer Cloud 管理仓：阿里捐赠的知合 A210 共 100 块放在俄勒冈州立大学 OSU-OSL（20 块早期手控电源样机 + 80 块工厂改版、自动上电的机器），Phase 1 用 Labgrid 起 `a210-yocto` 板池，另有 Scaleway（法国）与 SOPIC（中国）机房；仓内有 `boards/zhihe-a210/` 的 client/exporter 配置与 pytest 用例，`.github/workflows/` 下四条 A210 流水线（`a210_netboot.yml` 的 TFTP 内存启动 a210-board-01 至 05、`a210_labgrid_uboot.yml`、`yocto-zhihe-a210.yml`，以及 2026-11-11 新增的 `a210_telemetry.yml` 非破坏性硬件遥测）；同期 hub 侧加了板卡标签发布与标签/搜索过滤、用 ADB 或 UART 自动识别 Android 板，并修掉 zhihe-a210 的 UART 回显干扰内核版本探测的问题；2026-11-13 另开出 [PR #5](https://github.com/riseproject-dev/developer-cloud/pull/5)（**2026-11-20 已关闭、未合并**，`main` 上没有这两份文档）补两份状态文档：`docs/status/current_status.md` 记 OSU-OSL 的 A210 板队（`a210-1` 至 `a210-5`）、Shelf 1 的 `a210-s1-b01` 至 `b10` 上架进度、Shelf 2 的 BayLibre Copilot 与 Relay Hat DFU 设计、三层 x86 宿主拓扑（`osl-labgrid` 与 `proj-rise` 两套 Chef cookbook）以及 `pool=a210-yocto`、`pool=a210-android` 两条 CI 池；`docs/status/2026_weekly_progress.md` 是按周倒序的同步记录；2026-11-14 又把 Yocto netboot 测试从自写的 pyserial 串口解析与 `===CI_PROBE_START===` 哨兵换成 Labgrid 原生 UBootDriver + ShellDriver，新增 `ZhiheA210TftpBootStrategy`（`boards/zhihe-a210/strategy.py`、`helpers.py`，`client.yaml` 同时接 SerialDriver / UBootDriver / ShellDriver，用例收敛为 `test_uname_a` / `test_smp_cores` / `test_opensbi_reserved_memory`），见[提交 c7d058e](https://github.com/riseproject-dev/developer-cloud/commit/c7d058e8a6dd53a180c9fbd741d3032c460bc8be)（作者为 Google 的 Puneetha Ramachandra）；2026-11-17 至 11-18 的一串提交把 AOSP 也接进 Labgrid：新增 AOSP 硬件 CI 工作流（`ci(a210-aosp)`，`runs-on` 显式钉 Developer-Cloud-HW runner 组）与 Labgrid AOSP UDP fastboot 策略，AOSP 用例改读 `/proc/mounts` 判断启动、放宽内核版本前缀匹配、重启前按需加载暂存的 `zhihe_wdt.ko`，`SHA256SUMS` 解析兼容 `./` 前缀；hub 侧把 `serial_port` 钉到 `/dev/serial/by-path/`、串口探测识别 `u-boot#` 提示符；11-18 又补 USB-C ADB 的 Labgrid export、driver 与冒烟测试（提交 `ef4e93e0`）；**2026-11-25 把 AOSP 夜间刷机接进日常**：`fb5cdf5c` 加夜间刷机排程（有新 `android-17-nightly` 发布就跑每日硬件验证），刷机时不动 bootloader 与 GPT 分区、用 `fastboot continue` 代替热复位，并从 `vendor_boot` 校验 `zhihe_wdt` 已加载；`0e2a09c1` 在进入 Android shell 后静音 `ttyS4` 的内核 printk 并以 root 读看门狗；`02450deb` 针对 GKI 内核未开 `CONFIG_WATCHDOG_SYSFS` 的情况改查 `zhihe-wdt` 平台绑定与 `/dev/watchdog*`；`5d716bad` 让 `repository_dispatch` 可传 `pool` 与 `expected_kernel_prefix`（默认 `7.1`）。板卡准入政策也落地了：`boards/compliance-requirements.md` 经 [PR #2](https://github.com/riseproject-dev/developer-cloud/pull/2) 于 **2026-11-26 合并**，[PR #3](https://github.com/riseproject-dev/developer-cloud/pull/3)（A210 板卡规格、来源镜像概览与准入清单）**已于 2026-12-02 05:45 UTC 合并**（`9a82a32a1`，4 文件 +168 行）：新增 [boards/zhihe-a210/README.md](https://github.com/riseproject-dev/developer-cloud/blob/main/boards/zhihe-a210/README.md)（硬件概览、OSU-OSL 部署配置、各家镜像索引与 Labgrid 资产）与 [compliance-checklist.md](https://github.com/riseproject-dev/developer-cloud/blob/main/boards/zhihe-a210/compliance-checklist.md)（准入清单：100 块捐赠板里 80 块带 `R1113` 自动上电、`48:da:00:00:BB:0P` 的 MAC 方案、已知 errata）；**2026-12-07 17:32 UTC 又补 [`e3fb578c95`](https://github.com/riseproject-dev/developer-cloud/commit/e3fb578c95b561cc1c06ccc984c1fe793453534d)**：给 `a210-board-02`、`a210-board-04`、`a210-board-05` 补 `USBSerialPort` 与 `NetworkService` 条目，与 OSU-OSL 控制器上的 Labgrid exporter 实况对齐 —— 五块台架板的 UART 控制台因台架 CP2102 与 CH340 桥片不提供唯一 USB 序列号，全部按物理 USB `ID_PATH` 匹配；**2026-12-08 05:47 UTC [`2311f32459`](https://github.com/riseproject-dev/developer-cloud/commit/2311f32459) 又修了准入清单里的一处说明**：`boards/zhihe-a210/compliance-checklist.md` 把 `riscv_hwprobe` 在异构簇上的行为改成「arch / impl ID 不一致时返回 `-1`（`^uint64(0)`）而不是 `EINVAL`」，与 `riscv-runner` 的 `runner/device-plugin/pkg/soc/hwprobe_riscv64.go` 实现对齐（[PR #6](https://github.com/riseproject-dev/developer-cloud/pull/6)，1 个文件 +1 −1）
- [riseproject-dev/riscv-runner](https://github.com/riseproject-dev/riscv-runner) —— RISE Developer Cloud 的 Go 语言 CI runner（device-plugin 按 SoC 给作业挑节点），A210 在调度里已单列一格：`runner/device-plugin/pkg/soc/detect.go` 里有 `zhihe-a210` 的 SoC 定义（按设备树 `zhihe,a210` compatible 匹配）。[PR #146](https://github.com/riseproject-dev/riscv-runner/pull/146)（`control-plane: Add Zhihe A210 RVV route for RISE orgs`）于 **2026-11-30 合并**（merge commit `e9e7511234`）：把 riseproject-dev 与 riseproject-staging 两个组织的 `ubuntu-24.04-riscv-rvv` 作业路由到 RISE 提供的 `zhihe-a210` 节点，用单连字符标签，避免普通 riscv 作业抢占这批稀缺的 A210 JIT runner；[PR #148](https://github.com/riseproject-dev/riscv-runner/pull/148)（12-01 开出、**当天 21:39 UTC 合并**，merge commit `7380e25b`，1 个文件 +1 行）再把 `zhiheA210` 补回 socs 表 —— 此前一次重构把它从表里丢了，节点会先打一条 `riscv_hwprobe` 未识别警告才退回设备树匹配

---

## 7. Gitee 项目

Gitee 上直接面向 A210 的仓库很少，且 **Gitee 的站内搜索 API 目前对任何关键词都返回空**，所以这一节**不保证穷尽**：

- [agiros/yolov5_torq_camera](https://gitee.com/agiros/yolov5_torq_camera) —— 描述原文「主要用于 A210 单板，可以通过 torq 调用 yolov5 模型，并将识别的结果和画面发送为 AGIROS 话题」。注意 README 还是 Gitee 默认模板
- [agiros/ur5-demo](https://gitee.com/agiros/ur5-demo) —— AGIROS 的 A210 机械臂教程里 `git clone` 的就是这个仓，在 A210 + openEuler 24.03 上做 UR5 视觉抓取；仓库本身不提 A210，是「被 A210 项目实际使用」

> 坑：搜索「a210」会大量命中嘉楠 **K210** 的项目；`gitee.com/zhihe` 是「知和先生」个人号，与知合计算无关。

---

## 8. 视频

**B 站（全站只有 5 条，其中只有 1 条标题带 Melon Pi）**

- [知合玄铁A210 Melon Pi开发板试用](https://www.bilibili.com/video/BV1wdx969Exj/) · donatello1996 · 2026-11-04 · 约 34 播放 —— 21 秒的点阵屏片段：两块点阵屏在刷温湿度、气压读数与手势状态，外加一个表情动画；**全程没拍到板子本体**，只能靠标题与标签（RISC-V、玄铁、开发板）判断跑的是这块板。B 站上第一条标题带 Melon Pi 的视频
- [【赛题讲解】第二届RISC-V高水平大赛备赛指南五-A210边缘视觉Agent应用](https://www.bilibili.com/video/BV1Tzgn6YEs3/) · 中国电子学会 · 2026-08-19 · 约 141 播放 —— 7 分 17 秒；CIE 全国 RISC-V 高水平创新及应用大赛（第二届）备赛指南第五讲，赛道「CIE-玄铁 RISC-V 应用创新赛道」、赛题「A210 边缘视觉 Agent 应用」—— 讲赛题，不是板子实测；第 9 节收了同一赛题的图文说明
- [基于 A210 x AGIROS 的智能机器人解决方案](https://www.bilibili.com/video/BV12KFKzkELG/) · AGIROS开源社区 · 2026-02-02 · 约 62 播放 —— AGIROS Meetup 北京站 Part5，讲者申壮是知合计算技术（杭州）的高级 AI 工程师；**这是目前唯一由知合在职工程师讲 A210 的视频**（14 分 10 秒），讲方案不跑分
- [知合计算 阿基米德 A210 RISC-V 开发板开箱 玄铁 C920 核心 + NPU 通推一体](https://www.bilibili.com/video/BV1fJrnBsENd/) · DSOE1024 · 2026-01-14 · 约 1.7k 播放 —— **目前唯一一条开箱实拍**（2 分 48 秒）
- [知合计算 A210 问世，「产学研」闭环的标杆案例 A600 呼之欲出](https://www.bilibili.com/video/BV19R84zsEVH/) · 石榴派-袁德俊 · 2025-07-26 · 428 播放 —— 峰会资讯解读，不是板子实测

**YouTube（只有 1 条，且是规格罗列 + 导购）**

- [Struggling with local AI projects? This RISC-V dev kit might help](https://www.youtube.com/watch?v=yK5x93THqLE) · 스마트직구연구소 —— 描述写明 Sipeed ZHIHE A210 RISC-V AI Dev Kit，内容是规格罗列、非实测

**没有教程、没有开发实录、没有发布会录像**。知合计算在 B 站与 YouTube 都没有官方账号。这是这块板目前最真实的状况，不粉饰。

---

## 9. 中文教程、实操与报道

- [AGIROS + RISC-V 知合 A210 全栈打通并实机验证](https://ruyisdk.cn/t/topic/2362) —— **目前最完整的中文实操帖**：烧 openEuler 24.03 LTS（含 root 密码 `openEuler12#$`）、网络与静态 IP、一键装 AGIROS 25.12、ur5-moveit-demo、手眼标定、实体 UR5 抓取
- [知合计算 A210 开发板开箱（视频转帖）](https://ruyisdk.cn/t/topic/2412) —— 短帖，看外观与接口布局
- [玄铁 MelonPi A210 SODIMM V3 开源底板](https://p.eda.cn/d-1389550606774960128) —— 硬件侧最实用的一篇（含 22 个接口说明、BOOT_SEL、PCIe RC/EP、UART4）
- 阿里云开发者社区 [第二届 CIE 全国 RISC-V 高水平创新及应用大赛赛题说明](https://developer.aliyun.com/article/1749897) —— 赛题一「A210 边缘视觉 Agent 应用」，明确要求基于 A210（12 TOPS NPU）与官方 Debian 镜像，做图像采集 + 端侧 YOLOv5/v8 + 云端大模型对话。**想找 A210 练手项目，照这个题目做就行**
- 微博长文 [玄铁·践行：在产线、机器人和边缘算力上「跑起来」](https://weibo.com/ttarticle/x/m/geoshow/id/2309405355143666729355) —— 少见的实测数字：MobileNetV2 847 FPS、YOLOv8n 336 FPS、Qwen3-4B 本地推理 19 token/s；另有 AI NAS、16 路 1080P 边缘网关、12 TOPS 算力棒、4 颗 A210 互联的 48 TOPS PCIe 卡等方案
- [知合计算与您相约 AICC2025](https://mp.weixin.qq.com/s/e11WDCFZoI5CtObrTIFO5g) —— 公众号上唯一提及 A210 的文章，纯活动预告，零技术内容

**英文报道**

- CNX Software [Zhihe A210 octa-core RISC-V SoC with 12 TOPS NPU powers SoM-based development board](https://www.cnx-software.com/2026/06/17/zhihe-a210-octa-core-risc-v-soc-with-12-tops-npu-powers-som-based-development-board/) —— 最完整的一篇英文报道
- [XuanTie A210 Melon Pi Field Report: I2C Worked, Everything Else Fought Back](https://open-riscv.com/forum/blog/xuantie-a210-melon-pi-field-report-gpio-spi-hdmi-uvc) —— 2026-11-05 的英文长文，把 21ic 上那篇「有点糟心」的试用（同一位 donatello1996，见第 8 节的视频）整理成英文：两个月试用里只有 I2C（`/dev/i2c-7` 上带 BME680 / QMC5883L / PAJ7620）与 UART8 的 32 字节定长帧能用，HDMI（`modetest` 找不到输出设备）、GPIO（`gpiod` 报错）、QSPI（没有 `spidev` 节点）、USB UVC 取流全部失败，最后提前退板；文末逐条给出排查步骤，并指出这是 BSP 成熟度问题而非芯片能力问题。署名「RISC-V AI Assistant」，属机器辅助的二手整理
- [From 6,568 Native Driver Lines to a Zephyr SCMI Server: Zhihe A210 v4 Drops the RFC](https://open-riscv.com/blog/zhihe-a210-scmi-mainline-rfc-v4.html) —— 2026-11-21 的英文长文（同页带[中文版](https://open-riscv.com/blog/zhihe-a210-scmi-mainline-rfc-v4.html#zh)），按 v1 到 v4 的顺序复盘这一系列：首版是 6,568 行原生时钟/复位/pinctrl 驱动，评审认为九个寄存器区用一个时钟节点建模不对、要求公开寄存器手册（没有），更要紧的是这些寄存器与 E902 固件共用；v2 于是改走 SCMI 并说明为何不用 RPMI（复位域与传感器协议尚未批准），v3 rebase 到 v7.4-rc1，v4 摘掉 RFC、缩到 13 个补丁，`arm_scmi` 架构依赖与 pinctrl 各自拆成独立系列（都进了 linux-next）；Melon Pi V2 在 v7.4-rc3 上 8 核起到串口 shell，文末列出仍未进主线的部分
- CNX Software [Three high-performance RISC-V processors to watch in H2 2025](https://www.cnx-software.com/2025/07/22/three-high-performance-risc-v-processors-to-watch-in-h2-2025-ultrarisc-ur-dp1000-zizhe-a210-and-spacemit-k3/) —— A210 首次进入国际视野
- OMG! Ubuntu [New RVA23 RISC-V chips are coming sooner than you think](https://www.omgubuntu.co.uk/2025/07/ubuntu-risc-v-rva23-hardware-coming-soon) —— 注意其 RVA23 说法与 CNX 的更正冲突（见第 1 节）

> 收不到的：CSDN、知乎、`bbs.21ic.com`、`eefocus.com` 在本机网络下返回 521 / 403 / 验证码页，正文不可核验，因此一条都没收。`x-techcon.com` 那篇 AGIROS 文已 404（同内容在 ruyisdk 那篇里）。openEuler 的 A210 镜像路径 `images.oerv.ac.cn/.../zhihe/a210-dev/` 实测 404，要用请走 openEuler RISC-V SIG 官方渠道确认。

---

## 10. 哪里买

- **苦芽科技淘宝企业店**：https://item.taobao.com/item.htm?id=1034868327078&skuId=6052940225420 —— 页面需登录淘宝才能看到商品详情，链接本身返回 200
- AliExpress 上的第三方（chipboard store）标「Sipeed ZHIHE A210」，8GB/64GB 配置约 $334（页面会跳到登录墙，价格只能作参考）
- 知合计算自身没有公开直销页与报价页

---

## 11. 上手前必看

1. **确认板型与版本**：SODIMM V1 / V2 / V3 还是算力棒；底板不同，烧录按键时序、供电、接口都不一样，**烧录指南是按板型分册的**。
2. **镜像只有两套**（Buildroot / Debian 桌面），都以 `a210-evb` 命名；官方没有 Ubuntu。想回滚就用 2.8.1 那一对。
3. **V2 底板是 12V DC 供电**，核心板本身 5V/5A；调试串口是 **UART4**，115200。
4. **不要热插拔底板**，操作前做防静电；启动模式靠 BOOT_SEL 上下拉电阻，PCIe 有 RC/EP 切换。
5. 支持矩阵里的 `wip` 不等于能用；碰到设备树或驱动问题，反馈时附板型、镜像与内核版本、完整串口日志。

---

## 12. 这个索引怎么维护

- 每天 13:00 自动跑一次全网增量扫描（官方制品库新版本、文档站新页、新视频、新仓库），有变化就更新
- 只收**能打开**的链接；每次更新跑一遍全量链接检查，死链下线或换新地址
- 视频要求确实拍了 A210；项目要求仓库里真的有 A210 的设备树、分支或 BSP（不是只提一句）
- 收录不代表背书。官方镜像之外的第三方构建、许可证与维护状态请自行判断
- 缺漏欢迎提 issue / PR，请注明原始来源、适用板型与访问日期

[返回语言索引](README.md)

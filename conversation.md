# Linux 驱动开发学习路线 · 对话记录

2026-12-23

> **后续调整（2026-12-23）**　我们把第 1–2 周的主线改为 [Linux Kernel Labs 字符设备实验](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html)，原计划的 `/dev/xpipe` 改为选做。
>
> 第 1 周完成练习 0–6。第 2 周完成练习 7 和三道额外练习，补上 `poll` 和双进程测试，最后脱离骨架独立写一个字符设备驱动。第 3 周起照原计划学习 USB 驱动。具体任务和验收标准见 [tasks.md](./tasks.md)。
>
> 下文保留原始对话。

## 用户

你好，我打算学习 linux驱动开发。我的基础是：刚刚非常细致地做完 MIT6.S081 xv6 所有实验。我不喜欢视频，看得太慢。你帮我找找适合我的 pdf 电子书或者博客网页，最好是有附带 github 源码的。我希望我学完后能够独立开发一个 USB驱动 和 一个摄像头驱动。

请实际打开并核对推荐的资料和源码链接。每个阶段只选 1–2 份主资料，说明该读哪些章节、配套 GitHub 仓库在哪里、示例面向哪个内核版本，以及哪些内容需要对照当前 Linux 内核文档。给出每个阶段的动手项目和验收标准。请区分 USB 设备驱动、USB UVC 摄像头和板载 MIPI CSI‑2 传感器，并说明如果我只想买1-3块设备来练手，选哪类硬件能覆盖哪些目标。

## 助手

<details>
<summary>展开查看资料核对和手册编写过程中的进度消息</summary>

我会把学习路线分成 Linux 驱动基础、USB 设备、UVC 摄像头和 MIPI CSI‑2 传感器四部分，逐一打开资料和源码，核对内核版本，再按能完成的实验来选硬件。

我核对到两个会影响开工的细节。Bootlin 讲义刚更新过，但实验手册第 7 页仍指定 Linux 6.7.y。你当前用的是 WSL2 6.18.40.1，默认的模块构建目录也不存在。我会把教材版本、源码版本和实际编译环境分开写清楚。

我已解压 USB‑IF 的 UVC 1.1 和 1.5 规范包，核对了两版中描述符、协商和组帧的章节。硬件方面也发现一个容易买错的地方，树莓派官方说 2026 年 11 月起生产的 Camera Module 2 改用了 IMX355。想跟着 IMX219 源码做实验，需要确认芯片型号。

两件设备就能完成两个独立的真机项目，Pico 做普通 USB 回环，UVC 摄像头做视频采集。要把板载传感器也算进去，我核对了另一套三件组合。Pi 4B 可以先通过 USB‑C 给电脑做回环外设，再接 IMX219 做相机主机。

基础和 USB 两个实验已经写进学习手册。我把源码里容易踩坑的地方也标了出来，例如 Bootlin 的 `remove` 回调签名已经变化，Pico 回显固件要等上一包发完才会接下一包。这些差异会直接影响编译和测试。

摄像头部分已经拆成三个可单独验收的实验。先用虚拟视频驱动测通缓冲区，再做 UVC 或 IMX219。这样遇到花屏、丢帧或停流卡死时，就有一套已经验证过的采集程序可用来排查。接下来我会检查 PDF 的排版和链接。

PDF 已排成 7 页，里面的 53 个不同链接与 Markdown 版逐一对应。我再试编译一下 Linux v6.18 文档里的用户态采集示例，确认你可以直接拿它做视频实验的起点。

</details>

你已经细致地做完了 MIT 6.S081 的所有实验，我建议你**直接从 Linux 设备驱动模型开始学，以写出两个真正能工作的驱动为目标**。进程调度、虚拟内存、文件系统这些基础知识可以先跳过。

我按照你的情况整理了一份 **7 页中文学习手册**，包含阅读章节、GitHub 源码、版本差异、实验步骤、验收标准和硬件选购建议。

- **[PDF 学习手册，推荐阅读](./linux-driver-roadmap.pdf)**
- [Markdown 版本，方便后续做笔记](./README.md)

我实际打开核对了手册中的 53 个不同链接，下载并检查了 Bootlin 的两份 PDF，解压核对了 USB-IF 的 UVC 规范，还成功编译了 Linux v6.18 文档中的用户态摄像头采集示例。硬件实验尚未实际运行。

---

### 一、先明确你要学习的三类驱动

这三类驱动的技术路线有明显区别。

| | 普通 USB 设备驱动 | USB UVC 摄像头驱动 | MIPI CSI-2 摄像头传感器驱动 |
|---|---|---|---|
| 典型硬件 | 自定义 USB 外设 | USB 免驱摄像头 | 树莓派摄像头模组 |
| 控制方式 | USB | USB Control Transfer | I²C |
| 数据传输 | Bulk、Interrupt 等 | Isochronous 或 Bulk | MIPI CSI-2 |
| 核心框架 | USB Core | USB Core + V4L2 + vb2 | I²C + V4L2 Subdev + Media Controller |
| 开发重点 | 收发数据、异步请求、热插拔 | 视频协商、组帧、缓冲区 | 寄存器、曝光、时钟、电源管理 |

我的推荐学习顺序如下。

```text
                 MIT 6.S081
                      │
             ① Linux 驱动基础
                      │
             ② USB 设备驱动
                      │
             ③ V4L2 视频框架
                      │
             ┌────────┴────────┐
             │                 │
       ④ UVC 摄像头       ⑤ MIPI 传感器
```

如果你的目标是尽快独立完成两个驱动，先完成 ①②③④。如果以后想往嵌入式 Linux、相机 BSP 开发方向走，再完成⑤。

### 二、分阶段学习路线

截至此次核对，[kernel.org](https://kernel.org/) 列出的主线版本为 Linux 7.4，6.18 仍是长期维护分支。

**我选择 Linux v6.18 作为统一的上游源码阅读版本。** 实际编译模块时使用与目标机运行内核匹配的构建目录。

#### 阶段一：Linux 驱动开发基础

建议用时 **1～2 周**。

##### 主资料

**① [Bootlin — Linux Kernel and Driver Development（446 页 PDF）](https://bootlin.com/doc/training/linux-kernel/linux-kernel-slides.pdf)**

这是我最推荐你作为第一本教材阅读的资料。

| 页码 | 阅读内容 |
|---|---|
| 84–108 | 内核模块及编译 |
| 176–203 | Linux 设备模型、驱动匹配、probe |
| 231–239 | 字符设备、file_operations、用户空间数据交换 |
| 309–314 | misc 设备 |
| 323–335 | 阻塞、睡眠、等待队列 |
| 352–364 | mutex、spinlock、并发 |
| 109–164、204–223 | 设备树、I²C，做板载摄像头前补读 |

**② [Bootlin 配套实验手册（55 页 PDF）](https://bootlin.com/doc/training/linux-kernel/linux-kernel-bbb-labs.pdf)**

重点阅读第 16–18、42–48 页。

配套 GitHub 源码：

- [hello_version.c](https://github.com/bootlin/training-materials/blob/master/lab-data/linux-kernel-bbb/modules/nfsroot/root/hello/hello_version.c)
- [serial.c](https://github.com/bootlin/training-materials/blob/master/lab-data/linux-kernel-bbb/modules/nfsroot/root/serial/serial.c)

这些代码是留有待完成部分的实验骨架，很适合习惯 xv6 实验的人。

**版本注意事项**　实验手册第 7 页明确指定 Linux 6.7.y。比如配套代码中的 `platform_driver.remove` 返回 `int`，而 [v6.18 头文件](https://github.com/torvalds/linux/blob/v6.18/include/linux/platform_device.h) 已改为 `void`。编译方式对照当前 [Kbuild 文档](https://docs.kernel.org/kbuild/modules.html)。

##### 动手项目

把你在 xv6 中熟悉的 `pipe` 改写成 Linux 内核模块，提供 `/dev/xpipe`。

实现环形缓冲区、阻塞读写、非阻塞读写、等待队列和 `poll`。

**验收标准**

- 两个进程并发传输 1 MiB 随机数据，逐字节一致。
- 空缓冲区阻塞读正确睡眠，写入后正确唤醒。
- 非阻塞读正确返回 `EAGAIN`。
- 模块连续加载卸载 20 次，无内核告警。

这个阶段完全可以不买开发板。

---

#### 阶段二：独立开发 USB 设备驱动

建议用时 **2～3 周**。

##### 主资料

**① [Writing USB Device Drivers — Greg Kroah-Hartman](https://docs.kernel.org/driver-api/usb/writing_usb_driver.html)**

重点阅读：

- Linux USB Basics
- Device operation
- Isochronous Data

**② [The Linux-USB Host Side API](https://docs.kernel.org/driver-api/usb/usb.html)**

重点理解 `usb_driver`、endpoint、URB、异步回调与请求取消。

##### 配套源码

**[Linux v6.18 — usb-skeleton.c](https://github.com/torvalds/linux/blob/v6.18/drivers/usb/usb-skeleton.c)**

这是整个阶段最值得精读的文件。

建议按下面的顺序读：

```text
skel_probe
    ↓
skel_open
    ↓
skel_read / skel_write
    ↓
URB completion callback
    ↓
skel_disconnect
    ↓
skel_release
```

重点研究一个 xv6 实验里很少遇到的问题：

**用户进程还持有打开的文件描述符，USB 设备突然被拔掉，驱动什么时候才能释放内存？**

版本方面，第一篇教程年代较早。其中部分示例使用同步读取和显式注册，v6.18 的骨架已经采用异步 URB 和 `module_usb_driver`。取消请求及回调行为需要对照[当前 URB 文档](https://docs.kernel.org/driver-api/usb/URB.html)。

##### 动手项目

购买一块 **Raspberry Pi Pico（RP2040）**，刷入官方 USB 回显固件，然后独立开发 Linux 主机侧驱动。

我找到了恰好适合这个实验的官方固件，版本为 Pico SDK 2.2.0。

- [dev_lowlevel.c 固件源码](https://github.com/raspberrypi/pico-examples/blob/sdk-2.2.0/usb/device/dev_lowlevel/dev_lowlevel.c)
- [dev_lowlevel.h USB 描述符](https://github.com/raspberrypi/pico-examples/blob/sdk-2.2.0/usb/device/dev_lowlevel/dev_lowlevel.h)

实际核对后的设备参数如下。

| 参数 | 值 |
|---|---|
| Interface Class | 0xff，厂商自定义 |
| Bulk OUT | 0x01 |
| Bulk IN | 0x82 |
| 最大包长 | 64 字节 |

这个固件会将主机发送的数据原样返回，并在回送完成后接收下一包。

**验收标准**

- 插入设备自动匹配，创建 `/dev/usb_echo0`。
- 随机发送 1、63、64 字节数据，一写一读 1,000 次，全部一致。
- 完成异步 URB 读写。
- 阻塞读取期间拔掉设备，进程能收到错误并退出等待。
- 重新插入后可以继续使用，无内核崩溃或告警。

做到这里，你已经完成了第一个独立的 Linux USB 驱动。

---

#### 阶段三：掌握 V4L2 视频框架

建议用时 **2 周**。

我建议先脱离真实摄像头，理解 Linux 如何把一帧图像从内核交给用户程序。

##### 主资料

**① [V4L2 用户态编程手册——MMAP](https://docs.kernel.org/userspace-api/media/v4l/mmap.html)**

配合同册的 [capture.c 完整采集示例](https://docs.kernel.org/userspace-api/media/v4l/capture.c.html)。

**② [Video4Linux devices 内核驱动手册](https://docs.kernel.org/driver-api/media/v4l2-core.html)**

阅读 §3.2–3.6 和 §3.16，重点掌握 `video_device`、`v4l2_device`、`vb2_queue`。

##### 配套源码

均固定为 Linux v6.18。

- [capture.c.rst 用户态示例源码](https://github.com/torvalds/linux/blob/v6.18/Documentation/userspace-api/media/v4l/capture.c.rst)
- [vimc-capture.c 虚拟视频采集驱动](https://github.com/torvalds/linux/blob/v6.18/drivers/media/test-drivers/vimc/vimc-capture.c)

特别关注当前 [videobuf2 文档](https://docs.kernel.org/driver-api/media/v4l2-videobuf2.html) 中的缓冲区归还规则，以及启动失败和停止采集时的清理逻辑。

##### 动手项目

自己写一个虚拟摄像头驱动，在内核中生成不断移动的彩色条纹。

```text
内核工作线程
      ↓
生成 YUYV 图像
      ↓
videobuf2 缓冲区
      ↓
    MMAP
      ↓
用户态采集程序
```

**验收标准**

- 支持 640 × 480 YUYV 单平面采集。
- 能使用自己编写的用户程序连续获取 300 帧。
- 每帧有效数据为 614,400 字节，无行填充。
- 连续启动、停止 20 次，无缓冲区泄漏。
- 使用 `v4l2-compliance` 检查适用的接口。

这个阶段同样不需要购买硬件。

---

#### 阶段四：独立开发 USB UVC 摄像头驱动

建议用时 **3～5 周**。

这是前面 USB 和 V4L2 两个阶段的综合实验。

##### 主资料

**① [USB-IF 官方 UVC 规范下载页](https://www.usb.org/documents?items_per_page=50&search=Video+Class)**

我实际下载并解压检查了以下两套文档。

- [UVC 1.1 规范包](https://www.usb.org/sites/default/files/USB_Video_Class_1_1_090711.zip)
- [UVC 1.5 规范包](https://www.usb.org/sites/default/files/USB_Video_Class_1_5.zip)

根据摄像头描述符中的 `bcdUVC` 选择对应版本。

| 主规范章节 | 内容 |
|---|---|
| §2.4.2–3 | VideoControl、VideoStreaming |
| §3.7 | 控制接口描述符 |
| §3.9–10 | 视频流接口和端点 |
| §4.3.1.1 | Probe / Commit 参数协商 |

另外阅读压缩包中的 Uncompressed Payload 或 MJPEG Payload 文档。

**② [Linux videobuf2 内核文档](https://docs.kernel.org/driver-api/media/v4l2-videobuf2.html)**

重点复习开流、停流、缓冲区所有权。

##### 配套源码

Linux v6.18 自带的 `uvcvideo` 驱动：

| 文件 | 重点 |
|---|---|
| [uvc_driver.c](https://github.com/torvalds/linux/blob/v6.18/drivers/media/usb/uvc/uvc_driver.c) | 设备识别、描述符解析 |
| [uvc_v4l2.c](https://github.com/torvalds/linux/blob/v6.18/drivers/media/usb/uvc/uvc_v4l2.c) | V4L2 接口 |
| [uvc_queue.c](https://github.com/torvalds/linux/blob/v6.18/drivers/media/usb/uvc/uvc_queue.c) | 缓冲区管理 |
| [uvc_video.c](https://github.com/torvalds/linux/blob/v6.18/drivers/media/usb/uvc/uvc_video.c) | 视频协商、USB 收包、组帧 |

##### 动手项目

限定一款 USB 摄像头、一种视频格式、一个分辨率和帧率，自己实现最小可用 UVC 驱动。

需要完成参数协商、URB 提交、视频负载解析、FID/EOF 组帧和 V4L2 视频输出。

**验收标准**

- 系统原有 `uvcvideo` 驱动退出该测试设备后，自写驱动能够接管它。
- 通过 `v4l2-ctl` 获取 300 帧真实图像。
- 画面随镜头前的物体移动而正确变化。
- 采集中拔出摄像头，应用程序可以退出等待。
- 连续开关摄像头 20 次，无内核告警。

完成这个阶段，你就独立开发出了一个真正采集图像的 USB 摄像头驱动。

---

#### 阶段五：MIPI CSI-2 摄像头传感器驱动

建议用时 **3～5 周**。

推荐使用 **树莓派 4B + IMX219 摄像头模组**。

##### 主资料

**① [Raspberry Pi 官方摄像头开发指南](https://www.raspberrypi.com/documentation/accessories/camera-software.html#unicam)**

网页内搜索以下章节：

- Unicam
- Write a third-party driver
- Camera sensors
- Device Tree

**② [Writing camera sensor drivers](https://docs.kernel.org/driver-api/media/camera-sensor.html)**

重点阅读 §9.1–9.3 和 §9.5，涵盖时钟、电源管理、传感器控制和推荐参考驱动。

##### 配套源码

- [Linux v6.18 IMX219 驱动](https://github.com/torvalds/linux/blob/v6.18/drivers/media/i2c/imx219.c)
- [树莓派 rpi-6.18.y IMX219 驱动](https://github.com/raspberrypi/linux/blob/rpi-6.18.y/drivers/media/i2c/imx219.c)
- [IMX219 设备树 overlay](https://github.com/raspberrypi/linux/blob/rpi-6.18.y/arch/arm/boot/dts/overlays/imx219-overlay.dts)
- [IMX219 设备树节点](https://github.com/raspberrypi/linux/blob/rpi-6.18.y/arch/arm/boot/dts/overlays/imx219.dtsi)

这里有一个非常值得注意的版本变化。

| 内核版本 | 视频流控制接口 |
|---|---|
| [Linux v6.12](https://github.com/torvalds/linux/blob/v6.12/drivers/media/i2c/imx219.c) | `imx219_set_stream` |
| Linux v6.18 | `.enable_streams`、`.disable_streams`，兼容旧接口 |

开发时还要对照当前 [V4L2 Sub-device 文档](https://docs.kernel.org/driver-api/media/v4l2-subdev.html)，尤其是状态管理、异步注册以及 runtime PM。

##### 动手项目

复用树莓派现有 CSI-2 接收器驱动，自己编写 IMX219 传感器驱动。

第一版只支持 1640 × 1232 RAW10 模式。

**验收标准**

- 通过 I²C 正确读取芯片 ID `0x0219`。
- 完成时钟、供电、复位和初始化寄存器配置。
- `media-ctl -p` 可以看到正确的媒体拓扑。
- 可以连续采集真实 RAW 图像。
- 手动调整曝光后，图像亮度产生预期变化。
- 停流后能够进入低功耗状态，再次开流正常。

如果还要兼容 `rpicam`，需要实现 [libcamera 要求的传感器控件](https://docs.libcamera.org/master/sensor_driver_requirements.html)。

---

### 三、只购买 1～3 件设备，应该怎么买？

假设你已经有一台可以运行 Linux 的电脑。

| 数量 | 购买组合 | 能练习的内容 |
|---|---|---|
| 1 件 | Raspberry Pi Pico | 普通 USB 驱动、异步请求、热插拔 |
| 1 件 | USB UVC 摄像头 | UVC 摄像头驱动、V4L2 |
| **2 件** | **Pico + USB UVC 摄像头** | **普通 USB 驱动和 USB 摄像头驱动，最推荐** |
| 2 件 | 树莓派 4B + IMX219 | 板载传感器驱动、USB Gadget 回环 |
| 3 件 | Pico + 树莓派 4B + IMX219 | 普通 USB 驱动和板载传感器驱动 |
| **3 件** | **树莓派 4B + IMX219 + USB UVC 摄像头** | **三个方向全部覆盖** |

#### 为什么三件设备就能全部覆盖？

树莓派 4B 可以通过 USB-C 口工作在 USB 外设模式。

可以先让它作为 USB 回环设备，电脑作为主机运行你写的驱动。完成普通 USB 实验后，再用树莓派接 IMX219。

相关功能我也核对过了：

- [树莓派官方 USB Gadget 模式及供电说明](https://www.raspberrypi.com/news/usb-gadget-mode-in-raspberry-pi-os-ssh-over-usb/)
- [Linux USB Gadget Testing 第 7 节 Loopback](https://docs.kernel.org/usb/gadget-testing.html)
- [Linux v6.18 USB 回环功能源码](https://github.com/torvalds/linux/blob/v6.18/drivers/usb/gadget/function/f_loopback.c)

这种组合需要额外配置 Gadget，并注意 USB-C 供电能力。

#### 购买时有两个细节

**USB 摄像头**：优先选择支持 Linux UVC、能够输出低分辨率 YUYV 的普通免驱摄像头。最好在购买前拿到 `v4l2-ctl --list-formats-ext` 的输出。

**MIPI 摄像头**：一定要确认实际的传感器型号。

我查到[树莓派官方换芯说明](https://www.raspberrypi.com/documentation/accessories/camera-module-2.html)，2026 年 11 月起生产的 Camera Module 2 已经改用 IMX355。如果想跟着 IMX219 源码学习，购买时要明确指定 IMX219。

### 四、针对你目前开发环境的建议

我检查了你当前工作区的环境。

```text
6.18.40.1-microsoft-standard-WSL2
```

目前默认的内核模块构建目录缺失，而且内核没有启用 `CONFIG_V4L_TEST_DRIVERS`。

建议这样分配开发环境：

- **WSL2** 用来阅读源码、编辑代码、管理 Git 仓库。
- **Linux 虚拟机** 用来加载实验模块、调试内核、测试虚拟摄像头，方便快照恢复。
- **原生 Linux** 用来做真实 USB 和 UVC 热插拔实验。
- **树莓派** 用来完成 MIPI 传感器实验。

---

**如果我是你，现在就会开始 Bootlin 第 84 页，然后动手实现 `/dev/xpipe`。**

先不用购买任何硬件。等字符设备、并发和等待队列实验通过，再买 Pico 和一个普通 USB 摄像头。这条路线能够最大程度利用你刚刚积累的 xv6 知识，也能让每个阶段都有一个可以独立运行、测试和展示的作品。

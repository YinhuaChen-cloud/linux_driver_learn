# Linux 驱动开发学习路线 · 对话记录

**用户**

你好，我打算学习 linux驱动开发。我的基础是：刚刚非常细致地做完 MIT6.S081 xv6 所有实验。我不喜欢视频，看得太慢。你帮我找找适合我的 pdf 电子书或者博客网页，最好是有附带 github 源码的。我希望我学完后能够独立开发一个 USB驱动 和 一个摄像头驱动。

**助手**

你好！既然你已经非常细致地做完了 MIT 6.S081 的全部实验，我建议你**直接从 Linux 内核编程和设备驱动实验入手**，可以跳过大量操作系统基础知识的学习。

你现在最需要补充的是 Linux 特有的驱动框架、内核 API、硬件通信协议，以及真实设备的生命周期管理。

我帮你筛选了一批资料，全部是文字、PDF 和源码，不需要看视频。

**另外，我已经把 5 份 PDF 下载到了你的项目目录，并整理了一份[中文学习路线 README.md](./README.md)，包含具体阅读页码、GitHub 源码、实验内容和验收标准。**

---

# 一、Linux 驱动开发基础

## 1. Linux Kernel Labs ⭐⭐⭐⭐⭐

**这是我最推荐你从这里开始的课程。**

它是布加勒斯特理工大学的 Linux 内核实验课程，学习形式和 6.S081 非常相似，有理论讲解、QEMU 实验环境、代码骨架和具体的编程任务。

- [中文教程](https://linux-kernel-labs-zh.github.io/)
- [英文原版](https://linux-kernel-labs.github.io/refs/heads/master/)
- [GitHub 实验源码](https://github.com/linux-kernel-labs/linux)
- [GitHub 实验环境配置](https://github.com/linux-kernel-labs-zh/so2-labs)

建议你按下面的顺序做实验。

| 实验 | 主要学习内容 | 优先级 |
|---|---|---|
| [内核模块](https://linux-kernel-labs-zh.github.io/labs/kernel_modules.html) | 模块编译、加载、卸载 | 必做 |
| [内核 API](https://linux-kernel-labs-zh.github.io/labs/kernel_api.html) | 内存分配、链表、内核数据结构 | 必读 |
| [字符设备驱动](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html) | file_operations、ioctl、等待队列 | 必做 |
| [I/O 访问和中断](https://linux-kernel-labs-zh.github.io/labs/interrupts.html) | 硬件访问、中断处理 | 必做 |
| [延迟工作](https://linux-kernel-labs-zh.github.io/labs/deferred_work.html) | workqueue、定时器 | 必做 |
| [内存映射](https://linux-kernel-labs-zh.github.io/labs/memory_mapping.html) | mmap、内存映射 | 必做 |
| [Linux 设备模型](https://linux-kernel-labs-zh.github.io/labs/device_model.html) | 总线、设备、驱动匹配 | 必做 |

文件系统、网络和块设备实验暂时可以跳过。

## 2. The Linux Kernel Module Programming Guide ⭐⭐⭐⭐⭐

一本非常适合边读边敲代码的免费电子书，维护者针对 Linux 5.x、6.x 内核更新了示例。

- [PDF 电子书（已下载）](./reading/01-lkmpg.pdf)
- [在线阅读](https://sysprog21.github.io/lkmpg/)
- [GitHub 源码](https://github.com/sysprog21/lkmpg/tree/master/examples)

全书 196 页，建议重点阅读以下部分。

| PDF 页码 | 内容 |
|---|---|
| 13～31 | 内核模块编程 |
| 39～46 | 字符设备驱动 |
| 64～77 | ioctl 等设备通信机制 |
| 88～106 | 阻塞与同步 |
| 113～123 | 内存管理、DMA、mmap |
| 137～153 | 中断处理 |
| 167～169 | USB 驱动 |
| 181～187 | 设备模型与设备树 |

建议和 Linux Kernel Labs 配合使用。

## 3. Bootlin — Linux Kernel and Driver Development ⭐⭐⭐⭐⭐

Bootlin 是一家专注于嵌入式 Linux 和内核开发的公司，公开了大量培训材料。它的讲义很适合已经有操作系统基础、希望快速进入实际驱动开发的人。

- [446 页 PDF 讲义（已下载）](./reading/02-bootlin-kernel.pdf)
- [55 页实验手册（已下载）](./reading/05-bootlin-bbb-labs.pdf)
- [GitHub 课程源码](https://github.com/bootlin/training-materials)
- [官方下载页面](https://bootlin.com/doc/training/linux-kernel/)

尤其推荐以下章节。

| PDF 页码 | 内容 |
|---|---|
| 92～108 | 内核模块开发 |
| 109～164 | Device Tree |
| 176～203 | Linux 设备驱动模型 |
| 204～223 | I²C 子系统 |
| 224～265 | 设备驱动框架 |
| 316～351 | 睡眠、中断 |
| 352～374 | 并发与锁 |
| 375～400 | DMA |
| 401～420 | 内核调试 |

实验手册使用 BeagleBone Black 开发板，前期可以只读讲义，在 QEMU 中完成其他课程的实验。

---

# 二、如何从 xv6 过渡到 Linux 驱动

你之前学的 xv6 知识有很大一部分可以直接迁移。

| xv6 中已经掌握的内容 | Linux 中对应的学习内容 |
|---|---|
| `devsw` | `struct file_operations` |
| `file.c` | VFS、字符设备框架 |
| `copyin()` / `copyout()` | `copy_from_user()` / `copy_to_user()` |
| `sleep()` / `wakeup()` | wait queue |
| `spinlock` | spinlock、mutex、原子操作 |
| `kalloc()` | kmalloc、vmalloc、slab |
| `trap.c` | Linux 中断子系统 |
| `virtio_disk.c` | DMA、异步请求、完成回调 |
| mmap 实验 | 驱动 mmap、视频缓冲区映射 |
| 网卡驱动实验 | USB 异步传输、缓冲区管理 |

这些是概念上的对应关系，具体 API 语义需要重新学习。

我认为你最值得深入理解的三个 Linux 特有问题是：

1. 一个设备插入后，内核如何找到对应的驱动？
2. 哪些执行上下文允许睡眠，哪些不允许？
3. 当设备被拔出，但用户进程仍然持有文件描述符时，什么时候才能释放驱动的数据结构？

这三个问题会贯穿之后的 USB 和摄像头驱动开发。

---

# 三、USB 驱动开发

这里先按照你的目标是开发 **Linux 主机端 USB 外设驱动** 来安排。

## 推荐阅读资料

### 1. Linux Device Drivers, Third Edition，第 13 章

经典的《Linux 设备驱动程序》第三版。

- [USB Drivers 章节 PDF（已下载）](./reading/03-ldd3-usb.pdf)
- [原版 PDF](https://static.lwn.net/images/pdf/LDD3/ch13.pdf)

虽然这本书基于较老的 Linux 2.6 内核，但对 USB 基础概念的介绍依然值得阅读。

重点理解：

- Device Descriptor
- Configuration
- Interface
- Endpoint
- Control、Bulk、Interrupt、Isochronous 四种传输方式
- URB（USB Request Block）

涉及具体内核 API 的地方，以当前内核文档和源码为准。

### 2. Linux 官方 USB 驱动文档

按顺序阅读：

1. [Writing USB Device Drivers](https://docs.kernel.org/driver-api/usb/writing_usb_driver.html)
2. [USB Request Block](https://docs.kernel.org/driver-api/usb/URB.html)
3. [The Linux-USB Host Side API](https://docs.kernel.org/driver-api/usb/usb.html)
4. [USB Anchors](https://docs.kernel.org/driver-api/usb/anchors.html)
5. [usbmon 抓包调试](https://docs.kernel.org/usb/usbmon.html)

### 3. Linux 内核自带的 USB 驱动教学源码

**[GitHub：usb-skeleton.c](https://github.com/torvalds/linux/blob/master/drivers/usb/usb-skeleton.c)**

这是你学习 USB 驱动时最值得精读的文件之一。

建议沿着这几条调用路径阅读。

```text
设备插入
    skel_probe()

用户打开设备
    skel_open()

用户读取数据
    skel_read()
    skel_do_read_io()
    skel_read_bulk_callback()

用户写入数据
    skel_write()
    skel_write_bulk_callback()

设备拔出
    skel_disconnect()
    skel_release()
    skel_delete()
```

重点观察异步操作、引用计数、并发控制和资源释放。

## 第一个独立项目：USB 回环驱动

你甚至可以暂时不购买 USB 硬件。

Linux 提供了模拟 USB 主机和外设的机制。

- [dummy_hcd.c 模拟 USB 控制器](https://github.com/torvalds/linux/blob/master/drivers/usb/gadget/udc/dummy_hcd.c)
- [f_loopback.c 回环设备源码](https://github.com/torvalds/linux/blob/master/drivers/usb/gadget/function/f_loopback.c)
- [USB Gadget 配置教程](https://docs.kernel.org/usb/gadget_configfs.html)

在启用了相应内核配置的测试环境中，可以构建下面的系统。

```text
        用户测试程序
              │
          read/write
              │
       你编写的 USB 驱动
              │
           USB Core
              │
          dummy_hcd
              │
       USB Loopback 设备
```

独立完成以下功能：

- [ ] 自动匹配 USB 设备
- [ ] 创建用户空间设备节点
- [ ] 实现 Bulk IN 和 Bulk OUT
- [ ] 实现异步 URB 传输
- [ ] 支持阻塞和非阻塞读取
- [ ] 正确处理设备热插拔
- [ ] 正确处理传输过程中设备突然断开
- [ ] 编写用户态测试程序

完成这个项目后，你就具备了比较扎实的 USB 驱动开发基础。

---

# 四、摄像头驱动开发

这里有一个非常重要的分支。摄像头驱动通常有两种学习方向。

| | USB 摄像头 | MIPI CSI-2 摄像头 |
|---|---|---|
| 常见设备 | 电脑外接摄像头 | 树莓派、嵌入式开发板摄像头 |
| 数据传输 | USB | MIPI CSI-2 |
| 控制方式 | USB Control | 通常为 I²C |
| 驱动框架 | UVC、V4L2 | V4L2 Sub-device、Media Controller |
| 学习重点 | 视频数据接收、组帧 | 传感器寄存器、时钟、供电、设备树 |

**结合你的两个学习目标，我建议先学习 USB 摄像头，再学习 MIPI 摄像头。** 这样前面掌握的 USB 知识可以直接复用。

## 1. 摄像头整体架构

推荐 Bootlin 的这份讲义。

- [Advanced Camera Support on Allwinner SoCs（已下载）](./reading/04-bootlin-camera.pdf)

共 53 页，重点阅读第 4～15 页、第 22～31 页。

了解一张图片如何从传感器到达应用程序。

```text
Camera Sensor
      │
   MIPI CSI-2
      │
 CSI Receiver
      │
     ISP
      │
 DMA / Buffer
      │
    V4L2
      │
 /dev/videoX
      │
 Application
```

## 2. 学习 V4L2 框架

推荐以下官方资料。

| 资料 | 用途 |
|---|---|
| [capture.c](https://docs.kernel.org/userspace-api/media/v4l/capture.c.html) | 用户空间视频采集完整示例 |
| [V4L2 Sub-device](https://docs.kernel.org/driver-api/media/v4l2-subdev.html) | 摄像头子设备框架 |
| [V4L2 Controls](https://docs.kernel.org/driver-api/media/v4l2-controls.html) | 曝光、增益等控制 |
| [Videobuf2](https://docs.kernel.org/driver-api/media/v4l2-videobuf2.html) | 视频缓冲区管理 |
| [V4L2 驱动骨架源码](https://github.com/torvalds/linux/blob/master/samples/v4l/v4l2-pci-skeleton.c) | 理解采集驱动结构 |

建议你先独立写一个用户态摄像头采集程序，彻底理解下面的过程。

```text
VIDIOC_QUERYCAP
       ↓
VIDIOC_S_FMT
       ↓
VIDIOC_REQBUFS
       ↓
VIDIOC_QUERYBUF
       ↓
     mmap()
       ↓
VIDIOC_QBUF
       ↓
VIDIOC_STREAMON
       ↓
VIDIOC_DQBUF ←────┐
       ↓          │
    处理图像       │
       ↓          │
VIDIOC_QBUF ──────┘
```

然后再反过来研究内核驱动如何实现这些操作。

没有摄像头也可以先使用 Linux 自带的虚拟视频设备。

- [vivid 虚拟摄像头](https://docs.kernel.org/admin-guide/media/vivid.html)
- [vimc 虚拟摄像头处理链](https://docs.kernel.org/admin-guide/media/vimc.html)

## 3. 精读三个真实的摄像头驱动

### 第一个：sq905c.c ⭐⭐⭐⭐⭐

[GitHub 源码](https://github.com/torvalds/linux/blob/master/drivers/media/usb/gspca/sq905c.c)

这个文件特别适合你，**只有 330 行代码**，把 USB 和摄像头两个知识领域连接了起来。

重点阅读：

```text
sd_start()
    ↓
sq905c_dostream()
    ↓
usb_bulk_msg()
    ↓
gspca_frame_add()
```

它展示了如何从 USB 设备读取数据，并将数据交给摄像头框架。它使用特定厂商协议，适合作为学习标准 UVC 之前的过渡。

### 第二个：uvcvideo

[GitHub 源码目录](https://github.com/torvalds/linux/tree/master/drivers/media/usb/uvc)

这是 Linux 的标准 USB Video Class 摄像头驱动。

| 文件 | 重点 |
|---|---|
| `uvc_driver.c` | USB 设备识别、描述符解析 |
| `uvc_video.c` | 视频流传输、URB、图像组帧 |
| `uvc_queue.c` | 视频缓冲区队列 |
| `uvc_v4l2.c` | V4L2 接口 |
| `uvc_ctrl.c` | 摄像头控制 |

最终可以尝试独立开发一个只支持特定摄像头、单一分辨率和单一格式的简化版 UVC 驱动。

### 第三个：imx219.c

如果你希望进入嵌入式摄像头驱动开发领域，我非常推荐这个传感器。

- [GitHub：IMX219 驱动源码](https://github.com/torvalds/linux/blob/master/drivers/media/i2c/imx219.c)
- [设备树绑定说明](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/media/i2c/sony,imx219.yaml)
- [Linux 官方传感器驱动编写指南](https://docs.kernel.org/driver-api/media/camera-sensor.html)
- [树莓派 CSI-2 摄像头开发文档](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/accessories/camera/csi-2-usage.adoc)

Linux 官方的传感器驱动开发文档也将 IMX219 列为了参考实现。

最终目标是独立完成传感器上电、芯片识别、寄存器配置、曝光控制、格式配置和视频流启停。

---

# 五、我给你安排的学习计划

假设每天投入 2～3 小时，下面是一个预估的学习节奏。

| 阶段 | 时间 | 学习内容 | 阶段成果 |
|---|---|---|---|
| 第一阶段 | 第 1～2 周 | Linux Kernel Labs | 独立编写字符设备驱动 |
| 第二阶段 | 第 3 周 | 设备模型、中断、锁、异步工作 | 支持阻塞读写的驱动 |
| 第三阶段 | 第 4～5 周 | USB 协议、URB、热插拔 | 独立编写 USB 回环驱动 |
| 第四阶段 | 第 6 周 | V4L2 用户空间接口 | 独立编写视频采集程序 |
| 第五阶段 | 第 7～8 周 | Videobuf2、视频缓冲区 | 实现简单虚拟摄像头 |
| 第六阶段 | 第 9～12 周 | USB 摄像头、UVC | 实现特定设备的简化摄像头驱动 |
| 进阶阶段 | 第 13～16 周 | I²C、设备树、MIPI CSI-2 | 编写实际 Sensor 驱动 |

实际进度会受到硬件、协议资料完整程度和调试难度的影响。

---

# 六、已经帮你整理好的本地资料

你当前的 `linux_driver_learn` 项目中已经有以下文件。

```text
linux_driver_learn/
├── README.md                       # 中文学习路线
└── reading/
    ├── 01-lkmpg.pdf                # 内核模块编程
    ├── 02-bootlin-kernel.pdf       # Linux 驱动开发
    ├── 03-ldd3-usb.pdf             # USB 驱动原理
    ├── 04-bootlin-camera.pdf       # 摄像头架构
    └── 05-bootlin-bbb-labs.pdf     # 嵌入式驱动实验
```

共约 17 MB。5 份 PDF 均已验证可读取，README 中的 43 个外部链接也已检查。实验环境尚未搭建，硬件实验尚未实际运行。

**如果我是你，明天就会直接开始做 Linux Kernel Labs 的字符设备实验。** 遇到不理解的 Linux 机制就查 LKMPG 和 Bootlin，保持你做 6.S081 时那种一边阅读源码、一边实现、一边验证的学习方式。

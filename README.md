# 从 xv6 到 Linux USB 和摄像头驱动

**第一项练习：在 QEMU 里做一个会阻塞的字符设备。** 先打开 [Linux Kernel Labs 中文版的字符设备实验](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-12)，看完题目再查下面的资料。做过 6.S081 后，可以跳过通用的进程、分页和文件系统原理。

这里把 USB 目标定为 Linux 主机端的外设驱动。摄像头有两条路线。桌面 USB 摄像头走 A，开发板上通过 I²C 配置、通过 MIPI CSI-2 传输像素的传感器走 B。没有硬件时先做第 1～3 节。

## 1. 把熟悉的 xv6 机制换成 Linux 接口

[中文实验环境说明](https://github.com/linux-kernel-labs-zh/so2-labs) · [手动配置虚拟机](https://linux-kernel-labs-zh.github.io/info/vm.html) · [英文实验原文](https://linux-kernel-labs.github.io/refs/heads/master/labs/device_drivers.html) · [GitHub 实验模板](https://github.com/linux-kernel-labs/linux/tree/master/tools/labs/templates/device_drivers)

先用课程的模板生成带 TODO 的骨架，保留完整模板作参考。课程环境和自己选的开发内核可以分开。写独立驱动时，用目标内核的构建目录编译，对照同一版本的头文件和驱动。下文 Linux 源码链接指向主线，函数名可能随版本变化。

| xv6 里做过的事 | Linux 里值得追的问题 | 必读实验或选读页码 |
| --- | --- | --- |
| 在内核中加入代码 | 模块怎样编译、装载、卸载？初始化中途失败如何清理？ | [内核模块](https://linux-kernel-labs-zh.github.io/labs/kernel_modules.html)，LKMPG 第 13～31 页挑读 |
| 经由 `devsw` 分派读写，使用 `copyin/copyout` | `file_operations` 怎么找到设备？`file->private_data` 属于谁？`copy_to_user` 返回值表示什么？ | [字符设备](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html)，LKMPG 第 39～46、116 页 |
| `pipe.c` 的 `sleep/wakeup` | 哪些路径可以睡眠？等待条件、锁、信号和非阻塞 I/O 怎样配合？ | [延迟工作](https://linux-kernel-labs-zh.github.io/labs/deferred_work.html)，Bootlin 第 323～335、352～365 页 |
| 启动时初始化已知外设 | 设备和驱动怎么匹配？设备拔出时还有进程持有文件描述符，谁负责最终释放？ | [设备模型](https://linux-kernel-labs-zh.github.io/labs/device_model.html)，Bootlin 第 176～195、257～265 页 |

**独立加练。** 关掉参考代码，把 xv6 的单向管道简化成一个带环形缓冲区的字符设备。先让一个进程阻塞读，另一个进程写入后唤醒它。再测空队列非阻塞读返回 `EAGAIN`、信号打断等待、`poll()` 就绪和读写交错。这个练习会在 USB 拔出时派上用场。

## 2. 项目一 · USB Bulk 回环驱动

**先看协议。** 读 [LDD3 第 13 章](reading/03-ldd3-usb.pdf) 的 PDF 第 2～6 页，画出 configuration、interface、endpoint 的层次。读第 9 页理解 URB（USB 请求块）。书中内核代码较老，接口以 [Linux USB 主机端 API](https://docs.kernel.org/driver-api/usb/usb.html) 为准。再读 [Writing USB Device Drivers](https://docs.kernel.org/driver-api/usb/writing_usb_driver.html) 和 [URB 概览](https://docs.kernel.org/driver-api/usb/URB.html)。

**搭测试对端。** 在测试内核中，用 [dummy_hcd](https://github.com/torvalds/linux/blob/master/drivers/usb/gadget/udc/dummy_hcd.c) 模拟主机和设备控制器，通过 [configfs](https://docs.kernel.org/usb/gadget_configfs.html) 配置 [Loopback 功能](https://docs.kernel.org/usb/gadget-testing.html)。设备端已有 [f_loopback.c](https://github.com/torvalds/linux/blob/master/drivers/usb/gadget/function/f_loopback.c) 将数据原样送回。你负责主机端。检查 `CONFIG_USB_DUMMY_HCD`、`CONFIG_USB_CONFIGFS`、`CONFIG_USB_CONFIGFS_F_LB_SS`，课程镜像未必启用这些选项。仅匹配自己的测试设备和接口。

**读源码时分三遍。** 打开 [usb-skeleton.c](https://github.com/torvalds/linux/blob/master/drivers/usb/usb-skeleton.c)，先看各条路径，随后关掉源码自己写。

1. 从 `skel_probe` 找到 Bulk IN 和 OUT 端点。第一版用带超时的 `usb_bulk_msg()` 收发短消息，检查实际传输长度。
2. 从 `skel_write` 跟到 `skel_write_bulk_callback`，把发送改成异步 URB。用 [usbmon](https://docs.kernel.org/usb/usbmon.html) 核对提交和完成事件。
3. 把 `skel_open`、`skel_disconnect`、`skel_release`、`skel_delete` 画在同一条时间线上。对照 [USB Anchors](https://docs.kernel.org/driver-api/usb/anchors.html) 理解怎样撤销在途请求。区分设备已断开和最后一个引用已释放。

**验收。** 在回环端收发不同长度的二进制数据，逐字节比较。让读进程等待时解除 Gadget 与 UDC 的绑定，确认读者能退出、旧文件描述符能关闭、重新连接后能再次读写。最后在真实设备上复测断开和重连。

## 3. 两条摄像头路线的公共实验

先读 [Bootlin 摄像头讲义](reading/04-bootlin-camera.pdf) 第 4～15 页和第 22～31 页，弄清像素数据经过哪些部件。然后用 [vivid](https://docs.kernel.org/admin-guide/media/vivid.html) 模拟视频设备。测试内核需有 `CONFIG_VIDEO_VIVID`，用户空间需安装 `v4l-utils`。

```sh
sudo modprobe vivid
v4l2-ctl --list-devices
# 把下行中的 videoN 换成上面列出的 vivid 视频采集节点
v4l2-ctl -d /dev/videoN --stream-mmap --stream-count=100 --stream-to=/dev/null
```

读 [官方 capture.c](https://docs.kernel.org/userspace-api/media/v4l/capture.c.html) 的 mmap 路径，自己写一个抓帧程序。给每个缓冲区标注所有者，依次跟踪 `REQBUFS → QUERYBUF/mmap → QBUF → STREAMON → DQBUF → QBUF → STREAMOFF`。再对照 [videobuf2 文档](https://docs.kernel.org/driver-api/media/v4l2-videobuf2.html) 和 [内核采集驱动示例](https://github.com/torvalds/linux/blob/master/samples/v4l/v4l2-pci-skeleton.c) 中的 `vb2_ops`。示例使用 PCI，只看队列与开停流部分。抓帧程序用于测试后面的内核驱动。

## 4A. 项目二 · USB 摄像头

先读 [gspca/sq905c.c](https://github.com/torvalds/linux/blob/master/drivers/media/usb/gspca/sq905c.c)。这是使用特定厂商协议的短驱动。沿 `sd_start → sq905c_dostream → usb_bulk_msg → gspca_frame_add` 追一帧，再看 `sd_stop0`。试着解释一次 Bulk 传输和一帧图像之间的关系。

如果手头是标准 UVC 摄像头，进入 [uvcvideo 源码目录](https://github.com/torvalds/linux/tree/master/drivers/media/usb/uvc)。从 `uvc_driver.c` 看描述符解析，再看 [uvc_video.c](https://github.com/torvalds/linux/blob/master/drivers/media/usb/uvc/uvc_video.c) 的 `uvc_video_complete` 和 `uvc_video_decode_isoc/bulk`，最后看 `uvc_queue.c`。根据设备描述符选实际支持的传输方式。

**验收。** 把目标限定到一款设备、一种格式、一个分辨率。独立实现流参数协商、接收数据、按帧边界组帧和递交 V4L2 缓冲区。用第 3 节的程序连续采集，验证图像内容、重复开停流和采集中拔出。标准 UVC 已有通用驱动，自己实现子集适合练习。

## 4B. 项目二 · I²C + MIPI CSI-2 传感器

选已有可用 CSI-2 接收驱动的板子，并先用原厂或主线驱动跑通采集，留下一组可比较的参数。传感器驱动一般注册 V4L2 sub-device，负责配置传感器。图像缓冲队列通常由接收或采集驱动管理。

1. 读 Bootlin 内核讲义第 109～164 页设备树部分和第 204～223 页 I²C。用 [vimc](https://docs.kernel.org/admin-guide/media/vimc.html) 练习 `media-ctl -p`，对照 [虚拟传感器源码](https://github.com/torvalds/linux/blob/master/drivers/media/test-drivers/vimc/vimc-sensor.c) 找到 pad 和格式操作。
2. 读 [内核传感器驱动指南](https://docs.kernel.org/driver-api/media/camera-sensor.html)、[V4L2 子设备](https://docs.kernel.org/driver-api/media/v4l2-subdev.html) 和 [Controls](https://docs.kernel.org/driver-api/media/v4l2-controls.html)。用 [IMX219 设备树绑定](https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/media/i2c/sony,imx219.yaml) 对照 [imx219.c](https://github.com/torvalds/linux/blob/master/drivers/media/i2c/imx219.c)。
3. 第一遍只追 `imx219_probe`、`imx219_power_on` 和芯片 ID 读取。第二遍看 `imx219_set_pad_format`、`imx219_set_ctrl` 和开停流。最后再结合手头模组的寄存器资料读模式表。树莓派用户可对照 [官方 CSI-2 实践指南](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/accessories/camera/csi-2-usage.adoc)。

**验收。** 独立完成单模式传感器驱动，正确识别芯片并接入媒体拓扑。在采集节点抓取连续 RAW 帧，验证改变曝光或增益确实影响画面。反复停流、恢复后能重新出图。虚拟设备能验证软件接口，供电时序、时钟和 CSI-2 链路需要实物验证。

## 离线 PDF 索引

页码按本目录保存的 PDF 阅读器页序。在线版本更新后可按章节名查找。

| 本地 PDF | 用法 | 原始资料和 GitHub |
| --- | --- | --- |
| [01 · The Linux Kernel Module Programming Guide](reading/01-lkmpg.pdf) | 先读字符设备、阻塞和同步。第 167～169 页是 USB 概览 | [网页版](https://sysprog21.github.io/lkmpg/) · [PDF 发布页](https://github.com/sysprog21/lkmpg/releases/tag/latest) · [例程](https://github.com/sysprog21/lkmpg/tree/master/examples) |
| [02 · Bootlin Linux kernel and driver development](reading/02-bootlin-kernel.pdf) | 重点看第 183～195 页 USB 总线示例，按需查第 375～400 页 DMA | [原版 PDF](https://bootlin.com/doc/training/linux-kernel/linux-kernel-slides.pdf) · [课程仓库](https://github.com/bootlin/training-materials) |
| [03 · Linux Device Drivers 第三版第 13 章](reading/03-ldd3-usb.pdf) | USB 基本概念，旧版 API 仅供历史参考 | [LWN 原版 PDF](https://static.lwn.net/images/pdf/LDD3/ch13.pdf) · [主线驱动骨架](https://github.com/torvalds/linux/blob/master/drivers/usb/usb-skeleton.c) |
| [04 · Advanced Camera Support on Allwinner SoCs](reading/04-bootlin-camera.pdf) | 硬件框图、V4L2、subdev、Media Controller | [Bootlin 原版 PDF](https://bootlin.com/pub/conferences/2022/embedded-recipes/kocialkowski-advanced-camera-support-allwinner-socs-mainline-linux/kocialkowski-advanced-camera-support-allwinner-socs-mainline-linux.pdf) |
| [05 · Bootlin BeagleBone Black 实验手册](reading/05-bootlin-bbb-labs.pdf) | 选修。第 28～31 页 I²C，第 42～48 页 misc 驱动、中断和锁。完整复现需要相应硬件 | [原版 PDF](https://bootlin.com/doc/training/linux-kernel/linux-kernel-bbb-labs.pdf) · [实验材料](https://bootlin.com/doc/training/linux-kernel/) |

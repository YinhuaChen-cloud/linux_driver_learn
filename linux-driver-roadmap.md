# 从 xv6 到 Linux 驱动

*Linux / Driver Labs · 6.S081 · Kernel v6.18 · 资料核对日期 2026-12-23*

你已经做完 6.S081，可以直接从 [Linux Kernel Labs 字符设备实验](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html) 开始。前两周按 [tasks.md](./tasks.md) 逐题完成，第 3 周开始写 USB 驱动。读源码时留意三个问题。谁调用我？现在能睡眠吗？拔掉设备以后，谁还握着指针？

## 先选你要交付的驱动

| 目标 | 自己写的部分 | 复用的部分 |
| --- | --- | --- |
| 普通 USB 外设 | 主机侧 `usb_driver`，匹配接口、Bulk 收发、热拔插 | USB 核心、主控和外设固件 |
| USB UVC 摄像头 | 视频参数协商、USB 接收、拼帧、交给 V4L2 | 摄像头内部的传感器配置和图像处理 |
| 板载 MIPI CSI-2 传感器 | 通过 I²C 设置寄存器、模式、曝光和供电，注册 V4L2 子设备 | SoC 的 CSI-2 接收器、DMA 和 ISP |

**最快完成两个作品**　依次做 01 字符设备、02 USB 回环、03 视频队列、04 UVC。普通 USB 驱动和 UVC 驱动分别交付。它们共用 USB 知识，第二个作品要解决视频流特有的问题。

**偏向嵌入式相机**　做 01、02、03、05。03 重点理解用户如何收帧。05 复用板上采集驱动，无需先做 04。要掌握两种摄像头，就把 04 和 05 都做完。

## 读源码用一个版本，编译跟着目标机

核对日期为 2026-12-23。[kernel.org](https://kernel.org/) 当时列出的主线是 7.4，6.18.y 仍是长期维护分支。下文固定用 torvalds/linux 的 v6.18 标签讲解上游代码。没有版本号的内核文档链接随主线更新，本次核对时显示 7.4.0。上板用与运行内核匹配的板厂源码、配置、生成文件和符号表。

当前工作区运行在 WSL2，内核为 `6.18.40.1-microsoft-standard-WSL2`，缺少默认的模块构建目录，且未开启 `CONFIG_V4L_TEST_DRIVERS`。01 在 Docker 容器中编译，用课程的 QEMU 虚拟机加载模块。02 和 04 的 USB 真机测试优先用原生 Linux，03 用支持 `vivid` 的 Linux 虚拟机。WSL 连接外设另见[微软 USB 转接说明](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)。

### 在实验机上先做三项检查

第 3 周开始，在实际加载模块的 Linux 系统上检查前两项。第 6 周做视频实验前再检查第三项。前两周可以直接使用 01 的课程环境。

```bash
uname -r
test -f "/lib/modules/$(uname -r)/build/Makefile" && echo "Kbuild found"
modinfo vivid
```

第二项无输出时先安装匹配的内核开发包或准备好构建树。第三项找不到模块时，检查内核配置，内建的驱动也可能没有独立的模块文件。

> 资料和源码已逐项打开，USB-IF 两个压缩包已解压核对。下列实验与次数是建议的自测标准，未在实体设备上执行。每个阶段的主读材料不超过两份，其余链接供写代码时查阅。

## 选购 / 一到三件设备如何分配

假设已有一台能运行 Linux 的电脑。开发板、独立摄像头模组和 USB 外设各算一件，电源、存储卡、数据线与排线另计。先看 `lsusb -t`，已有闲置 UVC 摄像头就能省下一件。

| 件数 | 组合 | 真机覆盖范围 |
| --- | --- | --- |
| 1 | 普通 Pico，RP2040 版 | 专练 02，可控协议和真实热插拔。视频先用 03 的虚拟设备。 |
| 1 | 有 YUYV 模式的 USB UVC 摄像头 | 练 04 的真实视频流。02 可用软件回环，摄像头本身没有通用回显协议。 |
| 2 | Pico + USB UVC | 首选。两个独立的真机驱动，均可在 PC 上调试。 |
| 2 | Pi 4B + IMX219 模组 | 练 05。Pi 还能切换为 USB 外设完成 02，配置比 Pico 多。 |
| 3 | Pico + Pi 4B + IMX219 | 普通 USB 和传感器都能实测，适合以板载相机为目标。 |
| 3 | Pi 4B + IMX219 + USB UVC | 三个方向都能上真机。先让 Pi 做 USB 回环外设，再恢复为相机主机。 |

### 三件覆盖全部目标时，如何复用 Pi

1. 查看 [Pi 的 USB 外设模式和供电说明](https://www.raspberrypi.com/news/usb-gadget-mode-in-raspberry-pi-os-ssh-over-usb/)。Pi 4B 用板上的 USB-C 数据口连接 PC。确认供电能力和数据线，别用拔掉唯一电源的方法测试断连。
2. 启用设备模式，确认 `/sys/class/udc` 出现控制器且空闲。官方文章演示的是网络功能，这里改用 [configfs 第 1–6 节](https://docs.kernel.org/usb/gadget_configfs.html)和 [Gadget Testing 第 7 节](https://docs.kernel.org/usb/gadget-testing.html)的 `functions/Loopback.0`，关联配置后绑定 UDC。PC 上运行你写的主机驱动。
3. [Pi 6.18.y 默认配置](https://github.com/raspberrypi/linux/blob/rpi-6.18.y/arch/arm64/configs/bcm2711_defconfig)有 `CONFIG_USB_CONFIGFS_F_LB_SS=y`，仍要查实际运行配置。读 [v6.18 `f_loopback.c`](https://github.com/torvalds/linux/blob/v6.18/drivers/usb/gadget/function/f_loopback.c)，先用 31 和 63 字节短包。整包倍数要根据接收端规则处理零长度包。解绑、重绑 UDC 可模拟断开和恢复。

### 两个下单条件

**UVC**　优先选能提供 Linux 格式列表、支持低分辨率 YUYV 的免驱款。等时与 Bulk 都可能出现，按实际端点做一个。只买到 MJPEG 也能做，验收改用逐帧解码。

**MIPI**　明确指定兼容 Pi 4B、芯片为 IMX219、标准 15 针接口的模组和相应排线。[官方换芯说明](https://www.raspberrypi.com/documentation/accessories/camera-module-2.html)指出，2026 年 11 月起生产的 Camera Module 2 改用 IMX355。断电接线，先用原厂系统执行 `rpicam-hello --list-cameras` 核实芯片。

> 暂时零采购也可做 02。在支持的测试内核里，用 [v6.18 `dummy_hcd`](https://github.com/torvalds/linux/blob/v6.18/drivers/usb/gadget/udc/dummy_hcd.c) 同时模拟主机和外设控制器，按上述方法配置 Loopback。它不支持等时传输，无法代替等时 UVC 实验。

## 01 / Linux Kernel Labs 字符设备驱动

**项目目标**　用两周完成 [Linux Kernel Labs 中文版《字符设备驱动程序》](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html)。先在课程骨架里实现 `/dev/so2_cdev`，再脱离骨架写一个最小字符设备驱动。按 [每周任务清单](./tasks.md) 逐题验收。

### 在 WSL2 中启动实验

1. 在 WSL2 里用 `docker info` 确认能连接 Docker。如果找不到 `docker` 命令，先安装 Docker 或启用 Docker Desktop 对当前 WSL 发行版的集成。克隆 [so2-labs 仓库](https://github.com/linux-kernel-labs-zh/so2-labs#快速开始)，在仓库根目录运行 `sudo ./local.sh docker interactive`。
2. 在容器的 `/linux/tools/labs` 下生成实验骨架、构建模块和启动虚拟机。可用 `tmux` 分成两个窗格，一个用于编译，一个运行 `make console`。

   ```bash
   LABS=device_drivers make skels
   make build
   make console
   ```

3. 在 QEMU 控制台以 `root` 登录，记录 `uname -r`。在 `/home/root/skels/device_drivers/` 下找到 `so2_cdev.ko` 和测试程序。在虚拟机里加载、测试和卸载模块。修改代码后，在容器内重新执行 `make build`，再在虚拟机里重新加载模块。

课程使用配套的内核和构建树。容器里的 `/linux` 保存在 Docker 卷中，记得把完成的源码和测试程序另存到自己的学习仓库。

### 第 1 周　练习 0–6

- [练习 0–2](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-13)　从 `vfs_read()` 追到文件操作表。按骨架里的主次设备号用 `mknod` 创建节点，在模块中注册同一设备号，观察重复注册时的错误。
- [练习 3–4](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-16)　用 `cdev_init` 和 `cdev_add` 关联文件操作表。实现 `open` 和 `release`，用原子操作限制同一时间只能打开一次。
- [练习 5–6](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-18)　用 `copy_to_user` 和 `copy_from_user` 传递消息。检查请求长度和缓冲区容量，读完消息后返回 0，让 `cat` 能退出。

### 第 2 周　练习 7、额外练习与扩展

1. 做[练习 7](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#ioctl-2)和[带消息的 ioctl](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#ioctl-3)，用 `user/so2_cdev_test.c` 验证打印、设置和读取消息。
2. 做[等待队列](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#ioctl-4)前，去掉练习 4 的独占限制，让两个进程能同时打开设备。分别调用 `MY_IOCTL_DOWN` 和 `MY_IOCTL_UP` 验证睡眠与唤醒。
3. 做 [O_NONBLOCK](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#o-nonblock) 时从空缓冲区开始。把读取行为改成无数据时等待写入，非阻塞模式下立即报错。用定长读取测试，避免 `cat` 读完消息后继续等待。
4. 自行补上 `.poll` 和双进程测试。用 `poll_wait` 登记等待队列，再检查与 `read` 相同的可读条件。可查 [LKMPG §10.1](./reading/01-lkmpg.pdf) 和 [Bootlin 讲义第 323–331、352–364 页](./reading/02-bootlin-kernel.pdf#page=323)。

### 验收

- [ ] 第 1 周能写入并读回消息，第二次打开能触发 `EBUSY`，关闭后能重新打开。
- [ ] 第 2 周能用 `ioctl` 打印、设置和读取消息，`DOWN` 阻塞后能由 `UP` 唤醒。缓冲区为空时非阻塞读返回 `EAGAIN`，阻塞读会睡眠。分两次测试，确认写入能唤醒读者，也能让 `poll` 报可读。
- [ ] 独立编写一个最小字符设备驱动，从注册到注销完整跑一遍，用第 1 周的消息读写测试验证。通过后进入 02。

### 选做　用字符设备重写 xv6 管道

想进一步练习并发时，用 [`misc_register`](https://docs.kernel.org/driver-api/misc_devices.html) 注册 `/dev/xpipe`。实现 4 KiB 环形缓冲区、短读写、空读与满写等待、`O_NONBLOCK` 和 `poll`。参考 [Bootlin 讲义第 309–314 页](./reading/02-bootlin-kernel.pdf#page=309)。

先写 3,000 字节、读 2,000、再写 3,000、读 4,000，检查跨越缓冲区末尾的数据顺序。再用两个进程分别以最多 257 和 509 字节的块写入和读回 1 MiB 伪随机数据，逐字节比对。保持文件打开时正常卸载应失败，关闭后加载、卸载 20 轮应无新增内核告警。

### 学习笔记

## 02 / 独立完成 USB 主机驱动

**项目目标**　写一个只绑定测试外设指定接口的 `usb_driver`。通过 `/dev/usb_echoN` 发送字节并读回。外设固件负责回显，你写的驱动运行在 Linux 主机上。

### 主读两份网页

1. Greg Kroah-Hartman 的 [Writing USB Device Drivers](https://docs.kernel.org/driver-api/usb/writing_usb_driver.html)。按 Linux USB Basics、Device operation、Isochronous Data 顺序读。这篇历史教程未标明统一的内核版本。先理解接口匹配、端点方向和打开设备的过程。
2. [The Linux-USB Host Side API](https://docs.kernel.org/driver-api/usb/usb.html)。读 USB Host-Side API Model，再查 `usb_driver`、`usb_submit_urb`、`usb_kill_urb` 以及 URB 的所有权。URB 是提交给 USB 核心的异步请求。

### 源码对读

**主机**　打开 [Linux v6.18 `usb-skeleton.c`](https://github.com/torvalds/linux/blob/v6.18/drivers/usb/usb-skeleton.c)。先读 `skel_probe` 和 `skel_disconnect`，再串起 `open`、`skel_do_read_io`、读写回调、`release`。原文用显式注册和同步读。此版使用 `module_usb_driver`、`usb_find_common_endpoints` 和异步读写。重点追踪 `kref` 和已提交的 URB。

**外设**　Pico 使用 raspberrypi/pico-examples 的 sdk-2.2.0，这是固件版本。[构建目标](https://github.com/raspberrypi/pico-examples/blob/sdk-2.2.0/usb/device/dev_lowlevel/CMakeLists.txt)为 `dev_lowlevel`，给 RP2040 Pico 烧录同名 UF2。[描述符](https://github.com/raspberrypi/pico-examples/blob/sdk-2.2.0/usb/device/dev_lowlevel/dev_lowlevel.h)为接口 0、类 `0xff`、Bulk OUT `0x01`、IN `0x82`，最大包长均为 64 字节。[回显代码](https://github.com/raspberrypi/pico-examples/blob/sdk-2.2.0/usb/device/dev_lowlevel/dev_lowlevel.c)在 IN 完成后才接收下一包。

### 实现顺序

1. 用 `lsusb -v` 核对自己的设备。骨架的 `fff0:fff0` 与 Pico 示例的 `0000:0001` 都是占位值。按实测 VID、PID 和接口匹配，校验端点，避免仅凭厂商自定义类匹配所有设备。
2. 先用有超时的同步 Bulk 请求确认协议，再换成异步 URB，接入等待队列。Pico 每次写 1–64 字节，读回相同长度后再写。用 [usbmon](https://docs.kernel.org/usb/usbmon.html) 对照一组提交、完成和实际长度。
3. 拔出时阻止新提交，取消在途请求，唤醒等待者。最后一个引用释放后才回收对象。按 [URB 手册](https://docs.kernel.org/driver-api/usb/URB.html)核对取消语义，完成回调里不能睡眠。

**调试线索**　如果 63 字节成功，64 字节却超时，先比对主机请求长度和固件回送长度。主机若申请读 512 字节，恰好收满一个 64 字节包并不必然代表传输结束。

### 验收

- [ ] 随机选择 1、63、64 字节，Pico 一写一读 1,000 轮，长度与内容全对。用 Pi Loopback 时先测 31 和 63 字节。
- [ ] 保持旧 fd 打开，在无数据的阻塞读期间断开。读者在 2 秒内收到错误，旧 fd 不会访问新设备。重连后重新打开成功，连续 20 轮无挂死、Oops 或 WARN。

> 合上示例，画清楚断开时文件、接口、URB 三者的引用关系，再让读、写、断开三条路径同时运行。

### 学习笔记

## 03 / 先让一帧图像走完 V4L2

**项目目标**　先写一个用户态采集程序，再写一个生成移动条纹的内核视频驱动。这样到了 UVC 阶段，可以单独判断是 USB 组帧有误，还是视频队列出了问题。

### 主读两份手册

1. Linux 媒体用户态 API 的 [§3.2 Streaming I/O（MMAP）](https://docs.kernel.org/userspace-api/media/v4l/mmap.html)和同册 [§10.1 `capture.c`](https://docs.kernel.org/userspace-api/media/v4l/capture.c.html)。只追踪 MMAP 分支。画出申请缓冲区、映射、入队、开流、出队、重新入队和停流的顺序。
2. [Video4Linux devices](https://docs.kernel.org/driver-api/media/v4l2-core.html) 的 §3.2–3.6 与 §3.16。优先认清 `v4l2_device`、`video_device`、`vb2_queue` 分别保存什么，以及哪些 ioctl 已由 videobuf2（vb2）实现。

### 配套源码

上述网页随主线更新。对应 v6.18 的用户态示例在 [`capture.c.rst`](https://github.com/torvalds/linux/blob/v6.18/Documentation/userspace-api/media/v4l/capture.c.rst)，代码嵌在文档中。下载该文件的 Raw 版本，按下方前三行提取编译。已用 GCC 13.3 编译并运行帮助页。第一轮用内核自带的 [vivid 虚拟视频设备](https://docs.kernel.org/admin-guide/media/vivid.html)，源码只查 [`vivid-vid-cap.c`](https://github.com/torvalds/linux/blob/v6.18/drivers/media/test-drivers/vivid/vivid-vid-cap.c) 的 `vivid_vid_cap_qops`。

自己写驱动时读更短的 [`vimc-capture.c`](https://github.com/torvalds/linux/blob/v6.18/drivers/media/test-drivers/vimc/vimc-capture.c)。按 `vimc_capture_ioctl_ops`、`vimc_capture_qops`、`vimc_capture_process_frame` 读。vimc 是另一套虚拟媒体管线，这里只借鉴它的采集节点。

### 实现顺序

1. 在有 vivid 的内核上跑下面的基线。选择具备 Video Capture 能力的节点，把后文的 X 换成实际编号。用自己的程序复现抓帧，记录序号、时间戳和 `bytesused`。

   ```bash
   sed -e '1,7d' -e 's/^    //' capture.c.rst > capture.c
   gcc -O2 -Wall capture.c -o capture
   ./capture -h
   sudo modprobe vivid
   v4l2-ctl --list-devices
   v4l2-ctl -d /dev/videoX --list-formats-ext
   ./capture -d /dev/videoX -m -c 300
   ```

2. 注册自己的 [`video_device`](https://docs.kernel.org/driver-api/media/v4l2-dev.html)，只实现单平面 YUYV、640 × 480、无行填充和 MMAP。用可停止的工作线程取出空缓冲区，画移动条纹，设置 payload、序号和时间戳，再调用 `vb2_buffer_done`。
3. 对照 [`vb2_ops`](https://docs.kernel.org/driver-api/media/v4l2-videobuf2.html) 查 `buf_queue` 与开流的先后顺序。启动失败时将已接手的缓冲区按 QUEUED 退回。停流先同步停止生产者，再按 DONE 或 ERROR 归还剩余缓冲区，每块只交还一次。

### 验收

- [ ] 同一程序能采集 vivid 和自写节点。自写节点连续输出 300 帧，每帧有效数据为 640 × 480 × 2 = 614,400 字节，序号递增，图案移动。
- [ ] 开停 20 轮，再故意让启动失败一次，恢复后仍可采集。运行 `v4l2-compliance -d /dev/videoX`，定位并修复适用于该节点的失败项，确认停流后驱动持有的缓冲区数量为零。

> 做 UVC 时保留这个可工作的测试源。切换数据来源后如果画面损坏，用相同的读取程序交叉验证。

### 学习笔记

## 04 / 给一款 USB 摄像头写 UVC 驱动

**项目目标**　限定一款设备、一种传输方式、一个分辨率和帧率。先让系统的 `uvcvideo` 留下基准画面，再让自写驱动接管同一台摄像头，复用 03 的采集程序。

### 主读协议和 Linux 队列文档

1. [USB-IF Video Class 文档集](https://www.usb.org/documents?items_per_page=50&search=Video+Class)。从 `lsusb -v` 看 `bcdUVC`，按设备选 [1.1 ZIP](https://www.usb.org/sites/default/files/USB_Video_Class_1_1_090711.zip) 或 [1.5 ZIP](https://www.usb.org/sites/default/files/USB_Video_Class_1_5.zip)。这是协议版本。压缩包内主 PDF 读 §2.4.2–3 控制与流接口、§3.7 和 §3.9–10 描述符、§4.3.1.1 Probe/Commit 协商。
2. 复读 [Linux videobuf2 §3.16](https://docs.kernel.org/driver-api/media/v4l2-videobuf2.html) 的开流、停流和缓冲区归还约定。按实机格式回到上面的协议包，YUYV 读 Uncompressed Payload §2.4 和 §3，MJPEG 读 MJPEG Payload §2.2 和 §3。

### 按调用关系读 GitHub 上的 Linux v6.18

| 关心的问题 | 源码与入口 |
| --- | --- |
| 谁解析和认领接口 | [`uvc_driver.c`](https://github.com/torvalds/linux/blob/v6.18/drivers/media/usb/uvc/uvc_driver.c) 的 `uvc_probe`、`uvc_parse_streaming` |
| 用户选的格式如何参与协商 | [`uvc_v4l2.c`](https://github.com/torvalds/linux/blob/v6.18/drivers/media/usb/uvc/uvc_v4l2.c) 中调用 `uvc_probe_video` 的位置 |
| 排队后是谁开始传输 | [`uvc_queue.c`](https://github.com/torvalds/linux/blob/v6.18/drivers/media/usb/uvc/uvc_queue.c) 的 `uvc_start_streaming_video` |
| 字节在哪里成为一帧 | [`uvc_video.c`](https://github.com/torvalds/linux/blob/v6.18/drivers/media/usb/uvc/uvc_video.c) 的 `uvc_commit_video`、`uvc_video_complete`、`uvc_video_decode_isoc` 或 `uvc_video_decode_bulk` |

### 实现顺序

1. 原驱动下用 `v4l2-ctl -d /dev/videoX --list-formats-ext` 选确实支持的低带宽模式。通过 [usbmon](https://docs.kernel.org/usb/usbmon.html) 记录协商。只解绑测试摄像头的有关视频接口，保留音频等无关接口，确认新节点确由自己的模块提供。
2. 解析 VC（控制）和 VS（流）描述符，协商格式、帧间隔及负载上限。等时端点按带宽选备用设置并逐包检查状态。Bulk 端点要处理跨 URB 的负载。对照当前 [URB 文档](https://docs.kernel.org/driver-api/usb/URB.html)处理提交、回调和取消。
3. 校验头长度、错误位和缓冲区边界。按 FID 变化和 EOF 标志拼帧，损坏帧报错后重新同步。停流和拔出时先禁止重新提交，取消请求并回收缓冲区，唤醒正在等帧的应用。

选好模式后，用下面的命令保存数据。把 X 换成自己驱动的采集节点编号。

```bash
v4l2-ctl -d /dev/videoX --stream-mmap --stream-count=300 --stream-to=frames.bin
```

### 验收

- [ ] 用自己的模块采 300 帧。移动镜头前的物体，抽查图像顺序和边界。紧密排列的 YUYV 按宽 × 高 × 2 检查，MJPEG 按每帧有效长度分别解码。
- [ ] 连续开停 20 轮，采集中拔出时阻塞的 `DQBUF` 能退出，重插可再采集，无内核告警。

> 一次 URB 完成和一帧图像完成是两件事。用抓包解释一帧跨越多少个负载，以及如何识别下一帧。

### 学习笔记

## 05 / 为 IMX219 写板载传感器驱动

**项目目标**　选 Pi 4B 和明确标注 IMX219 的 CSI-2 模组。I²C 负责控制，CSI-2 传送像素。自己写传感器子设备，复用 Pi 的 Unicam 接收器。采集节点和 DMA 由接收端负责。

### 主读两份网页

1. [Raspberry Pi 相机指南](https://www.raspberrypi.com/documentation/accessories/camera-software.html)。搜 Unicam，读 Write a third-party driver 下的 Camera sensors 和设备树部分。页面示例指向 [rpi-6.1.y](https://github.com/raspberrypi/linux/blob/rpi-6.1.y/drivers/media/i2c/imx219.c)。用它理解分工，移植时查目标板对应源码。
2. [Writing camera sensor drivers](https://docs.kernel.org/driver-api/media/camera-sensor.html)。读 §9.1–9.3 的总线、时钟、电源和控制处理，以及 §9.5 的范例。这里列出的寄存器表型参考驱动正是 IMX219。

### 上游接口和板级配置

上游 [v6.12](https://github.com/torvalds/linux/blob/v6.12/drivers/media/i2c/imx219.c) 仍以 `imx219_set_stream` 实现 `.s_stream`。上游 [v6.18 `imx219.c`](https://github.com/torvalds/linux/blob/v6.18/drivers/media/i2c/imx219.c) 已实现 `.enable_streams` 和 `.disable_streams`，再用 `v4l2_subdev_s_stream_helper` 兼容旧入口。对照 [V4L2 子设备](https://docs.kernel.org/driver-api/media/v4l2-subdev.html)检查 TRY 和 ACTIVE 状态、[异步注册](https://docs.kernel.org/driver-api/media/v4l2-async.html)、`devm_v4l2_sensor_clk_get` 和 runtime PM。新驱动避免使用已弃用的 `.s_power`。

上板对读 Pi 的 rpi-6.18.y 分支[传感器驱动](https://github.com/raspberrypi/linux/blob/rpi-6.18.y/drivers/media/i2c/imx219.c)、[overlay](https://github.com/raspberrypi/linux/blob/rpi-6.18.y/arch/arm/boot/dts/overlays/imx219-overlay.dts)、[`imx219.dtsi`](https://github.com/raspberrypi/linux/blob/rpi-6.18.y/arch/arm/boot/dts/overlays/imx219.dtsi) 和[上游设备树约束](https://github.com/torvalds/linux/blob/v6.18/Documentation/devicetree/bindings/media/i2c/sony,imx219.yaml)。示例里 I²C 地址是 `0x10`，外部时钟为 24 MHz，两条数据通道，链路频率为 456 MHz。按板级描述核对，保留两端匹配的 endpoint。

### 实现顺序

1. 先用原厂驱动跑通下列命令。找出连接 imx219 和接收器的媒体图，保存拓扑、模式、帧布局与 RAW 样本。X 是对应媒体设备编号。

   ```bash
   rpicam-hello --list-cameras
   media-ctl -d /dev/mediaX -p
   rpicam-raw -t 2000 -o baseline.raw
   ```

2. 在可回退的测试系统中替换传感器驱动，避免两份驱动抢同一设备。先完成供电、时钟、复位和读 ID，再注册子设备。用上游已验证的寄存器序列，仅开放 1640 × 1232 RAW10，补齐模式枚举、格式和开停流。
3. 实现曝光、模拟增益和时序控件。若用 rpicam 验收，按 [libcamera 必备要求](https://docs.libcamera.org/master/sensor_driver_requirements.html)提供 `ANALOGUE_GAIN`、`EXPOSURE`（行）、`HBLANK`、`VBLANK` 和 `PIXEL_RATE`，并保持传感器可识别。核对曝光上限是否随 VBLANK 更新。

### 验收

- [ ] 自写驱动读出芯片 ID `0x0219`，媒体图链路完整，接收端实际得到连续 RAW 帧。按报告的格式和行步长解包，遮住镜头时像素均值明显下降。
- [ ] 固定光源、关闭自动曝光并固定增益，增大曝光后未饱和区域变亮。开停 20 轮，空闲后能挂起，再次开流正常。

> 最后的独立测试可以选 1920 × 1080 作为第二个模式。先推算帧时序和曝光上限，再测量帧间隔，解释预期与实测之间的差别。

### 学习笔记

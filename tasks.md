# Linux 驱动开发任务清单

**主线 12 周，按每周 10–12 小时估算，共 120–144 小时。** 第 5 周完成一个普通 USB 设备的 Linux 主机驱动，第 12 周完成一个能拍到真实画面的 USB UVC 摄像头驱动。想再写板载 MIPI CSI-2 传感器驱动，就加 4 周，合计 **16 周**。

| 周次 | 到阶段末能演示什么 | 实验条件 | 资料与源码 |
| --- | --- | --- | --- |
| 第 1–2 周 | 完成 Linux Kernel Labs 字符设备实验，独立写出可读写的驱动 | Docker + QEMU | [路线图 01](./linux-driver-roadmap.md#01--linux-kernel-labs-字符设备驱动) |
| 第 3–5 周 | **作品一** · USB 回环 1,000 轮，拔出后重连可用 | 原生 Linux + Pico（RP2040） | [路线图 02](./linux-driver-roadmap.md#02--独立完成-usb-主机驱动) |
| 第 6–7 周 | 用同一个程序从 `vivid` 和自己的虚拟摄像头各采 300 帧 | Linux 虚拟机 | [路线图 03](./linux-driver-roadmap.md#03--先让一帧图像走完-v4l2) |
| 第 8–12 周 | **作品二** · 自写 UVC 驱动连续采集 300 帧实景 | 原生 Linux + USB UVC 摄像头 | [路线图 04](./linux-driver-roadmap.md#04--给一款-usb-摄像头写-uvc-驱动) |
| 第 13–16 周（选修） | 自写 IMX219 驱动输出 RAW 图像，手动调曝光 | Pi 4B + IMX219 | [路线图 05](./linux-driver-roadmap.md#05--为-imx219-写板载传感器驱动) |

每周先读指定的小节，再写代码。最后一项是本周验收，跑通后把命令和实测结果记在路线图对应的「学习笔记」里，再打勾。前两周用课程自带的内核和构建环境。第 3 周起，上游源码读 Linux **v6.18**，编译模块时用实验机当前内核的构建目录。

## 第 1–2 周　完成 Linux Kernel Labs 字符设备实验

主读 [Linux Kernel Labs 中文版《字符设备驱动程序》](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html)。点击练习编号可直接跳到题目。三道「额外练习」都做，`poll`、双进程测试和独立编写驱动是本计划加的练习。

### 第 1 周　完成练习 0–6，读写 `/dev/so2_cdev`

- [ ] 按 [so2-labs 的 WSL 说明](https://github.com/linux-kernel-labs-zh/so2-labs#快速开始)启动容器，生成 `device_drivers` 骨架，编译并登录 QEMU。记下虚拟机的 `uname -r`。
- [ ] 从「概述」读到「读取和写入」。画出设备号、`struct cdev`、`inode`、`file` 和 `file_operations` 的关系。
- [ ] [练习 0](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-13)　在课程源码中找到 `struct file`、`struct file_operations`、`generic_ro_fops` 和 `vfs_read()`。
- [ ] [练习 1](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-14)　注册和注销设备号，用 `mknod` 创建节点，对比模块加载前后的 `/proc/devices`。
- [ ] [练习 2](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-15)　故意注册已占用的设备号，解释错误码，再恢复原配置。
- [ ] [练习 3](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-16)　初始化并添加 `cdev`，实现 `open` 和 `release`，在内核日志中确认调用顺序。
- [ ] [练习 4](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-17)　用原子操作实现独占打开。第一个进程持有设备时，第二个进程打开得到 `EBUSY`，释放后能再次打开。
- [ ] [练习 5](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-18)　实现 `read`，按请求长度分段读取，更新偏移量，读到末尾返回 0。
- [ ] [练习 6](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#section-19)　实现 `write`，用新消息替换旧消息，限制复制长度，避免越过内核缓冲区。
- [ ] **验收**　向 `/dev/so2_cdev` 写入一行消息，`cat` 能原样读回一次并退出。关闭设备后能卸载模块，再加载仍能读写。

### 第 2 周　完成练习 7、三道额外练习和独立验收

- [ ] [练习 7](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#ioctl-2)　读 `ioctl` 和等待队列两节。实现 `MY_IOCTL_PRINT`，用 `so2_cdev_test` 触发并检查内核日志。
- [ ] [额外练习 1](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#ioctl-3)　实现 `MY_IOCTL_SET_BUFFER` 和 `MY_IOCTL_GET_BUFFER`，验证消息写入后能原样取回。
- [ ] [额外练习 2](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#ioctl-4)　先取消练习 4 的独占限制。用等待队列让一个进程在 `MY_IOCTL_DOWN` 上睡眠，另一个进程用 `MY_IOCTL_UP` 唤醒它。
- [ ] [额外练习 3](https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#o-nonblock)　实现 `O_NONBLOCK`，将初始数据长度设为 0。空缓冲区上的阻塞读等待写入，非阻塞读立即返回 `EAGAIN`。
- [ ] **扩展**　实现 `.poll`，与 `read` 共用等待队列和可读条件。可参考 [LKMPG §10.1](./reading/01-lkmpg.pdf)。
- [ ] **扩展**　写双进程测试，分别验证空读阻塞、写入唤醒、非阻塞空读立即失败，以及 `poll` 从超时变为可读。
- [ ] **验收**　脱离骨架，从空文件写一个最小字符设备驱动，独立完成注册、打开、读写、释放和注销。用第 1 周的消息读写测试验收。

> **选做**　想再练环形缓冲区，可以写 `/dev/xpipe` 做 1 MiB 并发传输测试。第 2 周验收通过即可进入 USB 阶段。

## 第 3–5 周　独立完成 USB 回环驱动

第 3 周前准备好 Pico 和 USB 数据线。若硬件还没到，可以先做第 6–7 周的虚拟视频实验，再回来补 USB。计划用三件设备覆盖全部方向时，可按[路线图的 Pi 回环方案](./linux-driver-roadmap.md#三件覆盖全部目标时如何复用-pi)用 Pi 4B 替代 Pico，包长改用 31 和 63 字节。

### 第 3 周　让驱动认出自己的设备

- [ ] 给 Pico 刷入 `pico-examples` 的 `sdk-2.2.0` 版 `dev_lowlevel.uf2`。用 `lsusb -v` 记录 VID、PID、接口号、Bulk IN/OUT 端点和最大包长。
- [ ] 读[内核讲义第 183–195 页](./reading/02-bootlin-kernel.pdf#page=183)，对照 `usb-skeleton.c` 的 `skel_probe` 和 `skel_disconnect` 写自己的 `usb_driver`。按实测信息匹配接口并校验端点。
- [ ] **验收**　插入 Pico 后出现 `/dev/usb_echoN`，可以打开、关闭。拔出后节点消失，重新插入能再次匹配，其他 USB 设备不受影响。

### 第 4 周　从同步收发改到异步收发

- [ ] 先用带超时的同步 Bulk 请求分别回显 1、63、64 字节。每次只写一包，读回同样长度后再写下一包。
- [ ] 用 [LDD3 USB 第 9–10 页](./reading/03-ldd3-usb.pdf#page=9)理解异步请求（URB），接口写法以 v6.18 的 `usb-skeleton.c` 为准。把读写都改成异步提交，在完成回调里记录状态和实际长度并唤醒进程。
- [ ] **验收**　随机选上述三种长度，异步回环 1,000 轮，长度和内容全部一致。用 `usbmon` 找到一次 64 字节收发的提交和完成记录。

### 第 5 周　拔掉设备，验证旧文件描述符的行为

- [ ] 画出打开的文件、USB 接口和在途 URB 分别在何时持有、释放引用。断开时禁止新提交，取消在途请求，唤醒等待者，最后一个引用释放后再回收对象。
- [ ] 让进程在没有数据时阻塞读，拔掉 Pico。读操作应在 2 秒内报错。保留旧文件描述符，重插后确认它不能操作新设备，重新打开才能回显。
- [ ] **作品一验收**　重复断开、重连 20 轮，无挂死、Oops 或 WARN。用最终版驱动重跑 1,000 轮回环，保存驱动源码、测试程序和复现命令。

## 第 6–7 周　先用虚拟摄像头跑通 V4L2

### 第 6 周　自己写一个 MMAP 采集程序

- [ ] 按路线图 03 加载 `vivid`，用 `v4l2-ctl --list-devices` 找到采集节点。先用内核文档里的 `capture.c` 跑通 MMAP 采集。
- [ ] 自己实现格式设置、申请并映射缓冲区、入队、开流、出队、重新入队、停流和释放。把设备路径和帧数做成参数。
- [ ] **验收**　自己的程序从 `vivid` 连续取出 300 帧，记录每帧的序号、时间戳和有效字节数 `bytesused`，并能保存指定帧供查看。

### 第 7 周　自己写一个生成移动彩条的驱动

- [ ] 对照 `vimc-capture.c` 注册 `video_device`，用 videobuf2（vb2）管理缓冲区。只实现单平面、无行填充的 640 × 480 YUYV，工作线程每帧移动一次彩条。
- [ ] 用第 6 周的程序切换到自己的节点。连续抓 300 帧，每帧 614,400 字节，序号递增。抽看第 1、150、300 帧，确认彩条移动。
- [ ] **验收**　连续开停流 20 轮，模拟一次启动失败后再成功采集。检查停流后驱动持有的缓冲区为零，运行 `v4l2-compliance -d /dev/videoX` 并修复适用的失败项。这里和下文的 `X` 都换成实际采集节点编号。

## 第 8–12 周　独立完成一款 USB 摄像头的 UVC 驱动

第 8 周前准备一只 UVC 摄像头，优先选支持低分辨率 YUYV 的型号。第一版只做实机支持的**一种格式、一个分辨率、一个帧率和一种传输方式**。

### 第 8 周　用系统驱动留一份对照样本

- [ ] 保留系统的 `uvcvideo`，用 `lsusb -v` 和 `v4l2-ctl -d /dev/videoX --list-formats-ext` 选模式。记录 `bcdUVC`、控制和流接口号、端点、传输方式及所选模式。
- [ ] 按 `bcdUVC` 选路线图 04 的 UVC 规范，读 §2.4.2–3、§3.7、§3.9–10。把描述符中的格式和帧索引对应到所选模式。
- [ ] **验收**　先启动 `usbmon`，再用第 6 周的程序设置模式并抓取实景。保存几帧样图，在抓包记录里找到 Probe 和 Commit 请求。

### 第 9 周　用自己的驱动接管并协商模式

- [ ] 只解绑测试摄像头的有关视频接口，保留音频等其他接口。参照 `uvc_driver.c` 认领控制和流接口，解析第 8 周用到的描述符。
- [ ] 读 UVC 主规范 §4.3.1.1，对照 `uvc_video.c` 实现 Probe/Commit，记录设备接受的格式、帧索引、帧间隔和最大负载。
- [ ] **验收**　确认视频接口绑定到自己的驱动，协商出的模式与第 8 周一致。卸载后能切回系统驱动再次出图。

### 第 10 周　持续接收视频数据

- [ ] 复用第 7 周的 V4L2 和 vb2 队列，用开流和停流控制一组 URB 的提交和取消。等时端点按带宽选择备用设置并逐包检查状态，Bulk 端点处理跨 URB 的负载。只做实机对应的分支。
- [ ] 读对应格式的 Payload 规范，在接收路径检查头长度和错误位，记录帧标识（FID）、帧结束标志（EOF）和有效负载长度。
- [ ] **验收**　连续收包 10 秒后主动停止，在途 URB 数归零。用一段日志标出两帧之间的边界，再次启动仍能收到数据。

### 第 11 周　拼出第一帧并交给用户程序

- [ ] 按 FID 变化和 EOF 拼帧，去掉负载头，检查缓冲区边界。用一段截断的测试数据验证能丢弃坏帧并从下一帧恢复。
- [ ] 把拼好的图像写入 vb2 缓冲区，设置有效长度、序号和时间戳，每帧只交还一次。确认 `/dev/videoX` 由自写驱动提供。
- [ ] **验收**　用第 6 周的程序拍下物体移动前后的图像，与第 8 周样图比较。紧密排列的 YUYV 每帧应为宽 × 高 × 2 字节，若选 MJPEG 则按实际长度逐帧解码。

### 第 12 周　测连续采集、停流和热拔插

- [ ] 用 `v4l2-ctl -d /dev/videoX --stream-mmap --stream-count=300 --stream-to=frames.bin` 采集 300 帧。移动镜头前的物体，抽查开头、中间和结尾的画面，确认顺序和帧边界正确。
- [ ] 停流和拔出时禁止重新提交 URB，取消在途请求，归还缓冲区并唤醒等待者。连续开停流 20 轮，再在采集中拔出摄像头，确认阻塞在 `DQBUF` 的进程能退出等待，重插后能重新采集，内核无新增告警。
- [ ] **作品二验收**　从未加载实验模块的状态开始，按自己写的说明完成编译、接管、采集、停流和恢复系统驱动。保留源码、测试命令、样图与已支持的模式。

**第 12 周验收通过后，普通 USB 驱动和 USB 摄像头驱动两个目标就都完成了。**

## 第 13–16 周（选修）　给 Pi 4B 写 IMX219 传感器驱动

这部分通过 I²C 配置传感器，像素经 MIPI CSI-2 传输，复用 Pi 的 Unicam 接收器和 DMA。若只想做板载摄像头，第 7 周后可直接做下面四周。

### 第 13 周　确认硬件和原厂驱动能出图

- [ ] 读[内核讲义第 132–137、204–220 页](./reading/02-bootlin-kernel.pdf#page=132)，对照 Pi 的设备树找出 I²C 地址、时钟、数据通道和接收端。[相机讲义第 27–31 页](./reading/04-bootlin-camera.pdf#page=27)用来理解媒体拓扑，板级配置以 Pi 为准。
- [ ] **验收**　断电接好模组，用原厂系统运行 `rpicam-hello --list-cameras` 确认是 IMX219。用 `media-ctl -d /dev/mediaX -p` 保存拓扑，另存一份 RAW 样本并记下模式和行步长。

### 第 14 周　让自写驱动读出芯片 ID

- [ ] 在可恢复的系统中替换原传感器驱动。写好供电、时钟、复位、I²C 读取和失败时的资源释放逻辑。
- [ ] **验收**　由自己的驱动读出芯片 ID `0x0219`，注册 V4L2 子设备，媒体拓扑中能看到传感器到 Unicam 的链路。

### 第 15 周　跑通一个 RAW10 模式

- [ ] 对照目标内核的 `imx219.c`，采用已验证的寄存器序列，仅实现 1640 × 1232 RAW10 的格式设置和开停流。
- [ ] **验收**　接收端能连续采到 RAW 帧。按实际格式和行步长解包，同一场景下遮住镜头后像素均值明显下降。

### 第 16 周　验证曝光控制和电源管理

- [ ] 实现曝光、模拟增益、水平和垂直消隐、像素率控件及运行时电源管理。改变垂直消隐后检查曝光上限是否随之更新。
- [ ] **验收**　固定光源和增益，关闭自动曝光，增大曝光后未饱和区域变亮。开停流 20 轮，确认空闲后能挂起，再开流仍能出图。

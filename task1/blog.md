(undone) USB驱动编写 (4) 第一个Linux驱动 - 字符设备驱动

---

url: https://linux-kernel-labs-zh.github.io/labs/device_drivers.html#

---

博客只记难记、容易出错的内容

# 如何区分字符设备、块设备和网络设备

在 Linux 里，区分这三类设备，主要看**驱动把设备注册到哪个内核子系统，以及内核怎样把数据交给驱动**。

| 设备类型 | 内核怎样与驱动交互 | 用户程序通常怎样访问 | 例子 |
| --- | --- | --- | --- |
| 字符设备 | 通过驱动提供的文件操作函数处理请求。数据可以是字节流、事件或图像帧 | 打开 `/dev/` 下的设备节点，调用 `read()`、`write()`、`ioctl()` 等 | 串口 `/dev/ttyS0`、摄像头 `/dev/video0` |
| 块设备 | 块设备层把读写请求交给驱动，请求里指定起始扇区和数据长度 | 通过文件系统读写文件，也可以直接打开设备节点 | 磁盘 `/dev/sda`、分区 `/dev/sda1` |
| 网络设备 | 网络子系统通过网络接口收发数据包 | 通常通过 `socket` 收发数据，网络接口一般没有对应的 `/dev/` 节点 | 有线网卡 `eth0`、无线网卡 `wlan0`、回环接口 `lo` |

在终端里也能直接区分。用 `ls -l` 查看设备节点，权限字段的第一个字符是 `c` 就是字符设备，是 `b` 就是块设备。用 `ip link show` 可以列出网络接口。

例如，摄像头一次交付 4096 字节的图像，磁盘也能一次读出 4096 字节。**摄像头驱动交付的是采集到的一帧，磁盘驱动处理的是从指定扇区开始的读写请求。** 两者的数据量可以一样，内核处理请求的方式不同。

# 主设备号和次设备号

在 UNIX 中，设备通常有一个唯一的、固定的标识符与之关联。

这种传统在 Linux 中得以保留，尽管标识符可以动态分配（出于兼容性的原因，大多数驱动程序仍然使用静态标识符）。

这个标识符由两部分组成：主设备号（major）和次设备号（minor）。

第一部分用于标识设备类型（如 IDE 硬盘、SCSI 硬盘、串口等），而第二部分用于标识设备本身（如第一个硬盘、第二个串口等）。

大多数情况下，主设备号用于标识驱动程序，而次设备号用于标识驱动程序所服务的某个物理设备。

通常情况下，一个驱动程序会有一个关联的主设备号，并负责处理与该主设备号关联的所有次设备号。

在 UNIX 系统中，用户通过特殊的设备文件访问硬件设备。这些文件被组织在 /dev 目录下，并且操作系统会将对这些文件的系统调用（如 open、 read、 write、 close、 lseek、 mmap 等），重定向到与物理设备关联的设备驱动程序。设备驱动程序是与硬件设备交互的内核组件（通常是一个模块）。

```bash
$ ls -la /dev/hda? /dev/ttyS?
brw-rw----  1 root disk    3,  1 2004-09-18 14:51 /dev/hda1
brw-rw----  1 root disk    3,  2 2004-09-18 14:51 /dev/hda2
crw-rw----  1 root dialout 4, 64 2004-09-18 14:52 /dev/ttyS0
crw-rw----  1 root dialout 4, 65 2004-09-18 14:52 /dev/ttyS1
```

如上例所示，可以使用 ls 命令找到设备类型信息。特殊字符文件在命令输出的第一列中通过字符 c 进行标识，块类型则通过字符 b 进行标识。在结果的第 5 和第 6 列中，可以看到每个设备的主设备号和次设备号。

某些主设备号是静态分配给设备的（可以在内核源代码的 Documentation/admin-guide/devices.txt 文件中查看）。选择新设备的标识符时，你可以使用两种方法：静态方法（选择一个尚未被使用的数字）或动态方法。/proc/devices 目录中列出了已加载的设备，以及其主设备号。

要创建设备类型文件，请使用 mknod 命令；该命令的参数为设备的类型 (block 或 character)、主设备号和次设备号 (mknod name type major minor)。因此，要想创建一个名为 mycdev、主设备号为 42、次设备号为 0 的字符设备，可以使用以下命令：

```bash
# sudo mknod /dev/mycdev c 42 0
```

要创建名为 mybdev、主设备号为 240 并且次设备号为 0 的块设备，请使用如下命令：

```bash
# sudo mknod /dev/mybdev b 240 0
```

# 字符设备的数据结构

在内核中，字符设备由 struct cdev 结构表示，该结构用于在系统中注册字符设备。大多数驱动程序操作都用到了三个重要的结构:
- struct file_operations
- struct file
- struct inode。

## struct file_operations

如上所述，字符设备驱动程序接收用户对设备类型文件的原始系统调用。

因此，要想实现字符设备驱动程序，我们就需要实现特定于文件的系统调用，例如 open、 close、 read、 write、 lseek 以及 mmap 等。

<font color="red">测试驱动的用户态程序，它会调用 open()、read()、close()</font>

这些操作在 struct file_operations 结构的字段中描述：

```c
#include <linux/fs.h>

struct file_operations {
    struct module *owner;
    loff_t (*llseek) (struct file *, loff_t, int);
    ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);
    ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *);
    [...]
    long (*unlocked_ioctl) (struct file *, unsigned int, unsigned long);
    [...]
    int (*open) (struct inode *, struct file *);
    int (*flush) (struct file *, fl_owner_t id);
    int (*release) (struct inode *, struct file *);
    [...]
```

可以看出，函数的签名与用户使用的系统调用不同。操作系统位于用户和设备驱动程序之间，其简化了设备驱动程序的实现。

open 函数不接收参数路径或控制文件打开模式的各种参数。同样， read、 write、 release、 ioctl、 lseek 的参数也不包括文件描述符。相反，这些例程接收两个结构作为参数： file 和 inode。这两个结构都从不同的角度表示文件。

<font color="red">我们写的驱动程序，是要实现 file_operations 里这些回调函数的，但测试驱动的用户态程序使用的是 open / read / close 等系统调用</font>

## 所提供操作的大多数参数具有直接的含义：
- file 和 inode 标识设备类型文件；
- size 是要读取或写入的字节数；
- offset 是要读取或写入的位移（将相应地更新）；
- user_buffer 是要读取/写入的用户缓冲区；
- whence 是寻找的方式（搜索操作开始的位置）；
- cmd 和 arg 是由用户发送到 ioctl（IO 控制）调用的参数。

补充 --- start

ioctl() 和驱动的关系，跟 read() 和驱动的关系一样：用户态调用 ioctl()，内核找到对应的设备驱动，再调用它在 file_operations 里注册的 .unlocked_ioctl 回调。

比如，你写了一个 LED 驱动，希望测试程序能打开灯。可以约定一个命令 LED_SET_STATE：
```c
int on = 1;
ioctl(fd, LED_SET_STATE, &on);
```
- fd 告诉内核要操作哪个已打开的设备。
- cmd 就是 LED_SET_STATE，告诉驱动要执行什么操作。
- arg 在这里是 &on，指向这条命令需要的参数。驱动从用户空间读出 1，然后点亮 LED。
所以第 97 行说的 cmd 和 arg，就是从用户态一路传到驱动回调的命令和参数。你写驱动时，在回调里处理自己支持的命令。

补充 --- end

## inode 和 file 结构

inode 代表文件系统视角中的文件。inode 的属性包括文件大小、权限和相关时间。单个 inode 在文件系统中唯一标识一个文件。

file 结构仍然代表单个文件，但更接近用户的视角。file 结构的属性中，有 inode、文件名、文件打开属性和文件位置等。在给定时间内，所有打开的文件都有一个关联的 file 结构。

为了更好的理解 inode 和 file 之间的区别，我们可以使用面向对象编程的类比：如果我们将 inode 视为一个类，那么文件就是对象，即 inode 类的实例。inode 表示文件的静态映像（inode 没有状态），而 file 表示文件的动态映像（file 具有状态）。

回到设备驱动程序，这两个实体几乎总是有标准的使用方式：inode 用于确定操作执行的设备的主设备号和次设备号，而 file 用于确定文件的打开标志，还可以保存和（稍后）访问私有数据。

file 结构包含许多字段，其中包括：

- f_mode，指定是读取 (FMODE_READ) 还是写入 (FMODE_WRITE)；
- f_flags，指定文件的打开标志 (O_RDONLY、 O_NONBLOCK、 O_SYNC、 O_APPEND、 O_TRUNC 等)；
- f_op，指定与文件关联的操作（指向 file_operations 结构的指针）；
- private_data，一个指针，程序员可以用来存储特定于设备的数据；该指针将被初始化到程序员分配的内存位置。
- f_pos，文件内的偏移量。

inode 结构包含许多信息，其中包括一个 i_cdev 字段，它是一个指向定义字符设备的结构的指针（如果 inode 对应于字符设备）。

# 实现操作

为了实现设备驱动程序，建议创建一个包含有关设备信息和模块使用的信息的结构体。如果是字符设备驱动程序，则结构体将包含一个指向设备的 cdev 结构体字段。下面的示例使用了名为 my_device_data 的结构体：

```c
#include <linux/fs.h>
#include <linux/cdev.h>

struct my_device_data {
    struct cdev cdev;
    /* 数据从这里开始 */
    //...
};

static int my_open(struct inode *inode, struct file *file)
{
    struct my_device_data *my_data;

    my_data = container_of(inode->i_cdev, struct my_device_data, cdev);

    file->private_data = my_data;
    //...
}

static int my_read(struct file *file, char __user *user_buffer, size_t size, loff_t *offset)
{
    struct my_device_data *my_data;

    my_data = (struct my_device_data *) file->private_data;

    //...
}
```

名为 my_device_data 的结构包含与设备相关的数据。cdev 字段 (cdev 类型)对应字符设备，用于在系统中记录和识别设备。可以使用 inode 结构的 i_cdev 字段（使用 container_of 宏）找到指向 cdev 的指针。可以在打开文件时，在 file 结构的 private_data 字段中存储可用于 read、 write、 release 等函数的信息。

# 字符设备的注册和注销

要想注册和注销设备，你需要指定主设备号和次设备号。dev_t 类型用于保存设备的标识符（包括主设备号和次设备号），其可以通过使用 MKDEV 宏来获取。

要想完成设备标识符的静态分配和释放，可以使用 register_chrdev_region 和 unregister_chrdev_region 函数：

```c
#include <linux/fs.h>

int register_chrdev_region(dev_t first, unsigned int count, char *name);
void unregister_chrdev_region(dev_t first, unsigned int count);
```

建议将设备标识符动态分配给 alloc_chrdev_region 函数。

以下程序准备了 my_minor_count 个设备，从 my_major 主设备号和 my_first_minor 次设备号开始（如果次设备号的最大值溢出了，就会切换到下一个主设备号）：

```c
#include <linux/fs.h>
...

err = register_chrdev_region(MKDEV(my_major, my_first_minor), my_minor_count,
                             "my_device_driver");
if (err != 0) {
    /* 报告错误 */
    return err;
}
...
```

在分配标识符之后，字符设备需要进行初始化（使用 cdev_init 函数），并通知内核（使用 cdev_add 函数）。只有在设备准备好接收调用时才能调用 cdev_add 函数。使用 cdev_del 函数可以移除设备。

```c
#include <linux/cdev.h>

void cdev_init(struct cdev *cdev, struct file_operations *fops);
int cdev_add(struct cdev *dev, dev_t num, unsigned int count);
void cdev_del(struct cdev *dev);
```

以下程序注册并初始化 MY_MAX_MINORS 个设备：

```c
#include <linux/fs.h>
#include <linux/cdev.h>

#define MY_MAJOR       42
#define MY_MAX_MINORS  5

struct my_device_data {
    struct cdev cdev;
    /* 数据从这里开始 */
    //...
};

struct my_device_data devs[MY_MAX_MINORS];

const struct file_operations my_fops = {
    .owner = THIS_MODULE,
    .open = my_open,
    .read = my_read,
    .write = my_write,
    .release = my_release,
    .unlocked_ioctl = my_ioctl
};

int init_module(void)
{
    int i, err;

    err = register_chrdev_region(MKDEV(MY_MAJOR, 0), MY_MAX_MINORS,
                                 "my_device_driver");
    if (err != 0) {
        /* 报告错误 */
        return err;
    }

    for(i = 0; i < MY_MAX_MINORS; i++) {
        /* 初始化 devs[i] 字段 */
        cdev_init(&devs[i].cdev, &my_fops);
        cdev_add(&devs[i].cdev, MKDEV(MY_MAJOR, i), 1);
    }

    return 0;
}
```

以下代码删除并注销它们：

```c
void cleanup_module(void)
{
    int i;

    for(i = 0; i < MY_MAX_MINORS; i++) {
        /* 释放 devs[i] 字段 */
        cdev_del(&devs[i].cdev);
    }
    unregister_chrdev_region(MKDEV(MY_MAJOR, 0), MY_MAX_MINORS);
}
```

注解 --- start
my_fops 结构的初始化使用了 C99 标准中的按名称初始化成员的方法（参见指定初始化器和 file_operations 结构）。未在此初始化中显式出现的结构成员将被设置为其类型的默认值。例如，在上述初始化之后，my_fops.mmap 将为 NULL。
注解 --- end

# 访问进程地址空间

设备的驱动程序是应用程序与硬件之间的接口。因此，我们经常需要访问用户空间数据。直接访问用户空间数据是不可行的（通过解引用用户空间指针）。直接访问用户空间指针可能导致不正确的行为（根据体系结构，用户空间指针可能无效或映射到内核空间）、内核 oops（用户态指针可能引用非驻留内存区域）或安全问题。请通过调用下面的宏/函数来正确访问用户空间数据：

```c
#include <asm/uaccess.h>

put_user(type val, type *address);
get_user(type val, type *address);
unsigned long copy_to_user(void __user *to, const void *from, unsigned long n);
unsigned long copy_from_user(void *to, const void __user *from, unsigned long n);
```

这些宏/函数成功后返回 0，错误时返回其他值，并具有以下作用：

- put_user 将值 val 存储到用户空间地址 address；类型可以是 8 位、16 位、32 位，也可以是 64 位（最大的支持类型取决于硬件平台）；
- get_user 类似于前一个函数，只是将值设置为与用户空间地址 address 处的值相同的值；
- copy_to_user 从 from 引用的内核空间地址开始复制 n 字节到由 to 引用的用户空间地址；
- copy_from_user 从 from 引用的用户空间地址开始复制 n 字节到由 to 引用的内核空间地址；

以下是这些函数的常用代码示例：
```c
#include <asm/uaccess.h>

/*
* 将最多 size 字节复制到用户空间。
* 成功则返回 0，错误则返回其他值。
*/
if (copy_to_user(user_buffer, kernel_buffer, size))
   return -EFAULT;
else
   return 0;
```

------------------



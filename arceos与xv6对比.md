#### apps目录

- 相当于`xv6-riscv/user`目录下的各个应用程序

#### crates目录

##### driver_block

- 只实现了ramdisc，对应`ramdisk.c`。

##### spinlock

- 自旋锁，对应`spinlock.c`

#### modules目录

##### axconfig

- 平台相关的常量。

##### axdisplay

- 显示，xv6-riscv无对应代码。

##### axdriver

- 是对`crates/driver_xxx`的抽象，其中`driver_virtio`包含了对virtio块设备的驱动，实际上是调用了外部仓库`virtio-drivers.git`。这个外部仓库对应了`virtio_disk.c`。

##### axfs

- 是对外部库`rust-fatfs`的封装，对应`bio.c, log.c, fs.c, file.c, stat.h`

##### axhal, axalloc

- 串口驱动：`platform/qemu-virt-riscv/console.rs, platform/qemu-virt-aarch64/pl011.rs, platform/pc-x86/uart16550.rs`，相当于`console.c, uart.c`。
- 内存管理：`mem.rs`，对应了`kalloc.c, vm.c`。
- 硬件平台的初始化：`platform_init()`， 相当于`start.c`里的`timerinit()`和`start().w_sie()`。
- 中断管理：`irq.rs`，相当于`trap.c`。
- 启动代码：`boot.rs`，相当于`entry.S`。
- 链接脚本：`linker_riscv64.lds`，相当于`kernel.ld`。

##### axlog

- 日志系统，xv6-riscv无对应代码，但`printf.c`实现了其部分功能。

##### axnet

- 网络栈，xv6-riscv无对应代码。

##### axruntime

- `rust_main()`是unikernel的总控函数，相当于`main.c`里的`main()`函数。

##### axsync

- 自旋锁与互斥锁的接口。

##### axtask

- 任务管理，相当于`proc.c, proc.h`。

#### scripts目录

- make目录下是Makefile的脚本，test目录用于测试各个app

#### tools目录

- 只有一个deptools，似乎用来检查依赖关系

#### ulib目录

- 相当于`xv6-riscv/user`目录下的`user.h, ulib.c, string.c`

### arceos没有的功能

#### 生成userland

- 宏内核需要userland，对应`xv6-riscv/mkfs`目录。arceos也有此功能，对应`axfs/resources/create_test_img.sh`。

#### userinit

生成第一个用户进程，在`proc.c`。arceos没有此功能。

#### 系统调用

`exec.c, syscall.c, syscall.h, sysfile.c, sysproc.c`

#### 特权级切换

`trampoline.S`

#### 睡眠锁

`sleeplock.c, sleeplock.h`

#### 管道

`pipe.c`

#### 架构相关的定义与操作

`riscv.h`

#### PLIC

`plic.c`
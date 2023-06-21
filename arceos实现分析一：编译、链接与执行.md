#### 编译过程概述

1. 输入`make A=apps/c/helloworld ARCH=riscv64 run`

   变量`A`既是应用程序源码所在目录，也是最终镜像的存放目录。

   变量`ARCH`将影响目标平台和编译工具链。

   目标`run`的意思是即构建也运行。(build和justrun)

2. 构建的对象是`$(OUT_BIN)`

   `$(OUT_BIN)`是从`$(OUT_ELF)`执行strip而来

   `$(OUT_ELF)`生成方式依据app源码而不同：

   - 如果是Rust app，在`_cargo_build`对象里调用`cargo_build`得到`$(OUT_ELF)`，`cargo_build`函数定义在`cargo.mk`，是一条`cargo rustc`命令。

   - 如果是C app，在`_cargo_build`对象里调用`cargo_build`先生成Rust库`liblibax.a`，再调用gcc生成C库`libc.a`，最后再调用`lld`把`liblibax.a`、`libc.a`和应用程序链接为`$(OUT_ELF)`。

3. `justrun`对象调用`run_qemu`，定义在`qemu.mk`

   其中最重要的是用`-kernel`来指定要运行的镜像

#### 链接过程

链接脚本`linker_riscv64.lds`指定了链接规则，其中`ENTRY(_start)`使得裸机程序可以从`_start`标记开始执行，而不是从`main`函数开始执行。

#### 模块化的实现规则

使用了Rust语言提供的功能，在`Cargo.toml`里通过指定`features`来包含不同的模块。

模块之间的依赖关系是单向的，上层可依赖本层或下层，但下层不能依赖上层，且同层之间不允许循环依赖。

#### 执行过程

1. `_start`：设置栈，初始化启动页表，初始化mmu，调用`rust_entry`。
2. `rust_entry`：清空bss，初始化cpu，设置trap向量，调用`rust_main`。
3. `rust_main`：
   1. 打印LOGO，
   2. 打印系统信息，
   3. 初始化日志系统，
   4. 打印内存布局
   5. 初始化内存分配器
   6. 初始化内核页表
   7. 初始化平台设备
   8. 初始化调度器
   9. 初始化驱动程序、文件系统、网络、显示等
   10. 开启smp
   11. 初始化中断
   12. 调用`main`
4. `main`：打印hello信息。
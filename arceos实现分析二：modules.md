### 简介

模块以ax开头，表明它们的设计与arceos内核是绑定的。要严格控制模块的数量。目前有11个模块。

### 与OS的设计紧耦合

#### axruntime

必选。启动、初始化、组件总体管控。

- 是模块里的最顶层模块，是其它模块的管理者，为上层应用提供了运行时支持。其中`rust_main()`是总控函数。

#### axlog

必选。控制日志的打印。

- 实现了`Logger`结构体，向上提供了`init(), set_max_level()`函数。

#### axhal

必选。硬件抽象层。提供跨平台的统一的API。

- arch模块，依据架构选择对应的模块。模块里包含架构相关的操作，比如上下文切换、中断等。
- platform模块，依据硬件平台选择对应的模块。模块里包含启动代码和平台初始化代码。
- cpu模块，包含cpu相关的操作。
- irq，中断。
- mem，内存。
- paging，分页。
- time，时间相关。
- trap，自陷。

#### axconfig

必选。平台相关的常量与内核参数。

- 按架构和平台选择对应的文件，该文件包含了硬件相关的常量。

#### axtask

可选。提供多任务或多线程支持。

- api_s模块，单任务情况下的顶层api支持。
- api模块，多任务情况下的顶层api支持。
- run_queue模块，操作运行队列。
- wait_queue模块，操作等待队列。
- task模块，对任务的抽象与操作。
- timer模块，对计时器的操作。

#### axsync

可选。

- 提供同步原语。目前支持互斥锁和自旋锁。封装了crates里的`spinlock`，互斥锁是自己实现的。

#### axnet

可选。网络栈。

- 是对smoltcp的封装。提供`init_network()`函数来代表网络设备。

#### axfs

可选。文件系统。

- 是对axdriver里`AxBlockDevice`，和crate层里`axfs_*`的封装。对上层提供了`init_filesystems()`函数。
- root模块提供了文件系统根目录下的操作。
- fopts模块提供了底层的文件系统操作。
- dev模块提供了对磁盘的操作。
- api模块提供了高层的文件系统操作。
- fs模块代表了具体的文件系统。

### 对crates的封装

#### axalloc

可选。是对allocator的简单封装。对内存进行动态分配。

- 创建了一个`GlobalAllocator`的结构体，是对crate层里内存分配器的封装。对ulib层表现为`global_allocator()`函数，代表了一个全局的`GlabalAllocator`实体。
- `GlobalAllocator`提供的操作有：分配和释放内存、分配和释放页、可用页或可用内存查询、已用页或已用内存查询。

#### axdriver

可选。提供设备驱动，如网络、存储、图形等。

- 创建了一个`AllDevices`结构体，是对crate层里`driver_*`的封装。对上层表现为`init_drivers()`函数。
- bus模块提供主要是提供了`probe_bus_devices()`方法。
- structs模块主要是提供了`AxDeviceEnum`类型。
- drivers模块主要是提供了注册驱动的函数。
- dummy模块提供了伪设备，伪设备都是不可操作的。
- macros模块提供了一些宏的定义。
- prelude模块预加载了一些traits和类型。
- virtio模块是对`driver_virtio`的封装。

#### axdisplay

可选。图形显示。

- 仅是对`axdriver`里`AxDisplayDevice`的简单封装。对ulib层表现为`init_display(), framebuffer_info(), framebuffer_flush()`。
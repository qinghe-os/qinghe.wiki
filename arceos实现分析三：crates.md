### 简介

是与OS的设计无关的公共组件。应尽量增加crates的数量。目前有29个crates。

### 文件系统

#### axfs_vfs

#### axfs_ramfs

### 内存分配

#### allocator

被axalloc模块调用

#### buddy

#### slab

### 调度

#### scheduler

被axtask模块调用

#### FIFO

#### RR

### 设备驱动

#### driver_blk

被axdriver模块调用

#### driver_net

被axdriver模块调用

#### driver_virtio

#### e1000

### 网络协议栈

#### smoltcp

被axnet模块调用

#### lwip_rust

被axnet模块调用

### 其它

#### linked_list

#### page_table

#### page_table_entry

#### percpu_macros
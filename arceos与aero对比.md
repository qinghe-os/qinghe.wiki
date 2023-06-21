#### crates目录

对应`drivers`目录，其中`drm`目录是gpu驱动，drm意为直接渲染管理。

#### modules目录

##### axdriver

对应`net`目录。

##### axfs

对应`fs`目录。

##### axhal, axalloc

硬件抽象层，对应`arch, mem`目录。

> 虽然有arch和platform两个底层模块，但实际上platfom应该是没有必要存在的。platform是通过设备树来定义的，或应该有uefi的支持。

##### axlog

对应`logger.rs`

##### axnet

对应`socket`目录。

##### axruntime

对应`main.rs`

##### axsync

对应`utils/sync.rs`

### arceos没有的功能

#### userland

`userland`目录

#### 系统调用

`syscall`目录
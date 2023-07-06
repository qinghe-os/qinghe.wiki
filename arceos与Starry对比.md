#### Starry的两种内核模式

在`Makefile`里`APP`变量的值决定了使用哪种内核。

- 当值为`apps/syscall/junior`的时候，使用宏内核。因为`make`命令会调用`cargo rustc`的时候使用参数`--manifest-path apps/syscall/junior/Cargo.toml`，而那个`Cargo.toml`文件里会依赖`ulib/starry_libax`，`starry_libax`的`Cargo.toml`里的`[features]`列表下有`deafult = ["macro"]`，又有`macro = ["axruntime/macro", "fs"]`。这样`macro`属性就在内核的模块里传递开了。
- 当值不是`apps/syscall/junior`，在`Cargo.toml`里依赖的是`ulib/libax`，`libax`的`Cargo.toml`文件里并没有定义`macro`属性，不会向内核传递`macro`属性。
- Starry现在依然是内核进程。
- `junior`程序只是在执行`starry_libas::test::run_testcases()`。
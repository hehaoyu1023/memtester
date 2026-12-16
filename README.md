# memtester 多线程内存测试版

当前版本：**4.6.0**

本项目基于 [jnavila/memtester](https://github.com/jnavila/memtester)，在原有内存测试功能上增加了多线程执行能力，适用于 Linux 服务器内存压力与故障筛查。

## 功能

- 执行 memtester 原有的一组内存数据读写测试。
- 使用 `-j N` 指定并行工作线程数；默认 `1`，即单线程。
- 测试内存总量由所有工作线程共同处理，线程使用互不重叠的内存区间。
- Stuck Address（固定地址）检查仍按原逻辑对整块测试内存执行。
- 支持指定测试轮数；不指定时持续循环，直到中断。

多线程会提高内存带宽和系统负载，但用户态测试无法直接指定或保证覆盖某一根 DIMM、内存通道或物理地址。ECC 错误的采集与定位应同时查看系统固件/BMC 的 SEL、Linux EDAC/RAS 记录等平台信息。

## 编译

建议在目标 Linux 发行版上编译和验证。本项目使用 pthread，构建配置会将线程库选项加入链接过程。

```sh
make clean
make
```

在 openEuler 22.03 上可先确保已安装 GCC、Make 和 glibc 开发文件，再执行上述命令。编译完成后生成当前目录下的 `memtester`。

## 发布包

当前发布包面向 `aarch64`（ARM64）Linux，包含可执行文件、man 手册、README 和许可证文件。请确认服务器架构为 AArch64 后再使用。

## 用法

```text
memtester [-j threads] [-p physaddr [-d device] [-u]] <memory>[B|K|M|G] [loops]
```

- `-j threads`：并行工作线程数，范围为 1 到 256，默认 1。
- `<memory>`：总测试内存大小；默认单位为 MiB，可使用 `B`、`K`、`M`、`G` 后缀。
- `[loops]`：完整测试轮数；省略时持续运行。
- `-p physaddr`：从指定物理地址映射测试。仅用于确认可安全覆盖的专用设备或内存区域。
- `-d device`：与 `-p` 配合，指定映射的设备文件；默认 `/dev/mem`。
- `-u`：配合物理地址模式使用，具体行为见 `memtester(8)`。

例如，测试 8 GiB 内存、4 个线程、运行 3 轮：

```sh
sudo ./memtester -j 4 8G 3
```

也可以使用安装后的命令：

```sh
sudo memtester -j 4 8192M 3
```

## 注意事项

测试会覆盖所分配的内存内容。请关闭重要业务并为操作系统及其他进程预留足够内存；不要把整机可用内存都交给测试程序。建议先从较小内存量、较少线程开始，再逐步增加。锁页失败时程序可能仍继续运行，但测试速度和有效性可能受到影响。

`-p` 物理地址模式风险更高：错误地址可能覆盖内核或正在使用的内存并导致系统崩溃。只有在已确认该地址范围可安全写入时才使用。

此工具用于发现内存数据读写异常，不会替代 BIOS/UEFI 内存诊断，也不能单独证明每条 DIMM 均被独立、完整地覆盖。服务器 ECC 纠错/不可纠错事件请结合 EDAC/RAS、内核日志及 BMC/固件记录判断。

## 许可证与来源

本项目沿用上游 memtester 的 GPL-2.0-only 许可，详见 [COPYING](COPYING)。原始项目及源码来源：

- [jnavila/memtester](https://github.com/jnavila/memtester)
- 上游作者与版权信息见源码文件头及项目文档。

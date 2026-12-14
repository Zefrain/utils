# utils

面向 Linux 的 C 静态库和维护工具。CMake 里保留了 macOS 和 Windows 的库路径，但核心接口只支持 Linux；能编译不等于能运行。

## 使用边界

库中有读取 Linux DMI 标识、向配置的服务发送设备与进程信息，以及按响应处理进程的逻辑。只在你有权限管理的测试环境中运行，使用自己控制的测试服务和虚构数据。不要把真实设备标识、地址、凭据或进程清单贴到公开 Issue。仓库也包含独立的 `git-auto-tag` 脚本；它涉及标签和 Release 的变更，不属于常规构建或测试步骤。

## 在 Ubuntu / Debian 上构建

安装 C 编译工具、CMake 和 libcurl 开发包。仓库按操作系统和架构选择预编译的 gtgo 静态库。

```bash
sudo apt update
sudo apt install build-essential cmake libcurl4-openssl-dev
cmake -S . -B build
cmake --build build
```

构建产物位于 `build/lib/` 和 `build/bin/`。如果配置失败，记录 Linux 发行版、CPU 架构、编译器、CMake 和 libcurl 版本，以及第一条配置或链接错误。

## 复现与测试

现有 CTest 用例会启动本地 Go 测试服务，然后运行 C 测试程序。执行前需要安装 Go。由于测试会接触机器标识和进程相关逻辑，请只在可销毁的 Linux 虚拟机中以普通用户身份运行，不要在生产机执行。先用 `ctest -N` 列出测试；确认环境后再运行。

```bash
cd build
ctest -N
ctest --output-on-failure
```

若测试启动失败，先检查 Go 是否可用、本地测试端口是否冲突，以及测试结束后服务进程是否已退出。CTest 日志位于 `build/Testing/Temporary/`；分享前先脱敏。

## 贡献与维护

- [提交 Issue](https://github.com/Zefrain/utils/issues/new) 时，请注明提交版本、系统和架构，并附最小复现步骤、实际输出和预期结果。用合成数据代替设备或服务的真实记录。
- 修复尽量一次对应一个问题；涉及 Linux 运行行为时，说明测试环境、验证过的路径和未验证的范围。
- 维护重点：先让本地集成测试能稳定启动和退出，再减少对真机标识和真实进程的依赖。这是后续工作，不是仓库现在已实现的功能。

许可证：[MIT](LICENSE)。

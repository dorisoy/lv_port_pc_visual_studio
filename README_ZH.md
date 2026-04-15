# LVGL Windows Visual Studio 移植版本

![截图](Screenshot.png)

## 简介

这是一个预配置好的 Visual Studio 项目，用于在 Windows PC 上体验 LVGL。
该项目仅依赖 Win32 API、C 运行时和 C++ STL，因此你无需安装任何额外依赖即可编译。

本项目目前使用 Visual Studio 2022 维护。它在 Visual Studio 2019 和 2017 上可能无需修改也能正常工作，
但我们不主动支持这些旧版本，因此在报告任何 bug 之前，请先使用 Visual Studio 2022 安装并测试。

**本项目面向 Visual Studio，而非 Visual Studio Code。**

克隆、构建和运行应用程序的说明见下文。

## 已知问题

- `lv_conf.h` 中的 `LV_MEM_SIZE` 宏应设置为 128 KiB 或更大，否则在使用 64 位模拟器时可能会遇到内存不足问题。
  - 注意：在本项目中，该值已设置为 256 KiB。
- 用户需要检查 Visual Studio 中选择的目标平台，因为模拟器项目支持 ARM64，而 Visual Studio 会因字母顺序优先选择 ARM64。

## 支持的特性

### 所有模式

- 仅依赖 Win32 API、C 运行时和 C++ STL。
- 原生支持 x86、x64 和 ARM64 Windows。
- 支持使用 [VC-LTL](https://github.com/Chuyu-Team/VC-LTL) 工具链编译，使二进制文件大小接近 MinGW 编译的效果。
- 支持 LVGL 指针、键盘和编码器设备集成。
- 支持 Windows 触摸输入。
- 支持 Windows 输入法集成输入。
- 支持 Per-monitor DPI 感知（V1 和 V2）。

### 模拟器模式特有

- 专为 LVGL 仿真场景设计。
- 始终保持 LVGL 显示分辨率不变，以尽可能模拟生产设备上将看到的 UI 布局。
- 当 Windows DPI 缩放设置更改时，Windows 后端会拉伸显示内容。
- 集成 FreeType。

### 桌面应用模式特有

- 专为 Windows 桌面应用程序开发场景设计。
- 支持窗口大小调整，LVGL 显示分辨率会随之改变。
- 当 Windows DPI 缩放设置更改时，LVGL 显示的 DPI 值也会相应改变。

## 如何克隆

本仓库将其他必要的 LVGL 软件仓库作为 
[git 子模块](https://git-scm.com/book/en/v2/Git-Tools-Submodules) 包含在内。
普通的 `git clone` 命令不会拉取这些子模块，但它们是必需的。以下是几种拉取子模块的方法。

### 一步到位

此命令将一次性克隆 `lv_port_pc_visual_studio` 仓库及其所有子模块。

```
git clone --recurse-submodules https://github.com/lvgl/lv_port_pc_visual_studio.git
```

### 先克隆主仓库，再拉取子模块

如果你已经克隆了主仓库，可以通过第二条命令拉取子模块。两条命令如下：

```
git clone https://github.com/lvgl/lv_port_pc_visual_studio.git
cd lv_port_win_visual_studio
git submodule update --init --recursive
```

### 保持克隆内容最新

如果你已经克隆了本仓库，并希望拉取最新更改，需要分两步完成。
第一步拉取主仓库的更新（包括对子模块引用的更新），
第二步将子模块的代码更新到与引用匹配的版本。
所需的两条命令如下，请在主仓库目录下运行（顶层 `lv_port_pc_visual_studio` 目录即可）。

```
git pull
git submodule update --init --recursive
```

如果你 fork 了本仓库，则需要采用不同的、更复杂的流程来同步上游更新。

## 如何构建与运行

在 Visual Studio 中打开 `LVGL.sln` 解决方案文件。
将 `LvglWindowsSimulator` 项目设为启动项目，然后点击顶部工具栏的 `Local Windows Debugger` 按钮。
包含的项目将被编译并运行，从命令行窗口启动。

## 体验各种功能

在 [LvglWindowsSimulator.cpp](LvglWindowsSimulator/LvglWindowsSimulator.cpp) 文件中有一系列可选的测试应用程序。
每个测试或演示都通过单个函数调用启动。默认情况下运行的是 `lv_demo_widgets` 函数，
但你可以注释掉它并选择其他任意函数进行编译和运行。

使用这些示例来开始在模拟器中构建你自己的应用程序测试代码。

## 关于版本的说明

本仓库的子模块引用会在 LittlevGL 核心 
[lvgl](https://github.com/lvgl/lvgl) 项目发布新的主要版本后不久进行更新。
当子模块更新时，会添加一个与此仓库匹配的版本标签。
偶尔也会进行小幅版本更新。

如果你需要拉取子模块中更新的 bug 修复，你需要自行更新引用。
如果子模块中新增或删除了源文件，Visual Studio 项目可能需要进行相应调整。
请参阅提交日志中关于子模块更新及相关 Visual Studio 文件变更的示例以获取指导。

## 文档

- [ARM32 支持移除通知](Documents/Arm32SupportRemovedNotice.md)
- [如何同步 LVGL 相关子模块](Documents/HowToSynchronizeLvglRelatedSubmodules.md)

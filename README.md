# 异环启动桥接器（Neverness to Everness Launch Bridge）

`NevernessToEvernessLaunchBridge.exe` 是使用 C++20 和原生 Win32 API 开发的 Windows x64 桥接器，基于 [Clearlove0923/GameLaunchBridges](https://github.com/Clearlove0923/GameLaunchBridges) 中的异环桥接器 v1.1 修改。正式产物静态链接 MSVC 运行库，不依赖 .NET、Python 或额外 VC++ Runtime。

> **修改版说明**：本仓库只包含异环（Neverness to Everness）桥接器，是独立维护的修改版，与原项目作者无关，也未获其官方背书；原项目及代码版权归原作者所有。主要改动是新增**待更新资源快速检测**（上游 issue [#3](https://github.com/Clearlove0923/GameLaunchBridges/issues/3)、PR [#4](https://github.com/Clearlove0923/GameLaunchBridges/pull/4)）：等待资源检查时，若本次官方日志出现 `patcherVersionInfoGetted` 版本号不一致（如 `[fhd]1.6.7 --> 1.6.8`），立即停止隐藏、恢复官方启动器窗口并弹窗提示先完成更新，不再空等 120 秒超时；仍不自动下载或安装更新。详见 [`NevernessToEverness/README.md`](NevernessToEverness/README.md) 和 [`docs/NevernessToEvernessLaunchBridge.md`](docs/NevernessToEvernessLaunchBridge.md)。

## 目录结构

- `NevernessToEverness/`：桥接器源码（`src/`）、配置示例（`examples/`）、构建脚本（`build.ps1`）、测试（`tests/`）、图标与采集工具（`tools/`）。
- `docs/NevernessToEvernessLaunchBridge.md`：实现原理、日志、更新边界和修改说明。
- `.github/workflows/nte-build.yml`：GitHub Actions 自动编译工作流。

## 构建与自动编译

推送到 `main`、推送 `nte-*` 标签或在 Actions 页面手动触发 `Build Neverness to Everness bridge` 工作流时，GitHub Actions 会在 `windows-latest` 上使用 MSVC 编译并运行 `NevernessToEverness/tests/Test-Bridge.ps1`，通过后上传产物 `NevernessToEvernessLaunchBridge-fixed`（即 `NevernessToEverness/Release/NevernessToEvernessLaunchBridge.exe`）。

本地构建需要 Visual Studio 2022 Build Tools，包含“使用 C++ 的桌面开发”、Windows SDK 和 CMake：

```powershell
cd NevernessToEverness
.\build.ps1
.\tests\Test-Bridge.ps1
```

`build.ps1` 默认使用仓库内的多尺寸 ICO；需要从官方入口重新提取图标时可加 `-GameExe "<官方安装根目录>\NTELauncher.exe"`。产物位于 `NevernessToEverness\Release\NevernessToEvernessLaunchBridge.exe`。

## 使用与配置

桥接器包含管理员权限清单，启动时会出现一次 UAC：

```powershell
.\NevernessToEverness\Release\NevernessToEvernessLaunchBridge.exe --install-root "<官方安装根目录>"
```

把 EXE 放到官方安装根目录（或任意子目录）时可直接双击。Steam 启动项可写为：

```text
"<异环安装根目录>\NevernessToEvernessLaunchBridge.exe" %command%
```

`--validate` 仅验证路径与配置，`--no-dialog` 禁止错误窗口，`--config <路径>` 加载可选 INI。示例配置位于 `NevernessToEverness/examples/NevernessToEvernessLaunchBridge.ini`。日志写入 EXE 同级的 `NevernessToEvernessLaunchBridge-log/NevernessToEvernessLaunchBridge.log`，保留最近 7 天。

## 启动流程摘要

官方入口以 `/launcher /directly` 启动 `NTEGame.exe`，先完成本地游戏资源检查；用户点击“开始游戏”后，启动器从 `Client` 工作目录启动 `HTGame.exe`。桥接器隐藏启动官方启动器，从本次启动器日志确认资源就绪后通过 MSAA 调用“开始游戏”控件，再按完整路径跟踪 `HTGame.exe`。完整说明、v1.1 变更和验证边界见 [`NevernessToEverness/README.md`](NevernessToEverness/README.md) 与 [`docs/NevernessToEvernessLaunchBridge.md`](docs/NevernessToEvernessLaunchBridge.md)。
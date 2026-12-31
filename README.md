# 极光 Aurora 1.0.8.2（W101）· 六端可运行发行版

本仓库**只提供可运行程序与说明文档，不包含任何源码**。完整免安装版、单文件版与全部平台包见 [Releases](../../releases)（v1.0.8.2）。

## 各端可运行文件（仓库内）

| 平台 | 文件 | 运行方式 |
|---|---|---|
| Windows | `极光Aurora_1.0.8.2_setup.exe` | 双击安装（x64/x86 单文件 + WebView2 Loader） |
| macOS | `极光Aurora_macOS_arm64.app.zip`（Apple Silicon）<br>`极光Aurora_macOS_x64.app.zip`（Intel） | 解压后拖入「应用程序」，首次打开若被 Gatekeeper 拦截：右键 → 打开 |
| Linux | `极光Aurora_1.0.8.2_amd64.deb` | `sudo dpkg -i 极光Aurora_1.0.8.2_amd64.deb` |
| Android | `极光Aurora_1.0.8.2_setup.apk` | 直接安装（已签名，零危险权限） |
| iOS | `极光Aurora_可运行_iOS_PWA.zip` | 解压 `Web内核/index.html`，浏览器打开或添加到主屏幕 |
| 鸿蒙 | `极光Aurora_可运行_鸿蒙_PWA.zip` | 解压 `Web内核/index.html`，浏览器打开或添加到主屏幕 |

## Release 附件（全部可运行，无源码）

- Windows：`极光Aurora_免安装_Windows.zip`
- Linux：`极光Aurora`（单文件 ELF）、`极光Aurora_免安装_Linux.zip`
- macOS：`极光Aurora_macOS_arm64_单文件`、`极光Aurora_macOS_x64_单文件`、`极光Aurora_免安装_macOS.zip`
- Android：`极光Aurora_免安装_Android.zip`
- iOS / 鸿蒙：对应 PWA 可运行包

## 版本要点

- **W101**：界面语言 3 → 12 种，设置内即时切换并本机持久化，主界面布局不变。
- **W100**：深度零空壳，应用中心 39 个真实动作、能力门控、Linux/macOS 真实 QEMU 客户机。
- **W99 / W98**：完整虚拟机工作台、兼容层运行时编排（APK / ELF / JAR / ISO 等）。
- **W97**：图形化权限查看与修复、文档另存纯净守护。
- **W96 / W95**：ECW / ENBX / NWB 课件高保真转可编辑 PPTX；六端逐字节同源主界面、431 类只读文件宇宙、本机闹钟、通知中心、悬浮球、快捷操作与左侧栏自定义。

合规说明：所有功能均为用户态、本机、离线、用户主动触发；详见 `文档/` 内四文档与各端功能删减清单。

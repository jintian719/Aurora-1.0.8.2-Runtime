# 极光 Aurora 1.0.8.2（W104）· 六端可运行发行版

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

## Release 附件（v1.0.8.2，共 14 个，全部可运行，无源码）

| 平台 | 附件 |
|---|---|
| Windows | `Aurora_1.0.8.2_Windows_setup.exe`、`Aurora_1.0.8.2_Windows_portable.zip` |
| Linux | `Aurora_1.0.8.2_Linux_x64.deb`、`Aurora_1.0.8.2_Linux_x64.bin`（单文件 ELF）、`Aurora_1.0.8.2_Linux_portable.zip` |
| macOS | `Aurora_1.0.8.2_macOS_arm64_app.zip`、`Aurora_1.0.8.2_macOS_x64_app.zip`、`Aurora_1.0.8.2_macOS_arm64_single.bin`、`Aurora_1.0.8.2_macOS_x64_single.bin`、`Aurora_1.0.8.2_macOS_portable.zip` |
| Android | `Aurora_1.0.8.2_Android_setup.apk`、`Aurora_1.0.8.2_Android_portable.zip` |
| iOS / 鸿蒙 | `Aurora_1.0.8.2_iOS_PWA.zip`、`Aurora_1.0.8.2_HarmonyOS_PWA.zip` |

## 版本要点

- **W104**：界面语言 3 → 12 种，设置内即时切换并本机持久化，主界面布局不变。
- **W100**：深度零空壳，应用中心 39 个真实动作、能力门控、Linux/macOS 真实 QEMU 客户机。
- **W99 / W98**：完整虚拟机工作台、兼容层运行时编排（APK / ELF / JAR / ISO 等）。
- **W97**：图形化权限查看与修复、文档另存纯净守护。
- **W96 / W95**：ECW / ENBX / NWB 课件高保真转可编辑 PPTX；六端逐字节同源主界面、431 类只读文件宇宙、本机闹钟、通知中心、悬浮球、快捷操作与左侧栏自定义。

合规说明：所有功能均为用户态、本机、离线、用户主动触发；详见 `文档/` 内四文档与各端功能删减清单。

## W104 新增能力

- 应用商店与系统命令直达移入左侧栏（防火墙开关 / 定时关机秒数可调 / 网络重置等直接执行，应用网站默认自带浏览器可改）
- GeekEverything 自研极速检索、TeXWorks 排版、PayLink 离线二维码、88 类可编辑文件与自动备份
- Win7/10/11 辅助运行环境隔离构建（免装第三方兼容包）、音视频剪辑/插入/插帧/混合、GUI 构建器、定时消息
- .aurorapack 全量设置与数据导入导出、托盘小图标默认启动且退出关闭后台、另存中心文件夹管理、每条功能附专业定向应用

## W103 新增能力

- 左侧栏「开源工具」集成中心：内置官方原版 7-Zip 26.06（LGPL，7z/ZIP/TAR/GZ/BZ2/XZ 打包、列表、校验、AES-256 加密与哈希）与 Rufus 4.16（GPLv3，独立进程聚合分发，U 盘检测 + ISO 校验 + 启动盘向导），附许可原文与源码地址
- Geek 式深度卸载引擎（极光自研等价实现：注册表卸载项枚举、残留深度扫描、启动项清理、标准/强制卸载；Geek Uninstaller 为闭源免费软件无公开源码，未复制其代码）
- W102 全部能力：应用商店与系统命令直达移入左侧栏（防火墙开关 / 定时关机秒数可调 / 网络重置）、GeekEverything 极速检索、TeXWorks、PayLink 离线二维码、Win7/10/11 辅助运行环境、音视频剪辑/插帧/混合、GUI 构建器、定时消息、88 类可编辑文件、.aurorapack 全量导入导出、托盘小图标默认启动且退出关闭后台、另存中心文件夹管理

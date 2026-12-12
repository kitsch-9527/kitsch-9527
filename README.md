# 你好，我是 kitsch

我做全栈开发，用 Kotlin 写 Android 摄影工具，也用 Go 和 Rust 做 Windows 应急采集与离线取证。

## 影渡 · CamFerry

<a href="https://github.com/kitsch-9527/camferry"><img align="right" width="88" src="https://raw.githubusercontent.com/kitsch-9527/camferry/main/site/images/icon.png" alt="影渡应用图标"></a>

拍完照，手机连上相机或无线 SD 卡的 Wi-Fi，就能用 [影渡](https://github.com/kitsch-9527/camferry) 挑选原片、批量导入。断开连接后，仍能在手机上离线浏览已导入的照片。

我在 Panasonic GX85、Sony α7S（一代）和 ez Share 无线 SD 卡上验证了导入和离线浏览。影渡支持 Android 8.0 及以上版本。

[下载最新版](https://github.com/kitsch-9527/camferry/releases/latest) · [查看官网](https://kitsch-9527.github.io/camferry/) · [接入新设备](https://github.com/kitsch-9527/camferry/blob/main/docs/plugin-implementation.md)

## Windows 应急采集与分析

[winir-toolbox](https://github.com/kitsch-9527/winir-toolbox) 在 Windows 主机上运行 Starlark 采集任务，把报告和各项证据打成 ZIP。[WinIR Analyzer](https://github.com/kitsch-9527/winir-analyzer) 在本地打开证据包，可以从报告里的某个来源直接查看对应的 CSV、日志或数据库。

[![WinIR Analyzer 桌面端展示合成的 Windows 服务清单，包含运行状态、启动类型和账户](https://raw.githubusercontent.com/kitsch-9527/winir-analyzer/main/docs/images/service-inventory.png)](https://github.com/kitsch-9527/winir-analyzer)

在分析端打开[服务清单合成样例](https://github.com/kitsch-9527/winir-analyzer/tree/HEAD/examples/service-inventory)，搜索 `Stopped`，就能看到样例中已停止的服务。

## 离线还原 Windows 事件日志

1. 在来源主机上，用 Go 工具 [msgdb-dump](https://github.com/kitsch-9527/msgdb-dump) 把事件消息模板和语言资源导出为 SQLite 消息库。
2. 在分析机上，用 Rust 工具 [evtx-tools](https://github.com/kitsch-9527/evtx-tools) 结合消息库读取 EVTX，还原事件文本，再导出 SQLite 或 CSV。仓库提供了一个包含 6 条服务状态变更事件的例子。

做 Windows 系统编程时，我也维护 [wcorefx](https://github.com/kitsch-9527/wcorefx)，用 Go 查询进程、服务、已加载的驱动和事件日志。

## 日常工具

- [lman-cli](https://github.com/kitsch-9527/lman-cli) · 在终端模糊搜索 Linux 命令，边查边读内嵌文档。
- [MindDump for Obsidian](https://github.com/kitsch-9527/obsidian-minddump-plugin) · 我的 Fork，用于快速记录想法，再按标签、日期或全文搜索找回笔记。

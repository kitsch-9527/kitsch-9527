# 你好，我是 kitsch

我做 Java 后端开发，也用 Go 和 Rust 写 Windows 取证工具。我关注两个具体问题：怎样把现场数据带回来，以及怎样在另一台机器上读懂它。

## Windows 应急采集与分析

[winir-toolbox](https://github.com/kitsch-9527/winir-toolbox) 在 Windows 主机上运行 Starlark 采集任务，把报告和各项证据打成 ZIP。[WinIR Analyzer](https://github.com/kitsch-9527/winir-analyzer) 在本地打开证据包，可以从报告里的某个来源直接查看对应的 CSV、日志或数据库。

[![WinIR Analyzer 桌面端展示合成的 Windows 服务清单，包含运行状态、启动类型和账户](https://raw.githubusercontent.com/kitsch-9527/winir-analyzer/main/docs/images/service-inventory.png)](https://github.com/kitsch-9527/winir-analyzer)

想先试一下分析端，可以打开仓库自带的服务清单，搜索 `Stopped`，查看样本中哪些服务已停止。[合成样例](https://github.com/kitsch-9527/winir-analyzer/tree/HEAD/examples/service-inventory)

## 离线还原 Windows 事件日志

1. 在来源主机上，用 Go 工具 [msgdb-dump](https://github.com/kitsch-9527/msgdb-dump) 把事件消息模板和语言资源导出为 SQLite 消息库。
2. 在分析机上，用 Rust 工具 [evtx-tools](https://github.com/kitsch-9527/evtx-tools) 结合消息库读取 EVTX，还原事件文本，再导出 SQLite 或 CSV。仓库提供了一个包含 6 条服务状态变更事件的例子。

做 Windows 系统编程时，我也维护 [wcorefx](https://github.com/kitsch-9527/wcorefx)，用 Go 查询进程、服务、已加载的驱动和事件日志。

## 日常工具

- [lman-cli](https://github.com/kitsch-9527/lman-cli) · 在终端模糊搜索 Linux 命令，边查边读内嵌文档。
- [MindDump for Obsidian](https://github.com/kitsch-9527/obsidian-minddump-plugin) · 我的 Fork，用于快速记录想法，再按标签、日期或全文搜索找回笔记。

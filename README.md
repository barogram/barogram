# Barogram

Java 后端工程师，住在杭州。我做过银行基础平台的告警聚合、发布审计和金融机构对账。

做对账时，我既要核对一整份文件的汇总金额，也要能从一笔差额找到对应的原始记录。写开发工具时，我也习惯把核对过程留给使用者。比如让 AI 改代码，我希望合并前能同时看到补丁、测试结果和另一位评审的意见。

## 我在做的工具

| 项目 | 用它做什么 | 从这里开始 |
| --- | --- | --- |
| [Agent Relay](https://github.com/barogram/AgentRelayNext) | 在 macOS 上把代码实现和只读评审分给不同的 Agent，逐项核对修改和测试结果。 | [跑通一次评审](https://github.com/barogram/AgentRelayNext/blob/main/docs/getting-started.md) |
| [CFDeck](https://github.com/barogram/CFDeck) | 在桌面和 Android 上管理 Cloudflare，查 DNS 记录、Tunnel 和域名状态。 | [官网与下载](https://cfdeck.bevelic.dev/) |
| [Lyra](https://github.com/barogram/lyra) | 整理自托管音乐库，核对歌词、标签和重复曲目，预览后再写入。 | [安装与使用](https://barogram.github.io/lyra/) |
| [HomeHub](https://github.com/barogram/HomeHub) | 用 Python 标准库和 SQLite 搭一个家庭服务导航页，集中查看设备与服务状态。 | [部署说明](https://github.com/barogram/HomeHub#readme) |

## 开发笔记

我在 [北纬海狸](https://bevelic.dev/) 记录 Java 后端、金融对账和自托管服务的排查过程。早期的 Java 公共库及前后端项目整理在 [Bevelic 组织](https://github.com/bevelic)。

遇到问题可以在对应仓库的 Issues 里附上版本、复现步骤和脱敏后的报错。

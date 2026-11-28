# 这里是LanternFlower的记录

现在电脑几乎已经是必需品，但并非所有人都能顺利解决在使用过程中遇到的问题，我在各类交流群内总是会遇到电脑出现问题的人

该仓库旨在作为记录，记录我遇到的问题或我帮助解决过的问题，并记录下解决的流程、思路与方案，以及后续处理

留下记录可用作参考，现在ai已经能解决大部分问题，但网络上仍然有许多过时甚至错误的所谓“解决方案”，会影响到ai的判断

于是创建这个仓库，留下成功解决问题的思路，与一些尚未完全解决的疑难杂症，以供agent工作流参考

<a href="https://github.com/LanternFlower/system-troubleshooting">system-troubleshooting</a> © 2026 by <a href="https://github.com/LanternFlower">LanternFlower</a> is licensed under <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a><img src="https://mirrors.creativecommons.org/presskit/icons/cc.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/by.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;"><img src="https://mirrors.creativecommons.org/presskit/icons/sa.svg" alt="" style="max-width: 1em;max-height:1em;margin-left: .2em;">

## 系统故障排查手册

遇到故障时，从下表按症状查找排查入口。问题档案记录怎样选择下一项检查；每份案例报告保留一次事件的环境、原始证据、处置过程和验收结论。

| 平台与症状 | 问题档案 | 已归档案例 |
| --- | --- | --- |
| Windows · 启动蓝屏 `0x74` | [BAD_SYSTEM_CONFIG_INFO 排查入口](issues/windows/boot/0x74-bad-system-config-info.md) | [2026-11-28 · SECURITY 配置单元加载失败，已验收](reports/2026/2026-11-28-windows-0x74-security-hive/report.md) |
| Windows · 加装内存散热后反复蓝屏 | [拆机后出现不同停止码](issues/windows/bsod/after-memory-heatsink.md) | [2026-11-28 · 两份转储，排查中](reports/2026/2026-11-28-memory-heatsink-bsod/report.md) |

## 目录

| 位置 | 用途 |
| --- | --- |
| [AGENTS.md](AGENTS.md) | 排查、记录和结案时共用的工作约定 |
| `issues/<平台>/<类别>/` | 按故障发生时能观察到的症状整理，例如 Windows 启动、Linux 网络。出现新类别时再建目录。 |
| `reports/<年份>/<日期>-<主题>/` | 一次事件一个目录，正文为 `report.md`。需要引用脱敏图片时，在同级建立 `assets/`。 |
| [templates/issue.md](templates/issue.md) · [templates/report.md](templates/report.md) | 新建问题档案和案例报告的起点 |
| `work/` | 本地暂存原始材料，已列入 Git 忽略规则 |

## 收录下一起故障

1. 按平台、现象或错误码搜索已有档案，记录故障环境和最初症状。
2. 复制报告模板到当年的案例目录，按证据出现的先后填写。保留失败尝试及其返回信息。
3. 复用或新建对应的问题档案，把这次事件能支持的判断写入诊断分支，并在档案与报告之间互相链接。
4. 收到验收反馈后更新报告状态及本页索引。

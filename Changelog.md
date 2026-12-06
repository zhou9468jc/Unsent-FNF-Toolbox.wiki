# 更新记录

## v3.0（当前版本）

发布说明（来自 `pack.json`）：

> **Version 3.0**
> This version adds some optimizations and fixes some bugs.
> 本版本添加了一些优化以及修复一些 Bug。

v3.0 发布包内容概览：

| 项目 | 数量 / 内容 |
| --- | --- |
| 脚本 | 30 个 `.lua` + 11 个 `.hx` |
| 配置与数据 | 15 个 `.json`（设置、语言、键位、成就、快捷命令、彩蛋谱面） |
| 图像 | 50 个 `.png`（含 HUD、评级、水印、Note Skin/Splash、长按覆盖、图标、角色图集） |
| 音频 | 31 个 `.ogg`（17 首暂停曲、音效、打击音、彩蛋曲 Inst） |
| 字体 | 5 个 `.ttf` |
| 设置格式适配 | NovaFlare Engine 1.2.1-Hotfix2 |
| 许可证 | MIT |

## 历史版本

Releases 里保留的版本（2.0–2.4.1 为 `.rar` 归档，2.5 起为 `.zip`）：

| 版本 | 备注 |
| --- | --- |
| v2.0 | 早期版本 |
| v2.1 | |
| v2.2 | |
| v2.2-Hotfix | 2.2 的修复版 |
| v2.3 | |
| v2.4 | |
| v2.4.1 | |
| v2.5 | 开始使用 zip 发布 |
| v2.5.1 | 快捷键改为可自定义（`data/keys.json`），默认键位换成主键盘 1/2/3/4/5/6 |
| v2.5.2 | |
| v2.6 | |
| v2.7 | |
| v2.8 | |
| v2.9 | |
| **v3.0** | 当前版本，优化与 Bug 修复 |

> 逐版本的详细改动以 [GitHub Releases](https://github.com/zhou9468jc/Unsent-FNF-Toolbox/releases) 页面的说明为准；本 Wiki 只对 v3.0 发布包做了完整整理，旧版本的功能差异未逐条归档。

## 从旧版升级到 v3.0

- 直接覆盖 `mods/Unsent's Toolbox NF Ver` 文件夹即可，设置与成就在存档中，不受影响。
- 2.5.1 之前的老版本默认键位是 `C`（Botplay）、`V`（练习）、`N/M`（调速）、`P`（输出）等；升级后默认键位变成主键盘 `1/2/3/4/5/6`。如果你习惯旧键位，可以在 `data/keys.json` 里改回去。
- 旧版如果改过 `data/settings.json` 的排版，升级会回到新排版；功能项名称以 v3.0 的 [设置项参考](Settings) 为准。

# Unsent's Toolbox NF Ver · Wiki

**NovaFlare Engine 1.2.x 调试与扩展工具箱**

当前文档对应版本：**v3.0**（发布包 `Unsent's Toolbox NF Ver v3.0.zip`）
作者：**难寄期许 / Unsent**（[@zhou9468jc](https://github.com/zhou9468jc)）｜许可证：**MIT**

> 本 Wiki 的全部内容依据 **v3.0 发布包内的实际文件**整理（`data/settings.json`、`data/keys.json`、`pack.json`、脚本与素材），不涉及源码仓库中的开发用文件，也不记录尚未随发布版放出的内容。

---

## 这是什么

Unsent's Toolbox 是给 **NovaFlare Engine（NF）1.2.x** 用的一个"全能外挂式工具箱"模组。它把调试快捷键、HUD 定制、判定增强、录屏用展示模式和一堆额外玩法塞进了一个模组里，装上就能用，不需要改引擎。

它不是游戏本体模组，也不添加新的周目或角色包——它的作用是**改变你玩任意歌曲时的界面、判定与调试体验**。

## 30 秒上手

1. 到 [Releases](https://github.com/zhou9468jc/Unsent-FNF-Toolbox/releases) 下载最新发布包（当前为 v3.0 的 zip）。
2. 解压后把 `Unsent's Toolbox NF Ver` 整个文件夹放进游戏目录的 `mods` 文件夹。
3. 启动游戏，在模组列表里启用本模组。
4. 打开模组设置，把 **`Enable Debug ToolBox`** 打开（否则所有调试快捷键都不会生效）。
5. 进歌后按 `1` 开关 Botplay；在任意界面按 `Shift + F6` 可以随时叫出工具箱设置菜单。

## 功能地图

| 分类 | 你能得到什么 | 详见 |
| --- | --- | --- |
| 调试快捷键 | Botplay / 假 Botplay / 练习模式、播放速度与滚动速度、血量、一键重置、软暂停 | [快捷键与自定义键位](Keybinds) |
| HUD 与视觉 | 分数文字颜色（含彩虹/RGB）、中文与像素字体自动适配、底部 HUD 背景、FC/AP 判定线染色、V-Slice 风格 HUD 与血条平滑 | [功能总览](Features) |
| 判定增强 | Ghost Tap 三档规则与计数、空敲上限惩罚、Miss 上限、盲打、四轨合一 | [功能总览](Features) |
| 录制与展示 | Showcase 模式：隐藏 HUD/UI/评级/连击与按键特效，透明度和纯净模式可调 | [功能总览](Features) |
| 玩法与外观 | 嘲讽互动、角色残影、Better BF/GF、随机暂停音乐、动态窗口标题、宽屏模式 | [功能总览](Features) |
| 系统工具 | Quick Command 快捷命令、自定义键位、多语言、成就、JustSay 文本替换、软重启 | [快捷命令](Quick-Commands) · [成就与彩蛋](Achievements-and-Easter-Eggs) |
| 素材与开发 | 附带字体/图标/打击音/暂停音乐，额外脚本加载器与可选组件 | [附带素材与可选脚本](Extras) |

## 三条最容易踩的坑

- **必须用 NovaFlare Engine 1.2.x。** 在原版 Psych Engine 上运行会直接弹窗提示引擎不对，功能也不保证。
- **重置功能要先开 `No Reset`。** 引擎没开 `No Reset`、且重置键仍是默认的 `R` 时，工具箱的重置会被禁用（按下去可能是直接重开）。
- **不要删 `data/language.json`。** 它是语言文件的兜底来源，删了会满屏 `Language_ReadError`。

## Wiki 目录

- [安装与升级](Installation)
- [功能总览](Features)
- [设置项参考](Settings)
- [快捷键与自定义键位](Keybinds)
- [快捷命令 Quick Command](Quick-Commands)
- [成就与彩蛋](Achievements-and-Easter-Eggs)
- [附带素材与可选脚本](Extras)
- [常见问题](FAQ)
- [更新记录](Changelog)
- [鸣谢与许可](Credits-and-License)

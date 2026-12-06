# Unsent's Toolbox NF Ver · Wiki

给 **NovaFlare Engine 1.2.x** 用的调试、HUD 与判定增强工具箱。装上即可改界面、改判定、录展示视频，不需要动引擎本体。

- 作者：**难寄期许 / Unsent**（[@zhou9468jc](https://github.com/zhou9468jc)）
- 仓库：[zhou9468jc/Unsent-FNF-Toolbox](https://github.com/zhou9468jc/Unsent-FNF-Toolbox)
- 发布包版本：**v3.0**；许可证：**MIT**

> **文档基准**：本 Wiki 按仓库**当前代码**逐文件核对（`scripts/`、`extraScript/`、`stageScripts/`、`data/*.json`），不是照抄设置菜单里的说明文字。v3.0 发布包之后才进入仓库的改动，以及代码与文案不一致的地方，都写在[更新记录](Changelog)里。

---

## 这是什么

它不增加周目、不增加角色包，而是一个**全局工具箱**：

- 进歌后改 **Botplay / 练习模式 / 播放速度 / 滚动速度 / 血量**，一键重置；
- 重写底部 **分数栏**（中文排版、评级、FC/AP、空敲数、颜色、底图）；
- 提供 **V-Slice 风格 HUD**、血条平滑、长条奖励、对手推条；
- 提供 **Ghost Tap 三档规则**、盲打、四轨合一、Miss 上限；
- 提供 **Showcase 展示模式**，方便录屏；
- 附带嘲讽键、角色残影、Better BF/GF、随机暂停音乐、动态窗口标题、宽屏、软重启、鼠标坐标等小工具；
- 自带 **Quick Command**（Lua / HScript 热键）与成就、彩蛋。

## 30 秒上手

1. 到 [Releases](https://github.com/zhou9468jc/Unsent-FNF-Toolbox/releases) 下载最新发布包。
2. 解压后把 `Unsent's toolbox NF Ver` 文件夹整个放进游戏的 `mods` 目录。
3. 启动游戏，在模组列表启用本模组（`pack.json` 里 `restart: true`，启用后通常要重启一次）。
4. 进游戏后按 **`Shift + F6`** 打开工具箱设置（也可以在模组设置里进）。
5. 想用快捷键，必须先把 **`Enable Debug ToolBox`** 打开——它是所有快捷键的总开关，默认是关的。

## 三个最容易踩的坑

- **快捷键全部无效？** 先看 `Enable Debug ToolBox` 是否为 `true`。代码在 `scripts/toolbox/main.lua` 的 `onCreate` 里直接 `if not developerMode then return end`，开关关着时 `scriptEnabled` 不会置真，快捷键分支全部跳过。
- **Showcase 模式下按什么都没反应？** 这是设计如此。`showCaseMode` 为真时 `onCreate` 提前 `return`，`scriptEnabled` 不会置真，快捷键与计数全部跳过（只有 `onUpdate` 最前面的 `showcase` 成就判断仍会执行）。
- **不要改模组文件夹名。** 版本检查写死了 `mods/Unsent's toolbox NF Ver/pack.json`，欢迎页写语言时也写死了设置键 `"Unsent's toolbox NF Ver"`。改名后可能出现“读不到本地版本、反复提示更新”或“语言改了不保存”。

## 功能地图

| 分类 | 内容 | 详见 |
| --- | --- | --- |
| 快捷键 | Botplay、假 Botplay、练习、速度、血量、重置、软暂停 | [快捷键与自定义键位](Keybinds) |
| 分数栏与 HUD | 中文分数栏、Better Rank、FC/AP、颜色、底部底图、V-Slice HUD | [功能总览](Features) |
| 判定 | Ghost Tap 三档、空敲计数与惩罚、盲打、One Note、Miss 上限 | [功能总览](Features) |
| 展示与录制 | Showcase、纯净 Showcase、透明度 | [功能总览](Features) |
| 角色与外观 | Better BF/GF、角色残影、长按遮罩、水花替换 | [功能总览](Features) |
| 小工具 | 嘲讽、暂停音乐、窗口标题、宽屏、软重启、鼠标、JustSay | [功能总览](Features) |
| 快捷命令 | 用 Lua / HScript 写自己的热键 | [快捷命令](Quick-Commands) |
| 成就与彩蛋 | 5 个成就、愚人节滤镜、隐藏语言、what-fxxk | [成就与彩蛋](Achievements-and-Easter-Eggs) |
| 素材结构 | 文件地图、可替换素材、废弃文件说明 | [附带素材与可选脚本](Extras) |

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

---

*本页依据：`pack.json`、`scripts/toolbox/main.lua`、`stageScripts/globals/startUp.hx`、`stageScripts/states/UI.hx`。*

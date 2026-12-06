# 常见问题

## 快捷键按了没反应

先确认模组设置里的 **`Enable Debug ToolBox`** 已打开——这是所有调试快捷键的总开关，默认是关的。

如果已经打开还是没反应，检查：

- 是不是在游戏进行中（PlayState）按的？调试快捷键只在这一状态生效。
- 按键是否被 `data/keys.json` 改过或设成了 `Disabled`。
- 是否开了 `Advanced Debug Mode` —— 该模式下输出无法关闭，但快捷键本身仍可用。

## 按重置键直接把歌重开了 / 重置没反应

工具箱的重置依赖引擎的 **`No Reset`** 选项。没开 `No Reset` 且重置键是默认 `R` 时，工具箱会禁用重置并在开歌时打印两条警告。解决办法二选一：

1. 在引擎设置里打开 `No Reset`；
2. 在 `data/keys.json` 里把 `Toggle.Reset` 改成别的键（非 `R` 即视为安全）。

## 启动时弹出 "引擎版本错误！请使用NF引擎！"

说明当前运行环境不是 NovaFlare Engine（弹窗里会顺带猜出你的 Psych Engine 版本）。本模组只为 NF 1.2.x 编写，请不要在原版 Psych 上强行使用。

## 弹出 "你的NF版本太低了(低于1.2.0)"

引擎太旧。脚本会尽量继续运行，但部分功能会失效，建议升级到 1.2.1 / 1.2.1-Hotfix。

## 弹出 "脚本目录信息读取错误！"

通常是解压不完整或目录层级被改动，导致 `scripts/toolbox` 等子目录找不到。重新解压一份，保持 `mods/Unsent's Toolbox NF Ver/scripts/...` 的原结构。

## 弹出 "检测到您使用源码运行UTB"

模组目录里存在 `.git`。请使用 Releases 里的发布包，不要直接把开发目录放进 `mods`。

## 每次启动都弹欢迎页 / 总是提示有新版本

欢迎页只在首次进入主菜单时出现，出现三种情况会再次触发：没选过语言（存档没有 `utbWelcomeSeen`）、更新检查还没完成、检测到新版本。

- 如果确实有新版本，更新后就不会再提示。
- 不想再检查：打开 `Disable Toolbox Version Check`，或在欢迎页点"不再询问"。

## `Shift + F6` 打不开设置

以下情况会被忽略：

- 当前已经有子菜单（暂停菜单、设置界面等）打开 —— 先关掉再按。
- 正处在加载遮罩或错误提示中 —— 按 `Enter` / `Esc` 关闭错误提示后重试。

如果提示 `UTB SETTINGS ERROR`，按提示里的信息检查 `data/settings.json` 是否被改坏、`pack.json` 是否缺失。

## 满屏 `Language_ReadError` 或文字变成英文

`data/language.json` 被删除或 JSON 格式损坏。恢复原文件即可；工具箱在读取失败时会回退到英文并输出错误，不会崩游戏。

## 开了 `Disable Botplay` 之后 Botplay 打不开

这是设计如此：该选项会强制关闭 `cpuControlled`，并把 Botplay 文字改成 `NO Botplay Mode`。关掉这个选项再试。

## 打开了 Botplay 但看不到 Botplay 文字

- `Change Botplay Text` 被关掉了；
- 或正在使用 `V-Slice HUD`（V-Slice 布局下不显示 Botplay 文字）。

## 展示模式里还能看到别的模组的 UI / 水印

`Pureful Showcase` 会清理其他脚本创建的 HUD Lua Sprite；FPS、水印、键盘显示、判定统计由展示模式临时关闭并在退出时恢复。如果仍有残留，多半是那个模组用 Haxe 直接添加的对象，需要在它自己的设置里关。

另外，Showcase 会强制 Botplay，所以按 `1` 只会提示"请先关闭 Botplay"，这是正常现象。

## 血条不平滑 / 长条被判定线挡住

- 确认 `Health Bar Smoothing` 已开启，并尝试切换 `Smooth Mode`（IL / VSlice / UTB Old 手感不同）。
- 长条遮挡关系由 `stageScripts/globals/sustain.hx` 调整，需要 NF 1.2.x；在旧引擎上可能无效。

## 长按 Cover 位置偏了

用 `Hold Cover Offset X/Y`（-500–500）微调。注意普通舞台与像素舞台使用不同资源，像素舞台的坐标基准不一样，可能需要分别调。

## 中文显示成方块

分数栏会自动切到 `unsentScoreText-CN.ttf`，但如果整个界面都缺字，通常是字体替换出了问题：检查 `fonts/` 里是否放了一个不完整的 `Lang-ZH.ttf`（它会全局替换字体），删掉或改名即可恢复。

## 和别的模组一起用时，血量掉得莫名其妙

如果你装了自带"推条"逻辑的模组，可能和 `Opponent Health Drain` 叠加扣血。可以：

- 关掉 `Opponent Health Drain`；
- 或打开 `Force Opponent Push`，让工具箱强制接管推条，不再检测其他脚本。

## 设置保存在哪？重装会丢吗

存在**游戏存档**的模组设置里，不在 `data/settings.json`。覆盖升级不会丢；删除模组后设置会留在存档中，重新装回可继续沿用。

## 能不能拿到原版 Psych Engine 上用

不建议。引擎版本检测会拦截，且大量功能依赖 NF 的 API（`readJson`、`cpuControlled_opponent` 等），即使强开 `Disable Engine Version Check` 也会大面积报错。

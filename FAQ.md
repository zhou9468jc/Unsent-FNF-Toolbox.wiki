# 常见问题

## 快捷键按了没反应

按顺序检查：

1. 模组设置里的 **`Enable Debug ToolBox`** 是否为开启。它默认关闭，关闭时 `scriptEnabled` 不会置真，快捷键分支全部跳过。
2. 是否开着 **Showcase Mode**。Showcase 下脚本在 `onCreate` 就返回，除 `showcase` 成就外所有快捷键都失效。
3. 是否在非 NFE 环境。代码检测不到 `cpuControlled_opponent` 时会把 `developerMode` 强制设为 false。
4. 是否刚改完设置但没重新进歌。设置是在脚本初始化时读取的。
5. 是否开了 **Disable Botplay**：`1` 会被禁用，且每帧强制 `cpuControlled = false`。
6. 键位是否被 `data/keys.json` 改过，或与其它模组冲突。

## 设置菜单怎么打开

- 任意界面按 **`Shift + F6`**；
- 或者在模组列表里点本模组的“设置”。

设置菜单是全局 HScript，不受 `Enable Debug ToolBox` 影响。

## 每次启动都弹“检查中/有更新”

`startUp.hx` 的条件是：

- 没看过欢迎页 → 一定显示欢迎页；
- 看过欢迎页，但版本检查没完成 → 显示“检查中”；
- 检查完成且远端版本更新 → 显示更新页。

常见的“每次都提示更新”原因是**本地 `pack.json` 读不到**：代码写死了 `mods/Unsent's toolbox NF Ver/pack.json`。把文件夹名改回去即可。更新页选“不再询问”会写入 `noCheckVer`，以后不再显示更新页，但首次欢迎页仍按首次逻辑出现。

另外，远端版本读的是 `https://zhou9468jc.github.io/Unsent-FNF-Toolbox/pack.json`；如果这个 Pages 没更新，检查结果也会不准。

## 语言改了不保存 / 界面还是英文

欢迎页写语言时用的是固定设置键：

```text
modSettings["Unsent's toolbox NF Ver"].language
```

如果模组文件夹名被改过、或存档里没有这个键，`setLanguage` 只会打印 `Mod settings not found!`，不会保存。保持文件夹名原样，或重新在模组设置里改一次语言。

## 分数栏没有变成工具箱样式

工具箱只接管 **NFE 1.2.x 的 `NPS:...|准确率:...` 分数栏**。检查：

- 是否在 NovaFlare Engine 上；
- `scoreTxt.text` 是否以 `NPS:` 开头并含有 `|`、`准确率:`/`Accuracy:`；
- 是否被其它 HUD 模组覆盖；
- 是否开着 Showcase（会隐藏 `scoreTxt`）；
- 是否开着 V-Slice HUD（会隐藏原 `scoreTxt`，改用 `unsentOriginalScore`）。

## 血量显示 50% 是不是只有一半？

不是。工具箱的百分比是 `health × 50`：

- `health = 1.0` → 显示 `50%`（这是引擎的默认满血基准）；
- `health = 2.0` → 显示 `100%`；
- `health = 0` → `0%`。

`Alt + 3/4` 每次改 0.1，也就是显示上的 5%；大步是 0.4，即 20%。

## 结算界面的评级没变

`Better Rank` 只改**游戏中底部分数栏的文本**（以及 `Follow Rank` 的文字颜色），不会改引擎结算界面的评级、也不会改引擎的 `ratingName`。

V-Slice HUD 下的评级图是工具箱自己画的，只影响游玩过程，不影响结算。

## 为什么没有 FC/AP 后缀

- `Better Rank` 必须开启；
- 分数栏必须是 NFE 格式；
- `songMisses` 必须为 0；有 Miss 就没有后缀；
- AP 需要 `ratingPercent >= 100`，否则只给 FC；
- Showcase 下 `note.rating` 被改成 `good`，也可能影响相关显示。

## 重置键按了却重开了歌曲

工具箱的重置逻辑本身不依赖 `No Reset`，但默认 `R` 同时是引擎的重开键。未开 `No Reset` 时，按 `R` 会先触发引擎重开。

解决：开启引擎的 `No Reset`，或在 `data/keys.json` 里把 `Toggle.Reset` 改成别的键。工具箱在开歌时发现条件不满足会打印两条警告，但不会阻止你按键。

## 软暂停没反应 / 卡住

- 需要先开启 `Soft Pause`；
- 进入是 **`Space + 6`**，退出是 **`Space`**；
- 进入后最多等 3 秒让音乐/timing 就绪，超时会打印 `Soft Pause initialization timed out after 3 seconds!` 并取消；
- 等待期间仍可用 `Ctrl + 3/4` 调播放速度。

## 开了宽屏后画面错位

`Widescreen mode` 会按屏幕高度重算游戏宽度并调整相机，切换后 1.5 秒自动软重启。**不要在打歌途中切换**：软重启会直接 `FlxG.resetGame()`，当前进度不会保留。建议在主菜单设置好再进歌。

## 暂停音乐不随机 / 没有声音

- 确认 `Enable ToolBox Pause Music` 开启；
- 曲目列表写死 `music/pause/1–17.ogg`，缺文件就不会播；
- 随机时会避开上一首和编号相邻的曲目，所以连续两次听起来可能“不够随机”；
- 暂停时音量固定 0.5。

## `noNote` 成就拿不到

条件很严：必须开启 Blind Play，并且整张谱面没有任何 `mustPress` 的玩家音符。普通谱面即使全空一段时间，只要存在玩家音符就不会解锁。

## `showcase` 成就怎么拿

同时开启 Showcase 和 `Enable Debug ToolBox`，在 Showcase 下按 **`1`**（不是 `Shift + 1`）。这一条判断在 `scriptEnabled` 检查之前，所以即使其它快捷键失效，它仍会执行。

## `press100` 是 100 次还是 500 次？

当前代码与 `data/achievements.json` 都是 **500 次**。v3.0 早期发布包是 100 次，仓库后来改成了 500；以你实际安装的版本为准，详见[更新记录](Changelog)。

## `data/readme.txt` 让我找 `settings.json.old1-2-1`，但文件不存在

那是旧版说明。当前发布包没有 `settings.json.old1-2-1`；仓库里的 `data/.NoBuild_setting.json.1-2-2`、`data/.NoBuild_settings.json.old1-2-EN` 是开发文件，打包时被 `.NoBuild_*` 规则排除。想重置设置，直接删 `data/settings.json` 或重置模组设置。

## 能和其它 HUD/判定模组一起用吗

不保证。工具箱会改写 `scoreTxt`、血条颜色、箭头颜色、音符贴图、评级/连击显示；与同类模组冲突时通常表现为“后加载的覆盖先加载的”。`Pureful Showcase` 还会主动清掉 `camHUD` 上的 `modchartSprites`，用之前要确认不会误删其它模组的东西。

## 为什么版本号还是 3.0，但功能和 Wiki 写的不完全一样

`pack.json` 的 `UTB_version` 仍是 `3.0`，主菜单水印也是 `Unsent's Toolbox v 3.0`；仓库在 v3.0 之后还有未发版改动（例如成就 500 次、`scroll100`、评级图目录调整）。本 Wiki 以仓库当前代码为准，差异集中列在[更新记录](Changelog)。

---

*本页依据：`scripts/toolbox/main.lua`、`stageScripts/globals/startUp.hx`、`stageScripts/states/UI.hx`、`scripts/playstate/HUD.lua`、`scripts/others/others.lua`、`extraScript/vsliceGhostTapping.lua`、`data/readme.txt`。*

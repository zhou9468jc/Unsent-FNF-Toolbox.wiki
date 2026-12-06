# 设置项参考

设置菜单由 `data/settings.json` 生成。表里的“存档键”是游戏存档 `modSettings["Unsent's toolbox NF Ver"]` 下真正使用的键；“菜单文案”是设置界面显示的文字（已去掉排版用空格）。**默认值取自 `settings.json` 的 `value`；“实际行为”按脚本代码核对，说明文字与代码冲突时以代码为准。**

> `title*`、`formatVer` 只是分组标题/版本信息行，不是功能开关。`formatVer` 的说明写明本设置格式对应 **NovaFlare Engine 1.2.1-Hotfix2**。

## 语言与调试

| 存档键 | 菜单文案 | 默认 | 实际行为 |
| --- | --- | --- | --- |
| `language` | Output Language | `English` | 可选 `English` / `Chinese`；影响分数栏、窗口标题、软暂停提示、控制台输出。缺失时回退 `English` |
| `developerMode` | Enable Debug ToolBox | `false` | **所有快捷键的总开关**。关闭时 `main.lua` 直接 return；非 NFE 时会被强制为 false |
| `softPause` | Soft Pause | `false` | 允许 `Space + 6` 进入软暂停、`Space` 退出 |
| `playbackRateNoScrollSpeed` | Independent Scroll Speed | `false` | 关闭时 `songSpeed = playbackRate × scrollSpeed`；开启后滚动速度不再乘播放速度 |
| `hideDevPrint` | Hide Tools Debug Print | `false` | 工具箱自己的 `debugPrint` 是否静音；`5` 键可切换 |
| `hideDevError` | Hide Tools Error/Warn Prints | `false` | 工具箱的 `devWarn/devError` 是否静音 |

## Showcase 展示模式

| 存档键 | 菜单文案 | 默认 | 实际行为 |
| --- | --- | --- | --- |
| `showCaseMode` | Showcase Mode | `false` | 开启后隐藏 HUD/UI/箭头/水花/评级/连击，强制 Botplay，并把音符贴图换成 `noteSkins/BlindNote` |
| `showCaseStrumAlpha` | Strum Alpha | `0` | Showcase 下箭头透明度，`0` 直接隐藏 |
| `showCaseHealthBarAlpha` | Health Bar Alpha | `0` | Showcase 下血条与小图标透明度，`0` 直接隐藏 |
| `cleanShowCase` | Pureful Showcase | `false` | 每帧清掉 `camHUD` 上所有 `modchartSprites`，会连带清掉其他模组（以及工具箱自己）的 HUD Lua 精灵 |

## 嘲讽 Taunt

| 存档键 | 菜单文案 | 默认 | 实际行为 |
| --- | --- | --- | --- |
| `taunt` | Taunt Key | `Disable` | 嘲讽键，填 Flixel 键名；`Disable` 表示关闭 |
| `tauntCharacter` | Taunt Character | `BF` | 可选 `BF` / `GF` / `Both` |
| `tauntDuration` | Taunt Duration | `0.6` | `Hey!` 事件持续秒数 |
| `tauntSoundVolume` | "Hey" Sound Volume | `1` | `hey` / `yeeh` 音效音量 |

## V-Slice HUD 与血条

| 存档键 | 菜单文案 | 默认 | 实际行为 |
| --- | --- | --- | --- |
| `healthSmooth` | Health Bar Smoothing | `false` | 开启血条缓动；具体实现由下一项决定 |
| `healthSmoothMode` | Smooth Mode | `Auto` | `Auto` / `IL Mode` / `VSlice Mode` / `UTB Old Mode`。`Auto` = 开了 V-Slice HUD 用 VSlice，否则用 IL |
| `healthSmoothSpeed` | Health Smooth Speed | `10` | **只有 `UTB Old Mode` 真正使用**（代码里乘 1.15 作为指数速度）；VSlice 固定 `elapsed×8`，IL 固定 `elapsed×5` |
| `healthOpponentPush` | Opponent Health Drain | `false` | 对手每命中一个音符，扣玩家血 |
| `healthOpponentPushAmount` | Opponent Drain Amount | `0.022` | 普通音符扣血量；血量低于 `0.25` 时不再扣，最低保到 `0.2` |
| `healthOpponentPushSustain` | Opponent Drain Sustain | `0.018` | 长条扣血量；只有开启“长条奖励”后才对长条生效 |
| `healthOpponentPushForce` | Force Opponent Push | `false` | 绕过引擎伤害差值的补偿逻辑，直接按数值扣 |
| `originalHealthBar` | V-Slice HUD | `false` | 开启后换成 V-Slice 风格 HUD，并加载评级图、图标缩放、长按保持等脚本 |
| `makeRatingsOnGame` | Show Ratings On Stage | `false` | V-Slice 评级图挂 `game` 相机（默认挂 `hud`） |
| `healthSustainReward` | Enable Sustain Note Reward | `false` | 命中长条加血，并额外加 30 分（非 Botplay） |
| `healthSustainAmount` | Sustain Health Amount | `0.020` | 每个长条判定段加的血量 |
| `holdCover` | Hold Cover | `true` | 长按音符时显示 V-Slice 风格遮罩 |
| `holdCoverOffsetX` | Hold Cover Offset X | `0` | 遮罩水平偏移 |
| `holdCoverOffsetY` | Hold Cover Offset Y | `0` | 遮罩垂直偏移 |

## Ghost Tap 空敲

| 存档键 | 菜单文案 | 默认 | 实际行为 |
| --- | --- | --- | --- |
| `ghostTapping` | Ghost Tapping | `Engine` | `Engine` / `V-Slice Mobile` / `UTB Punishment`，见[功能总览](Features#ghost-tap-空敲) |
| `ghostTapLimit` | Ghost Tap Limit | `8` | Punishment 模式 1 秒窗口内允许的空敲数，超出才惩罚 |
| `enableGhostTapColor` | Enable Ghost Tap Color | `true` | Punishment 模式下箭头按“已空敲/上限”比例变红 |
| `showGhostTapCount` | Show Ghost Tap Count | `false` | Punishment 模式下屏幕下方显示 `Ghost Tap: N / limit` |

> 旧版设置里的 `ghostTapPunishment` 已被注释掉，当前不是可调项；现在的入口是 `ghostTapping = UTB Punishment`。

## 其他玩法

| 存档键 | 菜单文案 | 默认 | 实际行为 |
| --- | --- | --- | --- |
| `showBotText` | Change Botplay Text | `true` | 用 `1` 开 Botplay 时是否显示 `botplayTxt`，关闭时是否隐藏；V-Slice HUD 下由 V-Slice 脚本接管显示 |
| `disableBotplay` | Disable Botplay | `false` | 每帧强制 `cpuControlled = false`，并把 `botplayTxt` 改成 `NO Botplay Mode`；此时 `1` 键失效 |
| `missLimit` | Miss Limit Count | `-1` | `-1` 关闭；`songMisses > missLimit` 时屏幕中央红字 `DIE!!!`，1 秒后血量归零 |
| `scoreTextColor` | Score Text Color | `Disable` | `Disable` 不接管颜色；还支持 `Follow Rank`、`Follow Player`、`Follow Op.`、`Rainbow`、`Custom` 和 27 个固定颜色名 |
| `unsentBottomHUDBackground` | Bottom HUD Background | `true` | 在 HUD 底部加 800×120 底图；下滚使用 `unsentBottomHUDBackground_down` |
| `unsentBottomHUDBackgroundAlpha` | HUD Background Alpha | `0.5` | 底图透明度，代码兜底 `0.65` 并夹在 0–1 |
| `blindPlay` | Blind Play | `Disable` | `Disable` / `Only Player` / `All`，把音符贴图换成 `noteSkins/BlindNote` |
| `oneNote` | One Note(Beta) | `false` | 四轨合一，所有音符视为 0 号轨，只保留 0 号箭头 |
| `characterGhostTrail` | Character Ghost Trail | `false` | 同一时刻的第二颗音符命中时生成角色残影 |
| `fcApIndicator` | FC/AP Indicator | `true` | 用箭头颜色提示 FC/AP 状态；Showcase 下会强制关闭 |
| `betterRank` | Better Rank | `true` | 在 NFE 分数栏文本里追加自定义评级与 FC/AP；不替换引擎结算界面 |
| `pauseMusic` | Enable ToolBox Pause Music | `true` | 暂停时从 `music/pause/1–17.ogg` 随机播放，避开上一首和编号相邻曲目 |
| `2026BfGf` | Better BF/GF Style | `false` | 开歌时把 BF/GF/对手换成 `unsent-*` 角色；开歌前按 `9` 可取消 |
| `moreTitle` | More WindowTitle Info | `false` | 窗口标题追加歌名、难度、连击、Botplay/Showcase 等状态 |

## 高级

| 存档键 | 菜单文案 | 默认 | 实际行为 |
| --- | --- | --- | --- |
| `arrowPosition` | OneNote Arrow Position | `0.5` | One Note 单箭头在屏幕上的水平位置（0–1） |
| `rainbowSpeed` | Rainbow Speed | `1` | `Rainbow` 颜色模式在 27 个颜色间循环的速度 |
| `textColorR/G/B` | R / G / B | `0` | `Custom` 颜色模式的 RGB，代码夹在 0–255 |
| `advancedDebugMode` | Advanced Debug Mode | `false` | 左上角显示歌曲/时间/Beat/BPM/血量/分数等调试信息；会强制打开控制台输出 |
| `disableCheckVer` | Disable Engine Version Check | `false` | 跳过 NFE 引擎检测；**不会**跳过工具箱自身的更新检查 |
| `hideDebugPrints` | Hide All DebugPrints | `false` | 每帧输出 50 个换行，把控制台日志顶掉（不是拦截别人的输出） |
| `softRestartKey` | Soft Restart Key | `Disable` | 任意界面按住该键 3 秒软重启；`Disable` 关闭。**不要在打歌时设成常用键** |
| `fullWindow` | Widescreen mode | `false` | 按屏幕高度/720 重新计算游戏宽度并调整相机；切换后 1.5 秒自动软重启 |
| `disableEGS` | Disable Easter Eggs | `false` | 关闭随机文字彩蛋和愚人节滤镜 |
| `noCheckVer` | Disable Toolbox Version Check | `false` | 更新页选择“不再询问”后写入；只抑制更新页，不抑制首次欢迎页 |
| `mouseXY` | Mouse Position | `false` | 鼠标旁显示 `X: n / Y: n` |
| `mouseDisplayFix` | Mouse Cursor Fix | `false` | 每帧把引擎光标克隆到最上层，修复光标被 HUD 挡住 |
| `muse` | MuseDash | `false` | 自定义倒计时：停止原倒计时，播放 `sfx_readygo`，等待 `5.968` 秒后重新开始；无 Miss 通关时播放 `sfx_full_combo` |

> 设置菜单的 `Score Text Color` 说明写着“28 Colors”，但代码里的固定颜色列表是 **27 个**（`scoreColorList`）。以代码为准。

---

*本页依据：`data/settings.json`、`scripts/toolbox/main.lua`、`scripts/playstate/HUD.lua`、`scripts/vsliceHUD/v-slice_HUD.lua`、`scripts/others/show_case.lua`、`stageScripts/globals/softRestartAndWindow.hx`、`stageScripts/states/UI.hx`。*

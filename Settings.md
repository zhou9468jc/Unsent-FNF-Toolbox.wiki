# 设置项参考

设置菜单由 `data/settings.json` 生成，`name` 以 `--...--` 形式的条目是分组标题，不能当开关用。下表按菜单里的分组顺序排列，"默认"取自 v3.0 发布包。

> 设置保存在**游戏存档**里，不在 `settings.json` 中。改 `settings.json` 只是改菜单定义，不会改变你当前的值。

---

## 基础

| 设置项 | 默认 | 说明 |
| --- | --- | --- |
| `Output Language` | English | 工具箱输出与 HUD 文本语言：English / Chinese。改完立即生效，无需重启 |
| `Enable Debug ToolBox` | 关 | **调试快捷键总开关**。不开这一项，所有快捷键都不会响应 |
| `Soft Pause` | 关 | 启用软暂停（只停音乐与谱面计时，脚本继续跑） |
| `Independent Scroll Speed` | 关 | 开启后调整播放速度不再影响滚动速度，两者独立 |
| `Hide Tools Debug Print` | 关 | 隐藏工具箱自己的普通输出（左上角） |
| `Hide Tools Error/Warn Prints` | 关 | 隐藏工具箱的报错与警告输出 |
| `Change Botplay Text` | 开 | 关闭后，用工具箱开关 Botplay 时不再改 `botplayTxt.visible` |

## Showcase Mode

| 设置项 | 默认 | 说明 |
| --- | --- | --- |
| `Showcase Mode` | 关 | 展示模式：隐藏 HUD/UI/评级/连击/音符等，强制 Botplay，适合录屏 |
| `Strum Alpha` | 0% | 展示模式下判定线透明度，0% 为完全隐藏 |
| `Health Bar Alpha` | 0% | 展示模式下血条与小图标透明度，0% 为完全隐藏 |
| `Pureful Showcase` | 关 | 额外清理其他脚本创建的 HUD Lua Sprite，避免残留元素入镜 |

## Taunt

| 设置项 | 默认 | 说明 |
| --- | --- | --- |
| `Taunt Key` | Disable | 嘲讽按键，可选全键盘任意键；`Disable` 为关闭 |
| `Taunt Character` | BF | 播 "hey" 动画的角色：BF / GF / Both |
| `Taunt Duration` | 0.6s | 动画时长，0.1–5 秒 |
| `"Hey" Sound Volume` | 100% | 嘲讽音效音量，0–100% |

## V-Slice 风格

| 设置项 | 默认 | 说明 |
| --- | --- | --- |
| `Health Bar Smoothing` | 关 | 血条平滑过渡，不再瞬间跳变 |
| `Smooth Mode` | Auto | 平滑算法：Auto / IL Mode（VS Impostor Legacy）/ VSlice Mode / UTB Old Mode |
| `Health Smooth Speed` | 10 | 缓动速度，1–50，越大跟手越快 |
| `Opponent Health Drain` | 关 | 对手音符会扣玩家血（推条） |
| `Opponent Drain Amount` | 0.022 | 对手普通音符单次扣血量，0–0.1 |
| `Opponent Drain Sustain` | 0.018 | 对手长条每节扣血量，0–0.1 |
| `Force Opponent Push` | 关 | 不检测其他模组的推条脚本，强制用工具箱的推条 |
| `V-Slice HUD` | 关 | 把血条与分数区换成 V-Slice 样式 |
| `Show Ratings On Stage` | 关 | 仅在 V-Slice HUD 开启时有效：评级显示在舞台上而不是 HUD |
| `Enable Sustain Note Reward` | 关 | 长条每节回血并加分（对手长条则扣血） |
| `Sustain Health Amount` | 0.020 | 长条每节回血量，0–0.1 |
| `Hold Cover` | 开 | V-Slice 风格长按覆盖效果，玩家/对手、普通/像素舞台均支持 |
| `Hold Cover Offset X` | 0 | 长按覆盖的 X 偏移，-500–500，一般不用调 |
| `Hold Cover Offset Y` | 0 | 长按覆盖的 Y 偏移，-500–500，一般不用调 |

## Ghost Tap

| 设置项 | 默认 | 说明 |
| --- | --- | --- |
| `Ghost Tapping` | Engine | 空敲规则：`Engine`（引擎原版）/ `V-Slice Mobile`（V-Slice 移动端组件）/ `UTB Punishment`（工具箱惩罚） |
| `Ghost Tap Limit` | 8 | 每 1 秒允许的空敲次数上限，超出后每多按一次算 Miss。0–50 |
| `Enable Ghost Tap Color` | 开 | 空敲越多，玩家箭头越红 |
| `Show Ghost Tap Count` | 关 | 在屏幕下方显示当前空敲数。另外只要 `Ghost Tapping` 不是 `Engine`，分数栏就会自动多出"空敲"一栏 |

## 其他

| 设置项 | 默认 | 说明 |
| --- | --- | --- |
| `Disable Botplay` | 关 | **完全禁用 Botplay**：强制关闭并显示 `NO Botplay Mode`。防开挂用 |
| `Miss Limit Count` | -1 | 失误超过该值立即失败，屏幕弹出 `DIE!!!`。`-1` 为关闭，范围 -1–50 |
| `Score Text Color` | Disable | 分数文字颜色。见下方选项说明 |
| `Bottom HUD Background` | 开 | 在血条和分数文字后面加底板 |
| `HUD Background Alpha` | 50% | 底板透明度 |
| `Blind Play` | Disable | 盲打：`Disable` / `Only Player`（只藏玩家侧）/ `All`（全藏） |
| `One Note(Beta)` | 关 | 四轨合一，任意方向键都能打，长条自动完成 |
| `Character Ghost Trail` | 关 | 双押时角色留残影 |
| `FC/AP Indicator` | 开 | 按 FC/AP/练习/Botplay 状态给判定线染色 |
| `Better Rank` | 开 | 使用工具箱的自定义最终评级表（P / E / SSS …） |
| `ToolBox Pause Music` | 开 | 启用工具箱的随机暂停音乐（17 首随机，不连续重复） |
| `Better BF/GF Style` | 关 | 替换 BF/GF 为改良版精灵图；出问题在开歌前按 `9` 临时禁用 |
| `More WindowTitle Info` | 关 | 窗口标题显示更多运行信息 |

`Score Text Color` 的完整选项：

- 跟随型：`Follow Rank`、`Follow Player`、`Follow Op.`
- 动态型：`Rainbow`、`Custom`
- 固定色：`White`、`Black`、`Red`、`DarkRed`、`Green`、`DarkGreen`、`Blue`、`DarkBlue`、`SkyBlue`、`DodgerBlue`、`Cyan`、`Teal`、`Yellow`、`Gold`、`Orange`、`Coral`、`Purple`、`Violet`、`Pink`、`HotPink`、`Magenta`、`Brown`、`Chocolate`、`Gray`、`DarkGray`、`LightGray`、`Silver`
- 不接管：`Disable`

## 高级设置（不懂别动）

| 设置项 | 默认 | 说明 |
| --- | --- | --- |
| `OneNote Arrow Position` | 0.5 | 合一轨判定线位置：0 = 左、0.5 = 中、1 = 右 |
| `Rainbow Speed` | 1x | 彩虹配色循环速度，0.1–50，仅在分数颜色为 `Rainbow` 时生效 |
| `Custom Score Text Color(RGB)` — `R` / `G` / `B` | 0 / 0 / 0 | 自定义分数颜色，0–255，仅在分数颜色为 `Custom` 时生效 |
| `Advanced Debug Mode` | 关 | 屏幕调试 HUD：显示歌曲、难度、BPM、播放/滚动速度、Botplay、练习状态，并在状态变化时输出日志。开启期间无法隐藏输出 |
| `Disable Engine Version Check` | 关 | 跳过"是否运行在 NovaFlare Engine"的检查。**正常情况千万别开**，非 NF 环境跑起来会到处报错 |
| `Hide All DebugPrints` | 关 | 连其他脚本的输出一起隐藏，无视来源 |
| `Soft Restart Key` | Disable | 在任意界面按住 3 秒软重启回标题。**不要设在 Playstate 里会按到的键**，否则打歌时会误触重启 |
| `Widescreen mode` | 关 | 按窗口高度横向扩展可视区域，不拉伸画面。**修改后需重启游戏** |
| `Disable Easter Eggs` | 关 | 关闭工具箱彩蛋 |
| `Disable Toolbox Version Check` | 关 | 关闭启动时的自动版本检查与更新提示（欢迎页"不再询问"也会写这里） |
| `Mouse Position` | 关 | 鼠标指针旁显示实时坐标 |
| `Mouse Cursor Fix` | 关 | 让鼠标指针保持在游戏元素之上，避免被遮挡 |
| `MuseDash` | 关 | 彩蛋/占位项，v3.0 发布包中没有对应功能逻辑，开关无实际效果 |
| `:)` | — | 信息行，显示这套设置格式对应的引擎版本（NovaFlare Engine 1.2.1-Hotfix2），不是开关 |

---

## 生效时机

- **即时生效**：语言、颜色、透明度、HUD 背景、空敲颜色、鼠标坐标等每帧读取的项。
- **进歌时读取**：One Note、Blind Play、Showcase、Hold Cover、角色替换、Ghost Tapping 档位等——改完请重进歌曲。
- **需重启游戏**：`Widescreen mode`、启用/停用模组本身。

# 功能总览

本页按“游戏里实际会发生什么”来讲，并标出代码里的判定条件。数值范围与默认值见[设置项参考](Settings)。

---

## 分数栏重写（NFE 专用）

`HUD.lua` 只有在同时满足以下条件时才接管分数栏：

- `scoreTxt.text` 以 `NPS:` 开头；
- 文本里含有 `|`；
- 文本里含有 `准确率:` 或 `Accuracy:`。

这是 NFE 1.2.x 的分数栏格式。**原版 Psych Engine 不会触发**，其它模组改过格式也可能不触发。改写时保留 `NPS:...|` 前缀，只替换后半段。

### 文本内容

中文格式（`data/language.json` 的 `HUD_ScoreText_Format`）：

```text
 分数: {分数} | 失误: {失误}{/上限} | 准确率: {准确率}% | 评级: {评级}
```

开启非 Engine 的 Ghost Tap 后多一列空敲：

```text
 分数: {分数} | 失误: {失误}{/上限} | 空敲: {空敲数} | 准确率: {准确率}% | 评级: {评级}
```

- `{/上限}` 只在 `missLimit ≠ -1` 时出现，例如 `2/10`。
- 空敲列的显示条件是 `ghostTapping ≠ Engine`；如果读到旧版布尔值 `false`，还会把空敲数从 Miss 里扣掉再显示。
- 准确率用 `%.2f` 后去掉末尾的 0，所以 100% 显示 `100`，不是 `100.00`。
- 没有 Miss 时追加 ` (AP)` 或 ` (FC)`；AP 要求 `ratingPercent >= 100`，否则是 FC。`Better Rank` 关闭时评级为 `N/A`，不会追加这两个后缀。
- 这里只改**文本**，不会改引擎结算界面的评级图标。

### Better Rank 评级表

百分比算法：`floor(ratingPercent × 10000 + 0.5) / 100`。边界是代码里的 `>=` / `>`，下表按实际比较写：

| 百分比 | 显示 | 用于文字的颜色 |
| --- | --- | --- |
| ≥ 99.5 | `P` | `FF69B4` |
| ≥ 98 | `E` | `FEDC21` |
| ≥ 96 | `SSS` | `FFA500` |
| ≥ 94 | `SS` | `FFFF00` |
| ≥ 92 | `S+` | `87CEBB` |
| ≥ 90 | `S` | `87CEBB` |
| > 85 | `A+` | `6666FF` |
| > 80 | `A` | `0000FF` |
| ≥ 75 | `Great` | `C0C0C0` |
| ≥ 70 | `Good` | `C77C3C` |
| ≥ 60 | `B` | `00008B` |
| ≥ 50 | `C` | `D2691E` |
| ≥ 40 | `D` | `808080` |
| ≥ 30 | `F` | `D3D3D3` |
| ≥ 20 | `F-` | `D3D3D3` |
| ≥ 10 | `You SUCK!` | `404040` |
| > 0 | `You Not Playing!` | `FFFFFF` |
| = 0 | `N/A` | — |

注意 `A+` / `A` 是**严格大于**：正好 85% 会落到 `A`，正好 80% 会落到 `Great`。

### 字体与底图

- 中文 + 像素舞台：`unsentScoreText-pixel.ttf`，描边 1.2，`letterSpacing = -1`。
- 中文 + 非像素舞台：`unsentScoreText-CN.ttf`，字号 20。
- 非中文：不改字体，只改文本与颜色。
- `Bottom HUD Background` 开启时创建 800×120 的 `unsentBottomHUDBackground`（下滚换成 `unsentBottomHUDBackground_down`），透明度取设置值，夹在 0–1。
- 下滚时血条/血条底图上移 30，图标上移约 16.7；上滚时图标下移 8。Showcase 下不创建底图。

### 分数文字颜色

`Score Text Color` 的取值：

- `Disable`：完全不接管，交给其它模组；
- `Follow Rank`：跟随 Better Rank 的颜色，按指数平滑过渡（速度 5/s）；**在 Follow Rank 模式下检测到本局开过 Botplay 后，就永久锁白色**；
- `Follow Player` / `Follow Op.`：取角色 `healthColorArray`；
- `Rainbow`：在 27 个固定颜色之间循环，速度由 `Rainbow Speed` 控制；
- `Custom`：使用 `textColorR/G/B`；
- 其余值按固定颜色名查表（白、黑、红、深红、绿、深绿、蓝、深蓝、天蓝、道奇蓝、青、蓝绿、黄、金、橙、珊瑚、紫、紫罗兰、粉、亮粉、洋红、棕、巧克力、灰、深灰、浅灰、银）。

---

## Ghost Tap 空敲

由 `ghostTapping` 三选一，`ghostTapAndFCAP.lua` 负责分发。

### Engine（默认）

不改引擎行为，不加载额外空敲脚本。

### V-Slice Mobile

加载 `extraScript/vsliceGhostTapping.lua`，把引擎的 `ghostTapping` 暂时设为 `true`，退出时恢复。规则：

- 只在**非 Botplay** 时生效；
- 按下某方向时，如果该方向没有可命中的普通音符，且“其它轨道有可击音符”或“存在激活中的长条”，判定为空敲；
- 惩罚：血量 `-0.07`、分数 `-10`、随机 `missnote1–3`、BF 播放 Miss 动画、触发 `onGhostTap` 回调；
- 注意：它**不会**加 Miss、不会断连击，和 Punishment 是两套逻辑。

### UTB Punishment

不额外加载脚本，由 `ghostTapAndFCAP.lua` 自己实现：

- 记录每个方向最后一次“正常命中”的时间；
- 按键时若距离上次正常命中超过 **20ms**，记一次空敲；
- 1 秒窗口内的空敲数 **超过 `Ghost Tap Limit`** 才惩罚（默认 8，即第 9 次触发）；
- 惩罚：血量 `-0.0475`、随机 Miss 音效、`addMisses(1)`、连击归零、触发 `noteMiss` 回调、BF Miss 动画；
- 屏幕下方（`y = screenHeight - 100`）可显示 `Ghost Tap: N / limit`，字号 24；
- 开启 `Enable Ghost Tap Color` 时，箭头按 `count / limit` 向红色渐变。

> 代码细节：Punishment 的惩罚不会调用 `onGhostTap`，而分数栏的“空敲”计数是由 `onGhostTap` 累加的。因此在 Punishment 模式下，分数栏的空敲列通常一直是 `0`，真正的计数看屏幕下方提示。

### FC/AP 指示

`FC/AP Indicator` 开启时，用箭头颜色提示整局状态，优先级从高到低：

1. Ghost Tap 渐变（Punishment）；
2. Botplay 紫 `(190, 80, 255)`；
3. Practice 青 `(0, 220, 200)`；
4. AP 金 `(255, 215, 0)`；
5. FC 蓝 `(77, 166, 255)`；
6. 原始颜色。

Botplay / Practice 一旦本局用过就整局锁定；Showcase 会强制关闭该功能。无限 Miss 且从未命中第一个音符时，代码会短暂按“金色”处理，避免一开始就显示 FC。

---

## V-Slice 风格 HUD

开启 `V-Slice HUD` 后，`v-slice_HUD.lua` 会：

- 暂时关闭并隐藏 FPS、水印、判定统计、键盘显示；退出歌曲时恢复原值；
- 把引擎原 `scoreTxt` 移到屏幕外，新建 `unsentOriginalScore` 文本（`origin.ttf`，16.5 号，白字黑边），位置在屏幕中心右移 100，上滚在血条下方 38、下滚在血条下方 3；
- 分数用滚动计数（指数平滑），长条期间减速；Botplay 且 `Change Botplay Text` 开启时显示 `Bot Play Enabled`；
- 血条颜色每帧强制红 `FF0000` / 绿 `00FF00`；
- 上滚时血条与图标下移 10，并把图标层排到 `iconP2` 之后；
- 加载 `iconScale.hx`：每 4 步图标缩放 1.2，0.175 秒衰减，同时禁用 NFE 原图标缩放；
- 加载 `vslice-hold.lua`：长按期间保持箭头 pressed 动画；
- 加载 `RatingsVslice.lua`：接管评级图与连击数字；
- 非中置判定线、非宽屏时，倒计时把玩家箭头左移 50、对手箭头左移 40；
- 长条音符的 `alpha` / `multAlpha` 强制为 1，隐藏 `botplayTxt`。

### 评级图与连击数字

`RatingsVslice.lua` 只在 V-Slice HUD 下加载，并关闭引擎的 `showRating` / `showComboNum`：

- 评级图：`sick` / `good` / `bad` / `shit`；`marvelous` 判定沿用 `sick` 图（`marvelous` 只被预加载，没有单独映射）；
- 非像素目录：`images/` 根目录，评级缩放 1.05，数字缩放 0.98；
- 像素目录：`images/pixelUI/`，评级缩放 7.05，数字缩放 10；
- 连击数字至少 3 位，前导补 `0`；达到 4 位时整体向左扩展（每数字 38px）；
- Miss 且之前的连击 ≥ 10 时显示 `000` 并锁定，直到下一次正常连击出现；
- `Show Ratings On Stage` 开启时改挂 `game` 相机，否则挂 `hud`；
- 支持事件 `MakeRating` 动态改 `fileDir` / `numDir`。

### 长条奖励与对手推条

- `Enable Sustain Note Reward`：每次长条判定加 `Sustain Health Amount` 血（默认 0.020）；非 Botplay 额外 `+30` 分。
- `Opponent Health Drain`：对手命中时扣玩家血，普通 0.022、长条 0.018；血量低于 0.25 时停止；最低保留 0.2。长条扣血需要同时开启“长条奖励”。
- `Force Opponent Push`：不做“引擎已扣多少”的差值补偿，直接按数值扣。

### 血条平滑

`Health Bar Smoothing` 开启后按 `Smooth Mode` 选择实现：

| 模式 | 实际算法 | `Health Smooth Speed` 是否生效 |
| --- | --- | --- |
| `Auto` | 开了 V-Slice HUD → VSlice；否则 IL | 否 |
| `VSlice Mode` | `lerp(当前, health×50, min(elapsed×8, 1))` | 否（该设置值在 VSlice 里只参与图标缩放计算） |
| `IL Mode` | `p = lerp(p, health×50, elapsed×5)` | 否（设置值被当作初始值） |
| `UTB Old Mode` | `1 - exp(-speed×1.15×elapsed)`，直接改写 `health` | **是** |

---

## Showcase 展示模式

`show_case.lua` 每帧执行：

- 隐藏血条/血条底图/图标，透明度由 `Health Bar Alpha` 控制，0 则完全隐藏；
- 隐藏 `scoreTxt`、`timeBar`、`timeBarBG`、`timeTxt`；
- 隐藏判定统计、键盘显示，并把它们的 `exists` 设为 false；
- 按 `Strum Alpha` 隐藏或半透明化箭头；
- 隐藏音符水花、评级、连击；
- 强制 Botplay；
- 关闭 `camGame` / `camHUD` 的震动；
- 每 0.1 秒把所有音符贴图换成 `noteSkins/BlindNote`，关闭 RGB shader，并把 `note.rating` 设为 `good`；
- 每帧输出 50 个换行，压掉控制台日志；
- 保存并在退出时恢复 `keyboardViewer`、`judgementCounter`、`showRating`、`showComboNum`、FPS、水印等 `ClientPrefs`。

`Pureful Showcase` 会额外挂 `luaSpriteCleaner.hx`，每帧销毁 `camHUD` 上所有 `modchartSprites`。这能清掉别的模组的 HUD 元素，也可能清掉工具箱自己的分数文本/底图，属于“更纯净但更霸道”的选项。

> **Showcase 下所有工具箱快捷键的效果都会失效**，因为 `main.lua` 的 `onCreate` 在 `showCaseMode` 为真时直接 return，`scriptEnabled` 保持 false。唯一例外是 `onUpdate` 最前面的 `showcase` 成就判断。录屏请提前把 Botplay、速度等调好。

---

## 音符与角色相关

### One Note（四轨合一）

- 所有音符 `noteData` 改为 0，长条隐藏（`visible/alpha = 0`，关闭 shader）；
- 同一 `strumTime`（四舍五入后相等）的和弦只保留第一个，其余 `blockHit`、`ignoreNote`、隐藏；
- 只显示 0 号箭头，水平位置 = `(屏幕宽 - 箭头宽) × OneNote Arrow Position`；
- 任意方向键都按“最早可击音符”判定，播放对应 sing 动画；长条直接 `canHold/wasGoodHit`；
- 与目标时间差 ≤ 1ms 的其它音符会合并隐藏；
- 每 0.1 秒修正一次生成后的音符，避免刚生成时没被处理。

### Blind Play 盲打

`Disable` / `Only Player` / `All`。命中生成时把对应音符贴图换成 `noteSkins/BlindNote` 并关闭 shader；`Only Player` 只处理 `mustPress` 的音符。

### 角色残影

`Character Ghost Trail` 开启时，同一 `strumTime` 的第二颗音符命中会生成残影：

- 使用角色当前 `imageFile`、hardlight、透明度 `0.8 × 角色 alpha`；
- 颜色取角色 `healthColorArray + 50`；
- 同步位置/缩放/flip，层级在角色组前 0.1；
- 随后 tween 移动并删除。

只对“同一时刻的第二颗音符”生效，单押不会出残影。

### Better BF/GF

`Better BF/GF Style` 开启时，开歌后替换角色：

- BF 名字含 `bf` / `boyfriend` → `unsent-bf`；像素舞台用 `unsent-bf-pixel`；
- GF 名字含 `gf` / `girlfriend`、不是像素、且不以 `no` / `hide` 开头 → `unsent-gf`；
- 对手（dad）含 `bf` / `boyfriend` → `unsent-bf-op`（像素版同理）；含 `gf` / `girlfriend` → `unsent-gf`；
- 通过 `Change Character` 事件替换，并恢复 x/y/scale/alpha/flip；
- 开歌前按 `9` 可以取消替换并恢复原角色。

### 长按遮罩 Hold Cover

`holdCover` 开启时显示 V-Slice 风格长按遮罩，方向配色固定：

- 左：紫 `holdCoverPurple`
- 下：蓝 `holdCoverBlue`
- 上：绿 `holdCoverGreen`
- 右：红 `holdCoverRed`

24fps 动画，玩家侧使用箭头 alpha（Showcase 用 `Strum Alpha`），对手侧 alpha 为 `strumAlpha × 1.5`，可叠加 `Hold Cover Offset X/Y`。

### 音符水花替换

只在 **V-Slice HUD + 对应舞台类型** 下生效：

- 非像素：`noteSplashes/noteSplashes-vslice`，动画 `note impact 1/2 purple|blue|green|red` 随机；
- 像素：`pixelUI/noteSplashes/pixelNoteSplash`，动画 `purple/blue/green/orange`，缩放 4，偏移 -24/-28，blend screen；
- 特殊 noteType：`FUCK HAXE9` / `FUCK HAXE10` → 红色 `vanilla splash`，`FUCK HAXE8` → 紫色，`FUCK HAXE7` → `ParryFX`。

---

## 小工具

### 禁用 Botplay

`Disable Botplay` 开启后每帧强制 `cpuControlled = false`，并把 `botplayTxt` 改成 `NO Botplay Mode` 且保持可见；`1` 键不再能开 Botplay。

### Miss 上限

`Miss Limit Count` 不是 -1 时，`songMisses > limit` 会在屏幕中央显示 200 号红字 `DIE!!!`，1 秒后把血量设为 0。设为 0 表示第一次 Miss 就触发。

### 嘲讽 Taunt

- 只在 `onSongStart` 之后可用；
- Botplay 时禁止；
- 条件不满足时按嘲讽键会播放 `cancelMenu`；
- 满足时触发 `Hey!` 事件（角色由 `Taunt Character` 决定，持续 `Taunt Duration` 秒），并检查 BF 当前动画是否为 `hey`；如果是，有 50% 概率播放 `yeeh` 或 `hey` 音效。

### 随机暂停音乐

`Enable ToolBox Pause Music` 开启时，暂停会从 `music/pause/1–17.ogg` 随机选一首，排除上一首和编号相邻（±1）的曲目；暂停时音量 0.5、从头播放；退出暂停解除锁定。

### 动态窗口标题

默认后缀是 ` - Unsent's ToolBox`：

- 开启 V-Slice HUD 时，标题直接变成 `Friday Night Funkin'`，不再追加后缀；
- `More WindowTitle Info` 开启后追加 `歌名―难度`，以及连击/Botplay/Showcase/暂停/GAMEOVER（带死亡次数）/AP/FC 等状态；
- 退出歌曲恢复原标题。

### 宽屏模式

`Widescreen mode` 按屏幕高度计算 `scale = 高度 / 720`，把游戏宽度改为 `ceil(屏幕宽 / scale)`，调整所有相机尺寸并水平居中；切换设置后 1.5 秒自动软重启，重启前会恢复原显示状态。

### 软重启

`Soft Restart Key` 设了键位后，在任意界面按住 3 秒，顶部红色进度条走满即 `FlxG.resetGame()`；松手清零。**不要把它设成打歌时常用的键**，设置页自己也这么警告。

### 鼠标工具

- `Mouse Position`：鼠标旁显示 `X: n / Y: n`，14 号 `_sans`，深底白字，跟随鼠标并置顶；
- `Mouse Cursor Fix`：每帧克隆引擎光标到最上层，同步矩阵/透明度/可见性，修复光标被 HUD 遮挡。

### MuseDash

`MuseDash` 开启后替换倒计时流程：第一次 `onStartCountdown` 返回 `Stop`，播放 `sfx_readygo`，等待 `5.968` 秒后重新调用 `startCountdown()`；整局无 Miss 通关时播放 `sfx_full_combo`。它不改谱面，只改倒计时和结算音效。

### JustSay 文本替换

`JustSay.hx` 在 `LoadingState` 中寻找 x≈10、宽度≈屏幕宽的 `FlxText`，读取 `JustSay/JustSay-Lang-<语言>.txt`，跳过空行和 `#` 注释，随机取一句（避免连续重复），显示成 `Tags: <句子>`；文件缺失会重试 5 帧后保留原文。

### 高级调试

`Advanced Debug Mode` 开启时，左上角以 10Hz 刷新 Song / Difficulty / Time / Step / Beat / Section / BPM / Health% / Score / Misses / Combo / Playback / Scroll / Song Speed / Botplay / Practice；状态变化会打日志。开启它会强制打开控制台输出，并让 `5` 键失效。

### 隐藏调试输出

`Hide All DebugPrints` 每帧输出 50 个换行，把控制台刷走；它不拦截其它脚本的输出。`Hide Tools Debug Print` 则是工具箱自己的输出静音。

---

*本页依据：`scripts/playstate/HUD.lua`、`scripts/playstate/ghostTapAndFCAP.lua`、`extraScript/vsliceGhostTapping.lua`、`scripts/vsliceHUD/*`、`extraScript/RatingsVslice.lua`、`scripts/others/*`、`scripts/playstate/changeChar.lua`、`scripts/playstate/doublePressGhost.lua`、`scripts/toolbox/advanced_debug.lua`、`stageScripts/globals/*.hx`。*

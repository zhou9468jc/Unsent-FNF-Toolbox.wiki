# 功能总览

本页按"你会在游戏里感知到什么"来分类。每个功能后面标注了控制它的设置项，具体数值范围见 [设置项参考](Settings)。

---

## 一、调试快捷键

前提：模组设置里的 **`Enable Debug ToolBox`** 必须打开，否则所有快捷键静默失效。默认键位见 [快捷键与自定义键位](Keybinds)。

### Botplay 与练习模式

- **Botplay**：直接切换引擎的 `cpuControlled`，并同步 `botplayTxt` 的显示（`Change Botplay Text` 可关掉这个同步）。
- **假 Botplay**：只显示/隐藏 Botplay 文字，不接管演奏——用来截图、整活或者骗人。真 Botplay 已开启时会提示先关掉。
- **练习模式**：直接切换引擎的 `practiceMode`。

### 播放速度与滚动速度

- 滚动速度、播放速度可以分开调，最终 `songSpeed = playbackRate × scrollSpeed`。
- 开启 **`Independent Scroll Speed`** 后，改播放速度不再带着滚动速度一起变，两者完全独立。
- 速度下限 0.1，步进 0.1（按住 `Shift` 为 0.5）。
- 每次调整都会在左上角输出一行当前三项数值，方便对轴。

### 血量

- 血量按 **0%–100%** 显示（引擎内部 `health` 为 0–2，`1.0` 正好显示 50%）。
- 每按一次步进 0.1，也就是 **5%**；按住 `Shift` 步进 0.4，也就是 20%。
- 一键把血量重置为 50%（即 `health = 1`）。

### 一键重置

| 组合 | 效果 |
| --- | --- |
| `Ctrl + R` | 播放速度回到 1.0 |
| `Shift + R` | 滚动速度回到本局初始值 |
| `Alt + R` | 血量回到 50% |

重置功能依赖引擎的 **`No Reset`** 选项：没开 `No Reset` 且重置键还是默认 `R` 时，工具箱会禁用重置并在开歌时给出警告（否则会和引擎的"R 重开"打架）。

### 软暂停（Soft Pause）

普通暂停会连脚本一起停，软暂停只停音乐与谱面计时：

- 进入：`Space` + 软暂停键（默认 `Space + 6`），需要先在设置里打开 **`Soft Pause`**。
- 期间音乐、人声、对手人声、`timing` 全部冻结，但脚本继续运行，屏幕上显示"当前处于软暂停，按 Space 退出"。
- 退出：按 `Space`。
- 软暂停期间依然可以用 `Ctrl + 3/4` 调播放速度，方便微调对轴。
- 初始化超过 3 秒没成功会报超时并自动放弃，不会卡死。

### 输出开关

按输出键（默认 `5`）可以开关左上角的工具箱输出；高级调试模式下不允许关闭。另有 `Hide All DebugPrints` 可以把包括其他脚本在内的全部输出一起压掉。

---

## 二、HUD 与视觉

### 分数文字

分数栏会按当前语言拼接成一整行：

```
分数: 123456 | 失误: 3 | 空敲: 12 | 准确率: 98.76% | 评级: S+
```

- 语言跟随 `Output Language`（中/英）。
- 字体自动适配：中文使用 `unsentScoreText-CN.ttf`，像素舞台使用 `unsentScoreText-pixel.ttf`，避免方块字。
- 当 `Ghost Tapping` 不是 `Engine` 时，分数栏会自动多出一栏"空敲"计数。

### 分数文字颜色

`Score Text Color` 提供 30 多种选择，分四类：

- **跟随型**：`Follow Rank`（跟随评级颜色）、`Follow Player` / `Follow Op.`（取角色血条颜色）
- **动态型**：`Rainbow`（彩虹循环，速度由 `Rainbow Speed` 控制）、`Custom`（自定义 RGB，用下面三个 R/G/B 滑条）
- **固定色**：White / Black / Red / DarkRed / Green / DarkGreen / Blue / DarkBlue / SkyBlue / DodgerBlue / Cyan / Teal / Yellow / Gold / Orange / Coral / Purple / Violet / Pink / HotPink / Magenta / Brown / Chocolate / Gray / DarkGray / LightGray / Silver
- **Disable**：完全不接管，交给其他模组或引擎

细节：颜色切换是平滑过渡的；`Follow Rank` 在 Botplay 状态下会永久锁白，避免截图时颜色乱跳。

### 底部 HUD 背景

在血条和分数文字后面加一块半透明底板，`HUD Background Alpha` 调透明度（默认 50%）。画面更"整"，也方便在亮色舞台上看清文字。

### FC / AP 判定线指示

根据当前成绩给玩家人判定线上色，颜色有明确优先级：

1. 空敲警告（渐红，最高优先级）
2. Botplay —— 紫色
3. 练习模式 —— 青色
4. AP（准确率 100% 且无 Miss）—— 金色
5. FC（无 Miss）—— 蓝色
6. 原始颜色

只要出现过一次 Miss 就不会再回到金色。Showcase 模式下该功能自动关闭。

### Better Rank（自定义最终评级）

开启后用自己的评级表替换引擎默认评级，百分数按两位小数计算：

| 准确率 | 评级 | 颜色 |
| --- | --- | --- |
| ≥ 99.5% | P | 粉色 |
| ≥ 98% | E | 黄色 |
| ≥ 96% | SSS | 橙色 |
| ≥ 94% | SS | 黄色 |
| ≥ 92% | S+ | 青绿 |
| ≥ 90% | S | 青绿 |
| > 85% | A+ | 蓝紫 |
| > 80% | A | 蓝色 |
| ≥ 75% | Great | 银灰 |
| ≥ 70% | Good | 棕橙 |
| ≥ 60% | B | 深蓝 |
| ≥ 50% | C | 巧克力 |
| ≥ 40% | D | 灰 |
| ≥ 30% | F | 浅灰 |
| ≥ 20% | F- | 浅灰 |
| ≥ 10% | You SUCK! | 深灰 |
| > 0% | You Not Playing! | — |
| 0% | N/A | — |

### V-Slice 风格 HUD

`V-Slice HUD` 会把血条和分数区换成 V-Slice 的样式，并顺带加载一组配套组件（图标缩放、V-Slice 评级数字、V-Slice 长按样式、血条缓动）。

- `Show Ratings On Stage`：把评级文字显示在舞台上而不是 HUD 里，更像 V-Slice 的观感。
- V-Slice 模式下 Botplay 文字不再自动显示（避免和 V-Slice 血条布局冲突）。

### 血条平滑

开启 `Health Bar Smoothing` 后血量变化会插值过渡，而不是瞬间跳变，有四种模式：

- `Auto`：按当前 HUD 类型自动选
- `IL Mode`：VS Impostor Legacy 风格
- `VSlice Mode`：V-Slice 风格
- `UTB Old Mode`：工具箱旧版手感

速度由 `Health Smooth Speed` 控制（1–50）。

### 对手推条与长条回血

- `Opponent Health Drain`：对手打中的音符会扣玩家血（普通音符与长条分别设置扣血量），实现"对手能推条"。
- `Force Opponent Push`：不检测其他模组的推条脚本，强制使用工具箱自己的推条。
- `Enable Sustain Note Reward`：长条每节回血并加分，对手长条则扣血。

### Hold Cover（长按覆盖）

V-Slice 那种按住时长条被判定线"吃掉"的效果，玩家侧与对手侧都有，普通舞台和像素舞台各有一套资源，默认开启。`Hold Cover Offset X/Y` 用于微调位置（一般不用动）。Showcase 模式下透明度会跟随判定线透明度。

### Note Splash

在 V-Slice HUD 下，玩家命中时会随机播放 V-Slice 风格的水花动画（仅普通舞台，像素舞台走自己的水花）。

---

## 三、判定增强

### Ghost Tap（空敲）

`Ghost Tapping` 有三档：

| 档位 | 行为 |
| --- | --- |
| `Engine` | 完全交给引擎原版空敲逻辑，工具箱不干预 |
| `V-Slice Mobile` | 加载 V-Slice 移动端的空敲组件，按它的规则消耗判定 |
| `UTB Punishment` | 工具箱自己的惩罚：1 秒内空敲超过 `Ghost Tap Limit` 次后，多按一次算一次 Miss 并扣血 |

配套：

- `Enable Ghost Tap Color`：随着空敲次数增加，玩家箭头逐渐变红，给手一个警告。
- `Show Ghost Tap Count`：在 HUD 上显示当前空敲数/空敲速度。

### Miss Limit（失误上限）

`Miss Limit Count` 大于等于 0 时生效：Miss 数超过该值，屏幕正中弹出红色 `DIE!!!`，1 秒后直接死亡。设为 `-1` 关闭。适合练"绝不能掉"的段落。

### Blind Play（盲打）

`Blind Play` 分 `Only Player`（只藏玩家侧）和 `All`（两边都藏）。音符在生成时就被替换成盲打皮肤并去掉着色，所以是真的看不见，不是把透明度调低。

### One Note（四轨合一，Beta）

把玩家四轨合成一条轨：

- 任意一个方向键都能打中任意音符
- 同一时刻的和弦只保留一个音符
- 长条体隐藏，长条自动判定完成

判定线位置用 `OneNote Arrow Position` 调（0 = 左，0.5 = 中，1 = 右）。和 Blind Play 一起用就是纯节奏游戏。

---

## 四、模式与玩法

### Showcase（展示/录屏模式）

打开 `Showcase Mode` 后，进歌自动进入展示状态：

- 隐藏血条与小图标（`Health Bar Alpha` 可留一点）
- 隐藏分数文字、时间条
- 隐藏判定线（`Strum Alpha` 可留一点）
- 隐藏键盘显示、判定统计、评级文字、连击数、音符水花
- 音符本体隐藏（录出来只有角色和背景）
- 强制 Botplay、锁定镜头震动
- 临时关闭 `ClientPrefs` 里的键盘/判定统计/FPS/水印并退出时恢复

`Pureful Showcase` 会额外清理其他脚本创建的 HUD Lua Sprite，适合装了多个 HUD 模组的情况。

### 角色残影

`Character Ghost Trail`：双押时角色留下残影，颜色取角色血条颜色，观感接近手游的打击反馈。

### Better BF/GF Style

用改良版 BF/GF 精灵图替换原版（素材来自模组 *Vs Impostor Legacy*），像素舞台有单独的像素版本。如果出现显示异常，**在歌曲开始前按 `9`** 可临时禁用本功能。

### Taunt（嘲讽）

设好 `Taunt Key` 后，游戏中按一下就让 BF 或 GF 播一次 "hey" 动画并播放 "Hey" 音效，可以连着按来打节奏嘲讽。可设置角色（BF / GF / Both）、动画时长（0.1–5 秒）和音量。Botplay 状态下不可用。

### 随机暂停音乐

`Enable ToolBox Pause Music` 开启后，暂停时会从 17 首暂停曲里随机挑一首（不会连续重复同一首），音量锁定在 0.5，并修掉了一些引擎原版暂停音乐的音量/续播问题。

### 动态窗口标题

窗口标题会跟着状态变化（暂停 / 游戏结束 / 开歌 / FC / AP），`More WindowTitle Info` 打开后附带更多运行信息。

### 宽屏模式

`Widescreen mode`：按窗口高度横向扩展可视区域，不拉伸画面，等于免费多看到两侧的舞台。**修改后需要重启游戏**才能生效。

### 鼠标辅助

- `Mouse Position`：在鼠标指针旁显示实时坐标，调整 UI 位置时很有用。
- `Mouse Cursor Fix`：把鼠标指针压在其他游戏元素上面，解决指针被遮挡。

---

## 五、系统与工具

- **全局设置菜单**：任意界面按 `Shift + F6` 直接打开工具箱设置（等同于进入模组设置，但不用退出当前界面）。
- **多语言**：所有输出与 HUD 文本跟随 `Output Language`；语言文件缺失时有兜底，不会让脚本崩掉。
- **成就**：使用工具箱自己的成就系统记录，见 [成就与彩蛋](Achievements-and-Easter-Eggs)。
- **Quick Command**：用 JSON 配置任意按键触发一段 Lua / HScript，见 [快捷命令](Quick-Commands)。
- **软重启**：设置 `Soft Restart Key` 后，在任意界面按住该键 3 秒直接软重启回标题。
- **JustSay 替换**：把加载界面的 "Tags:" 文本换成 `JustSay/` 里的随机句子，跟随引擎语言。
- **额外脚本加载器**：`scripts/` 下的 `toolbox`、`vsliceHUD`、`others`、`playstate` 四个子目录里的 `.lua` / `.hx` 会在模组加载时自动挂载，方便扩展。

面向模组作者的细节见 [附带素材与可选脚本](Extras)。

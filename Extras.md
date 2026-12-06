# 附带素材与可选脚本

本页是 v3.0 发布包的内容地图，方便你判断"这个文件夹是干什么的""能不能改""改了会不会出事"。

## 目录结构

```
Unsent's Toolbox NF Ver/
├─ pack.json                 模组信息（名称、描述、版本 3.0、重启生效、全局运行）
├─ pack.png                  模组列表里显示的图标
├─ LICENSE                   MIT 许可证
├─ characters/               替换用角色文件（Better BF/GF）
├─ data/                     设置定义、语言、键位、成就、快捷命令、彩蛋谱面
├─ extraScript/              由设置按需加载的内部组件（不建议手改）
├─ fonts/                    界面与分数文字字体
├─ images/                   HUD、判定线、评级、Note Skin / Splash、图标
├─ JustSay/                  加载界面 Tags 文本池（EN / ZH）
├─ music/pause/              17 首暂停音乐
├─ scripts/                  模组加载时自动挂载的 lua / hx
├─ shaders/                  AprilFoolsChaos 着色器
├─ songs/what-fxxk/          彩蛋谱面的 Inst
├─ sounds/                   音效与打击音
└─ stageScripts/             全局与界面脚本（设置菜单、欢迎页、软重启、宽屏等）
```

## data/

| 文件 | 作用 | 能改吗 |
| --- | --- | --- |
| `settings.json` | 设置菜单定义（名称、说明、默认值、选项、范围） | 能，改完重启生效；改错会让设置菜单报错 |
| `language.json` | 所有输出与 HUD 文案，**不要删** | 能加语言组，但删了会满屏 `Language_ReadError` |
| `keys.json` | 调试快捷键映射 | 能，见 [快捷键](Keybinds) |
| `achievements.json` | 成就名称、描述、隐藏标记、进度上限 | 能，但改了只是改文本/进度显示 |
| `quickCommand.json` / `quickCommand-example.json` | 快捷命令配置 / 示例 | 能，见 [快捷命令](Quick-Commands) |
| `credits.txt` | 制作名单条目 | 一般不动 |
| `what-fxxk/` | 彩蛋谱面（三难度 + 解锁脚本） | 可加载，不建议改 |

`data/readme.txt` 里还有两条作者留言：**不要删 `language.json`**；如果你使用旧版引擎或不喜欢新排版，可以按注释换成旧版设置文件（v3.0 发布包内没有附带旧版设置文件，需要的话去旧版本包里找）。

## scripts/（自动加载）

模组加载时会把下面四个目录里所有 `.lua` / `.hx` 自动挂载，不需要手动登记：

| 目录 | 内容 |
| --- | --- |
| `scripts/toolbox/` | `main.lua`（调试快捷键主逻辑）、`advanced_debug.lua`（高级调试 HUD）、`quickCommand.lua`（快捷命令） |
| `scripts/playstate/` | `HUD.lua`（分数文字/背景/颜色/评级）、`ghostTapAndFCAP.lua`（空敲与判定线染色）、`doublePressGhost.lua`（角色残影）、`changeChar.lua`（Better BF/GF 替换） |
| `scripts/vsliceHUD/` | `v-slice_HUD.lua`（V-Slice 血条与分数区）、`vslice_holdcover.lua`（长按覆盖装载器）、`changeNoteSplash.lua` / `changeNoteSplash-plxel.lua`（随机水花） |
| `scripts/others/` | `others.lua`（禁用 Botplay、Miss 上限、盲打）、`one_note.lua`（合一轨）、`taunt.lua`、`show_case.lua`、`windowTitle.lua`、`easterEggs.lua` |

## extraScript/（可选组件）

这些脚本**不会**开机全部加载，而是由主脚本按设置动态 `addLuaScript` / `addHScript`：

| 文件 | 被谁加载 | 作用 |
| --- | --- | --- |
| `lerp-IL.lua` / `lerp-VSlice.lua` / `lerp-old.lua` | `v-slice_HUD.lua`（按 `Smooth Mode` / `Auto` 选择） | 三种血条缓动算法 |
| `RatingsVslice.lua` | `v-slice_HUD.lua` | V-Slice 评级数字与舞台评级 |
| `v-slice_holdCover.lua` / `-Op` / `-pixel` / `-pixel-Op` | `vslice_holdcover.lua` | 玩家/对手侧、普通/像素舞台的长按覆盖 |
| `vsliceGhostTapping.lua` | `ghostTapAndFCAP.lua`（`Ghost Tapping = V-Slice Mobile`） | V-Slice 移动端空敲规则 |
| `vslice-hold.lua` | `v-slice_HUD.lua` | V-Slice 长条样式 |
| `iconScale.hx` | `v-slice_HUD.lua` | V-Slice 血条图标随血量缩放 |

写模组时可以参考这里的写法，但不要直接改：这些文件会随版本升级被覆盖，且依赖主脚本传入的状态。

## stageScripts/

| 文件 | 作用 |
| --- | --- |
| `globals/startUp.hx` | 读取版本、拉取远程 `pack.json` 检查更新、在主菜单前插入欢迎页 |
| `globals/modSettingMenu.hx` | `Shift + F6` 全局设置菜单（独立相机 + 加载遮罩 + 错误提示） |
| `globals/softRestartAndWindow.hx` | 软重启（按住 3 秒）与宽屏模式（相机/画布尺寸自适应） |
| `globals/pauseMusic.hx` | 随机暂停音乐 + 暂停音乐修复，音量锁定 0.5 |
| `globals/sustain.hx` | 把长条渲染层插到判定线之上，保证 Hold Cover 遮挡关系正确 |
| `globals/mouse.hx` | 鼠标坐标显示与指针层级修复 |
| `globals/JustSay.hx` | 加载界面 Tags 文本替换 |
| `globals/mainMenu.hx` | 主菜单左下角的版本水印 |
| `states/UI.hx` | 欢迎页与更新提示界面 |

## 素材

### fonts/

`vcr.ttf`（界面主字体）、`consolab.ttf`、`origin.ttf`、`unsentScoreText-CN.ttf`（中文分数栏）、`unsentScoreText-pixel.ttf`（像素舞台分数栏）。

`fonts/readme.txt` 提到：如果放入名为 `Lang-ZH.ttf` 的字体，会**全局替换**游戏字体；随包没有附带这个文件，需要自备。不想要就重命名或删除。

### images/

- `icons/`：自定义角色图标，文件名必须以 `icon-` 开头，分辨率至少 300×150，否则读不到
- `noteSkins/BlindNote.*`：盲打/OneNote 用的无方向音符皮肤
- `noteSplashes/noteSplashes-vslice.*`：V-Slice 随机水花图集
- `pixelUI/`：像素舞台专用的水花、长按覆盖、盲打皮肤与 `Rattings/` 评级图
- `Rattings/`：普通舞台的评级图（marvelous/sick/good/bad/shit 与数字）
- `holdCoverBlue/Green/Purple/Red.*`：四色长按覆盖
- `unsentBottomHUDBackground(_down).png`：底部 HUD 底板（两种状态）
- `characters/`：`BF_2026`、`Gf_Amane`、`unbfPixel` 的图集与 XML

### sounds/

`hey.ogg`（嘲讽）、`yeeh.ogg`、`missnote1-3.ogg`、`sfx_full_combo.ogg`、`sfx_readygo.ogg`，以及 `hitsounds/` 下的额外打击音：`FreshIntro`、`PhigrosClick`、`冰`、`冰0-75x`、`冰0-9x`、`冰1-5x`。

### music/pause/

`1.ogg` 到 `17.ogg` 共 17 首暂停曲，暂停时随机播放且不会连续重复同一首。

### JustSay/

`JustSay-Lang-EN.txt` / `JustSay-Lang-ZH.txt` 是加载界面 "Tags: xxx" 的文本池，按引擎语言自动选择文件，随机抽一行且不会连续重复。格式：

- 一行一句，空行忽略
- 以 `#` 开头的行是注释
- 想要原版 JustSay(tags) 文本，删掉这两个文件即可

### characters/

`unsent-bf`、`unsent-bf-op`、`unsent-bf-pixel`、`unsent-bf-pixel-op`、`unsent-gf` 五份角色定义，对应 `Better BF/GF Style` 的替换。开歌前按 `9` 可临时禁用。

### shaders/

`AprilFoolsChaos.frag`：愚人节彩蛋用的全屏着色器（时间驱动的噪点/扭曲）。

## pack.json 字段

| 字段 | 值 | 含义 |
| --- | --- | --- |
| `name` | `Unsent's toolbox` | 模组名 |
| `description` | 版本号 + 简介 + 仓库与更新日志链接 | 模组列表里显示的描述 |
| `restart` | `true` | 启用/停用后需重启游戏 |
| `runsGlobally` | `true` | 全局生效，不绑定周目 |
| `color` | `[243,188,144]` | 模组列表配色 |
| `UTB_version` | `3.0` | 本地版本号，用于更新检查 |
| `UTB_discription_Chinese` / `_English` | 版本说明 | 欢迎页更新提示里展示的说明 |

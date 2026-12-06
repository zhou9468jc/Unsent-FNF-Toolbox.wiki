# 附带素材与可选脚本

本页是**当前仓库代码对应发布包**的内容地图，方便判断“这个文件夹干什么”“能不能改”“改了会不会出事”。打包脚本会排除开发文件，所以仓库里看到的文件不一定都在发布 zip 里。

## 发布包里有什么

```text
Unsent's toolbox NF Ver/
├── pack.json / pack.png          模组信息与图标
├── characters/                   5 个角色 JSON
├── data/                         设置、语言、键位、成就、谱面
├── extraScript/                  被其它脚本动态加载的 Lua / HX
├── fonts/                        分数栏、UI、调试字体
├── images/                       评级图、数字、遮罩、水花、角色图、图标、底图
├── JustSay/                      Loading 页随机句子
├── music/pause/                  17 首暂停音乐
├── scripts/                      PlayState 脚本（toolbox / playstate / vsliceHUD / others）
├── shaders/                      AprilFoolsChaos.frag
├── songs/what-fxxk/Inst.ogg      彩蛋谱面音频
├── sounds/                       miss、hey、yeeh、readygo、full_combo
└── stageScripts/                 NFE 全局 HScript
```

发布 zip **不包含**：`.git`、`releases`、`NoBuildFiles`、`神秘远古版本😈`、`有用的小脚本`、`__wiki`；也不包含 `scripts/KeySettingInterpreter.txt`、`build_releases_zip.py`、`README.md`、`update_version.py`、`.gitignore` 和所有 `.NoBuild_*` 文件。

## 关键文件

| 路径 | 作用 | 能不能动 |
| --- | --- | --- |
| `pack.json` | 模组名、版本 `UTB_version`、颜色、全局运行标记 | 不要改版本号，否则更新检查会乱 |
| `data/settings.json` | 设置菜单定义（名称、默认值、选项） | 可以改，但删了会重置菜单；不是存档 |
| `data/language.json` | 所有界面文本与 HUD 格式串 | **不要删**，缺键会回退 English 并刷错误 |
| `data/keys.json` | 快捷键映射 | 可以改，填 Flixel 键名 |
| `data/achievements.json` | 5 个成就定义 | 可以改，但 ID 要和脚本对得上 |
| `data/quickCommand.json` | Quick Command 命令表 | 可自由编辑；不存在时不执行命令 |
| `data/what-fxxk/` | 彩蛋谱面与 `script.lua` | 用于解锁 `faxian`；删了就拿不到 |
| `scripts/` | 所有 PlayState 逻辑 | 不建议删；删了对应功能直接消失 |
| `extraScript/` | 被 `addLuaScript` 动态加载的实现 | 不建议删 |
| `stageScripts/` | 全局 HScript（欢迎页、设置菜单、标题等） | 不建议删 |
| `characters/` + `images/characters/` | Better BF/GF 与 what-fxxk 用的角色 | 可替换，但帧名要对得上 |
| `fonts/` | `origin.ttf`、`unsentScoreText-CN/pixel.ttf`、`vcr.ttf`、`consolab.ttf` | 可替换，保持文件名 |
| `images/` | 评级、数字、遮罩、水花、底图 | 可替换，见下 |
| `sounds/` | `missnote1–3`、`hey`、`yeeh`、`sfx_readygo`、`sfx_full_combo` | 可替换 |
| `music/pause/1–17.ogg` | 随机暂停音乐 | 可替换/增删，但代码只列了 1–17 |
| `JustSay/JustSay-Lang-EN.txt`、`-ZH.txt` | Loading 页随机句子 | 可编辑；删掉两个文件恢复原版 justsay |
| `shaders/AprilFoolsChaos.frag` | 愚人节滤镜 | 删了当天的滤镜会失效 |

## 可替换素材

### 角色图标

- 放在 `images/icons/`，文件名必须以 `icon-` 开头，例如 `icon-unsent-bf.png`；
- 分辨率至少 **300×150**；
- 名字要和角色 JSON 的 `healthicon` 对应：`unsent-bf`、`unsent-gf`；像素 BF 用的是引擎自带的 `bf-pixel`。

### 角色

`characters/` 下有 5 个 JSON：

| JSON | 贴图 | 图标 |
| --- | --- | --- |
| `unsent-bf.json` | `characters/Unsent_BF` | `unsent-bf` |
| `unsent-bf-op.json` | `characters/Unsent_BF` | `unsent-bf` |
| `unsent-bf-pixel.json` | `characters/Unsent_BF_Pixel` | `bf-pixel` |
| `unsent-bf-pixel-op.json` | `characters/Unsent_BF_Pixel` | `bf-pixel` |
| `unsent-gf.json` | `characters/Unsent_GF` | `unsent-gf` |

替换时保持 XML 里的动画名不变（`idle`、`singLEFT`、`singDOWN`、`singUP`、`singRIGHT`、`hey` 等），否则 Better BF/GF 和嘲讽动画会找不到帧。

### 评级图与连击数字

当前代码的目录布局（**没有** `images/Rattings/` 这个子目录了）：

- 非像素：`images/bad.png`、`good.png`、`sick.png`、`shit.png`、`marvelous.png`、`num0.png`–`num9.png`；
- 像素：`images/pixelUI/bad-pixel.png`、`good-pixel.png`、`sick-pixel.png`、`shit-pixel.png`、`marvelous-pixel.png`、`num0-pixel.png`–`num9-pixel.png`、`combo-pixel.png`。

`RatingsVslice.lua` 实际只映射 `sick / good / bad / shit`；`marvelous` 只预加载，不单独显示（沿用 `sick`）。

### 长按遮罩

- 非像素：`images/holdCoverPurple/Blue/Green/Red.png` + 同名 `.xml`；
- 像素：`images/pixelUI/pixelNoteHoldCover.png` + `.xml`；
- 方向配色固定：左紫、下蓝、上绿、右红；
- 位置偏移用设置里的 `Hold Cover Offset X/Y`。

### 音符水花

- 非像素：`images/noteSplashes/noteSplashes-vslice.png` + `.xml`；
- 像素：`images/pixelUI/noteSplashes/pixelNoteSplash.png` + `.xml`；
- 只在 V-Slice HUD 下替换，且分像素/非像素两套脚本。

### 盲打贴图

- 非像素：`images/noteSkins/BlindNote.png` + `.xml`；
- 像素：`images/pixelUI/noteSkins/BlindNote.png` + `BlindNoteENDS.png`。

### 底部 HUD 底图

- `images/unsentBottomHUDBackground.png`：上滚；
- `images/unsentBottomHUDBackground_down.png`：下滚；
- 代码按 800×120 缩放，替换时保持横条比例。

### 字体

| 文件 | 用途 |
| --- | --- |
| `origin.ttf` | V-Slice HUD 的 `unsentOriginalScore` 分数文本 |
| `unsentScoreText-CN.ttf` | 中文分数栏（非像素） |
| `unsentScoreText-pixel.ttf` | 中文分数栏（像素舞台） |
| `vcr.ttf` | 设置菜单/欢迎页 |
| `consolab.ttf` | Advanced Debug 面板 |

`fonts/readme.txt` 说放一个 `Lang-ZH.ttf` 会全局替换游戏字体；发布包默认没有这个文件。

### JustSay

- `JustSay/JustSay-Lang-EN.txt`、`JustSay-Lang-ZH.txt`；
- 按当前语言读对应文件，跳过空行与 `#` 注释，随机取一句且避免连续重复；
- 删掉这两个文件就恢复原版 justsay。

### 暂停音乐

`music/pause/1.ogg`–`17.ogg`。代码里的列表写死 1–17，随机时排除上一首和编号相邻的曲目；换成自己的歌时保持文件名。

### 音效

| 文件 | 用途 |
| --- | --- |
| `sounds/missnote1–3.ogg` | Ghost Tap 惩罚/空敲的 Miss 音 |
| `sounds/hey.ogg`、`yeeh.ogg` | 嘲讽音效 |
| `sounds/sfx_readygo.ogg` | MuseDash 自定义倒计时 |
| `sounds/sfx_full_combo.ogg` | MuseDash 无 Miss 结算 |
| `sounds/hitsounds/*` | **当前没有脚本引用**，只是附带素材 |

## 过时说明与废弃文件

- `data/readme.txt` 写着“删除 `settings.json`，把 `settings.json.old1-2-1` 改名”。**发布包里没有 `settings.json.old1-2-1`**；仓库里只有被 `.NoBuild_*` 排除的开发文件（`data/.NoBuild_setting.json.1-2-2`、`data/.NoBuild_settings.json.old1-2-EN`）。想重置设置，直接删 `data/settings.json` 或重置模组设置即可。
- `sounds/.NoBuild_hey.ogg.old`、`images/.NoBuild_unsentBottomHUDBackground.png.bak`、`fonts/.NoBuild_Lang-ZH.ttf` 等都不会进发布包。
- `images/credits/unsent.png` 与 `images/credits/unsent.png：不要删我＞﹏＜` 是占位/玩笑文件，不影响运行。
- `有用的小脚本/`、`神秘远古版本😈/` 只存在于仓库，不进发布包。

---

*本页依据：仓库文件树、`build_releases_zip.py`、`extraScript/v-slice_holdCover*.lua`、`scripts/vsliceHUD/changeNoteSplash*.lua`、`scripts/playstate/HUD.lua`、`data/readme.txt`、`fonts/readme.txt`、`images/icons/readme.txt`、`JustSay/readme.txt`。*

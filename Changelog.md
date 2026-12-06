# 更新记录

## 版本口径

- 发布包与主菜单水印：**v3.0**（`pack.json` 的 `UTB_version = "3.0"`，`mainMenu.hx` 显示 `Unsent's Toolbox v 3.0`）。
- 本 Wiki 的内容基准：**仓库当前代码**。仓库在 v3.0 发布之后还有一些未发版改动，下面单独列出。
- 发布 zip 由 `build_releases_zip.py` 生成，根目录名为 `Unsent's Toolbox NF Ver`；`__wiki` 已被加入排除列表，所以本目录会随仓库提交，但不会被打进发布包。

## v3.0（当前发布包）

`pack.json` 里的发布说明只有一句：

> Version 3.0
> 本版本添加了进行了一些优化以及修复一些bug。

因此这里不替作者编造详细条目。v3.0 发布包已经包含本 Wiki 描述的绝大部分功能：分数栏、Better Rank、Ghost Tap 三档、V-Slice HUD、Showcase、One Note、盲打、Better BF/GF、嘲讽、随机暂停音乐、宽屏、软重启、Quick Command、成就与彩蛋等。

## v3.0 之后仓库中的未发版改动

以下差异来自当前仓库代码与 v3.0 发布包的对比；使用发布包的用户可能看不到这些内容：

| 项目 | v3.0 发布包 | 仓库当前代码 |
| --- | --- | --- |
| `press100` 成就上限 | 100 次 | **500 次**（`achievements.json` 的 `maxScore` 与 `main.lua` 都改为 500） |
| `scroll100` 成就 | 无 | 新增隐藏成就：滚动速度 ≥ 100 解锁 |
| 评级图目录 | 使用 `images/Rattings/` 与 `pixelUI/Rattings/` | 改为 `images/` 根目录的 `bad/good/sick/shit/marvelous/num*.png`，像素版改为 `images/pixelUI/*-pixel.png` |
| 打包排除 | 无 `__wiki` | `build_releases_zip.py` 的 `EXCLUDE_DIRS` 增加 `__wiki` |
| `data/readme.txt` | 指向 `settings.json.old1-2-1` | 文件仍是旧文案，但发布包已不含该文件（相关旧配置被 `.NoBuild_*` 排除） |

> 如果你只使用 Releases 里的 v3.0，请按“v3.0 发布包”理解成就上限（100 次）和评级图目录；如果你直接用仓库目录运行，则以本文其他页面的“当前代码”为准。

## 本次 Wiki 修订（相对上一版）

上一版 Wiki 有几处与代码不一致，本版已按代码改正：

- 血量快捷键：`Alt + 3/4` 是 **±0.1（显示 ±5%）**，`Alt + Shift` 才是 ±0.4（±20%）；不是 ±10%。
- 血量显示：`health × 50`，范围是 **0–100%**（1.0 = 50%），不是 0–200%。
- 分数栏“空敲”列：由 **`ghostTapping ≠ Engine`** 决定，不是由 `Show Ghost Tap Count` 决定；后者只控制 Punishment 模式屏幕下方的计数文本。
- Better Rank：只改**分数栏文本**，不替换引擎结算评级。
- Health Smooth Speed：只有 **UTB Old Mode** 真正使用；VSlice/IL 是固定速度。
- 评级图路径：当前代码已没有 `images/Rattings/`，改为根目录与 `pixelUI/*-pixel`。
- `data/readme.txt` 提到的 `settings.json.old1-2-1` 不在发布包内，已标注为过时说明。
- 成就：当前代码是 **500 次**，并新增 `scroll100`。

## 已知代码现状 / 小问题

这些不是“功能说明”，而是读代码时能确认的行为，遇到时不必怀疑自己设置错了：

- **UTB Punishment 的空敲列**：惩罚函数没有调用 `onGhostTap`，而分数栏的空敲数由 `onGhostTap` 累加，所以 Punishment 模式下分数栏通常一直显示 `0`；实际计数看屏幕下方的 `Ghost Tap: N / limit`。
- **`5` 输出开关**：条件里包含 `not disableCheckVer`。也就是说开启“Disable Engine Version Check”后，`5` 反而不能切换输出。
- **下滚时原 `scoreTxt` 的上移**：`HUD.lua` 里的条件是 `if not getModSetting("originalHealthBar") == true`，Lua 运算顺序使它恒为 false，所以原分数文本不会被额外上移；V-Slice HUD 下原文本本来就被移到屏幕外，影响较小。
- **设置文案与代码数量不一致**：`Score Text Color` 的说明写“28 Colors”，代码固定颜色列表是 **27 个**。
- **每次启动可能看到“检查中”**：版本检查是异步的，主菜单加载时可能还没完成；这是 `startUp.hx` 的既定逻辑，不代表模组损坏。
- **`showcase` 成就**：判断写在 `onUpdate` 最前面、`scriptEnabled` 检查之前，所以 Showcase 下仍可用 `1` 解锁；但其它快捷键确实全部失效。

---

*本页依据：`pack.json`、`data/achievements.json`、`scripts/toolbox/main.lua`、`extraScript/RatingsVslice.lua`、`build_releases_zip.py`、`stageScripts/globals/mainMenu.hx`、`data/readme.txt`。*

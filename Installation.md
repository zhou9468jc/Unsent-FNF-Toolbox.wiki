# 安装与升级

## 环境要求

| 项目 | 要求 |
| --- | --- |
| 引擎 | **NovaFlare Engine 1.2.x**（设置格式按 1.2.1-Hotfix2 制作） |
| 运行方式 | 放进 `mods` 文件夹，在模组列表启用；`pack.json` 标记为 `runsGlobally`、`restart: true` |
| 引擎识别 | 脚本用 `cpuControlled_opponent` 是否存在判断“是不是 NFE” |
| 低版本 | 代码能识别 1.0.1 / 1.1.8，但 HUD、设置项和部分 API 不保证可用 |

安装前先确认游戏目录结构是：

```text
游戏目录/
└── mods/
    └── Unsent's toolbox NF Ver/
        ├── pack.json
        ├── data/
        ├── scripts/
        ├── extraScript/
        └── ...
```

**文件夹名建议保持 `Unsent's toolbox NF Ver` 原样。** Windows 不区分大小写，`Unsent's Toolbox NF Ver` 也能跑；但 `startUp.hx` 读取本地版本时写死了 `mods/Unsent's toolbox NF Ver/pack.json`，改成别的名字会让本地版本读成 `0.0`，更新提示就会一直出现。

## 安装步骤

1. 打开 [Releases](https://github.com/zhou9468jc/Unsent-FNF-Toolbox/releases)，下载最新的发布 zip（当前为 v3.0）。
2. 解压，把 **`Unsent's toolbox NF Ver` 整个文件夹**放进 `mods`，不要只拷贝里面的 `scripts`。
3. 启动游戏，在模组列表勾选启用；因为 `pack.json` 带 `restart: true`，启用后按提示重启。
4. 进入游戏后按 **`Shift + F6`** 打开工具箱设置；也可以在模组列表的“设置”里进。
5. 如果要使用快捷键，把 **`Enable Debug ToolBox`** 设为开启。它默认关闭，关闭时快捷键分支不会启用。

## 首次启动的欢迎页 / 更新页

`startUp.hx` 会拦截本次运行中**第一次进入主菜单**，并按下面的条件决定是否插入自己的页面：

- 从没看过欢迎页（存档键 `utbWelcomeSeen` 不为 `true`）→ 显示欢迎页，选语言后按 `Enter` / 点“确定”；
- 看过欢迎页，但版本检查还没完成 → 显示“检查中”页，检查完自动关闭或跳到更新页；
- 检查完成且远端版本更新 → 显示更新页，三个选项分别是：
  - **更新（Enter）**：打开 GitHub 仓库页面，不会自动下载；
  - **忽略（Escape / 忽略按钮）**：这次先不进更新页；
  - **不再询问**：把 `noCheckVer` 写成 `true`，以后不再显示更新页（欢迎页仍按首次逻辑出现）。

> 版本检查比较的是**本地 `pack.json` 的 `UTB_version`** 和远端 `https://zhou9468jc.github.io/Unsent-FNF-Toolbox/pack.json` 的 `UTB_version`。如果本地 `pack.json` 读不到，会按 `0.0` 处理，于是每次都提示更新——这通常就是文件夹被改名了。

## 升级

1. 关闭游戏。
2. 备份 `data/settings.json`（想保留设置的话）。
3. 用新发布包覆盖整个模组文件夹，或删掉旧文件夹后放入新文件夹。
4. 把备份的 `data/settings.json` 放回去；新增设置项会自动使用默认值。
5. `data/language.json` **不要删**，它是语言文本的兜底文件；缺语言键时会回退 `English` 并打印 `Language_ReadError`。

## 不要直接拿源码文件夹当发布版用

`main.lua` 会检测模组目录下是否存在 `.git`：

- 有 `.git`，且没有 `.NoBuild_UTB_Developer_dont_warnning_me_source_code` 标记 → 弹窗提醒“你用的是源码”；
- 发布 zip 已经排除了 `.git`、`releases`、`__wiki`、`build_releases_zip.py`、`README.md` 和 `.NoBuild_*` 开发文件。

所以正常使用请下载 Releases 里的 zip；只有开发时才直接把仓库目录放进 `mods`。

## 引擎检查与报错

`main.lua` 顶部的检测顺序：

1. 读不到 `cpuControlled_opponent` → 判定不是 NFE，弹出 `Incorrect_Engine`，提示需要 NovaFlare Engine；
2. 是 NFE，但缺少 `readJson`（对应 1.1.8 及更早）→ 弹出 `Version_Too_Old`；
3. `disableCheckVer` 开启时跳过以上两项检查，但**不会让旧引擎突然支持新 API**，出问题请关掉它再排查。

## 卸载

删除 `mods/Unsent's toolbox NF Ver` 文件夹即可。游戏存档里可能残留 `modSettings["Unsent's toolbox NF Ver"]` 与 `utbWelcomeSeen`、`utbLocalVersion` 等键，不影响其他模组；想彻底清掉可在游戏设置里重置模组设置。

---

*本页依据：`pack.json`、`stageScripts/globals/startUp.hx`、`stageScripts/states/UI.hx`、`scripts/toolbox/main.lua`、`build_releases_zip.py`。*

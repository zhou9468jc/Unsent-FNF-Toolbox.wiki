# 安装与升级

## 环境要求

| 项目 | 要求 |
| --- | --- |
| 引擎 | **NovaFlare Engine 1.2.x**（发布包面向 1.2.1 / 1.2.1-Hotfix 制作） |
| 引擎兼容下限 | 1.2.0 起为完整支持；1.1.8 能跑但会提示版本过旧，部分功能可能异常 |
| 原版 Psych Engine | **不支持**，启动时会弹窗提示"引擎版本错误" |
| 游戏本体 | Friday Night Funkin'（NF 引擎自带资源即可，不需要额外模组） |

模组在 `pack.json` 里声明了 `restart: true` 和 `runsGlobally: true`，因此**启用或停用模组后需要重启游戏**，并且它的脚本是全局生效的（不限某个周目/歌曲）。

## 安装步骤

1. 打开仓库的 [Releases](https://github.com/zhou9468jc/Unsent-FNF-Toolbox/releases)，下载最新发布包（当前为 `Unsent's Toolbox NF Ver v3.0.zip`）。
2. 解压压缩包。
3. 把解压出来的 `Unsent's Toolbox NF Ver` 文件夹整体放进游戏目录下的 `mods` 文件夹，最终路径类似：
   ```
   <游戏目录>/mods/Unsent's Toolbox NF Ver/pack.json
   ```
4. 启动游戏，在模组列表中勾选启用 Unsent's Toolbox。
5. **重启游戏**，然后进入 模组设置 → Unsent's Toolbox，把 `Enable Debug ToolBox` 打开。

> **建议保持文件夹原名。** 欢迎页的"不再询问"与设置菜单会按模组目录名写入存档，改名后这些偏好可能对不上。

## 首次启动会发生什么

第一次进入主菜单时，工具箱会先插入一个欢迎页：

1. **选择语言**：`English` / `中文`，确定后写入模组设置，之后可随时在模组设置里改。
2. **检查更新**：后台读取项目主页上的 `pack.json`，与本地版本号比较（支持 `hotfix` / `hf` 后缀）。发现新版本会显示当前版本、最新版本和三个按钮：
   - **前往更新**：打开 Releases 页面
   - **忽略**：本次不处理
   - **不再询问**：写入 `Disable Toolbox Version Check`，以后不再自动检查

没联网时检查会直接失败并跳过，不影响使用。欢迎页只在第一次出现；之后再想看到它，需要清除存档里的 `utbWelcomeSeen`。

## 升级

1. 关闭游戏。
2. 用新版本的文件夹**覆盖**旧的 `mods/Unsent's Toolbox NF Ver`。
3. 如果你改过下面这些文件，覆盖前先备份、覆盖后再放回去：
   - `data/keys.json`（自定义键位）
   - `data/quickCommand.json`（快捷命令）
   - `JustSay/JustSay-Lang-*.txt`（自定义加载文本）
   - `images/icons/`、`fonts/` 里自己加的素材
4. 启动游戏确认版本号（主菜单左下角会显示 `Unsent's Toolbox v x.x`）。

> 各项功能开关保存在**游戏存档**里，不在 `data/settings.json` 中。`settings.json` 只是设置菜单的定义文件，覆盖升级不会清掉你的设置。

## 停用与卸载

- 临时停用：在模组列表里取消勾选，重启游戏。
- 彻底删除：取消勾选后删除 `mods/Unsent's Toolbox NF Ver` 文件夹。存档里会留下该模组的设置项，一般无影响；若之后重新装回，旧设置会自动沿用。

## 关于"用源码运行"

如果模组目录里存在 `.git`，工具箱会弹窗提示 *Source code detected. It is recommended to use the release version.* —— 发布包不带 `.git`，正常安装不会看到这个提示。请使用 Releases 里的发布版，不要直接把开发目录丢进 `mods` 运行。

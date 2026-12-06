# 快捷键与自定义键位

## 前提

- 模组设置里 **`Enable Debug ToolBox`** 必须为开启状态，否则所有调试快捷键都不响应。
- 除 `Shift + F6`（全局设置菜单）与 `9`（临时禁用 Better BF/GF）外，其余都是工具箱的调试快捷键。

## 默认键位（v3.0）

| 按键 | 功能 |
| --- | --- |
| `1` | 开关 Botplay |
| `Shift + 1` | 开关假 Botplay（只显示/隐藏 Botplay 文字） |
| `2` | 开关练习模式 |
| `3` / `4` | 滚动速度 +0.1 / -0.1 |
| `Shift + 3` / `Shift + 4` | 滚动速度 +0.5 / -0.5 |
| `Ctrl + 3` / `Ctrl + 4` | 播放速度 +0.1 / -0.1 |
| `Ctrl + Shift + 3` / `Ctrl + Shift + 4` | 播放速度 +0.5 / -0.5 |
| `Alt + 3` / `Alt + 4` | 血量 +5% / -5% |
| `Alt + Shift + 3` / `Alt + Shift + 4` | 血量 +20% / -20% |
| `Ctrl + R` | 播放速度重置为 1.0 |
| `Shift + R` | 滚动速度重置为本局初始值 |
| `Alt + R` | 血量重置为 50% |
| `Space + 6` | 进入软暂停（需开启 `Soft Pause`） |
| `Space` | 退出软暂停 |
| `5` | 开关工具箱左上角输出（高级调试模式下不可关） |
| `Shift + F6` | 在任意界面打开工具箱设置菜单 |
| `9` | 歌曲开始前临时禁用 Better BF/GF 外观（一次性） |

补充说明：

- 单独按 `R` 不会触发任何重置，必须带 `Ctrl` / `Shift` / `Alt`。
- 调节类按键有冷却（0.1 秒），开关类为 0.3 秒，按住不会连发到失控。
- 软暂停期间仍然可以用 `Ctrl + 3/4` 改播放速度。
- 嘲讽键（`Taunt Key`）与软重启键（`Soft Restart Key`）在**模组设置**里选，不在 `keys.json` 里，默认都是 `Disable`。
- 播放速度与滚动速度的下限都是 0.1，不会调到 0 把谱面停住。

## 自定义键位：`data/keys.json`

工具箱的所有调试快捷键都可以在 `data/keys.json` 里改，改完重启游戏生效。

```json
{
  "comment": {
    "1": "自定义键位一定要填 Flixel 键位名！",
    "2": "禁用某个键时填 Disabled，不要填 NONE。"
  },
  "Toggle": {
    "Botplay": "ONE",
    "Practice": "TWO",
    "FakeBotplayModifier": "SHIFT",
    "Reset": "R",
    "Increase": "THREE",
    "Decrease": "FOUR",
    "SoftPause1": "SIX",
    "SoftPause2": "Disabled",
    "Print": "FIVE"
  },
  "Modifier": {
    "SoftPauseModifierAndExit": "SPACE",
    "Control": "CONTROL",
    "Alt": "ALT",
    "Shift": "SHIFT"
  }
}
```

| 字段 | 作用 |
| --- | --- |
| `Toggle.Botplay` | Botplay 开关 |
| `Toggle.Practice` | 练习模式开关 |
| `Toggle.FakeBotplayModifier` | 假 Botplay 的修饰键（默认与 `Botplay` 组合） |
| `Toggle.Reset` | 重置系列的基础按键 |
| `Toggle.Increase` / `Toggle.Decrease` | 加/减数值用的两个按键 |
| `Toggle.SoftPause1` / `Toggle.SoftPause2` | 两个软暂停触发键，都配合 `SoftPauseModifierAndExit` 使用 |
| `Toggle.Print` | 工具箱输出开关 |
| `Modifier.SoftPauseModifierAndExit` | 软暂停的进入修饰键，同时是退出键 |
| `Modifier.Control` / `Alt` / `Shift` | 三个修饰键，一般不要改 |

### 注意事项

- **必须填 Flixel 键位名**（例如 `ONE`、`TWO`、`R`、`SPACE`、`CONTROL`、`F1`），不能随便写 `Ctrl`、`数字1` 之类。
- 禁用某个键请填 `"Disabled"`。填 `"NONE"`、`"ANY"`、空字符串或删掉字段都可能让脚本报错。
- 改 `Toggle.Reset` 后，重置功能不再依赖引擎的 `No Reset` 开关（判定逻辑是"键位不是 R 就视为安全"）。
- 保留 JSON 结构、逗号和引号，改坏了工具箱会读不到键位并回落到默认值。
- 改之前备份一份 `keys.json`。

> 小提示：早期文档里把文件名写成 `data/key.json`，v3.0 发布包里的实际文件名是 **`data/keys.json`**（带 s）。

# 快捷键与自定义键位

## 生效前提

- **`Enable Debug ToolBox` 必须开启**。`main.lua` 在定义快捷键逻辑之前就判断 `developerMode`，关闭时整个快捷键部分不会执行。
- **Showcase 模式开启时不生效**。`onCreate` 会提前 `return`，`scriptEnabled` 保持 false，`onUpdate` 里的快捷键分支全部被跳过（只有最前面的 `showcase` 成就判断例外）。
- 非 NFE 环境下 `developerMode` 会被强制设为 `false`，快捷键同样不可用。
- `Shift + F6`（设置菜单）和 `9`（取消 Better BF/GF 替换）不属于上述快捷键系统，单独生效。

## 默认键位

“数值”列是代码里实际加减的量；血量一栏同时给出分数栏/提示里显示的百分比（`health × 50`）。

| 操作 | 默认键 | 数值 / 效果 | 冷却 |
| --- | --- | --- | --- |
| 开关 Botplay | `1` | `cpuControlled` 取反；开启时按 `showBotText` 决定是否显示 `botplayTxt`（V-Slice HUD 下不显示） | 0.3s |
| 假 Botplay | `Shift + 1` | 只切换 `botplayTxt.visible`，不真的自动打；真 Botplay 已开时会报“请先关闭 Botplay” | 0.3s |
| 开关练习模式 | `2` | `practiceMode` 取反 | 0.3s |
| 滚动速度 + | `3` | `+0.1` | 0.1s |
| 滚动速度 +（大步） | `Shift + 3` | `+0.5` | 0.1s |
| 滚动速度 - | `4` | `-0.1` | 0.1s |
| 滚动速度 -（大步） | `Shift + 4` | `-0.5` | 0.1s |
| 播放速度 + | `Ctrl + 3` | `+0.1` | 0.1s |
| 播放速度 +（大步） | `Ctrl + Shift + 3` | `+0.5` | 0.1s |
| 播放速度 - | `Ctrl + 4` | `-0.1` | 0.1s |
| 播放速度 -（大步） | `Ctrl + Shift + 4` | `-0.5` | 0.1s |
| 血量 + | `Alt + 3` | `+0.1`（显示 `+5%`） | 0.1s |
| 血量 +（大步） | `Alt + Shift + 3` | `+0.4`（显示 `+20%`） | 0.1s |
| 血量 - | `Alt + 4` | `-0.1`（显示 `-5%`） | 0.1s |
| 血量 -（大步） | `Alt + Shift + 4` | `-0.4`（显示 `-20%`） | 0.1s |
| 重置播放速度 | `Ctrl + R` | 播放速度回到 `1` | 0.3s |
| 重置滚动速度 | `Shift + R` | 回到本局开始时的滚动速度 | 0.3s |
| 重置血量 | `Alt + R` | 血量回到 `1`（显示 `50%`） | 0.3s |
| 单独按 `R` | `R` | **工具箱不处理**；这是引擎自己的重开键 | — |
| 进入软暂停 | `Space + 6` | 需开启 `Soft Pause`；暂停音乐、timing、vocals | 0.3s |
| 退出软暂停 | `Space` | 恢复上面四项 | 0.3s |
| 切换工具箱输出 | `5` | 切换 `hideDevPrint`；需要 `disableCheckVer` 关闭且 `advancedDebugMode` 关闭 | 0.3s |

### 范围与限制

- 滚动速度最低 `0.1`，**没有上限**；达到 `100` 会解锁隐藏成就 `scroll100`。
- 播放速度最低 `0.1`，没有上限。
- 血量夹在 `0–2`；显示百分比是 `health × 50`，所以 `1.0 = 50%`，`2.0 = 100%`，不是 0–200%。
- 软暂停进入后会等待音乐/timing 就绪，超过 **3 秒**仍未就绪会报 `Soft Pause initialization timed out after 3 seconds!`；等待期间仍可用 `Ctrl + 3/4` 调播放速度。
- 每次成功触发快捷键都会让 `shortcutUse + 1`；一局内达到 500 次会在结算时写入成就分数（见[成就](Achievements-and-Easter-Eggs)）。

## 关于重置键与 No Reset

工具箱的重置逻辑**不检查** `No Reset`，它只会在开歌时检查并打印两条警告：

- `WARNING: No Reset is disabled!`
- `Please enable No Reset before using "Reset Property"!`

但默认的 `R` 同时是引擎的重开键。如果引擎的 `No Reset` 没开，按 `R` 会先被引擎拿去重开歌曲，看起来就像“重置把歌重置了”。解决办法二选一：

1. 在引擎设置里开启 **No Reset**；
2. 或在 `data/keys.json` 里把 `Toggle.Reset` 改成别的键（代码检测到 `Reset ≠ "R"` 就认为不会冲突）。

## 自定义键位

键位表在 `data/keys.json`，读取失败时 `main.lua` 会退回内置默认值。结构如下：

```json
{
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

注意事项：

- 必须填 **Flixel 键名**（如 `ONE`、`TWO`、`SPACE`、`F1`）。
- 禁用某个键请填 `Disabled`，不要填 `NONE`——`data/keys.json` 的注释明确写了填错会让脚本出错。
- 改完需要重进歌曲/重启游戏让脚本重新读取。
- `Shift + F6` 的设置菜单是 Haxe 全局脚本，不受 `keys.json` 影响。

---

*本页依据：`scripts/toolbox/main.lua`、`data/keys.json`、`stageScripts/globals/modSettingMenu.hx`。*

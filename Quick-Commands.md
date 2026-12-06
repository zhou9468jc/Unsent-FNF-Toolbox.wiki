# 快捷命令 Quick Command

Quick Command 让你在 `data/quickCommand.json` 里配置“按某个键 → 执行一段 Lua 或 HScript”，不用改脚本就能做临时调试、加血、切相机、播声音之类的小操作。

它是**独立脚本** `scripts/toolbox/quickCommand.lua`，不受 `Enable Debug ToolBox` 影响，也不需要打开快捷键开关；但反过来，它也不会增加工具箱的快捷键计数。

## 文件

| 文件 | 作用 |
| --- | --- |
| `data/quickCommand.json` | 真正加载的命令表 |
| `data/quickCommand-example.json` | 示例，不会被执行；可以参考格式 |

## 格式

顶层可以是一个对象：

```json
{
  "enableAll": true,
  "commands": [
    {
      "name": "Health +10%",
      "enable": true,
      "key": "F2",
      "type": "lua",
      "code": "setProperty('health', getProperty('health') + 0.1)"
    }
  ]
}
```

也可以直接是一个数组（代码里 `data.commands or data`）：

```json
[
  {
    "name": "Camera Zoom",
    "key": "F4",
    "type": "hscript",
    "code": "game.camGame.zoom = 1.5;"
  }
]
```

字段说明：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | 否 | 只用于打印日志，缺省为 `Unknown` |
| `key` | 是 | Flixel 键名，如 `F1`、`ONE`、`SPACE` |
| `type` | 是 | `lua` 或 `hscript` |
| `code` | 是 | 要执行的代码 |
| `enable` | 否 | `false` 时跳过；缺省视为启用 |
| `enableAll` | 否 | 顶层开关，**只有显式写 `false` 才关闭全部** |

加载条件（代码原文）：`enableAll` 为真、`v.enable ~= false`、且 `key/type/code` 都存在时才加入命令表。

## 执行方式

- 每帧遍历命令表，检测 `keyboardJustPressed(key)`；
- `lua`：`load(code)` 后 `pcall(func)`；
- `hscript`：`runHaxeCode(code)`，失败会打印错误；
- 未知 `type` 会打印 `Unknown type`；
- 命令表在 `onCreate` 时加载一次，改完 JSON 需要重进歌曲/重启游戏。

Lua 代码运行在脚本环境里，可以直接用 `setProperty`、`getProperty`、`debugPrint` 等接口；HScript 里可以访问 `game`、`FlxG` 等。示例文件里就有加血、重置血量、改相机缩放、播 `confirmMenu`、读取 BF 坐标、切练习模式等写法，可以直接照抄改键。

## 注意

- **JSON 必须是严格 JSON**：不能写 `//` 注释，不能有尾逗号，否则解析失败，整个文件不会加载。
- 同一个键不要和工具箱快捷键（`1–6`、`R`、`Shift+F6` 等）冲突；两个脚本都会收到按键，可能同时执行。
- 这是任意代码执行入口。只加载你信任的 `quickCommand.json`，不要直接使用别人发给你的配置文件。
- 命令不会计入 `press100` 成就，也不会触发工具箱的冷却。

## 最小可用示例

```json
{
  "enableAll": true,
  "commands": [
    {
      "name": "Test Message",
      "key": "F1",
      "type": "lua",
      "code": "debugPrint('QuickCommand Test OK')"
    },
    {
      "name": "Health Reset",
      "key": "F3",
      "type": "lua",
      "code": "setProperty('health', 1)"
    }
  ]
}
```

---

*本页依据：`scripts/toolbox/quickCommand.lua`、`data/quickCommand.json`、`data/quickCommand-example.json`。*

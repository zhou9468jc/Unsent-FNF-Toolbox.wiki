# 快捷命令 Quick Command

Quick Command 让你在 `data/quickCommand.json` 里配置"按某个键 → 执行一段 Lua 或 HScript"，不用改脚本就能做临时调试、加血、切相机、播声音之类的小操作。

## 文件

| 文件 | 用途 |
| --- | --- |
| `data/quickCommand.json` | 正式配置，工具箱只读这个文件 |
| `data/quickCommand-example.json` | 官方示例，含 9 条命令，可直接复制参考 |

发布包自带的 `quickCommand.json` 只有一条测试命令：

```json
{
  "enableAll": true,
  "commands": [
    {
      "name": "Test Message",
      "enable": true,
      "key": "F1",
      "type": "lua",
      "code": "debugPrint(\"QuickCommand Test OK\")"
    }
  ]
}
```

## 字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `enableAll` | Boolean | 总开关。只有不为 `false` 时才加载命令 |
| `commands` | Array | 命令列表，可放多条 |
| `name` | String | 命令名，会在输出里显示，方便认 |
| `enable` | Boolean | 单条开关，`false` 时该条不加载 |
| `key` | String | **Flixel 键位名**，如 `F1`、`F2`、`K`、`SPACE` |
| `type` | String | `lua` 或 `hscript` |
| `code` | String | 要执行的代码，字符串形式 |

触发逻辑：`enableAll` 未关闭、该条 `enable` 未关闭、`key` / `type` / `code` 都存在时，这条命令才会注册；同一按键只能绑一条（后写的覆盖前面的）。

## 执行方式

- `lua`：把 `code` 当普通 Lua 代码 `load` 后在模组 Lua 环境里执行，所以可以直接用 `debugPrint`、`setProperty`、`getProperty`、`runTimer` 等模组 API。
- `hscript`：通过引擎的 `runHaxeCode` 执行，适合直接操作 `game.` 之类的 Haxe 对象。

执行失败不会崩游戏，会在左上角输出 `QuickCommand Lua Error` / `QuickCommand HScript Error` 等提示。

## 示例（摘自 `quickCommand-example.json`）

| 按键 | 类型 | 代码 | 效果 |
| --- | --- | --- | --- |
| `F1` | lua | `debugPrint("QuickCommand Test OK")` | 输出测试信息 |
| `F2` | lua | `setProperty('health',getProperty('health')+0.1)` | 血量 +10% |
| `F3` | lua | `setProperty('health',1)` | 血量重置 |
| `F4` | hscript | `game.camGame.zoom = 1.5;` | 相机放大 |
| `F5` | hscript | `FlxG.sound.play(Paths.sound('confirmMenu'));` | 播放确认音 |
| `F6` | lua | 读取并打印 BF 坐标 | 查角色位置 |
| `F7` | lua | `setProperty('practiceMode',not getProperty('practiceMode'))` | 切换练习模式 |
| `F8` | hscript | `trace("HScript QuickCommand Test");` | HScript 测试 |
| `F9` | lua | `debugPrint("This command is disabled")` | `enable: false`，不会执行 |

## 注意

- `key` 必须写 Flixel 键位名，写 `F1` 可以，写 `F1键` 不行。
- JSON 用英文双引号；代码字符串内部的双引号要写成 `\"`；最后一条后面不要加逗号。
- 多条命令之间用英文逗号分隔，整体结构别动。
- 命令只在模组加载时读取一次，改完 `quickCommand.json` 请重启游戏。
- 别拿来源不明的代码往里贴——`hscript` 等于直接跑 Haxe，权限和模组脚本一样大。

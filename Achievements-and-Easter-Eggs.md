# 成就与彩蛋

## 成就

成就定义在 `data/achievements.json`，进度随存档保存，和引擎原生成就互不影响。当前共 **5 个**：

| ID | 名称 | 隐藏 | 解锁条件（代码实际判定） |
| --- | --- | --- | --- |
| `noNote` | Self-Deception 自欺欺人 | 否 | 开启 Blind Play，且整张谱面没有任何 `mustPress` 的玩家音符 |
| `faxian` | CAUGHT! 被发现了！ | 是 | 游玩 `what-fxxk` 并坚持到曲终 |
| `showcase` | Do it YOURSELF? 自己来吗？ | 否 | Showcase 模式下按 `1` 尝试操作 Botplay |
| `press100` | What-are-you-DOING?! 你在干什么？！ | 否 | 单局使用工具箱快捷键累计 500 次 |
| `scroll100` | Faster-than-light 超光速 | 是 | 单局把滚动速度调到 ≥ 100 |

### noNote

`others.lua` 在 `onSongStart` 检查：Blind Play 不是 `Disable`，并且 `unspawnNotes` 和 `notes` 里都没有 `mustPress` 的音符，才调用 `unlockAchievement('noNote')`。

所以“开了盲打但谱面有玩家音符”不会解锁；要找一个确实没有玩家音符的谱面（或空谱）。

### faxian

`data/what-fxxk/script.lua` 只有三行有效逻辑：

```lua
function onEndSong()
    if songName == "what-fxxk" then
        unlockAchievement("faxian")
    end
end
```

必须**打完**这首曲子（`onEndSong`），中途退出不算；改名后的谱面也不会触发，因为判断的是 `songName`。

工具箱自带 `data/what-fxxk/` 与 `songs/what-fxxk/Inst.ogg`：

- 三个难度文件 `what-fxxk.json`、`-easy`、`-hard` 内容完全相同（MD5 一致）；
- BPM 150，`player1` 是 `unsent-bf`，`player2` 是 `dad`；
- 只有 `Inst.ogg`，没有 Voices；
- 谱面开头是空 section，适合用来测试/触发成就。

### showcase

触发点在 `main.lua` 的 `onUpdate` 最前面，**位于 `scriptEnabled` 检查之前**：

```lua
if keyboardJustPressed(Key.Toggle.Botplay)
and getModSetting("showCaseMode") == true
and getModSetting("developerMode") == true
and not keyboardJustPressed(Key.Toggle.FakeBotplayModifier) then
    unlockAchievement("showcase")
end
```

因此：

- 必须同时开着 Showcase 和 Debug ToolBox；
- 按的是 `1`，不是 `Shift + 1`；
- 虽然 Showcase 下其它快捷键都失效，但这一条成就分支仍然会执行。

### press100

- `shortcutUse` 在每次成功触发快捷键时 +1；
- 单局达到 500 次后，`onUpdate` 调用 `setAchievementScore("press100", 500)`；
- 结算时 `onEndSong` 还会用实际 `shortcutUse` 再写一次进度。

因为计数只在快捷键逻辑里，**必须开启 `Enable Debug ToolBox`**；用 Quick Command 按键不算。

### scroll100

`changeScrollSpeed` 里只要新速度 ≥ 100 就立即 `unlockAchievement('scroll100')`。滚动速度没有上限，最低 0.1；用 `Shift + 3` 大步加会更快。

---

## 彩蛋

### 随机文字彩蛋

`easterEggs.lua` 在谱面加载时用 `math.random(1, 50) ~= math.random(1, 50)` 决定是否出现，概率约 **1/50**。出现时在 `other` 相机中央显示 3 行 28 号文字，歌曲开始后 5 秒删除。

### 愚人节滤镜

只在**4 月 1 日**触发：

- 给 `camGame`、`camHUD`、`camOther` 挂 `AprilFoolsChaos` 滤镜；
- 每帧 `cameraShake("game", 0.025, 0.35)`、`cameraShake("hud", 0.01, 0.2)`；
- 箭头在 50px 半径内随机游走，延迟 0–0.2 秒，lerp 速度 5。

`Disable Easter Eggs` 会同时关闭上面两个彩蛋。

### 隐藏语言「老牧师？？？」

`data/language.json` 里除了 `Chinese` / `English`，还有一个键：

```text
老牧师？？？
```

里面有“这是一个隐藏语言自己研究怎么装”“老牧师别开挂了”“十八码别装了”“老牧师玩不起”等文案，以及一串 `91781367`。设置菜单的语言下拉只有 `English` / `Chinese`，正常选不到它；这是作者留的隐藏内容，不影响正常使用。

### 其它小彩蛋

- `images/credits/unsent.png：不要删我＞﹏＜` 是占位玩笑文件；
- `stageScripts/globals/18码的haxe真难用` 是空文件；
- `data/readme.txt` 末尾有一句“就问你是不是完成成就了吧”。

---

*本页依据：`data/achievements.json`、`scripts/others/others.lua`、`scripts/others/easterEggs.lua`、`scripts/toolbox/main.lua`、`data/what-fxxk/*`、`data/language.json`。*

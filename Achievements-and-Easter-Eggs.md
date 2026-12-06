# 成就与彩蛋

## 成就

工具箱使用自己的成就定义（`data/achievements.json`），进度随存档保存，与引擎原生成就互不影响。

| 成就 | 解锁条件 | 备注 |
| --- | --- | --- |
| **Self-Deception 自欺欺人** | 在**没有任何玩家音符**的关卡里开启 Blind Play | 开了盲打却发现根本没音符可打，属实自欺欺人 |
| **Caught! 被发现了！** | 游玩彩蛋谱面 `what-fxxk` 并打到曲终 | 隐藏成就，列表里默认不显示 |
| **Handcraftism 手搓主义** | 在 Showcase 模式下尝试关闭 Botplay | Showcase 会强制 Botplay，所以按 `1` 只会看到"请先关闭 Botplay"，这个动作本身就会解锁 |
| **What you DO?! 你在干什么？！** | 单局内使用工具箱快捷键累计 100 次 | 带进度（0–100），按满即解锁；成就描述里写着"你在干什么" |

> "What you DO?!" 计的是**工具箱快捷键**的触发次数，包括调速、血量、Botplay、软暂停等，单个按键连续按也算，只要每次触发有 0.1–0.3 秒冷却间隔。

## 彩蛋

### 神秘声音 → what-fxxk 谱面

进入歌曲时有约 2% 的概率触发：屏幕中央浮现三行提示（持续 5 秒）：

```
一个神秘的声音在召唤你...
qu pu mian bian ji qi , jia zai zhe ge pu mian: "what-fxxk"
```

英文语言下第二行会变成 IPA 音标，指向同一件事：**去谱面编辑器（Chart Editor）加载 `what-fxxk` 这张谱**。

发布包里确实带了这套东西：

- `data/what-fxxk/what-fxxk.json`、`what-fxxk-easy.json`、`what-fxxk-hard.json`（三个难度同一张谱）
- `data/what-fxxk/script.lua`（曲终解锁隐藏成就）
- `songs/what-fxxk/Inst.ogg`

把它当普通谱面加载、打通，就会拿到 **Caught! 被发现了！**

### 愚人节 Chaos

每年 **4 月 1 日**当天，游戏会自动挂上 `shaders/AprilFoolsChaos.frag` 这个全屏着色器：

- 游戏、HUD、other 三个相机都加滤镜
- 镜头持续轻微抖动
- 判定线箭头随机乱飘（半径约 50 像素）

退出歌曲或离开 PlayState 后自动卸掉滤镜。不想被整可以在设置里关 `Disable Easter Eggs`。

### 隐藏语言「老牧师？？？」

`data/language.json` 里除了 `Chinese` / `English`，还藏着一个没写进设置菜单的语言组 `老牧师？？？`，它的部分文本是作者的圈内梗（比如 Botplay 开启显示"老牧师别开挂了"）。

想启用需要自己动手：把 `data/settings.json` 中 `Output Language` 的 `options` 数组加上 `"老牧师？？？"`，再在设置里选中它。改坏了就把该选项删掉，不影响正常语言。

### 无害的玩笑文件

发布包里有些一看就是整活的东西，不用管也不用删：

- `images/credits/unsent.png：不要删我＞﹏＜`（16 字节的占位文件）
- `stageScripts/globals/18码的haxe真难用`（空文件）

## 关闭彩蛋

设置里的 `Disable Easter Eggs` 打开后，上述彩蛋脚本会直接退出，不再触发随机提示、愚人节滤镜与箭头乱飘。`what-fxxk` 谱面属于普通资源文件，仍可手动加载。

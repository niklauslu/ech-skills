# MiniMax H3 分镜提示词规范（Ref2VA 六段）

H3 参考图生视频的提示词是**固定六段、固定字段名、固定顺序**的纯文本（`.txt`，`--prompt-file` 传入）。空模板见本 skill `assets/prompt-templates/h3-ref2va-template.txt`。

## 六段结构

| # | 段名 | 写什么 | 常见错误 |
| --- | --- | --- | --- |
| 1 | `subject_definitions:` | 逐个定义 `<Subject N>`（人物 / 场景 / 道具）：**从 `<Picture N>` 只提取外观与全套服装，忽略背景**。发色、瞳色、每件服饰的材质纹样、每件配饰逐件写清 | 写了「as shown in the picture」这种偷懒指代——模型看不到图，必须复述 |
| 2 | `summary:` | 一段话总述：总时长（精确到 0.1s）、哪些 Subject 做了什么、主线情绪；台词内嵌 `<d>[Chinese] …</d>` | 写成抽象概述——要写成「谁在何时对谁做了什么」的具体事件 |
| 3 | `retention_analysis:` | 逐 `Subject` × 逐 `[Shot]` 声明外观保留：`fully_preserved` + **逐件复述**全部特征 | 只写「same as above」——每镜都要完整复述，这是连戏的生命线 |
| 4 | `detailed_description:` | 先一句锚定画风（对齐参考图的画风关键词 + 「zero text anywhere in the frame」），再 `[Shot 1]` `[Shot 2]`… 逐镜写：切点带时间戳（`[Shot 2] At 00:04.500, the camera cuts to…`），机位 / 景别 / 动作 / 对白**全部复述 Subject 全套特征** | 切镜不带时间戳；对白没复述人物特征导致换脸 |
| 5 | `overall_soundscape:` | 持续存在的环境声与拟音（车厢轰鸣、脚步、开门声） | 把配乐写进来——配乐归第 6 段管，且默认不做 |
| 6 | `non_diegetic_music:` | `N/A`——**配乐统一后期制作**，不让模型出带旋律的配乐 | 写了具体配乐描述，成品没法换配乐 |

## 生产纪律（实战踩坑，必须守）

1. **合并大场次法**：放弃 2–3 秒碎镜。一集拆成 8–10 条 **8–12 秒多镜头长场次**，同条内用 `[Shot N]` 切镜 + 连贯中文原声对白——音色、光影、连戏稳定性远好于碎镜。
2. **严禁让模型生成中文字**：墙上血字、条文等强可读文字，让 H3 只生成「焦黑裂纹 / 留白空墙（zero text）」，中文由剪辑后期叠加动态特效字——100% 杜绝乱码。
3. **参考图挂载顺序全篇一致**：`<Picture 1>` = 女主立绘、`<Picture 2>` = 男主立绘（或拼图分左右）、`<Picture 3>` = 场景图、`<Picture 4>` = 道具板……顺序在所有段里保持一致；构图控制首选**手绘分镜草图**（每张 4–5 格，代码画或手画都行）当第一参考图。
4. **台词纪律**：中文原声对白写 `<d>[Chinese] 台词内容</d>`，注明音色特征（「clear, hushed, decisive young female voice」）；一句话一个 `<d>`。
5. **描述与设定同源**：subject_definitions 的服装措辞必须与剧级 `characters` 角色设定、`style` 风格资料完全一致；所有分镜、所有模型共用同一份描述，连戏才不崩。
6. **480p 源片高清化**：最终上 1080×1920 时后期加极轻锐化 `unsharp=5:5:0.45:5:5:0.0`。

## 实战样例（节选自已交付短剧 EP07， Two-shot 藏匿戏）

```text
subject_definitions:
<Subject 1> is the young East Asian woman from <Picture 1> (extract only her appearance and
full costume, ignoring the background): long wavy pale ash-blonde hair with natural dark
roots, large clear light-amber eyes, wearing a pure black fitted gothic cape-coat adorned
with ornate silver vine embroidery (no gold embroidery), a layered double silver-bead chest
chain, a deep-burgundy velvet choker with a dark oval gemstone, an ivory vertical-lace
Victorian blouse with puffed sleeves and ruffled ivory lace cuffs, and a slender silver
bracelet with dark-crimson agate beads on her left wrist.
<Subject 2> is the young East Asian man Xie Lin from the left half of <Picture 2> (extract
only his appearance and full costume, ignoring the background): clean-cut dark blue-black
hair, razor-sharp obsidian phoenix eyes (NO glasses—removed, with a slender crimson scratch
across his left cheekbone and faint blood at his lip corner), wearing a double-breasted
dark navy gothic trench coat with wide upturned lapels covered in ornate silver baroque
vine embroidery, double silver shoulder chains, pleated black high-collar shirt, black silk
cravat pinned with an oval dark-sapphire silver-rimmed brooch, and sleek fitted black
leather gloves with a blood-stained white handkerchief bound around his left wrist.
<Subject 3> is the warm-lit vintage European gothic luxury first-class train carriage
interior from <Picture 3>, featuring dark mahogany paneling, a narrow carved walnut
louvered alcove door on the left, heavy layered burgundy velvet curtains on the right, and
a stark cold-white flashlight beam slashing across the frosted-glass partition door.

summary:
[reference generation] A frantic, decisive 10.13-second two-shot hiding scramble inside
<Subject 3> as the door lock clicks open and a harsh white flashlight beam slices across
the compartment: spotting fresh blood seeping through <Subject 2>'s bandaged wrist,
<Subject 1> decisively yanks <Subject 2> into the narrow walnut louvered alcove on the
left, then flashes a sharp commanding glance and whispered Mandarin order through the
closing slats toward the velvet curtains on the right.

retention_analysis:
<Subject 1> (appears in [Shot 1], [Shot 2]): fully_preserved - retains her pale ash-blonde
wavy hair, light-amber eyes, pure black silver-embroidered cape-coat, double silver-bead
chest chain, burgundy velvet gem choker, ivory lace blouse with ruffled cuffs, and
crimson-bead bracelet.
<Subject 2> (appears in [Shot 1], [Shot 2]): fully_preserved - retains Xie Lin's dark
blue-black hair, unspectacled obsidian eyes with left-cheekbone scratch and faint lip
blood, silver-embroidered dark navy trench coat, double silver shoulder chains, sapphire
cravat brooch, black leather gloves, and blood-stained white handkerchief at his left
wrist.
<Subject 3> (appears in [Shot 1], [Shot 2]): fully_preserved - retains the warm-lit gothic
carriage with its left louvered walnut alcove, right burgundy velvet curtains, and
slashing white flashlight beam from the door.

detailed_description:
The target video uses a hand-illustrated luxury Korean manhwa dark gothic art style
matching <Picture 1>, <Picture 2>, and <Picture 3>, with crisp dark ink lineart, matte
painterly gouache shading, subtle watercolor paper grain, warm brass chandelier lighting
dramatically slashed by a cold-white flashlight beam, and zero text anywhere in the frame.
[Shot 1] The scene bursts open in an urgent, handheld vertical medium shot inside
<Subject 3>. With a sharp metallic click of the frosted-glass door lock turning off-screen
and a blinding cold-white flashlight beam sweeping across the mahogany walls, <Subject 1>,
the pale ash-blonde-haired woman in her pure black fitted gothic cape-coat with ornate
silver vine embroidery (no gold embroidery), double silver-bead chest chain, burgundy
velvet gemstone choker, ivory vertical-lace blouse with ruffled lace cuffs, and
crimson-bead left-wrist bracelet, catches sight of fresh crimson blood seeping through the
white handkerchief wrapped around the left wrist of <Subject 2>. Without a second of
hesitation, she seizes the black-gloved wrist of <Subject 2>, the dark-blue-black-haired
man without glasses, showing a left-cheekbone scratch and faint lip blood in his
double-breasted dark navy silver-embroidered trench coat, and yanks him swiftly inside the
narrow carved walnut louvered alcove on the left with a rush of heavy coats.
[Shot 2] At 00:04.500, the camera cuts to a tight close-up on the closing walnut louvered
alcove door as <Subject 1> pulls it shut to a narrow slit, <Subject 2>'s dark navy
silver-embroidered shoulder pressed tight beside her in the dark space. Locking her calm,
commanding light-amber gaze straight across toward the curtain shadows, <Subject 1>
whispers urgently in a clear, hushed, decisive young female voice, <d>[Chinese]
他带伤会暴露，你在外面拖住查票员！</d> The wooden louvered door clicks silently shut with a
soft wooden latch sound through the final frame.

overall_soundscape:
Steady rhythmic mechanical rumble of the speeding train and heavy approaching footsteps
outside the sliding door continue throughout the scene.

non_diegetic_music:
N/A
```

## 写作流程（从分镜卡到成稿）

1. 读齐原料：剧级 `characters`（角色设定）与 `style`（风格）、集剧本、分镜卡（画面/运镜/台词）、挂载的参考素材清单。
2. 先定 `<Picture N>` 挂载顺序（立绘 → 场景 → 道具板 → 分镜草图），全篇不再变。
3. 填 `assets/prompt-templates/h3-ref2va-template.txt`（每个 `<<<…>>>` 占位符都替换掉），措辞全部取自角色设定原文。
4. 自检三件事：① 每个段落 Subject 特征是否逐件复述；② 中文字是否已改为留白方案；③ `non_diegetic_music` 是否 N/A。
5. `ech short shot update <分镜ID> --prompt-file 成稿.txt` 存档，再走生成路线。


## 运镜词库（100 招实测：通过率 50% → 92.2% 的五条规矩）

六段规范之外，**镜头运动词的写法直接决定成片可用率**。来源：100 招 AI 运镜实测（公众号 Huangserva学AI），完整词库见其飞书公开文档。

### 提示词骨架（每条运镜模板都是这个形状）

```
<焦段/机位定语>, <光线/场景定语>, zero text, 1x speed. [Shot 1] <运镜名（英文术语）>.
<0.0s 起点> ; <时间戳> <运动过程（带速度/轨迹词）>; <时间戳> <落点>. Single uncut take.
```

要点：①镜头术语用英文（slow dolly-in / whip-tilt / orbit / FPV…）；②每个运动节点带时间戳；③结尾 `Single uncut take`（一次成镜不切）；④`zero text` 常驻。

### 五条避坑规矩（把通过率从 50% 拉到 92.2%）

1. **前景遮挡压在 1 秒内**：穿门 / 柱子擦镜，起幅遮挡别超 1/3 画面，加 `clears completely within 0.8s, zero blackout`（防黑屏 2 秒像断片）。
2. **城市夜景别写文字招牌**：招牌必出乱码。改「无字灯管、玻璃反光和光斑」+ `zero text, no signboards, no lettering anywhere`。
3. **大环绕优先单主体**：纯文生双人 360° 易串色回摆。单主体加 `strictly unidirectional orbit without reversing`；双人先挂参考图、拆 180° 单向半弧。
4. **甩镜只在同一光区单向甩一次**：跨双光区来回甩易成硬切，加 `0.6s continuous motion blur smear`。
5. **侧面跟拍放宽街、写死 90° 侧影**：窄巷易被吸成正后追拍。换宽街 / 公路 + `strict 90-degree side profile parallel tracking`。

### 常用运镜速查（写分镜 camera 字段时从这里挑）

| 类别 | 招式（英文运镜词） |
| --- | --- |
| 推拉 | slow dolly-in / crash dolly-in / pass-through push（穿门，遮挡 <0.7s）/ reveal pull-back / slider push |
| 摇移 | locked tripod pan L-to-R / vertical tilt-up reveal / lateral truck（strict 90-degree side profile）/ counter-move truck |
| 环绕 | unidirectional 360° orbit（单主体）/ 180° half-arc orbit（双人）/ ascending spiral orbit / counter-rotating orbit |
| 升降 | pure vertical pedestal-up（zero pitch）/ crane pull-out / strict 90° top-down vertical drop-in |
| 跟拍 | trailing follow / parallel side track / crowd-weave gimbal track / steadicam OTS walk-and-talk（别写停顿） |
| 甩镜转场 | whip-tilt with 0.6s motion blur / object-pass wipe（<0.6s，同场景换季节）/ frame-through push |
| 变焦 | dolly zoom（dolly-back + zoom-in 同速率）/ rack focus fore-to-back / optical crash-zoom |
| 主观 | walking POV（step bounce）/ SnorriCam（机位锁胸前）/ first-person parkour vault POV |
| 航拍 | FPV cliff dive / drone pull-back ascend reveal / drone cloud-break reveal <0.8s |
| 特效 | speed ramp（1.5x→0.15x→1.5x）/ bullet-time orbit（frozen rain）/ reverse-time pull-back |

### 适用边界（三条别硬套）

1. 双人近身打斗 360° 环绕：纯文生易串色变形——改单人挥招或挂参考图拆 180° 半弧。
2. 单镜跨亮暗双光区来回甩：第二甩必成硬切——拆两段单向甩后期接。
3. 空旷纯色背景写高速掠飞 / 微弧：缺前景参照物会被压成慢推——先补前景立柱 / 芦苇 / 护栏再写速度词。

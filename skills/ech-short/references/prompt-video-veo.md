# Veo 分镜提示词（gflow CLI / Google Flow）

Veo 吃**英文自然语言一段**，自带原生音频（环境声 + 对白 + 音效可在提示词里描述）。本机 `gflow` CLI（Google Agent Stack）即可生成，计费走 Flow credits。产物回传 `--source gflow-veo`。

## 提示词骨架（英文一段，按序组织）

```
<风格与质感定语>. <场景描述>. <主体（外观逐件）动词短语描述主体动作>.
<镜头语言：机位 / 景别 / 运动>. <音频描述：ambience, dialogue, sfx>.
```

英文模板示例（对照 H3 场景）：

```text
Hand-illustrated Korean manhwa dark gothic art style with crisp ink lineart and matte
gouache shading. Inside a warm-lit vintage gothic train carriage with mahogany paneling
and burgundy velvet curtains, a pale ash-blonde woman in a black silver-embroidered
cape-coat yanks a wounded dark-haired man into a walnut louvered alcove and whispers
through the closing slats in Mandarin: "Don't make a sound. You've already broken a rule."
Handheld vertical medium shot pushing into a tight close-up on the closing door; distant
approaching footsteps and a steady mechanical train rumble throughout.
```

写法要点：

1. **一段成稿**：场景 → 主体 → 动作 → 镜头 → 音频，顺序组织；Veo 对「cinematic」「single uncut take」「shot on 35mm」这类电影术语响应好。
2. **对白**：直接写 `whispers in Mandarin: "…"`；Veo 3 支持生成对白音频，中文口音稳定性一般——短剧流程建议对白后期配音，提示词只写口型动作（`mouth moving as if whispering`）。
3. **负面控制**：Veo 支持 negative prompt 时统一带 `text, captions, subtitles, watermark`。
4. **首尾帧**：Veo 支持图生视频与首尾帧插值；构图控制用首帧图（分镜草图 / NB3 生成的首帧）。

## 从 H3 六段降载

- `summary` + `detailed_description` 融成一段英文（subject_definitions 的服装描述压缩进主体句）；
- `retention_analysis` 不需要；
- `overall_soundscape` → 音频描述段；`non_diegetic_music: N/A` 纪律不变（配乐后期）。

## 避坑

- 双人同框 360° 环绕易串色：同 H3 纪律，改 180° 单向半弧或挂参考图。
- 6–8 秒内别安排超过 2 个动作转折点。
- 中文对白音频慎用（发音 / 口型不稳定），优先「口型动作描述 + 后期配音」。

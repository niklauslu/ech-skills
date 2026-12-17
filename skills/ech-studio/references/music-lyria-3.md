# Lyria 3 音乐生成参考手册（`lyria-pro` / `lyria-clip`）

> 上游模型：`lyria-3-pro-preview`（完整歌曲，最长 184 秒，10 积分/次）、`lyria-3-clip-preview`（30 秒片段，5 积分/次）。  
> 官方文档：[Lyria 3 模型页](https://docs.cloud.google.com/gemini/platform/models/lyria/lyria-3) · [生成音乐指南](https://docs.cloud.google.com/gemini/platform/models/music/generate-music) · [提示词指南](https://docs.cloud.google.com/gemini/platform/models/music/music-gen-prompt-guide)

## 1. 模型选择与定价

| 标识         | 上游模型               | 适用场景                         | 时长       | 单价                      |
| ------------ | ---------------------- | -------------------------------- | ---------- | ------------------------- |
| `lyria-clip` | `lyria-3-clip-preview` | 试风格、短视频配乐、BGM 片段     | 固定 30 秒 | **5 积分**（参考图免费）  |
| `lyria-pro`  | `lyria-3-pro-preview`  | 完整歌曲、带段落推进与自定义歌词 | 30–184 秒  | **10 积分**（参考图免费） |

- 输出格式：MP3（`audio/mpeg`，44.1 kHz / 192 kbps），自动嵌入 SynthID 水印与 C2PA 凭证，转存平台 R2。
- 响应附带带时间轴的歌词（如有人声）与 `Caption` 风格描述，可在 `ech studio info <id>` 或工作台音乐舞台中查看。

## 2. 扩展参数（通过 `--param` 传入）

Lyria 3 在上游无专属结构化字段，平台驱动会把下列扩展参数拼装成标准英文提示词发送：

| 参数键      | 说明                                 | 可选值 / 范围                                                                                    |
| ----------- | ------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `vocal`     | 人声模式                             | `auto`（自动，默认）/ `instrumental`（纯器乐）/ `lyrics`（自定歌词）                             |
| `lyrics`    | 自定义歌词（仅 `vocal=lyrics` 生效） | 多行文本，可用 `[Verse]` / `[Chorus]` 标段落                                                     |
| `language`  | 演唱语言（仅有人声时生效）           | `en` 英语、`ja` 日语、`ko` 韩语、`es` 西班牙语、`fr` 法语、`de` 德语、`pt` 葡萄牙语、`hi` 印地语 |
| `bpm`       | 节拍速度                             | `40`–`200`（整数）                                                                               |
| `songKey`   | 调式                                 | 如 `A minor`、`C major`                                                                          |
| `intensity` | 能量强度                             | `1`–`10`（1 最轻柔，10 最激烈）                                                                  |
| `structure` | 分段结构（仅 Pro）                   | 如 `[0:00 - 0:15] Intro: solo piano\n[0:15 - 0:45] Chorus: full band`                            |

> **重要限制**：
>
> 1. **不支持中文演唱**：提示词本身可以用中文描述风格，但人声仅支持上述 8 种语言。
> 2. **不要写真实歌手/艺人/歌曲名**：上游强制开启人声相似度与版权复诵过滤，触发拦截会失败并自动全额退回积分。
> 3. **支持参考图（最多 10 张）**：可通过 `--ref-file` 传入封面或剧照定氛围（`image_to_music`），**不支持**参考音频或参考视频。

## 3. 常用 CLI 示例

```bash
# 1. 30 秒纯器乐配乐（5 积分）
ech studio create \
  --model lyria-clip --duration 30 \
  --param vocal=instrumental,bpm=85,intensity=4 \
  --prompt "雨夜的 lo-fi hip hop，温暖电钢琴与轻微黑胶底噪" \
  --wait --out ./music

# 2. Pro 完整歌曲（带英文人声与时长控制，10 积分）
ech studio create \
  --model lyria-pro --duration 90 \
  --param vocal=auto,language=en,bpm=118,intensity=7 \
  --prompt "复古城市流行 Synth-pop，夜晚沿海岸公路驾驶的氛围，清澈女声" \
  --wait --out ./music

# 3. 图生音乐（用画面定氛围，最多 10 张参考图）
ech studio create \
  --model lyria-clip --duration 30 \
  --ref-file ./cover.jpg \
  --param vocal=instrumental \
  --prompt "贴合这张封面光影与情绪的电影感弦乐配乐" \
  --wait --out ./music
```

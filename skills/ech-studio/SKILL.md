---
name: ech-studio
description: 「容易创造」平台 AI 创作中心（ech studio CLI）的生图、生视频与音乐生成操作技能。每当用户想要生成图片、画海报、做透明底 PNG 图标/Logo、商品换背景、多图融合/图生图、生成短视频、做带原生配音/配乐/音效的视频、图生视频、生成纯音乐/歌曲/BGM（Lyria 3）、预估创作积分、或查看/下载平台创作任务产物时使用——即使用户没有明确提到 ech 或 studio，只要在「容易创造」工作流中涉及 AI 图像、视频或音乐创作就应触发本技能。
---

# 容易创造 · AI 创作中心（`ech studio`）

通过 `ech studio` 命令行调用「容易创造」平台的统一 AI 创作服务。所有模型能力、比例、分辨率、时长、扩展参数与档位定价均由平台后台动态下发；提交即从当前组织积分池预扣积分，上游失败、排队取消或超过 30 分钟超时自动全额退回；所有成品自动转存至平台 R2 私有存储，永久可查可下。

做短剧 / 短片（剧 → 集 → 分镜、素材、审核、发布包）的管理走容易短片 `ech short`（见 `ech-short` skill）；这里生成的图 / 视频 / 音乐下载后可用 `ech short render upload` 回传为分镜产物。

## 按需读取参考手册

不要一次读完所有文档，按当前任务只读对应文件：

| 当前场景                                                                     | 读取这份文档                         |
| ---------------------------------------------------------------------------- | ------------------------------------ |
| 查完整 CLI 子命令、参数、`--json` 格式或排查报错                             | `references/cli-reference.md`        |
| 生图、透明底 PNG、中英文排版海报、多图参考编辑（Nano Banana 3）              | `references/image-nano-banana-3.md`  |
| 生视频、原生同步语音/音乐/音效、360p 试稿、图生视频（Gemini Omni 1.2 Flash） | `references/video-omni-1-2-flash.md` |
| 音乐生成、30 秒 BGM 片段、完整歌曲、自定歌词与图生音乐（Lyria 3）            | `references/music-lyria-3.md`        |

## 标准创作工作流（5 步）

按以下顺序执行，避免盲目扣积分或传错模型不支持的参数：

### 1. 确认可用模型与档位

首次执行或不确定当前开放哪些参数时，先查模型目录：

```bash
ech studio models
ech studio model nb3     # 查看生图模型逐档积分、支持比例与扩展参数
ech studio model omni    # 查看生视频模型每秒单价、分辨率与时长档位
```

### 2. 提交前先零扣费估价并向用户确认

创作任务提交即扣组织积分。除非用户已明确授权直接生成，先跑 `estimate` 告知精确消耗积分，得到确认后再提交：

```bash
ech studio estimate --model nb3 --resolution 2K
ech studio estimate --model omni --resolution 360p --duration 4
```

### 3. 选择合适档位与提示词策略

- **生图（`nb3`）**：试稿/图标用 `1K`（5 积分），商业配图主力用 `2K`（8 积分），印刷海报用 `4K`（17 积分）。需要透明底素材时加 `--param background=TRANSPARENT`；快速出图用 `thinkingLevel=minimal`，复杂排版/多图融合用 `thinkingLevel=high`。
- **生视频（`omni`）**：先用 `360p × 4 秒`（16 积分）低成本验证镜头运动与原生声音节奏，满意后再升 `720p`（10 积分/秒）或 `1080p`（15 积分/秒）出定稿。
- **音乐（`lyria-clip` / `lyria-pro`）**：试风格与短视频 BGM 用 `lyria-clip`（30 秒，5 积分），完整歌曲用 `lyria-pro`（30–184 秒，10 积分）；不支持中文人声，提示词切勿写真实歌手或歌曲名。
- 提示词写成自然、具体的视觉/镜头/声音描述；不要写空洞的“8k, masterpiece”。详细写作模板见对应模型手册。

### 4. 提交任务

`--mode` 可省略，CLI 会按模型类型与是否提供参考图自动推断（文生图 / 图生图 / 文生视频 / 图生视频）；本地参考图直接传 `--ref-file`，CLI 会自动上传到当前组织。

```bash
# 生图（通常 10–25 秒，推荐直接 --wait --out 一步到位）
ech studio create \
  --model nb3 --ratio 1:1 --resolution 1K \
  --param background=TRANSPARENT,thinkingLevel=minimal \
  --prompt "一只极简扁平风格橘猫徽章图标，干净锐利的外轮廓，透明背景" \
  --wait --out ./outputs

# 图生图 / 多图参考（最多 14 张，逗号分隔）
ech studio create \
  --model nb3 --ratio 3:4 --resolution 2K \
  --ref-file ./product.png,./scene.jpg \
  --param thinkingLevel=high \
  --prompt "保持图 1 产品的瓶身造型和文字不变，摆放在图 2 的北欧石材台面上，自然柔光摄影" \
  --wait --out ./outputs

# 生视频（通常 1–5 分钟，先提交拿任务 ID，再用 wait 等待）
ech studio create \
  --model omni --ratio 16:9 --resolution 360p --duration 4 \
  --prompt "清晨阳光洒在木桌上的手冲咖啡杯，细微热气缓缓升起，缓慢推镜头，伴随轻柔的咖啡水流声与窗外鸟鸣"
```

### 5. 等待、下载与交付

- **生图**：带 `--wait --out ./outputs` 一条命令直接落盘。
- **生视频**：提交后先把任务 ID 和预计耗时（1–5 分钟）告诉用户，再用 `ech studio wait <任务ID> --interval 15 --out ./videos` 等待并自动下载；若任务仍在渲染，可稍后用 `ech studio info <任务ID>` 推进轮询。
- **失败处理**：失败任务会自动全额退回积分（输出中标「（已退）」）。先看 `ech studio info <任务ID>` 里的失败原因并调整参数或提示词，不要原样反复重试。

## 常用运维与环境速查

- 未登录时运行 `ech auth login`（设备码授权，不经手密码）。
- 查组织与积分余额：`ech org list`、`ech org billing`；切组织：`ech org use <组织ID>`。
- 没全局安装 `ech` 时，把命令前缀替换为 `npx @niklauslu/ech-cli`。
- 需要以 JSON 解析结果时，给任意子命令加上 `--json`。

<!-- skill-version: 0.11.0 -->

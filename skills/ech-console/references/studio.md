# AI 创作：生图与生视频（创作中心）

创作中心是平台的 AI 生成应用：生图按分辨率分档、生视频按「分辨率每秒单价 × 时长」计费，**提交即预扣组织积分池，失败/取消/超时（30 分钟）自动全额退回**，产物自动转存平台 R2 永久保存。余额用 `ech org billing` 查看。

## 完整命令流程

```bash
ech studio models                                # 列出可用模型、定价区间与支持方式
ech studio model <标识>                          # 看单个模型的逐档积分表、比例、扩展参数与示例
ech studio estimate --model <标识> [--resolution 2K] [--duration 6]   # 提交前零扣费算价

# 提交生成（--mode 不传时自动按模型与是否带参考图推断；支持本地参考图自动上传、--wait 等待、--out 下载）
ech studio create --model nb3 --ratio 1:1 --resolution 1K \
  --param background=TRANSPARENT,thinkingLevel=minimal \
  --prompt "一只极简扁平风格橘猫徽章图标，干净边缘" --wait --out ./outputs

# 图生图 / 图生视频：直接传本地图片路径（逗号分隔多张），CLI 自动上传到当前组织
ech studio create --model nb3 --resolution 2K --ref-file ./a.png,./b.png --prompt "..." --wait --out ./outputs

# 长提示词/分镜脚本可放文件
ech studio create --model omni --resolution 360p --duration 4 --prompt-file ./script.txt

ech studio wait <任务ID> [--interval 15] [--out ./videos]   # 持续等待异步任务完成并自动下载
ech studio list                                             # 本组织创作记录（先新后旧）
ech studio info <任务ID>                                    # 查详情与参数快照（顺带推进上游轮询）
ech studio download <任务ID> [--dir ./outputs]              # 下载产物到本地
ech studio cancel <任务ID>                                  # 取消排队中（queued）的任务并退积分
```

## 主力模型实用技巧

### 1. 生图：`nb3`（Nano Banana 3）

- **档位**：`1K`（5 积分，试稿/图标）、`2K`（8 积分，商业配图主力）、`4K`（17 积分，印刷级海报）。
- **透明底 PNG**：传 `--param background=TRANSPARENT` 直接输出带 Alpha 通道的 RGBA PNG，适合 Logo/贴纸/素材。
- **思考强度**：`--param thinkingLevel=minimal`（10–15s 快速出图）、`medium`（默认均衡）、`high`（复杂文字排版与多图融合最稳）。
- **多图参考**：最多 14 张参考图（`--ref-file a.png,b.png`），提示词里明确指代「图 1」「图 2」的作用。
- **画面文字**：把要渲染的准确中英文放进双引号并指明位置与风格。

### 2. 生视频：`omni`（Gemini Omni 1.2 Flash，原生同步配音）

- **低成本试稿**：先用 `--resolution 360p --duration 4`（16 积分）验证运镜与声音，满意后再升 `720p`（10 积分/秒）或 `1080p`（15 积分/秒）。
- **原生声音**：直接在提示词末尾描述环境音效、配乐风格或引号内的简短人物对白，模型会同步生成音画。
- **图生视频**：用 `--ref-file ./frame.png` 传首帧或参考图（最多 10 张）。

## Agent 执行规矩

- **先估价再扣费**：提交前先跑 `ech studio estimate` 把精确消耗积分告知用户确认，不要默默扣积分。
- **生图可 `--wait`，生视频别阻塞干等**：生图约 10–25 秒，可直接 `--wait --out`；生视频约 1–5 分钟，提交后先回报任务 ID，或用 `ech studio wait` 后台等待。
- **失败已自动退**：看到状态为失败且标有「（已退）」时，先看 `ech studio info` 的失败原因调整参数/提示词，不要盲目重复提交同一报错。
- **扩展参数先查再传**：不同模型开放的扩展参数不同，先用 `ech studio model <标识>` 确认合法键名与可选值。

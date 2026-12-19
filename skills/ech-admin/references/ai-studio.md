# AI 创作配置：渠道、模型与创作任务

后台页：「AI 创作配置」（渠道 / 模型目录 / 创作任务三个页签）；CLI 是 `ech admin ai …`。

## 渠道（连哪里、用什么协议、怎么鉴权）

```
ech admin ai provider list
ech admin ai provider create --code <标识> --name <名称> --driver gemini|openai_compat \
    --base-url <地址>      # 可选，接中转站或本地网关时填
    --credentials '{"apiKey":"..."}'      # 明文只提交这一次，库里 AES-GCM 加密
ech admin ai provider update <ID> [--name --base-url --credentials '{"apiKey":"新key"}' --status enabled|disabled]
ech admin ai provider test <ID>       # 用解密后的凭据发一次轻探测，返回延迟
ech admin ai provider delete <ID>     # 先删掉或迁走渠道下的模型
```

- 驱动两种：`gemini`（原生生图 + Veo 生视频）与 `openai_compat`（OpenAI 兼容生图，通常配中转站 base_url）。
- 凭据密文用 Worker Secret `AI_CREDENTIALS_KEY`（256-bit）加解密；服务端没配这个 Secret 时保存凭据与执行创作都会报错。
- 前端永远拿不到凭据明文，只能看到脱敏 hint（如 `AIza...9f2k`）。

## 模型目录（前台选什么、扣多少积分）

```
ech admin ai model list
ech admin ai model create --provider <渠道ID> --code <标识> --upstream <上游模型名> --name <名称> \
    --kind image|video|audio --capabilities '<JSON>' [--cost <固定单次积分>] [--pricing '<JSON>'] [--description "..."] [--sort-order 10]
ech admin ai model update <ID> [--upstream --name --description --cost --pricing '<JSON>' --capabilities '<JSON>' --sort-order --status enabled|disabled]
ech admin ai model delete <ID>        # 已有创作记录的只能停用
```

`capabilities` JSON 驱动前端动态表单，新增模型无需发版：

```json
{
  "modes": ["text_to_image", "image_to_image"],
  "aspectRatios": ["1:1", "4:3", "3:4", "16:9", "9:16", "21:9"],
  "resolutions": ["1K", "2K", "4K"],
  "durations": [],
  "maxReferenceImages": 14,
  "supportsNegativePrompt": false,
  "extraParams": [
    {
      "key": "background",
      "label": "背景模式",
      "type": "select",
      "options": [
        { "value": "AUTO", "label": "自动" },
        { "value": "OPAQUE", "label": "不透明" },
        { "value": "TRANSPARENT", "label": "透明底 PNG" }
      ],
      "defaultValue": "AUTO",
      "advanced": false
    }
  ]
}
```

- **模型级可选扩展参数（`capabilities.extraParams`）**：声明后创作中心自动渲染对应控件（`select` / `boolean` / `number` / `text`，`advanced: true` 折叠进「更多参数」），服务端按白名单校验并透传给对应驱动（如 Gemini 的 `background` / `thinkingLevel` / `outputMimeType` / `personGeneration`、OpenAI 兼容的 `quality` / `style`）。

- **单模型多档位计费（`--pricing`）**：
  - 固定单价：`{"mode":"fixed"}`（沿用 `--cost`）；
  - 生图按分辨率分档：`{"mode":"by_resolution","byResolution":{"1K":5,"2K":8,"4K":17}}`；
  - 生视频按分辨率每秒 × 时长：`{"mode":"by_resolution_per_second","perSecondByResolution":{"360p":4,"720p":10,"1080p":15,"4k":30}}`（实际扣费 = 每秒积分 × 所选时长秒数）。
  - 开启按分辨率/按秒计费时，`capabilities.resolutions` 里的每一项都必须有对应定价，否则服务端拒绝保存。
- 上游模型名示例：`gemini-nano-banana-3`（生图主力）、`gemini-omni-1.2-flash`（原生带音频生视频，走 GCP Service Account + Interactions API）。

## 创作任务记录（只读运维视角）

```
ech admin ai tasks        # 最近 100 条：组织、模型、状态、积分、退回状态、失败原因
```

用来排障：卡 running 的会被懒轮询与每日 cron 扫尾推进或超时退款；失败原因里的上游原始报错在服务端日志，任务记录里是面向用户的中文原因。

## 客户侧（ech studio）

```
ech studio models / model <标识>                 # 查可用模型、逐档价目与扩展参数
ech studio estimate --model <标识> [--resolution 2K] [--duration 6]
ech studio create --model <码> [--mode ...] --prompt "..." [--prompt-file path] \
    [--ratio 16:9] [--resolution 1080p] [--duration 4] [--ref-file a.png,b.png] \
    [--param background=TRANSPARENT,thinkingLevel=minimal] [--wait --out ./outputs]
ech studio wait <任务ID> [--out ./outputs]
ech studio list / info <任务ID> / download <任务ID> [--dir 目录] / cancel <任务ID>
```

提交即扣积分、失败自动退；产物自动转存平台 R2，`download` 或 `--out` 拉到本地。完整 CLI 手册见 `docs/STUDIO-CLI.md`，给客户 Agent 的手册在 `skills/ech-console/references/studio.md`。

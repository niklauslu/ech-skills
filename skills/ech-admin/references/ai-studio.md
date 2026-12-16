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
    --kind image|video --capabilities '<JSON>' --cost <单次积分>
ech admin ai model update <ID> [--upstream --name --cost --capabilities '<JSON>' --status enabled|disabled]
ech admin ai model delete <ID>        # 已有创作记录的只能停用
```

`capabilities` JSON 驱动前端动态表单，新增模型无需发版：

```json
{
  "modes": ["text_to_image", "image_to_image"],
  "aspectRatios": ["1:1", "16:9", "9:16"],
  "resolutions": ["720p", "1080p"],
  "durations": [4, 6, 8],
  "maxReferenceImages": 1,
  "supportsNegativePrompt": false
}
```

- **`cost`（cost_credits）就是单次生成的积分单价**（可设 0 供免费体验）——D11 已定扣费口径：提交生成任务就预扣组织积分池，失败自动全额退。调价直接 update cost，实时生效。
- 上游模型名示例：`gemini-2.5-flash-image`（原生生图）、`veo-3.1-fast-generate-preview`（Veo 快速）。

## 创作任务记录（只读运维视角）

```
ech admin ai tasks        # 最近 100 条：组织、模型、状态、积分、退回状态、失败原因
```

用来排障：卡 running 的会被懒轮询与每日 cron 扫尾推进或超时退款；失败原因里的上游原始报错在服务端日志，任务记录里是面向用户的中文原因。

## 客户侧（ech studio）

```
ech studio models / create --model <码> --mode text_to_image|text_to_video --prompt "..." \
    [--ratio 16:9] [--resolution 1080p] [--duration 5] [--negative-prompt "..."]
ech studio list / info <任务ID> / download <任务ID> [--dir 目录]
```

提交即扣积分、失败自动退；产物转存平台 R2，`download` 拉到本地。给客户 Agent 的完整说明在 `skills/ech-agent/references/studio.md`。

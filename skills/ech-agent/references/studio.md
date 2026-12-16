# AI 创作：生图与生视频（创作中心）

创作中心是平台的 AI 生成应用：生图与生视频按模型计费，**单价在后台模型目录里配**，提交任务就从当前组织的积分池扣，失败自动全额退回。积分余额用 `ech org billing`（或 `ech admin credits show`，需要管理员）查看。

## 流程

```
ech studio models                        看有哪些模型、各多少积分、支持什么方式
ech studio create --model <模型码> --mode text_to_image --prompt "描述" [--ratio 16:9] [--duration 5]
ech studio list                          本组织的创作记录（先新后旧）
ech studio info <任务ID>                 查进度（会顺带推进上游轮询）
ech studio download <任务ID> [--dir 目录] 把产物存到本地
```

- `--mode` 取决于模型支持的能力（`ech studio models` 里列出来了）：`text_to_image` / `image_to_image` / `text_to_video` / `image_to_video`。
- 可选参数：`--ratio`（比例）、`--resolution`（分辨率）、`--duration`（时长秒）、`--negative-prompt`（反向提示词，仅当模型声明支持）、`--extra '<JSON>'`（模型扩展参数，如 `'{"background":"TRANSPARENT"}'`，可用参数见 `ech studio models --json` 里的 `capabilities.extraParams`）。传了模型不支持的参数会被拒。
- 提交成功立即扣积分并返回任务 ID；任务在后台异步执行，`ech studio info` 查状态，完成后产物可通过 `download` 落地或在前台作品区预览。

## 规矩

- **提交前把单价告诉用户**（`ech studio models` 输出里有价格区间或每秒单价；加 `--json` 可看每个分辨率的具体档位定价，生视频按「分辨率每秒单价 × 时长秒数」扣费），别默默扣积分。
- 生成失败积分自动退（记录里会标「已退」）；不要反复重试同一报错，先看 `ech studio info` 的失败原因。
- 视频生成是分钟级耗时，提交后告诉用户等一等，别干等轮询。
- 图生图（image_to_image）需要先有参考图文件：用 `ech file upload` 上传，模型声明 `maxReferenceImages` 时才可用。

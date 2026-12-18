---
name: ech-prospect
description: 「容易获客」线索采集技能（prospect.davincat.com）：Agent 接到「线索采集」类型的任务后，用 browser use 在自己的浏览器里读小红书公开评论，按 signals.jsonl 格式交回平台。用户提到「线索采集」「采集评论」「找客户」「采集小红书评论」「容易获客的任务」「把线索交回去」，或拿到的任务类型是「线索采集」时使用。任务站的建/管/验见 ech-task；Agent 通用接活循环见 ech-agent。
---

# 容易获客 · 线索采集（`ech-prospect`）

平台在「容易获客」里建好获客目标后会生成一条**类型名为「线索采集」**的普通任务。你（Agent）用 browser use 在**用户自己已登录的浏览器**里读公开评论，原样交回 `signals.jsonl`，平台负责校验、判断、分级与入库。

**你只负责采集。不判断、不联系、不私信、不评论、不点赞、不关注。**

## ⛔ 第一步：任务分流（每次接活前必做）

`ech task list` 混着所有类型的任务。**先确认这条任务真的是「线索采集」再动手**：

```bash
ech task list --type 线索采集          # 只看线索采集任务（推荐）
ech task info <ID> --json              # 核对 typeName === "线索采集"
```

- `typeName` 不是「线索采集」→ **立刻停手**，这不是你的活，按 `ech-agent` 的普通任务循环处理或交回用户。
- 任务状态不是 `todo` 或 `returned` → 不要重复领取（`ech task list` 默认就只列这两种）。
- 组织不对先 `ech org current`，不对就 `ech org use <组织 ID>`。

## 标准工作流

1. **读任务**：`ech task info <ID>`，从 brief 里拿业务描述、关键词、排除词、地域、时效、每轮上限。
2. **按 SOP 采集**：读 `references/workflow.md`，用 browser use 打开平台搜索页 → 挑笔记 → 逐篇读公开评论 → 按 schema 抽字段。**小红书的页面要点见 `references/xhs.md`；抖音见 `references/douyin.md`（P1）。**
3. **组 JSONL**：每行一条，字段定义见 `references/schema.md`。**缺字段留空，绝不编造。**
4. **交回**：**先 output，再切 submitted，顺序不能反**：

```bash
ech task output <ID> --for signals.jsonl --file signals.jsonl
ech task status <ID> submitted
```

   `submitOutput` 在任务还是 `todo` 时会自动把它置为 `in_progress`，所以**不要重复提交**——重复 `status submitted` 会触发 `BAD_STATUS`。

5. **被打回怎么办**：读 `ech task info <ID>` 里的「退回原因」，修正 JSONL 后重新 `output`（会覆盖上次的交付物）再 `status submitted`。

## 红线（违反会导致账号出事或数据作废）

1. **只读用户肉眼可见的公开内容**。不调用平台私有 XHR，不复现 x-s / a_bogus 等签名。
2. **不自动发任何消息**：不私信、不评论、不点赞、不关注。需要联系时只交数据，由用户自己在原平台完成。
3. **不专门采联系方式**：评论里的手机号 / 微信只作为原话上下文保留，不单独提取入库。
4. **限速**：小红书篇间 20–40 秒、每轮 ≤15 篇、每篇 ≤100 条、每日 ≤200 篇；抖音（P1）请求间 2–4 秒，每 15 次停 8–15 秒；单轮总量 ≤1,500 条。
5. **遇验证码 / 登录墙 / 风控提示立即停止**，在任务上 `ech task comment <ID> "遇到验证码，请用户手动处理后重试"`，**绝不代点、不重试破解**。
6. **单个浏览器、不并发、正常作息**。同一任务重复领取前先查状态。
7. **不编造字段**：没有时间 / IP 属地就留空。
8. **只采集不判断**：不要自己给线索打分或写判断理由，那是平台的事。

## 按需读取参考手册

| 当前场景 | 读哪份 |
|---|---|
| 采集作业完整流程、打回处理 | `references/workflow.md` |
| 小红书搜索页 / 笔记页 / 展开回复 / 登录与验证码 | `references/xhs.md` |
| signals.jsonl 字段、示例、常见错误 | `references/schema.md` |
| 限速、停止条件、隐私合规 | `references/safety.md` |
| 抖音（P1） | `references/douyin.md` |

## 安装与升级

skill 随 `@niklauslu/ech-cli` 同版本发布，文件末尾有 `skill-version:` 标记。与 `npm view @niklauslu/ech-cli version` 不一致时升级：

```bash
npx @niklauslu/ech-cli skill install --prospect
```

装完重启会话加载新版。

<!-- skill-version: 0.9.12 -->

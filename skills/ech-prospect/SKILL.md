---
name: ech-prospect
description: 「容易获客」线索采集技能（prospect.davincat.com）：独立于任务系统，Agent 使用 ech prospect CLI 认领待采轮次，在用户已登录的浏览器里按合规节奏读小红书/抖音公开评论，分批 push 上云端，遇验证码立刻 pause 保存断点，最后 finish 交云端异步判断。用户提到「获客」「线索采集」「采集评论」「找客户」「小红书评论」「抖音评论」「容易获客」时使用。
---

# 容易获客 · 独立采集（`ech prospect`）

容易获客 V2 **已彻底脱离任务系统（`ech task`）**。**不要再调用 `ech task list --type 线索采集`**！
所有业务数据（行业包、目标、轮次断点、原始快照、判断结果与机会）全在云端，你（Agent）只做**无状态的公开评论采集器**：在**用户自己已登录的浏览器**里按人的节奏读公开评论，分批 `push` 上云端。

**你只负责采集。不判断、不打分、不私信、不评论、不点赞、不关注。**

## 标准工作流

1. **自检与找轮次**：
   ```bash
   ech prospect doctor
   ech prospect run list --status pending   # 也可用 --status paused 找断点轮次
   ```
   - 组织不对先 `ech org current` / `ech org use <组织ID>`。
   - 若还没有待采轮次：`ech prospect goals list` → `ech prospect run start <goalId>`。

2. **认领并拉取配置（`pull`）**：
   ```bash
   ech prospect run pull <runId>
   ```
   返回：行业名称与合规提醒、业务描述、平台（小红书/抖音）、关键词、排除词、**爆款帖链接（`watchUrls`，优先采！）**、**对标同行主页（`watchAuthors`）**、地域、时效窗口、每轮上限与上次断点。

3. **按 SOP 合规采集 + 分批上报（`push`）**：
   - 先采 `watchUrls`（爆款帖问价密度最高），再采 `watchAuthors` 的近期新帖，最后用关键词切「最新」排序补足上限。
   - **每采完 1–3 篇立即分批上报一次**，不要攒到最后：
     ```bash
     ech prospect run push <runId> --file batch.jsonl --posts 3 --cursor "第3篇完成"
     ```
   - 长时间处理时可单独续租心跳：`ech prospect run progress <runId> --posts 6 --cursor "..."`。

4. **遇验证码 / 登录墙 / 风控 → 立即暂停存断点（`pause`）**：
   ```bash
   ech prospect run pause <runId> --reason "遇到小红书滑块验证码" --posts 9 --cursor "第10篇"
   ```
   **绝不代点验证码、不重试破解、不切号绕限制**。暂停后告知用户手动处理，恢复后重跑 `ech prospect run pull <runId>` 接着采。

5. **全部采完 → 结束并交云端异步判断（`finish`）**：
   ```bash
   ech prospect run finish <runId>
   ```
   `finish` 接口秒回 `ingested`，AI 判断在云端异步执行（`sweep()` 会自动补评滞留轮次并回收超时租约）。可用 `ech prospect opp list` 查看结果、`ech prospect brief --days 7` 查看漏斗简报，或 `ech prospect open <goalId|oppId>` 直达工作台详情页。

## 红线（违反会导致账号出事或数据作废）

1. **只读用户肉眼可见的公开内容**。不调用平台私有 XHR，不复现 `x-s` / `a_bogus` 等签名。
2. **不自动发任何消息**：不私信、不评论、不点赞、不关注。
3. **不专门采联系方式**：评论里的手机号 / 微信只作为原话上下文保留。
4. **限速**：小红书篇间 20–40 秒、每轮 ≤15 篇、每篇 ≤100 条、每日 ≤200 篇；抖音请求间 2–4 秒，每 15 次停 8–15 秒。
5. **单个浏览器、不并发、正常作息**。
6. **不编造字段**：缺时间 / IP 属地就留空。
7. **只采集不判断**：不要自己给线索打分或写回复话术。

## 按需读取参考手册

| 当前场景 | 读哪份 |
|---|---|
| 采集作业完整流程与断点续采 | `references/workflow.md` |
| 小红书搜索页 / 笔记页 / 展开回复 / 验证码 | `references/xhs.md` |
| 抖音采集要点 | `references/douyin.md` |
| signals.jsonl 字段与常见错误 | `references/schema.md` |
| 限速、停止条件、隐私合规 | `references/safety.md` |

## 安装与升级

```bash
npx @niklauslu/ech-cli skill install --prospect
```

<!-- skill-version: 0.24.0 -->

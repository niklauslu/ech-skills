# 容易获客独立采集作业流程（V2）

> 已彻底剥离 `ech task`。所有指令统一使用 `ech prospect`。

## 1. 自检与找轮次

```bash
ech prospect doctor
ech prospect run list --status pending
ech prospect run list --status paused
```

没有待采轮次时，先查目标再新建：

```bash
ech prospect goals list
ech prospect run start <goalId>
```

## 2. 认领并拉取配置

```bash
ech prospect run pull <runId>
```

记下：行业合规提醒、业务描述、平台、关键词、排除词、`watchUrls`（爆款链接优先）、`watchAuthors`（对标同行主页）、地域、时效、每轮上限与上次断点。

## 3. 打开用户已登录的浏览器

使用 browser use 连接用户日常已登录的浏览器。未登录或遇验证码/滑块/风控提示时立刻 `pause`：

```bash
ech prospect run pause <runId> --reason "请先在浏览器中登录/完成验证码" --posts <已完成篇数> --cursor "<位置>"
```

## 4. 三入口采集顺序

1. **优先采 `watchUrls`**（指定爆款帖评论区，问价密度最高）
2. **其次采 `watchAuthors`**（对标同行主页最近发布的新帖）
3. **最后用关键词搜索**，切「最新」排序补足本轮上限（默认 ≤15 篇）

每篇逐条读可见评论（按需展开回复），缺字段留空不编造；严格遵守 `safety.md` 的限速。

## 5. 分批上报（幂等去重）

每采完 1–3 篇就写一个 `batch.jsonl` 立即上报：

```bash
ech prospect run push <runId> --file batch.jsonl --posts 3 --cursor "已完成第 3 篇"
```

## 6. 结束并交云端判断

```bash
ech prospect run finish <runId>
```

接口立即返回 `ingested`，AI 判断在云端异步完成。可用 `ech prospect opp list` 查看结果。

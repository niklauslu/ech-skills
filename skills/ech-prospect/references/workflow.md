# 采集作业完整流程

## 1. 读任务

```bash
ech task list --type 线索采集
ech task info <ID>
```

从 brief 里记下：业务描述、平台、关键词、排除词、地域、时效（最近 N 天）、每轮上限（≤15 篇）。

## 2. 打开浏览器

用 browser use 连到**用户自己已登录**的浏览器。不要新开无登录态的实例，不要尝试绕过登录。

- 用户没登录 → 停在登录页，`ech task comment <ID> "请先在自己的浏览器里登录，我等你"` 后结束本轮。
- 遇到验证码 / 风控提示 → 同上，**不代点、不重试破解**。

## 3. 搜索与选笔记

1. 打开平台搜索页，输入 brief 里的关键词。
2. 切「最新」或按时间排序——时效是硬约束，旧内容不要。
3. 按每轮上限挑笔记（默认 ≤15 篇），优先评论数多、标题与业务强相关的。
4. 排除命中「排除词」的笔记。

## 4. 逐篇读公开评论

对每篇笔记：

1. 打开笔记页，滚动加载评论直到没有更多或到本篇上限（≤100 条）。
2. 点「展开回复」把折叠的子评论也读出来。
3. 每条记录：原话、页面显示时间、IP 属地、点赞数、笔记标题、笔记链接、评论者昵称。
4. **只读肉眼可见的字段**；页面没显示的留空，不猜。
5. 篇间等待 20–40 秒（见 `safety.md`）。

## 5. 组装 JSONL

按 `schema.md` 的字段写成 `signals.jsonl`，一行一条。用本地文件校验语法：

```bash
# 每行都该能单独解析成 JSON
node -e 'require("fs").readFileSync("signals.jsonl","utf8").trim().split("\n").forEach((l,i)=>{try{JSON.parse(l)}catch(e){console.error("第"+(i+1)+"行坏掉",e.message)}})'
```

## 6. 交回平台（顺序不能反）

```bash
ech task output <ID> --for signals.jsonl --file signals.jsonl
ech task status <ID> submitted
```

- **先 output 再 submitted**。`submitOutput` 在任务还是 `todo` 时会自动把它置为 `in_progress`；重复 `status submitted` 会 `BAD_STATUS`。
- 提交后响应立即返回，平台的判断在后台跑。你可以 `ech task info <ID>` 看状态。

## 7. 被打回的处理

平台发现格式错误会写一条「退回原因」（`taskMessages.kind=return`），任务状态变 `returned`。处理：

1. `ech task info <ID>` 读退回原因。
2. 修正 `signals.jsonl`。
3. 重新 `ech task output`（覆盖上次交付物）→ `ech task status <ID> submitted`。

注意：`returned` 状态下直接 `status submitted` 会失败，必须重新走 `output` 或先 `ech task status <ID> in_progress`（若 CLI 支持）。按退回原因里的提示操作。

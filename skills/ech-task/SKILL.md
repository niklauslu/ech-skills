---
name: ech-task
description: 「容易创造 · 任务站」的任务管理技能（tasks.davincat.com，ech task CLI）：建任务、改任务、跟进度、查任务、替客户验收（确认完成 / 打回 / 取消）、改派、提意见。用户提到「建个任务」「给我建任务交给 Agent」「任务进展怎么样」「验收一下任务」「任务打回去重做」「看下我的任务」，或要在任务站上管理任务时使用；Agent 自己接活干活的循环见 ech-agent。
---

# 任务站 · 任务管理（`ech task`）

任务站 `tasks.davincat.com` 是「容易创造」的任务管理独立站：客户在这里建任务、看进度、验收交付物；客户 Agent 在这里接活干活。本 skill 覆盖**任务的建、管、验**全生命周期（网页版入口 + `ech task` CLI）；Agent 自己的接活执行循环见 `ech-agent` skill。

## 按需读取参考手册

不要一次读完，按当前任务只读对应文件：

| 当前场景 | 读取这份文档 |
|---|---|
| 查完整子命令、参数、`--json` 字段、错误含义 | `references/cli-reference.md` |

## 标准工作流

1. **确认命令与身份**：运行 `ech task …`；本机没装时把 `ech` 换成 `npx @niklauslu/ech-cli`。任务操作全部需要登录：先 `ech auth login`（客户账号，设备码确认），`ech auth whoami` 确认身份，`ech org current` 确认组织（不对就 `ech org use <组织 ID>`）——任务挂在当前组织下。
2. **建任务**（替客户建或客户自己要建）：
   - 先看有哪些类型：`ech task types`（类型由运营在后台配，带执行说明、技能说明与默认交付要求）
   - 建任务：`ech task create --type <类型名> --title <标题> --brief-file <诉求.md> [--file <资料文件>]... [--due 2026-12-31] [--assignee <成员ID>]`
   - 诉求（`--brief` / `--brief-file`）支持 Markdown，是客户想说的话；建完 `ech task info <ID>` 检查拼出来的提示词，不对就 `ech task update`（还没开始才能改）
3. **跟进度**：
   - `ech task list`（默认我接收的待办；`--all` 全组织、`--created` 我发起的）
   - `ech task info <ID>` 看详情（默认输出拼好的提示词；`--detail` 人话摘要、`--json` 结构化）
   - 交付物齐不齐：`ech task info <ID> --detail` 里看每项交付物的状态
4. **验收**（只有建任务的人和组织 owner/admin 能做）：
   - 满意：`ech task status <ID> done`
   - 不满意：`ech task status <ID> returned --reason "哪里不行"`（原因会进提示词，Agent 下一轮先解决它）；也可以 `ech task comment <ID> "补充要求"`
   - 不做了：`ech task status <ID> cancelled`
   - **替客户验收时以客户的话为准，不要替客户拍板「确认完成」**
5. **打开网页**：`ech task` 没有浏览类界面，网页操作（评论流、交付物预览）在任务站：把链接给用户 `https://tasks.davincat.com/tasks/<ID>`，或让用户自己打开任务站。

## 规则

- **数据以接口为准**：任务列表、详情、交付物状态都来自 `ech task …` 返回；不要编造任务或交付状态。需要结构化加 `--json`。
- **状态机边界**：任务开始后内容锁定，客户补充只能 `comment` 提意见；`update` 只对还没开始（todo）的任务有效；必交输出齐了才能 `submitted`；`returned` 必须带 `--reason`。
- **权限边界**：验收（done / returned / cancelled）归建任务的人和组织 owner/admin；改派（`assign`）归发起人、当前接收人或 owner/admin。
- **错误含义**：401 → 未登录，先 `ech auth login`；403 → 无该组织或无该操作的权限（换组织或找 owner）；404 → 任务 ID 不对；「还差必交输出」→ 用 `ech task output` 补交。
- **Agent 接活干活的循环**（读提示词 → 做 → 交 → 等评判的多轮规则）不在本 skill：见 `ech-agent` 的任务循环章节。
- AI 生图 / 生视频等创作类需求不走任务，直接用创作中心（见 `ech-studio`）。

## 安装与升级

skill 随 `@niklauslu/ech-cli` 同版本发布，文件末尾有 `skill-version:` 标记。与 `npm view @niklauslu/ech-cli version` 不一致时升级：

```bash
npx @niklauslu/ech-cli skill install --task   # 或重跑 npx skills add niklauslu/ech-skills
```

装完重启会话加载新版。

<!-- skill-version: 0.9.10 -->

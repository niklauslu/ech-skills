---
name: ech-learn
description: 「容易创造 · 容易学习」AI 课程培训站（ech learn CLI）的课程查找、课时阅读、学习进度、收藏课程、个人积分开通与申请开通付费课的技能。每当用户想学 AI 课程、找 WorkBuddy 入门 / 进阶 / 高级课、学 AI 创作（生图、生视频、音乐、短视频、短剧）或平台上手，查课程方向与目录、读图文或视频课时、继续上次学习、标记课时完成、收藏课程、看「我的课程」、用个人积分开通或申请开通付费课时使用；登录可见的课要先登录，付费课支持积分自助开通或申请审核——即使用户没提 ech 或学习站，只要涉及「容易学习」的课程培训、收藏或学习进度就应触发本技能。
---

# 容易学习 · AI 课程培训站（`ech learn`）

通过 `ech learn` 读取「容易学习」学习站：平台做 AI 相关课程体系培训（不是平台帮助文档）。课程既按「课程方向（分类标签）」筛选，也可以按「系列（课程包）」成组学习；内容结构为课程 → 章 → 课时，课时正文是 Markdown，可另配一组讲解视频（按顺序播放），两者可同时存在；还在做的章或课时会标「制作中」。课程、系列与目录以接口实时返回为准，不背课程名。

## 按需读取参考手册

不要一次读完，按当前任务只读对应文件：

| 当前场景 | 读取这份文档 |
|---|---|
| 查完整子命令、参数、`--json` 字段、错误含义或直接调接口 | `references/cli-reference.md` |

## 标准工作流

1. **确认命令**：运行 `ech learn …`；本机没装时把 `ech` 换成 `npx @niklauslu/ech-cli`。只浏览课程不用登录；标记进度、收藏、申请开通前先 `ech auth login`（客户账号，设备码确认）。
2. **找课**（实时查）：
   - 有哪些方向：`ech learn categories`
   - 首页推荐：`ech learn home`（后台配置的精选课程与推荐系列）
   - 按系列系统学：`ech learn series` 列表，`ech learn series <系列地址>` 看详情与编排顺序
   - 按方向 / 分页浏览：`ech learn courses [--category <slug>] [--page <n>]`
   - 继续上次：`ech learn resume`
   - 我的课程：`ech learn my-courses`（三组：学习记录、已开通的付费课、收藏）
   - 想以后学的课先收藏：`ech learn favorite <slug>`（`--undo` 取消；收藏列表在 `my-courses` 里）
   - 已知课程地址：`ech learn course <slug>`（输出多方向标签与所属系列）
3. **看目录**：`ech learn course <slug>` 输出课程信息、自己的进度与带课时 ID 的目录（已完成标 `✓`）。访问权限三档：`public`（公开，谁都能看）；`login`（登录可见）课未登录时 `accessible=false`，先 `ech auth login`，不要把「请先登录」误报成课程不存在；`paid`（付费）课要登录**且开通后**才能学。若课程配了 `priceCredits`（正整数），学员可用自己的**个人积分**直接自助开通（`ech learn buy <slug>`，先用 `ech credits` 查个人余额；强制扣个人池、忽略当前组织）；也可以走申请审核（`ech learn apply <slug>`）。没开通时 `accessible=false`、卡片 `entitled=false`，详情里的 `accessRequest` 是申请状态（`pending` 审核中 / `declined` 未通过，`reviewNote` 是管理员给的理由）；读课时返回 403「这是付费课程，开通后才能学习」——这不是故障，也不要用 `--admin` 去绕：有 `priceCredits` 就先问用户是否扣个人积分开通，或者引导申请。
4. **学课时**：
   - 正文：`ech learn lesson <slug> <lessonId>` 输出 Markdown 正文（`contentMd`）；有视频时同一命令按顺序列出全部视频标题与地址（`videos`，`videoUrl` 为第一条），想下载/播放由用户决定。
   - 「制作中」占位课时（`placeholder: true`）：没有正文和视频，不能标记完成，直接告诉用户这一节还在制作中。
   - 让用户在网页上看：`ech learn open <slug> [--lesson <lessonId>]`（默认打开浏览器，只取链接加 `--url-only`）；系列页用 `ech learn open <系列地址> --series`。
5. **记进度**（需登录，记在当前账号）：
   - 学完标记：`ech learn done <lessonId>`
   - 标错取消：`ech learn done <lessonId> --undo`
   - 之后 `ech learn resume` 与 `ech learn course <slug>` 的进度会更新。
6. **收藏、积分开通与申请开通**（需登录，记在当前账号）：
   - 收藏：`ech learn favorite <slug>`；取消：`ech learn favorite <slug> --undo`。没开通的付费课也能先收藏。
   - **用个人积分自助开通**（课程配了 `priceCredits` 时可用）：先 `ech credits` 查我的个人积分余额，再让用户确认扣费后执行 `ech learn buy <slug>`。强制扣个人积分池（忽略当前组织 `X-Org-Id`），权益归个人账号、立即生效；积分不足时会报 409。
   - 申请开通付费课：`ech learn apply <slug> [--note <说明>]`（说明选填，最多 200 字；已经付了款的可以写付款信息，方便管理员核对）。已在审核中再执行不会重复提交，只会提示。
   - 看结果：`ech learn my-courses`——已开通（含积分开通的实付积分）、审核中、未通过（带管理员给的理由）都在里面；未通过的可以重新 `apply`。

## 规则

- **内容以接口为准**：课程标题、目录、正文、视频地址都来自 `ech learn …` 的返回；不要编造接口没返回的课程或正文。引用正文时保留原有标题、列表与代码块结构。
- **结构化处理加 `--json`**：筛课、拼摘要或需要字段时给子命令加 `--json`；不确定字段先看 `references/cli-reference.md`。
- **登录边界**：`categories / home / series / courses / course / lesson / resume / my-courses` 匿名可用（未登录时 `resume` / `my-courses` 返回空）；`done`、`favorite`、`apply`、`buy` 必须登录。登录走客户凭据槽 `ech auth login`，不要用 `--admin`。**扣费确认**：执行 `ech learn buy <slug>` 前一定要先告诉用户本课所需积分与当前个人积分余额，经用户明确同意再扣。
- **错误含义**：401 / 「请先登录」→ 先登录（登录可见课，或还没登录的付费课）；403 / 「这是付费课程，开通后才能学习」→ 付费课没开通：先 `ech learn course <slug>` 看 `priceCredits` 与 `accessRequest`——有积分价可先报余额和价格再由用户决定 `ech learn buy <slug>`，否则没申请过引导 `ech learn apply <slug>`，`pending` 让用户等审核（`ech learn my-courses` 看结果），`declined` 把 `reviewNote` 转述给用户、可以重新申请；409 / 「积分不足」→ 个人积分不够，提醒充值或改用 `apply`；不要反复重试，也不要替用户去后台开通（运营侧在 `ech-admin` skill）；403 / 「没有权限学习这门课程」→ 当前账号不能学；404 → 课程/系列地址或课时 ID 不对，或课程/系列未发布；「这一节还在制作中」→ 占位课时不能记进度。
- **推荐学习路线**：基于 `ech learn home`、`ech learn series`、`ech learn categories` 与 `ech learn courses` 的实时结果给建议，并说明依据（方向、系列编排顺序、课时数、是否公开）；不硬编码课程名。
- **运营录入 / 改课 / 系列与首页配置**（如何添加课程与录课规则、分类、讲师、课程、系列编排、首页配置、目录、发布）不在本 skill：用 `ech admin learn …`（见 `ech-admin` skill 的 `references/learn.md`）。

## 安装与升级

skill 随 `@niklauslu/ech-cli` 同版本发布，文件末尾有 `skill-version:` 标记。与 `npm view @niklauslu/ech-cli version` 不一致时升级：

```bash
npx @niklauslu/ech-cli skill install --learn   # 或重跑 npx skills add niklauslu/ech-skills
```

装完重启会话加载新版。

<!-- skill-version: 0.15.0 -->

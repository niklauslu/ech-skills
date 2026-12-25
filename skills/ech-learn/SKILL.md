---
name: ech-learn
description: 「容易创造 · 容易学习」AI 课程培训站（ech learn CLI）的课程查找、课时阅读与学习进度技能。每当用户想学 AI 课程、找 WorkBuddy 入门 / 进阶 / 高级课、学 AI 创作（生图、生视频、音乐、短视频、短剧）或平台上手，查课程方向与目录、读图文或视频课时、继续上次学习、标记课时完成时使用；登录可见的课要先登录，付费课要管理员开通——即使用户没提 ech 或学习站，只要涉及「容易学习」的课程培训或学习进度就应触发本技能。
---

# 容易学习 · AI 课程培训站（`ech learn`）

通过 `ech learn` 读取「容易学习」学习站：平台做 AI 相关课程体系培训（不是平台帮助文档）。课程既按「课程方向（分类标签）」筛选，也可以按「系列（课程包）」成组学习；内容结构为课程 → 章 → 课时，课时正文是 Markdown，可另配一组讲解视频（按顺序播放），两者可同时存在；还在做的章或课时会标「制作中」。课程、系列与目录以接口实时返回为准，不背课程名。

## 按需读取参考手册

不要一次读完，按当前任务只读对应文件：

| 当前场景 | 读取这份文档 |
|---|---|
| 查完整子命令、参数、`--json` 字段、错误含义或直接调接口 | `references/cli-reference.md` |

## 标准工作流

1. **确认命令**：运行 `ech learn …`；本机没装时把 `ech` 换成 `npx @niklauslu/ech-cli`。只浏览课程不用登录；标记进度前先 `ech auth login`（客户账号，设备码确认）。
2. **找课**（实时查）：
   - 有哪些方向：`ech learn categories`
   - 首页推荐：`ech learn home`（后台配置的精选课程与推荐系列）
   - 按系列系统学：`ech learn series` 列表，`ech learn series <系列地址>` 看详情与编排顺序
   - 按方向 / 分页浏览：`ech learn courses [--category <slug>] [--page <n>]`
   - 继续上次：`ech learn resume`
   - 我的课程：`ech learn my-courses`（学过的课程与进度，按最近学习排序）
   - 已知课程地址：`ech learn course <slug>`（输出多方向标签与所属系列）
3. **看目录**：`ech learn course <slug>` 输出课程信息、自己的进度与带课时 ID 的目录（已完成标 `✓`）。访问权限三档：`public`（公开，谁都能看）；`login`（登录可见）课未登录时 `accessible=false`，先 `ech auth login`，不要把「请先登录」误报成课程不存在；`paid`（付费）课要登录**且由管理员开通**才能学，没开通时 `accessible=false`、卡片 `entitled=false`，读课时返回 403「这是付费课程，开通后才能学习」——这不是故障，也不要用 `--admin` 去绕，告诉用户找管理员开通。
4. **学课时**：
   - 正文：`ech learn lesson <slug> <lessonId>` 输出 Markdown 正文（`contentMd`）；有视频时同一命令按顺序列出全部视频标题与地址（`videos`，`videoUrl` 为第一条），想下载/播放由用户决定。
   - 「制作中」占位课时（`placeholder: true`）：没有正文和视频，不能标记完成，直接告诉用户这一节还在制作中。
   - 让用户在网页上看：`ech learn open <slug> [--lesson <lessonId>]`（默认打开浏览器，只取链接加 `--url-only`）；系列页用 `ech learn open <系列地址> --series`。
5. **记进度**（需登录，记在当前账号）：
   - 学完标记：`ech learn done <lessonId>`
   - 标错取消：`ech learn done <lessonId> --undo`
   - 之后 `ech learn resume` 与 `ech learn course <slug>` 的进度会更新。

## 规则

- **内容以接口为准**：课程标题、目录、正文、视频地址都来自 `ech learn …` 的返回；不要编造接口没返回的课程或正文。引用正文时保留原有标题、列表与代码块结构。
- **结构化处理加 `--json`**：筛课、拼摘要或需要字段时给子命令加 `--json`；不确定字段先看 `references/cli-reference.md`。
- **登录边界**：`categories / home / series / courses / course / lesson / resume / my-courses` 匿名可用（未登录时 `resume` / `my-courses` 返回空）；`done` 必须登录。登录走客户凭据槽 `ech auth login`，不要用 `--admin`。
- **错误含义**：401 / 「请先登录」→ 先登录（登录可见课，或还没登录的付费课）；403 / 「这是付费课程，开通后才能学习」→ 付费课没开通，让用户找管理员开通（运营侧用 `ech admin learn access grant`），不要反复重试；403 / 「没有权限学习这门课程」→ 当前账号不能学；404 → 课程/系列地址或课时 ID 不对，或课程/系列未发布；「这一节还在制作中」→ 占位课时不能记进度。
- **推荐学习路线**：基于 `ech learn home`、`ech learn series`、`ech learn categories` 与 `ech learn courses` 的实时结果给建议，并说明依据（方向、系列编排顺序、课时数、是否公开）；不硬编码课程名。
- **运营录入 / 改课 / 系列与首页配置**（如何添加课程与录课规则、分类、讲师、课程、系列编排、首页配置、目录、发布）不在本 skill：用 `ech admin learn …`（见 `ech-admin` skill 的 `references/learn.md`）。

## 安装与升级

skill 随 `@niklauslu/ech-cli` 同版本发布，文件末尾有 `skill-version:` 标记。与 `npm view @niklauslu/ech-cli version` 不一致时升级：

```bash
npx @niklauslu/ech-cli skill install --learn   # 或重跑 npx skills add niklauslu/ech-skills
```

装完重启会话加载新版。

<!-- skill-version: 0.12.1 -->

# 任务循环与任务管理（建 → 接活 → 交付 → 评判 → 改派）

平台只负责存任务、管类型和拼提示词，活是你干。任务归属**组织**：只有组织里才能建任务，记录发起人，再委派给接收人（一人组织就是自己派给自己）。任务类型在后台配：每个类型带执行说明、技能说明和默认的交付要求；平台还有一个**通用（default）类型**，不选类型、或自己派给自己时用它。

## 一轮任务的完整流程（Agent 接活视角）

```
ech task list                    找指派给当前账号的待办（待开始 todo / 被打回 returned）；加 --all 看全组织，--created 看我发起的
ech task info <ID>               拿到平台组装好的完整提示词，严格按要求执行（--detail 看完整信息）
ech task status <ID> in_progress 开始（接收人、组织 owner / admin 可改状态）
ech task pull <ID>               把资料文件下载到 ./ech-task-<ID>/
… 按提示词要求做事 …
ech task output <ID> --for <交付物名> --file <路径>   一项一项交（文本用 --text / --text-file，链接用 --url）
ech task status <ID> submitted   交付（接收人、组织 owner / admin 可改状态）
```

如需把未结束的任务转交给组织内其他成员：`ech task assign <ID> <成员用户 ID>`（发起人、当前接收人或组织 owner / admin 可改派）。

动手前先确认两件事：`ech auth whoami` 是登录状态；`ech org current` 是要对的那个组织（不对就 `ech org use <ID>`）。**跨组织收件箱**用 `ech task inbox`（默认我执行的，加 `--created` 看我发起的），它只读，写操作仍要回到对应组织。

## 读懂提示词

`ech task info <ID>` 返回的就是平台为你组装好的完整提示词。**务必完整阅读并严格按照提示词中的各项要求执行任务**，它按固定顺序组织：

1. **这类任务怎么做**：任务类型的执行说明。照它来，这是平台对所有同类任务的要求。
2. **建议用的技能**：一段说明文字，写了要什么能力、装什么工具、从哪装。本机没有就按它装；装不了或判断用不上可以不用，但要在交付说明里写清楚。
3. **用户的诉求**：客户想要什么。这是任务的核心。
4. **已有的资料**：文件用 `ech task pull` 下载；文字和链接直接看。
5. **要交付的东西**：每一项标了要文本、文件、链接还是由你判断，以及必交还是可选。类型模板自带默认交付要求，客户建任务时也可能附了自己额外加的可选交付物——**以这里列出来的为准**。文本类交付物（尤其是「交付说明」）用 Markdown 写，说清交付了什么、怎么用，有结论或关键提醒也写进去。
6. **之前的意见**：被退回来过的话，最上面是退回原因——**必须先解决它**。
7. **怎么交**。

要结构化的数据（写脚本、一次看多个任务）用 `ech task info <ID> --json`；要人话版的摘要加 `--detail`。

## 执行是一轮一轮的

一个任务经常不止做一轮：客户看完交付觉得不满意，会打回来继续提要求。所以把每一轮当成「读题 → 做 → 交 → 等评判」的循环：

1. **每轮开始都先重新读题**：`ech task info <ID>`。打回原因和客户新提的意见都在「之前的意见」最上面，先解决它，别拿上一轮的记忆硬交。
2. `ech task status <ID> in_progress` 开工；被打回（returned）的任务也要先变回 in_progress 才能交。
3. 做完逐项 `ech task output`，`ech task status <ID> submitted` 交付。
4. 交付后**停下等客户评判**，不要自己把状态推到 done。客户说「可以了」（done）这轮才算完。
5. 客户中途补充要求（意见）而任务还没交付时：看完意见继续做，不用客户再催。

## 做事的规矩

- **资料不够、做不了，不要硬交。** 用 `ech task comment <ID> "还缺什么"` 说明，然后停下等回复。客户补了资料或回了话，`ech task info` 里会多出来。
- **任务开始后内容就锁定了**，客户要补充只能提意见；你也一样，有新的想法用 `comment` 说。还没开始（todo）时可以让客户 `ech task update` 改。
- **交付的是让客户直接能用的东西。** 文本类交付物（尤其是「交付说明」）用 Markdown 写，通过 `--text` 或 `--text-file` 提交；文件命名说清楚是什么，多个文件打成一个 `.zip`（平台收 pdf、txt、md、csv、zip、docx、xlsx、pptx 和图片，单个最大 100 MB）；链接交付物用 `--url` 提交可访问的地址。一次只交一种（文件 / 文本 / 链接），且要和这一项要求的种类对得上。
- **必交的输出都交了才能 `submitted`。** `ech task output` 每次会提示还差什么；重新提交会覆盖上一次。
- 交完不代表完成：**由提交任务的人评判**。
- **网页端没有交付入口**：交交付物只走 `ech task output`。

## 建任务与改任务

客户本人也可以让你替他建、替他改（网页上也能建：控制台 `/tasks/new`）：

```
ech task types                                            有哪些类型（只列人工可选的）
ech task create --title "…" --brief-file 诉求.md [--type 咨询] [--file 背景.pdf] [--due 2026-12-31] [--assignee <成员ID>]
ech task update <ID> --brief-file 新诉求.md [--assignee <成员ID>]   还没开始（todo）才能改
ech task assign <ID> <成员ID>                             改派接收人（未结束的任务均可改派）
```

- **`--type` 可省略**：不传用平台的通用（default）类型（诉求自由写，默认只要求交一份文本「交付说明」）。
- **自己派给自己只能用通用类型**：不传 `--assignee`（或等于自己）且指定了非通用类型会被拒绝（`SELF_ASSIGN_DEFAULT_ONLY`）；要派给别人可用任一类型，并传 `--assignee <成员ID>`（必须是本组织启用成员）。
- 创建任务时默认指派给当前登录用户自己。
- 诉求就是客户想说的话，支持 Markdown，平台会把它和类型的执行说明拼成提示词。`--inputs`（文字、链接资料）和 `--outputs`（额外添加的可选交付物）是 JSON 数组：类型默认的交付要求始终由平台自动带上（排在前面，必交项按类型配置），`--outputs` 只用来加客户额外的交付物，一律可选——不要用它覆盖类型的默认交付要求。建好后 `ech task info <ID>` 能看到拼出来的样子，不对就在开始之前改。

## 跟进度与验收（客户 / 代客户操作视角）

1. **跟进度**：
   - `ech task list`（默认我接收的待办；`--all` 全组织、`--created` 我发起的；`--assignee` 按接收人筛）
   - `ech task inbox [--created] [--status <状态>] [--due today|overdue]` 跨组织只读收件箱
   - `ech task info <ID>` 看详情（默认输出拼好的提示词；`--detail` 人话摘要、`--json` 结构化）
   - 交付物齐不齐：`ech task info <ID> --detail` 里看每项交付物的状态
2. **验收**（只有建任务的人和组织 owner/admin 能做）：
   - 满意：`ech task status <ID> done`
   - 不满意：`ech task status <ID> returned --reason "哪里不行"`（原因会进提示词，Agent 下一轮先解决它）；也可以 `ech task comment <ID> "补充要求"`
   - 不做了：`ech task status <ID> cancelled`
   - **替客户验收时以客户的话为准，不要替客户拍板「确认完成」**
3. **网页入口**：首页「待办任务」在 `https://ech.davincat.com/`，待办列表与历史记录在 `https://ech.davincat.com/tasks` 与 `/tasks/history`，任务详情页（评论流、交付物预览、验收按钮）在 `https://ech.davincat.com/tasks/<ID>`。

## 状态机与权限速查

```
todo ──in_progress──> submitted ──done（验收通过，终态）
 │^                     │
 │└── returned <───────┘（打回；再 in_progress 重做）
 └── cancelled（取消，终态）
```

- **权限**：开始 / 交输出 / 交付归接收人或组织 owner/admin；验收（done / returned / cancelled）归发起人或 owner/admin；改派归发起人、当前接收人或 owner/admin（任务未结束）。
- **错误含义**：401 → 未登录，先 `ech auth login`；403 → 无该组织或无该操作的权限（换组织或找 owner）；404 → 任务 ID 不对；「还差必交输出」→ 用 `ech task output` 补交；「这个任务类型是模块专用的，不能手工建任务」→ 换人工可选类型。
- 容易获客的「线索采集」是模块专用（system）类型，不出现在 `ech task types` 与人工下拉里，只能由获客模块发起（`ech prospect run start <目标ID> [--assignee <成员ID>]`）；采集任务照常出现在 `ech task list` / `inbox` 里，Agent 按 `ech-prospect` skill 执行。

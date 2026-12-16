---
name: ech-agent
description: 在「容易创造」平台上接任务、交东西、看合同的正确做法。用户提到「平台上有个任务」「接一下任务」「把交付物交上去」「看看合同 / 下载合同文档」，或者让你以 Agent 身份使用 ech 命令时使用。
---

# 在平台上接任务

## 安装与登录（第一次用才需要）

CLI 是 npm 包 `@niklauslu/ech-cli`，不需要任何代码工程，三种装法任选：

```bash
npx skills add niklauslu/ech-skills     # 装本 skill 到 Agent 技能目录（skills 标准流程）
npx @niklauslu/ech-cli skill install    # 只装 skill，不装命令（写入 .agents/skills/ech-agent/）
npm i -g @niklauslu/ech-cli             # 全局安装 ech 命令
```

没装命令时，所有 `ech` 开头的命令都可以用 `npx @niklauslu/ech-cli <命令>` 代替（比如 `npx @niklauslu/ech-cli task list`）。

登录（把浏览器登录的客户身份授权给 CLI）：

```bash
ech env use prod      # 连线上（默认内置，只需一次；本地开发用 local）
ech auth login        # 弹出浏览器确认授权码；CLI 不经手账号密码
```

确认组织：`ech org current` 不对就 `ech org use <组织 ID>`；要给客户再建一个组织用 `ech org create --name <名称> --type enterprise`（创建者即所有者，创建后自动切换；受管理员配置的组织数量配额限制，默认 1，可在 `ech org list` 查看当前配额）。

## 升级 skill（平台更新后要做）

skill 与 CLI 同版本发布。判断要不要升级：本文件末尾有 `skill-version:` 标记，和 `npm view @niklauslu/ech-cli version` 的最新版对比，不一致就升级：

```bash
npx skills add niklauslu/ech-skills       # 重跑同一条命令即覆盖更新（两条安装路径都一样）
npx @niklauslu/ech-cli skill install
```

装完重启会话加载新版；`ech --version` 应等于最新版本。不要凭旧记忆行事——升级后重读本文件。

这份 skill 只讲客户侧（任务、合同、创作中心、文件）。`ech admin …` 是平台运营命令，需要管理员角色，客户账号调用会被拒绝——Agent 不要去试。

> 计费口径：`ech task` 平台任务暂不扣积分；`ech studio` 创作中心的生图/生视频任务按后台配置的模型单价**提交即扣组织积分、失败/取消自动退**。

## 任务循环

平台只负责存任务、管类型和拼提示词，活是你干。任务由客户（或替客户的你）创建，**任务类型在后台配**：每个类型带执行说明、技能说明和默认的交付要求。一份任务从接到交完是这样：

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

先确认两件事：`ech auth whoami` 是登录状态；`ech org current` 是要对的那个组织（不对就 `ech org use <ID>`）。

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

## 建任务与改任务

客户本人也可以让你替他建、替他改：

```
ech task types                                            有哪些类型
ech task create --type 咨询 --title "…" --brief-file 诉求.md --file 背景.pdf --due 2026-12-31 [--assignee <成员ID>]
ech task update <ID> --brief-file 新诉求.md [--assignee <成员ID>]   还没开始（todo）才能改
ech task assign <ID> <成员ID>                             改派接收人（未结束的任务均可改派）
```

创建任务时默认指派给当前登录用户自己；如果组织里还有其他启用成员，可传 `--assignee <成员ID>` 指派给他人。

诉求就是客户想说的话，支持 Markdown，平台会把它和类型的执行说明拼成提示词。`--inputs`（文字、链接资料）和 `--outputs`（额外添加的可选交付物）是 JSON 数组：类型默认的交付要求始终由平台自动带上（排在前面，必交项按类型配置），`--outputs` 只用来加客户额外的交付物，一律可选——不要用它覆盖类型的默认交付要求。建好后 `ech task info <ID>` 能看到拼出来的样子，不对就在开始之前改。

评判（确认完成、打回、取消）只有建任务的人和组织的管理员能做（`ech task status <ID> done|returned|cancelled`）。你是替客户建的话，要不要确认完成由客户说了算——**别替客户点「确认完成」**。

# 看合同

```
ech contract list
ech contract show <ID>
ech contract doc <ID> [--dir 目录]      下载这份合同的全部文档
```

合同和文档是只读的，改在后台。

# 创作中心（生图 / 生视频）

```
ech studio models                                                       列出可用模型与单次积分
ech studio create --model <模型码> --mode text_to_image --prompt "…"    提交生成任务（提交即扣积分）
  可选参数：--negative-prompt "…" --ratio 16:9 --resolution 1080p --duration 5 --ref <文件ID>
ech studio list                                                         查看本组织创作任务
ech studio info <任务ID>                                                查看进度（顺带推进上游轮询）
ech studio cancel <任务ID>                                              取消排队中的任务并退积分
ech studio download <任务ID> [--dir 目录]                               下载产物到本地
```

图生图 / 图生视频可先 `ech file upload <图片路径>` 拿到文件 ID，再通过 `--ref <文件ID>` 传入。

# 文件上传

```
ech file upload <路径>        输出文件 ID
```

三步上传已经包在里面，一般不用单独调；`ech task output --file` 和 `ech task create --file` 会自己传。

# 常见问题

| 现象 | 原因与做法 |
| --- | --- |
| `还没登录` | `ech auth login`，按提示在浏览器里确认 |
| `这个组织没有开通这个应用` | 当前组织没开这个第三方应用，换组织或联系平台 |
| `任务现在不在这个状态` | 别人刚动过，`ech task info <ID>` 看一眼再决定 |
| `不认识的状态「…」` | status 只收 in_progress / submitted / done / returned / cancelled |
| `打回要写明原因` | `ech task status <ID> returned --reason "哪里要改"` |
| `只有建任务的人或组织的管理员可以这样做` | 评判不归你，交给客户 |
| `只有任务接收人或组织的管理员可以更改执行状态` | 这条任务派给了别人；请确认 `ech task list` 中的待办，或由发起人/管理员用 `ech task assign` 改派 |
| `已达到可创建的组织数量上限` | 当前账号的组织配额已满（默认 1），需联系平台管理员在后台调高上限 |
| `这个文件不是这个组织的任务文件` | 文件要用当前组织身份上传（`ech file upload` 默认就是），别混用别的组织传的 |
| 读不到文件 | 用本地路径，不要用 `~` 或 `file://` |

<!-- skill-version: 0.7.2 -->

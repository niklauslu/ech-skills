---
name: ech-console
description: 「容易创造」平台的客户面操作手册（CLI：ech 命令）：接任务、交交付物、建任务 / 改任务 / 跟进度 / 验收（确认完成 / 打回 / 取消）、改派、提意见、看合同 / 下载合同文档、AI 生图生视频、组织与积分。用户提到「平台上有个任务」「接一下任务」「把交付物交上去」「建个任务」「给我建任务交给 Agent」「任务进展怎么样」「验收一下任务」「任务打回去重做」「看下我的任务」「看看合同 / 下载合同文档」「生成一张图 / 生成一个视频」「建个项目」「项目协作 / 项目看板」「把任务建进项目」「拉他进项目」「归档项目」，或让你以 Agent 身份使用 ech 命令时使用。
---

# 容易创造 · 客户面手册（`ech-console`）

**这是给 Agent 读的 CLI 手册；网页入口 `https://ech.davincat.com/`（首页「待办任务」主区）与 `https://ech.davincat.com/tasks`（待办 / 历史记录）是给人看的，Agent 不需要开浏览器。名字里的 console 指「客户面」，不是「去操作网页」。**

`ech` 命令是「容易创造」平台的客户侧入口：接任务、交东西、建任务与验收、看合同、AI 创作。所有命令走设备码授权，CLI 不经手账号密码。网页上能做的（看进度、评论、验收、新建任务）都在控制台 `/tasks`；**交付仍只走 CLI**（网页端没有交交付物的入口）。

**按需读详情**（都在本目录 `references/` 下，用到哪份读哪份，不要一次全读）：

| 你要做的事 | 读这份 |
| --- | --- |
| 接任务、交交付物、多轮修改、建 / 改 / 验收任务 | `references/tasks.md` |
| 项目协作（board.davincat.com）：建项目、管成员、往项目里建任务 | 本文件「项目协作」一节 |
| 查完整子命令、参数、`--json` 字段、错误含义 | `references/cli-reference.md` |
| AI 生图 / 生视频（创作中心） | `references/studio.md` |
| 短剧 / 短片制作管理（容易短片） | 装 `ech-short` skill（`npx @niklauslu/ech-cli skill install --short`） |
| 线索采集（容易获客） | 装 `ech-prospect` skill（`npx @niklauslu/ech-cli skill install --prospect`） |
| 看合同、下载文档、上传文件 | `references/contracts-files.md` |
| 报错了，查现象和原因 | `references/troubleshooting.md` |

## 安装与登录（第一次用才需要）

CLI 是 npm 包 `@niklauslu/ech-cli`，不需要任何代码工程，三种装法任选：

```bash
npx skills add niklauslu/ech-skills     # 装本 skill 到 Agent 技能目录（skills 标准流程）
npx @niklauslu/ech-cli skill install    # 只装 skill，不装命令（写入 .agents/skills/ech-console/）
npm i -g @niklauslu/ech-cli             # 全局安装 ech 命令
```

没装命令时，所有 `ech` 开头的命令都可以用 `npx @niklauslu/ech-cli <命令>` 代替（比如 `npx @niklauslu/ech-cli task list`）。

登录（把浏览器登录的客户身份授权给 CLI）：

```bash
ech env use prod      # 连线上（默认内置，只需一次；本地开发用 local）
ech auth login        # 弹出浏览器确认授权码；CLI 不经手账号密码
```

确认组织：`ech org current` 不对就 `ech org use <组织 ID>`；要给客户再建一个组织用 `ech org create --name <名称> --type enterprise`（创建者即所有者，创建后自动切换；受管理员配置的组织数量配额限制，默认 1，可在 `ech org list` 查看当前配额）。**积分分层**：个人积分池用 `ech credits` 查看（忽略当前组织，可用于 `ech learn buy <slug>` 开通付费课程）；组织积分池供 AI 创作/获客按当前组织消耗，需要给组织补钱时，由目标组织的 `owner` 用 `ech org allocate <组织 ID> --amount <数量>` 从个人积分单向划拨（`admin` / `member` 不可操作）。

## 任务全生命周期（建 → 接活 → 交付 → 评判 → 改派）

任务归属**组织**：只有组织里才能建任务，记录发起人，再委派给谁谁去完成；一人组织就是自己派给自己。**首页「待办任务」与 `ech task inbox` 是跨组织只读收件箱**，写操作回到对应组织。

1. **确认身份与组织**：`ech auth whoami`、`ech org current`（不对就 `ech org use <组织 ID>`）。
2. **建任务**：
   - `ech task types` 看有哪些类型（只列人工可选的 user 类型；运营在后台配好执行说明、技能说明与默认交付要求）
   - `ech task create --title <标题> --brief-file <诉求.md> [--type <类型名或ID>] [--file <资料文件>]... [--due 2026-12-31] [--assignee <成员ID>]`
   - **不传 `--type` 用平台的「通用」类型**；**自己派给自己只能用通用类型**（`--assignee` 不传或等于自己时），派给别人可选任一类型
   - 诉求支持 Markdown；建完 `ech task info <ID>` 检查拼出来的提示词，不对就 `ech task update`（还没开始才能改）
3. **接活与交付**（Agent 视角，见 `references/tasks.md`）：
   - `ech task list` 找指派给自己的待办；`ech task inbox` 跨组织看「我执行的 / 我发起的」
   - `ech task info <ID>` 拿平台拼好的完整提示词，严格照做
   - `ech task status <ID> in_progress` 开始 → `ech task output <ID> --for <交付物名> ...` 逐项交 → `ech task status <ID> submitted` 交付
4. **验收**（只有建任务的人和组织 owner/admin 能做）：
   - 满意：`ech task status <ID> done`
   - 不满意：`ech task status <ID> returned --reason "哪里不行"`（原因会进提示词，Agent 下一轮先解决它）；也可 `ech task comment <ID> "补充要求"`
   - 不做了：`ech task status <ID> cancelled`
   - **替客户验收时以客户的话为准，不要替客户拍板「确认完成」**
5. **改派**：`ech task assign <ID> <成员用户 ID>`（发起人、当前接收人或组织 owner/admin，未结束的任务均可改派）。
6. **网页入口**：首页待办任务在 `https://ech.davincat.com/`，待办列表与历史记录在 `https://ech.davincat.com/tasks` 与 `/tasks/history`，任务详情页（评论流、交付物预览、验收按钮）在 `https://ech.davincat.com/tasks/<ID>`。把链接给用户即可，Agent 不必开浏览器。

## 项目协作（board.davincat.com）

项目是组织内的任务分组：项目只对项目成员可见，项目里的任务就是 `ech task` 的任务（建任务加 `--project`）。建项目 / 改项目 / 管成员限组织所有者和管理员；创建人自动成为成员且不能退出；项目只归档不删除，归档后项目里的任务只读（不能建 / 推进 / 改派 / 评论）。

```bash
ech project list [--status active|archived] [--q 关键词]   看我参与的项目
ech project create "项目名" [--desc 说明] [--start YYYY-MM-DD] [--due YYYY-MM-DD]
ech project info <项目ID>                                  详情（任务数、成员名单）
ech project update <项目ID> --name / --desc / --start / --due   改项目（日期传 none 清空）
ech project archive <项目ID> [--restore]                   归档 / 恢复
ech project members <项目ID>                               成员名单
ech project member-add <项目ID> <成员用户ID>               拉人进项目（管理员）
ech project member-remove <项目ID> <成员用户ID>            移出（创建人不能移；有未结束任务先改派）
ech project leave <项目ID>                                 退出项目（创建人不能退）
ech task create --project <项目ID> --title … --priority high   往项目里建任务
ech task list --project <项目ID> [--priority low|normal|high]  只看项目里的任务
```

注意：分派项目任务时接收人会被自动加进项目；不是项目成员的项目一律按不存在处理（404），看不到也别追问。web 入口 `https://board.davincat.com`。

## 核心速查

```
ech auth whoami                    确认登录身份
ech org current / use <ID>         当前组织与切换
ech credits                        查看我的个人积分余额与流水（忽略当前组织）
ech org allocate <ID> --amount N   从个人积分分配给组织（仅限目标组织 owner）
ech task list                      接活（当前组织，详情见 references/tasks.md）
ech project list                   我参与的项目（项目协作）
ech task inbox [--created]         我的任务收件箱（跨组织只读）
ech task info <ID>                 拿平台组装好的完整提示词，严格照做
ech studio models / create         AI 生图生视频（详情见 references/studio.md）
ech contract list / doc <ID>       看合同（只读）
```

## 边界

- 这份 skill 只讲客户侧。`ech admin …` 是平台运营命令，需要管理员角色，客户账号调用会被拒绝——Agent 不要去试。
- **数据以接口为准**：任务列表、详情、交付物状态都来自 `ech task …` 返回；不要编造任务或交付状态。需要结构化加 `--json`。
- **状态机边界**：任务开始后内容锁定，客户补充只能 `comment` 提意见；`update` 只对还没开始（todo）的任务有效；必交输出齐了才能 `submitted`；`returned` 必须带 `--reason`。
- **权限边界**：验收（done / returned / cancelled）归建任务的人和组织 owner/admin；改派（`assign`）归发起人、当前接收人或 owner/admin。
- **错误含义**：401 → 未登录，先 `ech auth login`；403 → 无该组织或无该操作的权限（换组织或找 owner）；404 → 任务 ID 不对；「还差必交输出」→ 用 `ech task output` 补交；「自己派给自己的任务只能用「通用」类型」→ 用通用类型或不传 `--type`。
- 应用开通与积分消费：创作中心的扣费（模型单价、失败退款）已上线；**任务执行目前不消耗积分**，也没有第三方应用可开通——组织页的「应用与积分」面板只展示现状。平台更新后这里会改。
- AI 生图 / 生视频等创作类需求不走任务，直接用创作中心（见 `ech-studio`）。

## 升级 skill（平台更新后要做）

skill 与 CLI 同版本发布。判断要不要升级：本文件末尾有 `skill-version:` 标记，和 `npm view @niklauslu/ech-cli version` 的最新版对比，不一致就升级：

```bash
npx skills add niklauslu/ech-skills       # 重跑同一条命令即覆盖更新（两条安装路径都一样）
npx @niklauslu/ech-cli skill install
```

装完重启会话加载新版；`ech --version` 应等于最新版本。不要凭旧记忆行事——升级后重读本文件。

<!-- skill-version: 0.16.0 -->

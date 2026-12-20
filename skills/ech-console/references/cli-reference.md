# `ech task` 命令参考（0.10.x）

任务的客户侧命令全集。所有命令都要求登录（客户凭据槽 `ech auth login`），任务挂在 `ech org current` 的当前组织下；跨组织只读收件箱见 `inbox`。需要原始数据时任何子命令都支持 `--json`。

## list — 列任务

```
ech task list [--status …] [--all] [--created] [--project <项目ID>] [--priority low|normal|high]
              [--assignee <成员用户ID>] [--q <关键词>] [--page 1] [--page-size 20]
```

- 默认只列**指派给当前登录用户**的待办视角（todo / returned 优先）
- `--all` 看全组织；`--created` 只看我发起的（`--mine` 同义，兼容旧参数）
- `--assignee` 需配合 `--all`；`--q` 搜标题和诉求

## inbox — 我的任务收件箱（跨组织只读）

```
ech task inbox [--assigned | --created] [--status <状态>] [--due all|today|overdue] [--page 1] [--page-size 20]
```

- 默认 `--assigned`：我执行的；`--created`：我发起的
- 聚合「我是成员且组织启用」的全部组织，只读；写操作回到对应组织的 `ech task ...`
- 返回 `{ items, page, pageSize, total }`

## types — 可用任务类型

```
ech task types
```

运营在后台配的类型（执行说明 / 技能说明 / 默认交付要求），只列人工可选的 user 类型（模块专用的「线索采集」等不出现）。`create --type` 接受 ID 或名称；不传用平台的通用（default）类型。

## create — 建任务

```
ech task create [--type <类型名或ID>] [--project <项目ID>] [--priority low|normal|high] --title <标题> [--brief <诉求文本>] [--brief-file <诉求.md>]
                [--file <资料文件>]...（可重复） [--inputs '<JSON>'] [--outputs '<JSON>']
                [--due YYYY-MM-DD] [--assignee <成员用户ID>]
```

- `--type` 可省略：缺省用平台的通用（default）类型
- **自己派给自己（不传 `--assignee` 或等于自己）只能用通用类型**，否则 400 `SELF_ASSIGN_DEFAULT_ONLY`

- 诉求支持 Markdown；`--brief` 与 `--brief-file` 二选一
- `--inputs` JSON 数组：`[{"name":"背景说明","kind":"text","text":"…"},{"name":"参考链接","kind":"url","url":"…"}]`
- `--outputs` JSON 数组：`[{"name":"设计稿","kind":"file"}]`——**只是额外加的可选交付物**，类型默认的交付要求由平台自动带上（必交项以类型配置为准）
- 默认指派给当前登录用户；组织里有其他启用成员时可 `--assignee` 指派
- 建完用 `ech task info <ID>` 检查拼好的提示词

## info — 读任务 / 拿提示词

```
ech task info <任务ID>            # 默认只输出拼好的完整提示词（Agent 干活就读它）
ech task info <任务ID> --detail   # 人话摘要：状态、交付物清单、意见流
ech task info <任务ID> --json     # 结构化
```

## update — 改任务（仅 todo 状态）

```
ech task update <任务ID> [--title <标题>] [--brief <文本>] [--brief-file <文件>]
                [--due YYYY-MM-DD] [--inputs '<JSON>'] [--outputs '<JSON>'] [--assignee <成员ID>]
```

## assign — 改派接收人

```
ech task assign <任务ID> <成员用户ID>
```

发起人、当前接收人或组织 owner/admin 可改派；未结束的任务均可改派。

## status — 状态流转

```
ech task status <任务ID> in_progress              # 开始（returned 打回后也要先回 in_progress）
ech task status <任务ID> submitted                # 交付（必交输出齐了才允许）
ech task status <任务ID> done                     # 确认完成（建任务的人 / owner / admin）
ech task status <任务ID> returned --reason <原因>  # 打回，原因必写，会进 Agent 下轮提示词
ech task status <任务ID> cancelled                # 取消（建任务的人 / owner / admin）
```

## pull — 下载资料

```
ech task pull <任务ID>    # 资料文件全部下载到 ./ech-task-<ID>/
```

## output — 交一项交付物

```
ech task output <任务ID> --for <交付物名> --file <文件路径>   # 文件（pdf/txt/md/csv/zip/docx/xlsx/pptx/图片，单个 ≤100MB）
ech task output <任务ID> --for <交付物名> --text <Markdown文本>          # 文本
ech task output <任务ID> --for <交付物名> --text-file <文件>             # 文本从文件读
ech task output <任务ID> --for <交付物名> --url <链接>                    # 链接
```

一次只交一种且要与该项要求的种类一致；重新提交覆盖上一次；每次会提示还差哪些必交输出。

## comment — 提意见 / 说明缺什么

```
ech task comment <任务ID> "还缺 XX 资料，请补充"
```

任务开始后内容锁定，双方补充要求都走意见；Agent 下次 `info` 能看到。

## 状态机速查

```
todo ──in_progress──> submitted ──done（验收通过，终态）
 │^                     │
 │└── returned <───────┘（打回；再 in_progress 重做）
 └── cancelled（取消，终态）
```

## 网页入口

控制台（`https://ech.davincat.com`）：首页「待办任务」在 `/`，待办列表与历史记录在 `/tasks` 与 `/tasks/history`，任务详情页（评论流、交付物预览、验收按钮）在 `/tasks/<ID>`。CLI 没有浏览类界面，需要用户在网页上看/点时把链接给用户；网页端没有交付入口，交付仍走 `ech task output`。

## 获客 · 开始一轮采集

```
ech prospect run start <获客目标ID> [--assignee <成员用户ID>]
```

经任务内核建一条「线索采集」任务（模块专用类型）+ 采集轮次；可指定组织成员执行，不传默认发起人自己。

## project — 项目协作（board.davincat.com）

项目是组织内的任务分组；项目只对项目成员可见，归档后项目里的任务只读。建 / 改 / 管成员限组织所有者和管理员。

```
ech project list [--status active|archived] [--q <关键词>] [--json]
ech project create <名称> [--desc <说明>] [--start YYYY-MM-DD] [--due YYYY-MM-DD] [--json]
ech project info <项目ID> [--json]
ech project update <项目ID> [--name <名称>] [--desc <说明>] [--start YYYY-MM-DD|none] [--due YYYY-MM-DD|none] [--json]
ech project archive <项目ID> [--restore] [--json]
ech project members <项目ID> [--json]
ech project member-add <项目ID> <成员用户ID> [--json]
ech project member-remove <项目ID> <成员用户ID> [--json]
ech project leave <项目ID>
```

- 创建人自动成为成员且不能退出（leave / member-remove 都会被拒）。
- member-remove 前先确认该成员在项目里没有未结束任务，否则 409「先改派」。
- 归档项目里的任务：建 / 推进 / 改派 / 评论都会 409「项目已归档，恢复后才能操作」。
- 分派项目任务给某人时，对方自动成为项目成员。
- 错误：404 → 项目不存在或你不是成员（按不存在处理）；403 → 不是组织所有者 / 管理员。

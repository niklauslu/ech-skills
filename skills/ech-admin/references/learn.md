# 容易学习：如何添加课程，分类、讲师、课程、系列与首页配置

后台「容易学习」页与 CLI 共用同一套接口。内容关系：**分类是课程标签（多选，学员端叫「方向」）**，**系列是课程包（按顺序编排多门课程）**，课程 → 目录（章 / 课时）。课时正文是 Markdown，可另挂一组讲解视频（MP4，最多 10 条，每条有标题和顺序，按顺序播放）；还没做完的章或课时标成「制作中」占位，前台不显示正文与视频、不计课时数。学习站是公开站点 `learn.davincat.com`，课程与系列发布后才会对外可见。

> 学员侧（浏览方向 / 系列 / 课程、读课时、看进度、`ech learn done`、收藏、申请开通付费课）用 `ech learn …`，见 `skills/ech-learn/`；本手册只讲运营侧管理与录课。
> **要新加一门课 / 加一节课，直接看下一节「如何添加课程（录课规则与步骤）」**；下面各节是命令参数参考。

## 如何添加课程（录课规则与步骤）

### 1. 先定层级：课程 → 章 → 课时

- **总体规划里的「章」= learn 上的一门课程；总体规划里的「节」= learn 上的一章；课时挂在章下面。** 不要把「节」直接建成课时（否则系统会自动套一个「第 1 章 课程内容」）。
- 目录是树：章（`chapter`）只分组，课时（`lesson`）是叶子，课时下面不能再挂东西；最多 3 层。
- 课时 = Markdown 正文 + 一组讲解视频（0–10 条，每条有标题、按顺序播放），两者可同时有；`lessonType` 按有没有绑视频自动推导（有视频 `video`，否则 `markdown`），不再有「图文 / 视频」两种类型，也没有 `--type`。
- **「制作中」占位**：还没做完的章或课时标成 `placeholder`。占位按祖先继承——章标占位，整棵子树都算占位。前台显示「制作中」、不给正文与视频、不计课时数、不进上下节、不记最近学习、学员不能标记学完；带占位的课程/系列卡片与系列页带「制作中」标识，首页自动补位跳过它们（手动配置的照常显示）。

### 2. 录课五步

**① 准备素材**

```bash
ech auth login --admin                                                     # 管理身份
ech admin files upload <配图.png> --purpose lesson-image                    # 返回地址，直接写进正文
ech admin files upload <视频.mp4> --purpose lesson-video                    # MP4 ≤ 200 MiB，返回文件 ID
ech admin files upload <封面.png> --purpose case-cover                      # 课程/系列封面，返回文件 ID
```

- 平台文件（`ownerType: site`）用 `ech admin files upload`；`ech file upload` 是客户身份，传不了课程素材。
- `lesson-image`：PNG / JPEG / WebP，≤ 5 MiB，公开可访问；命令会直接打印一行 `![说明](地址)`，贴进正文即可。正文写 `/files/…` 或完整地址都行，学习站会自动把 `/files/…` 补成 API 根地址。
- 封面安全区：课程封面按 4:3 / 16:10、系列封面按 16:9 裁切，标题等关键内容放中心安全区（后台课程/系列编辑页有裁切指引）。
- 讲解视频可选；有就传 `lesson-video`，可以传多条（上 / 中 / 下各一个 MP4，单个 ≤ 200 MiB，一个课时最多 10 条），每个文件记下返回的文件 ID；没有视频就只写正文。

**② 建课程（草稿）**

```bash
ech admin learn category list                                              # 取分类 ID（课程至少挂一个分类）
ech admin learn course create --title <标题> --slug <地址> --category-id <分类ID[,分类ID…]> \
  [--summary <简介>] [--instructor-id <讲师ID>] [--access-type public|login|paid] [--price-credits <积分>] [--cover-file-id <封面文件ID>] --json
```

- 记下返回的课程 `id`；`--slug` 全局唯一（小写字母、数字、中划线），学员页地址是 `/courses/<slug>`。
- 新建是草稿，排好目录再发布；`--access-type` 三档：`public`（公开，游客可看）、`login`（登录可见）、`paid`（付费：可设 `--price-credits` 支持个人积分自助开通，同时也支持申请审核或后台直接开通，见下面「付费课开通」）。

**③ 排目录（章 + 课时）**

```bash
ech admin learn course outline <课程ID> --json                             # 看整棵树，取章 / 课时 / 视频 ID
ech admin learn course outline-set <课程ID> --file <tree.json>             # 整棵树一次保存（加章、调顺序、改视频列表用它）
ech admin learn course lesson-add <课程ID> --title <标题> --parent <章ID> [--md-file <正文.md>] [--video-file-id <文件ID> [--video-title <标题>]] [--placeholder]
ech admin learn course lesson-update <节点ID> [--title <标题>] [--md-file <正文.md>] [--status published|placeholder]
ech admin learn course video-add <课时ID> --file-id <文件ID> [--title <标题>]   # 给已有课时追加一条视频（加在末尾；不给标题用文件名）
ech admin learn course video-update <视频ID> [--title <标题>] [--up | --down]  # 改视频标题，或上移 / 下移一位
ech admin learn course video-remove <视频ID>                                   # 删掉单条视频
ech admin learn course lesson-remove <课程ID> <节点ID>                     # 删课时或章（连同学员进度）
```

- **加章只能用 `outline-set`**（JSON 里加一个 `{"kind":"chapter","title":"…","children":[…]}`，或后台「容易学习」页目录编辑）；`lesson-add` 只加课时，`--video-file-id` 给新课时挂第一条视频，再挂更多用 `video-add`。
- 一个课时可以挂多条视频：每条有 `title`（如「上」「中」「下」）和顺序，学员在课时页图文上方看到播放器和视频列表，点哪条播哪条，播完一条自动接上一条；最后一条播完自动标记完成（仅登录用户）。侧栏与「下一节」不受影响。
- `outline-set` 的 JSON 是数组或 `{ "nodes": [...] }`：节点带 `id` 是改已有节点（没改的节点也要带上原 `id`，否则会被当成新增），不带 `id` 是新增；节点可带 `status: "published" | "placeholder"`（默认 `published`）。课时用 `videos: [{ "fileId": "…", "title": "上" }, …]` 给出完整有序视频列表（带 `id` 是改已有那条，不带是新增；不写 `videos` 视为清空）。旧写法 `"videoFileId": "<文件ID>"` 仍兼容，等同只有一条视频。示例：

```json
{
  "nodes": [
    {
      "kind": "chapter",
      "title": "前言：从聊天 AI 到干活 AI",
      "children": [
        {
          "kind": "lesson",
          "lessonType": "markdown",
          "title": "从聊天 AI 到干活 AI",
          "contentMd": "## 先想一件你自己的活\n\n…",
          "videos": [{ "fileId": "<视频文件ID>", "title": "上" }],
          "status": "published"
        }
      ]
    },
    {
      "kind": "chapter",
      "title": "AI 的背景与发展",
      "status": "placeholder",
      "children": [
        { "kind": "lesson", "lessonType": "markdown", "title": "AI 的背景与发展", "status": "placeholder" }
      ]
    }
  ]
}
```

- **整树保存会重排节点，课时 ID 可能变**：改完用 `outline` 或 `ech learn course <slug>` 现查，不要抄旧 ID。`outline` 里每条视频带自己的 `id`（`video-update` / `video-remove` 用它）。
- 后台「容易学习」页课时编辑区同样支持多条视频：上传、改标题、上移 / 下移、删单条，改完点「保存目录」生效。
- 占位章下面留一个同名占位课时当「以后要写的那一节」的坑位即可。启用某章时，把章和它下面要发布的课时都改回 `published`：`lesson-update <章ID> --status published` + `lesson-update <课时ID> --status published --md-file <正文.md>`（章还是占位时，课时改成 `published` 前台也仍按占位处理）。
- 课时正文单独存：改字用 `lesson-update <课时ID> --md-file <正文.md>`，不用重传整棵树。

**④ 发布课程**

```bash
ech admin learn course publish <课程ID>                                   # 至少 1 个已发布真课时（占位不算）
ech admin learn course unpublish <课程ID>                                 # 下线
```

- 草稿 / 未发布课程前台不可见；`publish` 只要求至少 1 个已发布真课时，图文、视频都可以，不强制配视频。

**⑤ 放进系列 / 首页**

```bash
ech admin learn series courses <系列ID> --course-ids <ID,ID…>             # 整组替换，顺序即前台顺序（可先挂草稿课）
ech admin learn series publish <系列ID>                                   # 至少 1 门已发布课程
ech admin learn home set [--course-ids <ID,ID…>] [--series-ids <ID,ID…>]  # 精选课程 / 推荐系列各最多 3 个，留空自动补位
```

- 首页自动补位跳过带「制作中」的课程 / 系列；手动选中的照常显示并带制作中标记。保存后配置版本 +1，并立即失效首页服务端缓存（不用手动清）。

### 3. 正文写作规则（写 Markdown 时遵守）

- **小节标题只用 `## `**：学习站会把正文的 `##` 提取成侧栏小节目录并加锚点 `sec-N`（围栏代码块里的 `##` 不算），点击平滑滚动并高亮。
- **不要手写小节编号**：渲染时自动给 `##` 加编号，与侧栏、概览一致——课时号按整门课的已发布课时顺序排 `1.`、`2.`、`3.`…（不按章号）；小节号接在课时号后：第 1 课时 → `1.1`、`1.2`…；第 2 课时 → `2.1`、`2.2`…。正文里再写「1.1 …」「一、…」会变成双重编号。
- **章标题不要带序号**（不要写「第 N 章」「一、二、三」）；课时标题也不带 `1.1` 之类编号。**学员端只展示「课程 → 课时 → 小节」三级，不出现「章」字**，章只是后台的数据分组壳。
- **单课时章 vs 多课时章**：一章下恰好 1 个已发布课时（非占位）时，页面把这一章折成一行课时（侧栏、概览都是）——标题直接进课时并高亮，下面直接挂小节（章标题与课时标题不同时显示成「章标题：课时标题」，课时标题已包含在章标题里则不重复拼）；一章有多个课时时，概览显示组标题 + 各课时行、侧栏展开，课时号仍按整门课顺序排。
- 正文配图：`![说明](/files/…/xxx.png)`，写清说明文字；图片 ≤ 5 MiB。
- 建议一节 3 分钟左右、`##` 小节 4–8 个，侧栏才好读。
- **分享**：课程概览页与课时页自带「分享」（复制链接 / 推荐文案 / 1200×1600 海报 + 二维码），制作中课时不显示；不需要任何配置。分享统计未做。

### 4. 上线后验收

```bash
ech admin learn course outline <课程ID>          # 看目录与占位标记（制作中）
ech admin learn course open <slug>               # 系统浏览器打开课程页（--lesson <课时ID> 直达课时，--url-only 只打印地址）
ech learn course <slug>                          # 学员视角：目录、课时数与自己进度
ech learn lesson <slug> <课时ID>                 # 学员视角：正文 / 全部视频地址（视频 1「上」：…）；占位课时会提示制作中
```

- 核对：课时数 = 已发布真课时数（占位不计）；带占位的课程 / 系列卡片有「制作中」；侧栏编号（`1.`、`1.1`）与正文小节编号一致；正文配图能显示；点侧栏小节能滚动到对应 `##` 并高亮；多条视频时课时页播放器下方列出全部视频、能切换，单视频课时照常播放。

## 分类

```
ech admin learn category list
ech admin learn category create --name <名称> --slug <地址> [--description <简介>] [--sort-order 0]
ech admin learn category update <分类ID> [--name --slug --description --sort-order]
ech admin learn category delete <分类ID>        # 解除课程关联，课程本身保留
```

- `--slug` 只能用小写字母、数字、中划线；分类地址全局唯一。
- 分类只是课程的标签、**没有启用/停用状态**；删除分类只解除关联，课程仍保留在全部课程、其他方向与所属系列里。

## 讲师

```
ech admin learn instructor list
ech admin learn instructor create --name <姓名> [--title <头衔>] [--bio <简介>]
ech admin learn instructor update <讲师ID> [--name --title --bio]
ech admin learn instructor delete <讲师ID>      # 关联课程自动解绑，课程本身留着
```

讲师只是内容署名，不绑账号、不涉及权限。

## 课程

```
ech admin learn course list [--category-id <ID>] [--instructor-id <ID>] [--status draft|published] [--access-type public|login|paid] [--q <关键词>]
ech admin learn course create --title <标题> --slug <地址> --category-id <分类ID[,分类ID…]> [--summary <简介>] [--instructor-id <ID>] [--access-type public|login|paid] [--price-credits <积分>] [--cover-file-id <文件ID>]
ech admin learn course update <课程ID> [--title --slug --category-id <ID[,ID…]> --summary --instructor-id none --access-type --price-credits <积分|none> --cover-file-id none]
ech admin learn course publish <课程ID>        # 至少一个已完成（非制作中）的课时
ech admin learn course unpublish <课程ID>
ech admin learn course delete <课程ID>          # 目录、分类关联、系列编排与进度一并清掉
ech admin learn course open <课程地址>            # 用系统浏览器打开课程页；不用登录
```

- 访问权限三档：`public`（公开）、`login`（登录可见）、`paid`（付费）。付费课要登录且开通后才能学：学员申请、管理员审核，也可以直接开通；用 `ech admin learn access …` 或后台**容易学习 → 课程开通**页（用户详情的「课程开通」页签只读）。课程从付费改回公开 / 登录时，已有的开通记录留着不动、不再起作用。
- 分类是标签：`--category-id` 多个用英文逗号分隔，至少给一个；按分类筛选走关联表去重。`update` 给了就是整组替换。
- 课程建好是草稿：排好目录再 `publish`。发布只要求至少 1 个已发布课时，图文和视频都可以，不再强制每节配视频。封面用 `--cover-file-id`（图片文件，后台传也行）。
- 课程地址 `--slug` 全局唯一。
- `open` 只拼地址再用系统默认浏览器打开：地址按环境推断（local → `http://localhost:27806`，prod → `https://learn.davincat.com`），别的环境用 `--site` 指定；`--lesson <课时ID>` 定位到某个课时，`--url-only` 只打印地址不开浏览器。

## 系列（课程包）

```
ech admin learn series list
ech admin learn series create --title <标题> --slug <地址> [--tagline <定位>] [--description <介绍>] [--cover-file-id <ID>] [--sort-order 0] [--course-ids <ID,ID…>]
ech admin learn series update <系列ID> [--title --slug --tagline --description --cover-file-id none --sort-order]
ech admin learn series courses <系列ID> [--course-ids <ID,ID…>]   # 整组替换并按顺序编排；不给表示清空
ech admin learn series publish <系列ID>        # 至少包含 1 门已发布课程
ech admin learn series unpublish <系列ID>
ech admin learn series delete <系列ID>          # 编排关系清掉，课程本身保留
```

- 系列是课程包（如「WorkBuddy 从入门到实战」）；`--course-ids` 顺序就是前台展示顺序。
- 编排里可以先挂草稿课程，前台只展示已发布课程；发布前至少要有一门已发布课程。
- 一门课可以同时出现在多个系列里。`--slug` 全局唯一。
- 后台页签：课程 / 系列 / 分类 / 讲师 / 学习进度 / 课程开通 / 首页配置。

## 首页配置

```
ech admin learn home show
ech admin learn home set [--course-ids <ID[,ID…]>] [--series-ids <ID[,ID…]>]
```

- 精选课程最多 3 门（第 1 门同时用于首屏「本周推荐」），推荐系列最多 3 个（首页「课程体系」）；都按给出的顺序展示。
- 不选满 3 个时，其余已发布内容按排序自动补位；已下架或删除的配置项自动忽略。**自动补位跳过带「制作中」的课程/系列**，手动选中的照常显示。
- 保存后配置版本 +1，并立即失效学习站首页的服务端缓存（`GET /api/learn/home`，无登录态内容缓存 5 分钟）；不用手动清缓存。

## 目录与课时

```
ech admin learn course outline <课程ID> [--json]                     # 看整棵树（--json 输出含 id / status / 正文 / videos 的 JSON）
ech admin learn course outline-set <课程ID> --file <tree.json>       # 整棵树一次保存
ech admin learn course lesson-add <课程ID> --title <标题> [--parent <章ID>] [--md-file <正文.md>] [--video-file-id <文件ID>] [--video-title <标题>] [--placeholder]
ech admin learn course lesson-remove <课程ID> <节点ID>
ech admin learn course lesson-update <节点ID> [--title <标题>] [--md-file <正文.md>] [--status published|placeholder]
ech admin learn course video-add <课时ID> --file-id <文件ID> [--title <标题>]
ech admin learn course video-update <视频ID> [--title <标题>] [--up | --down]
ech admin learn course video-remove <视频ID>
```

- 目录是树：章（chapter）只分组，课时（lesson）是叶子，课时下面不能再挂东西；最多 3 层。
- `outline` 加 `--json` 输出完整目录树（节点含 `id`、`kind`、`lessonType`、`status`、`title`、`contentMd`、`videos`、`children` 等），方便脚本读章、课时与视频的 UUID 和状态；`videos` 每项是 `{ id, title, fileId, url, name, size }`，按播放顺序排列。
- `outline-set` 的 JSON 是数组或 `{ "nodes": [...] }`；节点带 `id` 是改已有节点，不带 `id` 是新增；每个节点可带 `status: "published" | "placeholder"`（默认 `published`）；课时用 `videos: [{ fileId, title }]` 给出完整有序视频列表（带 `id` 改已有那条，不带 `id` 新增；不写 `videos` 视为清空；旧字段 `videoFileId` 仍兼容）。
- 课时不再分「图文 / 视频」两种类型：`lessonType` 按有没有绑视频自动推导（有视频为 `video`，否则 `markdown`）。一节可以同时有正文和一组视频，前台两个都显示。视频用 `ech admin files upload <文件> --purpose lesson-video` 传（MP4，≤ 200 MiB，单个课时最多 10 条），再用 `--video-file-id` / `video-add` 绑定；`video-update` 改标题或上移 / 下移，`video-remove` 删单条。
- **「制作中」占位**：课时或章标成 `placeholder` 后，自己及整棵子树都按占位处理——前台显示「制作中」提示、不显示正文与视频、不计入课时数、不进上下节、不记最近学习，学员也不能标记学完。后台和 CLI 的树里会标「（制作中）」。课程或系列下有占位内容时，前台卡片与系列页带「制作中」标识；课程 `lessonCount` 只算已发布课时，`placeholderCount` 另计。
- **正文配图**：用 `ech admin files upload <图片> --purpose lesson-image` 上传（PNG/JPEG/WebP，≤ 5 MiB，公开可访问），返回的地址直接写进正文 Markdown（`![说明](地址)`）；学习站会自动把 `/files/…` 补成 API 绝对地址。后台编辑器里有「插入配图」按钮。
- 删掉课时或整门课时，学员的学习进度会一起清掉。
- 课时正文单独存（`lesson-update`），改字不用重传整棵树。

## 学员的学习进度

进度记在学员账号里：学员在 `learn.davincat.com` 学时自动记录（匿名先记在本机浏览器，登录后自动并进账号）。后台与 CLI **只读**（看谁学到哪了、收藏了什么、开通了什么），不能替学员改进度。学过、收藏过、申请或被开通过付费课的学员都在名单里：

```bash
ech admin learn progress list [--q <姓名或账号>] [--page <n>] [--page-size <n>]
ech admin learn progress detail <用户ID>   # 他在各课程的进度明细（list 里能看到用户 ID）
```

明细末尾会列出这位学员收藏的课程和付费课的开通记录。

## 付费课开通

课程的访问权限是 `paid`（付费）时，学员要登录且**开通后**才能学。支持**个人积分自助开通**（课程配了 `priceCredits > 0`），也保留「学员申请、管理员审核」与后台手动开通：

- **学员侧**：课程配了积分价格时，点「用 N 积分开通」（或 `ech learn buy <课程地址>`），强制扣个人积分池（忽略组织），立即生效；否则点「申请开通」（或 `ech learn apply <课程地址>`），可以附一句说明。结果在学习站「我的课程 → 已开通」里看（已开通 / 审核中 / 未通过）。
- **运营侧**：每件事记在**开通台账**上——一个学员对一门课一行，申请、通过、拒绝、积分开通、撤销都在这一行。积分开通会快照实付积分 `creditsSpent` 与流水单号 `ledgerRefId`，来源标「积分开通」（`purchase`）。后台入口在**容易学习 → 课程开通**（侧栏和页签有待审核数量的角标）；用户详情的「课程开通」页签只读，「个人积分」页签可查看扣费流水与调整积分。

```bash
ech admin learn course list --access-type paid                    # 哪些课是付费的（含积分价）
ech admin learn course update <课程ID> --price-credits <积分|none>  # 设置 / 清除自助开通积分价格
ech admin learn access requests [--status pending|approved|declined|revoked] [--course <课程ID>] [--q <关键词>]   # 开通台账（含积分开通的实付积分与流水单号）
ech admin learn access approve <记录ID> [--note <说明>]            # 审核通过；未通过的申请也能用它直接开通
ech admin learn access decline <记录ID> [--note <说明>]            # 拒绝；说明学员看得到
ech admin learn access list <用户ID>                               # 他已开通的付费课
ech admin learn access grant <用户ID> <课程ID> [--note <说明>]     # 不等申请直接开通（重复开通是幂等的）；说明是内部备注
ech admin learn access revoke <用户ID> <课程ID>                    # 撤销：学员立刻不能学，学习记录保留（积分开通不会自动退款）
```

- 只有付费课能设 `--price-credits`；设为 `none` 清除后只走申请 / 手动开通。
- 记录 ID 从 `access requests` 的输出里拿；用户 ID 从 `ech admin user list` 拿（`grant` 认用户 ID；后台页面的「手动开通」认登录账号）。
- 只有访问权限是 `paid` 的课能申请、开通、买课；对公开 / 登录课开通会报「这门课不是付费课程，不需要开通」。
- 拒绝时填的说明就是学员看到的未通过理由；通过和手动开通时填的说明只留在台账里，是内部备注，不给学员。被拒或被撤销后学员可以重新申请（或再次用积分开通），回到同一条记录上。
- 学员自己申请过的课，再用 `grant` / `approve` 开通，来源仍记「学员申请」；曾积分开通后被撤销再由管理员重开，来源记「手动开通」。
- 撤销积分开通**不会自动退积分**；如需退回，请到后台「用户详情 → 个人积分」或 `ech admin credits user-adjust` 手动调整并写明原因。

## 收藏记录

学员登录后可以在学习站收藏课程（`ech learn favorite`；没开通的付费课也能收藏）。后台与 CLI **只读**：

```bash
ech admin learn favorites list [--course <课程ID>] [--user <用户ID>] [--q <关键词>] [--page <n>] [--page-size <n>]
```

- 按收藏时间倒序。后台入口：课程列表的「收藏」列（点数字看是谁收藏了这门课）、学员进度明细里的「收藏的课程」。
- 课程列表（`ech admin learn course list --json`）每门课带 `favoriteCount`（收藏人数）。

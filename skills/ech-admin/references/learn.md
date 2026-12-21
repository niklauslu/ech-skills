# 容易学习：分类、讲师、课程、系列与首页配置

后台「容易学习」页与 CLI 共用同一套接口。内容关系：**分类是课程标签（多选，学员端叫「方向」）**，**系列是课程包（按顺序编排多门课程）**，课程 → 目录（章 / 课时）。课时正文是 Markdown，可另挂一段讲解视频（MP4）；还没做完的章或课时标成「制作中」占位，前台不显示正文与视频、不计课时数。学习站是公开站点 `learn.davincat.com`，课程与系列发布后才会对外可见。

> 学员侧（浏览方向 / 系列 / 课程、读课时、看进度、`ech learn done`）用 `ech learn …`，见 `skills/ech-learn/`；本手册只讲运营侧管理与录课。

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
ech admin learn course list [--category-id <ID>] [--instructor-id <ID>] [--status draft|published] [--access-type public|login] [--q <关键词>]
ech admin learn course create --title <标题> --slug <地址> --category-id <分类ID[,分类ID…]> [--summary <简介>] [--instructor-id <ID>] [--access-type public|login] [--cover-file-id <文件ID>]
ech admin learn course update <课程ID> [--title --slug --category-id <ID[,ID…]> --summary --instructor-id none --access-type --cover-file-id none]
ech admin learn course publish <课程ID>        # 至少一个已完成（非制作中）的课时
ech admin learn course unpublish <课程ID>
ech admin learn course delete <课程ID>          # 目录、分类关联、系列编排与进度一并清掉
ech admin learn course open <课程地址>            # 用系统浏览器打开课程页；不用登录
```

- 访问权限只有 `public`（公开）与 `login`（登录可见）；`paid` 只是预留，接口拒绝写入（提示「付费课程暂未开放」）。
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
- 后台页签：课程 / 系列 / 分类 / 讲师 / 首页配置。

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
ech admin learn course outline <课程ID> [--json]                     # 看整棵树（--json 输出含 id / status / 正文 / 视频字段的 JSON）
ech admin learn course outline-set <课程ID> --file <tree.json>       # 整棵树一次保存
ech admin learn course lesson-add <课程ID> --title <标题> [--parent <章ID>] [--md-file <正文.md>] [--video-file-id <文件ID>] [--placeholder]
ech admin learn course lesson-remove <课程ID> <节点ID>
ech admin learn course lesson-update <节点ID> [--title <标题>] [--md-file <正文.md>] [--status published|placeholder]
```

- 目录是树：章（chapter）只分组，课时（lesson）是叶子，课时下面不能再挂东西；最多 3 层。
- `outline` 加 `--json` 输出完整目录树（节点含 `id`、`kind`、`lessonType`、`status`、`title`、`contentMd`、`videoFileId`、`children` 等），方便脚本读章与课时的 UUID 和状态。
- `outline-set` 的 JSON 是数组或 `{ "nodes": [...] }`；节点带 `id` 是改已有节点，不带 `id` 是新增；每个节点可带 `status: "published" | "placeholder"`（默认 `published`）。
- 课时不再分「图文 / 视频」两种类型：`lessonType` 按有没有绑视频自动推导（有视频为 `video`，否则 `markdown`）。一节可以同时有正文和视频，前台两个都显示。视频用 `ech admin files upload <文件> --purpose lesson-video` 传（MP4，≤ 200 MiB），再用 `--video-file-id` 绑定。
- **「制作中」占位**：课时或章标成 `placeholder` 后，自己及整棵子树都按占位处理——前台显示「制作中」提示、不显示正文与视频、不计入课时数、不进上下节、不记最近学习，学员也不能标记学完。后台和 CLI 的树里会标「（制作中）」。课程或系列下有占位内容时，前台卡片与系列页带「制作中」标识；课程 `lessonCount` 只算已发布课时，`placeholderCount` 另计。
- **正文配图**：用 `ech admin files upload <图片> --purpose lesson-image` 上传（PNG/JPEG/WebP，≤ 5 MiB，公开可访问），返回的地址直接写进正文 Markdown（`![说明](地址)`）；学习站会自动把 `/files/…` 补成 API 绝对地址。后台编辑器里有「插入配图」按钮。
- 删掉课时或整门课时，学员的学习进度会一起清掉。
- 课时正文单独存（`lesson-update`），改字不用重传整棵树。

## 学员的学习进度

进度是客户侧的事：客户在 `learn.davincat.com` 登录后学时自动记录，后台与 CLI 都**不能**读写别人的进度。

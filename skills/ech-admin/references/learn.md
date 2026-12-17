# 容易学习：分类、讲师、课程与课时

后台「容易学习」页与 CLI 共用同一套接口。内容结构：分类 → 课程 → 目录（章 / 课时）。课时分图文（Markdown 正文）与视频（MP4）。学习站是公开站点 `learn.davincat.com`，课程发布后才会对外可见。

> 学员侧（浏览方向 / 课程、读课时、看进度、`ech learn done`）用 `ech learn …`，见 `skills/ech-learn/`；本手册只讲运营侧管理与录课。

## 分类

```
ech admin learn category list
ech admin learn category create --name <名称> --slug <地址> [--description <简介>] [--sort-order 0] [--disabled]
ech admin learn category update <分类ID> [--name --slug --description --sort-order --enable|--disable]
ech admin learn category delete <分类ID>        # 分类下还有课程时会被拒绝
```

- `--slug` 只能用小写字母、数字、中划线；分类地址全局唯一。
- 分类停用后，分类与它下面的课程都不在学习站显示。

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
ech admin learn course create --title <标题> --slug <地址> --category-id <分类ID> [--summary <简介>] [--instructor-id <ID>] [--access-type public|login] [--cover-file-id <文件ID>]
ech admin learn course update <课程ID> [--title --slug --category-id --summary --instructor-id none --access-type --cover-file-id none]
ech admin learn course publish <课程ID>        # 至少一个课时；视频课时必须已绑视频
ech admin learn course unpublish <课程ID>
ech admin learn course delete <课程ID>          # 目录与学习进度一并清掉
ech admin learn course open <课程地址>            # 用系统浏览器打开课程页；不用登录
```

- 访问权限只有 `public`（公开）与 `login`（登录可见）；`paid` 只是预留，接口拒绝写入（提示「付费课程暂未开放」）。
- 课程建好是草稿：排好目录再 `publish`。封面用 `--cover-file-id`（图片文件，后台传也行）。
- 课程地址 `--slug` 全局唯一。
- `open` 只拼地址再用系统默认浏览器打开：地址按环境推断（local → `http://localhost:27806`，prod → `https://learn.davincat.com`），别的环境用 `--site` 指定；`--lesson <课时ID>` 定位到某个课时，`--url-only` 只打印地址不开浏览器。

## 目录与课时

```
ech admin learn course outline <课程ID>                              # 看整棵树
ech admin learn course outline-set <课程ID> --file <tree.json>       # 整棵树一次保存
ech admin learn course lesson-add <课程ID> --title <标题> [--type markdown|video] [--parent <章ID>] [--md-file <正文.md>] [--video-file-id <文件ID>]
ech admin learn course lesson-remove <课程ID> <节点ID>
ech admin learn course lesson-update <节点ID> [--title <标题>] [--md-file <正文.md>]
```

- 目录是树：章（chapter）只分组，课时（lesson）是叶子，课时下面不能再挂东西；最多 3 层。
- `outline-set` 的 JSON 是数组或 `{ "nodes": [...] }`；节点带 `id` 是改已有节点，不带 `id` 是新增。
- `lesson-add` 的 `--type video` 必须配 `--video-file-id`；视频文件用后台传（用途 `lesson-video`，MP4，≤ 200 MiB）。
- 删掉课时或整门课时，学员的学习进度会一起清掉。
- 课时正文单独存（`lesson-update`），改字不用重传整棵树。

## 学员的学习进度

进度是客户侧的事：客户在 `learn.davincat.com` 登录后学时自动记录，后台与 CLI 都**不能**读写别人的进度。

# `ech learn` CLI 完整命令参考

所有命令复用客户凭据槽（`ech auth login`，设备码确认）；读接口匿名可调用，登录后自动带学习进度。任意子命令加 `--json` 输出结构化数据。没装全局命令时把 `ech` 换成 `npx @niklauslu/ech-cli`。

## 环境与登录

- `ech env use prod` 切线上（默认 `local`）；`ech auth whoami` 看是否已登录；`ech auth login` 登录客户账号。
- 学习站地址按环境推断：`local` → `http://localhost:27806`，`prod` → `https://learn.davincat.com`；其他环境用 `--site <地址>` 指定。
- 网页版路由：课程概览 `/courses/<slug>`，课时 `/courses/<slug>/lessons/<lessonId>`。

## 子命令

### `ech learn categories`

列出启用的课程方向。

| 参数 | 说明 |
|---|---|
| `--json` | 输出数组 |

返回 `LearnCategoryPublic[]`：`{ id, name, slug, description, courseCount }`。

```bash
ech learn categories
# WorkBuddy 入门（workbuddy-basic）  3 门  第一次用 WorkBuddy：…
```

### `ech learn courses`

分页列出已发布课程，可按方向过滤。停用方向与未发布课程不出现。

| 参数 | 说明 |
|---|---|
| `--category <slug>` | 按方向过滤；不存在的方向返回空列表 |
| `--page <n>` | 页码，从 1 起；非数字按 1；越界回落到最后一页 |
| `--page-size <n>` | 每页条数，默认 9，上限 24 |
| `--json` | 输出 `{ items, total, page, pageSize, totalPages }` |

`items` 每项（`LearnCourseCard`）：`{ id, title, slug, summary, coverUrl, lessonCount, categoryId, categoryName, categorySlug, instructorId, instructorName, accessType, progress }`。
- `accessType`：`public`（公开）或 `login`（登录可见）；`paid` 未开放。
- `progress`：未登录或无记录为 `null`，否则 `{ completed, total }`。

```bash
ech learn courses --category ai-creation
ech learn courses --page 2 --page-size 9 --json
```

### `ech learn course <slug>`

课程概览 + 目录 + 自己的进度。

| 参数 | 说明 |
|---|---|
| `<slug>` | 课程地址（小写字母、数字、中划线） |
| `--json` | 输出 `LearnCourseDetail` |

`LearnCourseDetail`：`{ id, title, slug, summary, coverUrl, accessType, categoryId, categoryName, categorySlug, instructor, lessonCount, accessible, outline, progress }`
- `accessible`：当前访客能不能学；`login` 课未登录为 `false`。
- `outline`：目录树（章 `kind=chapter` / 课时 `kind=lesson`），节点 `{ id, kind, lessonType, title, children }`；`lessonType` 为 `markdown` / `video`（章为 `null`）。
- `progress`：匿名或没学过为 `null`；否则 `{ completedLessonIds, lastLessonId, completed, total }`。

### `ech learn lesson <slug> <lessonId>`

读一节课时。

| 参数 | 说明 |
|---|---|
| `<slug>` | 课程地址 |
| `<lessonId>` | 课时 ID（UUID，在目录每节后面的括号里） |
| `--json` | 输出 `LearnLessonPayload` |

`LearnLessonPayload`：`{ lessonId, courseId, courseTitle, courseSlug, title, lessonType, contentMd, videoUrl }`。
- 图文课时：`contentMd` 是 Markdown 正文。
- 视频课时：`videoUrl` 是视频地址（没绑视频为 `null`）；`contentMd` 可能为空。
- 权限：`login` 课未登录报「请先登录」；登录了但不可学报 403。

### `ech learn resume`

上次学习的课时（对应首页「继续学习」）。

| 参数 | 说明 |
|---|---|
| `--json` | 输出 `LearnResumePayload` |

返回 `{ item: null }` 或 `{ item: { course, lesson, progress } }`：
- `course`：`LearnCourseCard`
- `lesson`：`{ id, title, chapterTitle }`（课时直接挂在课程根下时 `chapterTitle` 为 `null`）
- `progress`：`{ completedLessonIds, lastLessonId, completed, total }`

未登录、没学习记录、或课程下架 / 方向停用时 `item` 为 `null`。

### `ech learn done <lessonId> [--undo]`

标记课时已完成 / 取消完成（需要登录，记在当前客户账号）。

| 参数 | 说明 |
|---|---|
| `<lessonId>` | 课时 ID（UUID） |
| `--undo` | 取消已完成 |
| `--json` | 输出进度 `{ completedLessonIds, lastLessonId, completed, total }` |

状态变化会同步反映到 `resume`、`course`、`courses` 的进度。

### `ech learn open <slug> [--lesson <lessonId>] [--site <地址>] [--url-only]`

用系统默认浏览器打开学习站课程页 / 课时页，同时打印 URL。
- `--url-only`：只打印地址，不打开浏览器。
- `--site`：覆盖默认站点地址（非 local / prod 环境必须给）。

## 常见错误

| 现象 | 原因与处理 |
|---|---|
| 401 / 「请先登录」 | `login` 课读课时需要登录；`ech auth login` 后再试 |
| 403 / 「没有权限学习这门课程」 | 当前账号不能学这门课（登录可见课需换有权限账号；付费课暂未开放） |
| 404 / 「这门课程不存在」 | slug 不对，或课程未发布 / 方向已停用 |
| 「这个课时不存在」 | lessonId 不对，或课时不属于这门课 |
| 「还没登录，先运行 ech auth login」 | `done` 需要登录 |
| `--page` 越界 | 服务端回落到最后一页，返回的 `page` 是实际页 |

## 直接调接口（写程序时参考）

公开接口前缀 `/api/learn`（API 根地址：线上 `https://api-ech.davincat.com`，本地 `http://localhost:27801`）：

- `GET /api/learn/categories`
- `GET /api/learn/courses?category=&page=&pageSize=`
- `GET /api/learn/courses/:slug`
- `GET /api/learn/courses/:slug/lessons/:lessonId`
- `GET /api/learn/resume`
- `PUT /api/learn/lessons/:lessonId/progress`，JSON `{ "completed": true | false }`（需登录，带 Bearer token）

返回统一信封 `{ ok: true, data }` 或 `{ ok: false, code, message }`。

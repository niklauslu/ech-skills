# `ech learn` CLI 完整命令参考

所有命令复用客户凭据槽（`ech auth login`，设备码确认）；读接口匿名可调用，登录后自动带学习进度。任意子命令加 `--json` 输出结构化数据。没装全局命令时把 `ech` 换成 `npx @niklauslu/ech-cli`。

## 环境与登录

- `ech env use prod` 切线上（默认 `local`）；`ech auth whoami` 看是否已登录；`ech auth login` 登录客户账号。
- 学习站地址按环境推断：`local` → `http://localhost:27806`，`prod` → `https://learn.davincat.com`；其他环境用 `--site <地址>` 指定。
- 网页版路由：首页 `/`，课程概览 `/courses/<slug>`，课时 `/courses/<slug>/lessons/<lessonId>`，系列列表 `/series`，系列详情 `/series/<slug>`，我的课程 `/my`（`?tab=granted` 已开通、`?tab=favorites` 收藏）。

## 子命令

### `ech learn categories`

列出所有课程方向（分类标签，没有停用状态）。

| 参数 | 说明 |
|---|---|
| `--json` | 输出数组 |

返回 `LearnCategoryPublic[]`：`{ id, name, slug, description, courseCount }`。

```bash
ech learn categories
# WorkBuddy 入门（workbuddy-basic）  3 门  第一次用 WorkBuddy：…
```

### `ech learn home`

学习站首页聚合结果：后台配置的精选课程、推荐系列、分类与统计（服务端有缓存，登录后顺带带个人进度）。

| 参数 | 说明 |
|---|---|
| `--json` | 输出 `LearnHomePayload` |

`LearnHomePayload`：`{ version, updatedAt, categories, featuredCourses, featuredSeries, stats }`
- `version` / `updatedAt`：首页配置版本与最后更新时间；没配置过时 `version=0`、`updatedAt=null`。
- `featuredCourses`：最多 3 门 `LearnCourseCard`（第 1 门同时用于首屏推荐）；`featuredSeries`：最多 3 个 `LearnSeriesCard`。
- `stats`：`{ categories, courses, series, lessons }` 全站已发布统计。

### `ech learn series [slug]`

不给系列地址：列出全部已发布系列；给地址：看系列详情（定位、介绍、按编排顺序的已发布课程、自己的聚合进度与继续学习）。

| 参数 | 说明 |
|---|---|
| `[slug]` | 可选，系列地址（小写字母、数字、中划线） |
| `--json` | 列表为 `LearnSeriesCard[]`；详情为 `LearnSeriesDetail` |

`LearnSeriesCard`：`{ id, title, slug, tagline, coverUrl, courseCount, lessonCount, courses, progress, inProgress }`
- `courses`：按系列编排顺序的已发布课程 `LearnCourseCard[]`（草稿课程不出现）。
- `progress`：登录用户在整个系列上的聚合进度 `{ completed, total }`，匿名或未登录为 `null`。
- `inProgress`：系列下还有「制作中」的课程或课时时为 `true`，前台会带「制作中」标识。

`LearnSeriesDetail` 在卡片基础上多 `{ description, resume }`：
- `description`：系列介绍（Markdown 文本）；`resume` 为 `null` 或 `{ courseSlug, courseTitle, lessonId, lessonTitle }`（第一门未学完课程的下一节）。

### `ech learn courses`

分页列出已发布课程，可按方向（分类）筛选。未发布课程不出现；一门课可属于多个方向，筛选按关联去重。

| 参数 | 说明 |
|---|---|
| `--category <slug>` | 按方向过滤；不存在的方向返回空列表 |
| `--page <n>` | 页码，从 1 起；非数字按 1；越界回落到最后一页 |
| `--page-size <n>` | 每页条数，默认 9，上限 24 |
| `--json` | 输出 `{ items, total, page, pageSize, totalPages }` |

`items` 每项（`LearnCourseCard`）：`{ id, title, slug, summary, coverUrl, lessonCount, categories, instructorId, instructorName, accessType, priceCredits, entitled, favorited, progress, inProgress }`。
- `categories`：多分类标签 `{ id, name, slug }[]`（至少一个；学员端叫「方向」）。
- `accessType`：三档——`public`（公开，游客可看）、`login`（登录可见）、`paid`（付费：要登录且开通后才能学；配了 `priceCredits` 可用个人积分自助开通，也支持申请审核）。
- `priceCredits`：付费课自助开通所需个人积分（正整数），`null` 表示暂不支持积分购买。非付费课恒为 `null`。
- `entitled`：付费课且当前账号已开通为 `true`，其余都是 `false`。卡片要不要挂「付费」锁看它：`paid && !entitled`。
- `favorited`：当前账号收藏了这门课为 `true`；未登录永远是 `false`。
- `progress`：未登录或无记录为 `null`，否则 `{ completed, total, lastLessonNo }`（`lastLessonNo` 是上次学到的是第几课时，没有记录为 `null`）。
- `inProgress`：课程下还有「制作中」的章或课时时为 `true`；`lessonCount` 只算已发布课时。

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

`LearnCourseDetail`：`{ id, title, slug, summary, coverUrl, accessType, priceCredits, categories, series, instructor, lessonCount, inProgress, accessible, favorited, accessRequest, outline, progress }`
- `categories`：多方向标签；`series`：所属已发布系列 `{ id, title, slug }[]`。
- `accessible`：当前访客能不能学；`login` 课未登录、`paid` 课未登录或没开通时为 `false`。
- `favorited`：当前账号是否收藏；`accessRequest`：付费课的申请状态 `null` 或 `{ status, requestedAt, reviewNote }`——`pending` 审核中、`declined` 未通过（`reviewNote` 是管理员给的理由，没填为 `null`）；已开通、没申请过、被撤销后都是 `null`。
- `outline`：目录树（章 `kind=chapter` / 课时 `kind=lesson`），节点 `{ id, kind, lessonType, title, status, sections, children }`；`status` 为 `published` 或 `placeholder`（制作中，章占位时整棵子树都算占位）；`lessonType` 由有无视频推导，有视频为 `video`，否则 `markdown`（章为 `null`）；`sections` 是课时正文里 `##` 小节的标题 `{ id, text }[]`（没有小节、制作中、登录课未登录时为空数组）。
- `progress`：匿名或没学过为 `null`；否则 `{ completedLessonIds, lastLessonId, completed, total, positions, lastLessonNo }`（`lastLessonNo` 是上次学到的是第几课时；`positions` 是各课时的视频播放位置，秒）。

### `ech learn lesson <slug> <lessonId>`

读一节课时。

| 参数 | 说明 |
|---|---|
| `<slug>` | 课程地址 |
| `<lessonId>` | 课时 ID（UUID，在目录每节后面的括号里） |
| `--json` | 输出 `LearnLessonPayload` |

`LearnLessonPayload`：`{ lessonId, courseId, courseTitle, courseSlug, title, lessonType, placeholder, contentMd, videoUrl, videos }`。
- 正文是 Markdown（`contentMd`）；一个课时可挂多条讲解视频，`videos` 是按播放顺序排列的 `{ id, title, url }[]`，`videoUrl` 是第一条的地址（兼容字段，没有视频为 `null`）；图文和视频可以同时有。
- `placeholder` 为 `true` 表示这一节还在制作中：`contentMd` 为空、`videoUrl` 为 `null`、`videos` 为空数组，不能标记完成（CLI 会直接提示「制作中」）。
- 权限：`login` 课、`paid` 课未登录报 401「请先登录」；`paid` 课登录了但没开通报 403「这是付费课程，开通后才能学习」（先看 `ech learn course <slug>` 里的 `accessRequest`，没申请过就 `ech learn apply <slug>`）。

### `ech learn resume`

上次学习的课时（对应首页「继续学习」）。

| 参数 | 说明 |
|---|---|
| `--json` | 输出 `LearnResumePayload` |

返回 `{ item: null }` 或 `{ item: { course, lesson, progress } }`：
- `course`：`LearnCourseCard`
- `lesson`：`{ id, title, chapterTitle }`（课时直接挂在课程根下时 `chapterTitle` 为 `null`）
- `progress`：`{ completedLessonIds, lastLessonId, completed, total, positions, lastLessonNo }`

未登录、没学习记录、或课程下架时 `item` 为 `null`。

### `ech learn done <lessonId> [--undo]`

标记课时已完成 / 取消完成（需要登录，记在当前客户账号）。

| 参数 | 说明 |
|---|---|
| `<lessonId>` | 课时 ID（UUID） |
| `--undo` | 取消已完成 |
| `--json` | 输出进度 `{ completedLessonIds, lastLessonId, completed, total, positions, lastLessonNo }` |

状态变化会同步反映到 `resume`、`course`、`courses` 的进度。

### `ech learn favorite <slug> [--undo]`

收藏 / 取消收藏一门课（需要登录，记在当前客户账号；重复提交是幂等的）。没开通的付费课也可以先收藏。

| 参数 | 说明 |
|---|---|
| `<slug>` | 课程地址 |
| `--undo` | 取消收藏 |
| `--json` | 输出 `{ courseId, favorited }` |

输出「已收藏：《课程名》（slug）」；收藏列表在 `ech learn my-courses` 的「收藏」一组里。

### `ech learn apply <slug> [--note <说明>]`

对付费课申请开通（需要登录）。管理员审核通过后才能学；说明选填、最多 200 字，已经付了款的可以写付款信息方便管理员核对。

| 参数 | 说明 |
|---|---|
| `<slug>` | 课程地址；只有访问权限是「付费」的课能申请 |
| `--note <说明>` | 补充说明（选填，最多 200 字） |
| `--json` | 输出 `{ status, requestedAt, reviewNote }` |

- 已在审核中再执行：不会重复提交，也不覆盖上次的说明，只提示「已经在审核中」。
- 上次被拒（或被撤销）后再申请：回到审核中，说明换成这次的。
- 不是付费课报 400「这门课不是付费课程，不需要开通」；已开通报 400「这门课你已经开通了」。
- 审核结果看 `ech learn my-courses`：已开通、审核中、未通过（带管理员给的理由）。

### `ech learn buy <slug>`

用**我的个人积分**自助开通付费课（需要登录；强制扣 `personal_owner_user_id = userId` 个人积分池，完全忽略当前组织 `X-Org-Id`）。权益立即归个人账号。

| 参数 | 说明 |
|---|---|
| `<slug>` | 课程地址；须为已发布付费课且配置了 `priceCredits > 0` |
| `--json` | 输出 `LearnPurchaseResult` |

返回 `{ courseId, courseSlug, courseTitle, accessType, entitled, priceCredits, balanceAfter, refId, grantedAt }`。
- 扣费幂等：单号 `learn:course:<userId>:<courseId>`，之后每一笔是它加 `:g:<第几次>`；重复提交只扣一次，扣了款但没开通成功会自动退回。`priceCredits` 是这笔实际扣的积分（接着补完上一次没写完的开通时，可能是当时的价格）。
- 余额不足报 409「积分不足」；未配置积分价报 400「这门课暂不支持用积分自助开通」；已开通报 400「这门课你已经开通了」。

### `ech learn my-courses`

我的课程，三组分开显示（对应学习站「我的课程」的三个页签）；`--json` 输出 `LearnMyCoursesPayload`。未登录时三组都是空数组。

`LearnMyCoursesPayload`：`{ items, access, favorites }`
- `items`（学习记录）：`{ course, progress, lastViewedAt, lastLessonTitle }[]`，学过的课按最近学习倒序。被撤销开通的付费课也留在里面（进度没丢）：输出标「付费课，现在没有开通」，不给「接着学」，改提示开通方式（配了积分价的课给出 `ech learn buy <slug>`，也可以 `ech learn apply <slug>`）。
- `access`（已开通的付费课）：`{ course, progress, status, source, creditsSpent, grantedAt, requestedAt, reviewNote }[]`——`status` 为 `granted`（已开通）、`pending`（审核中）、`declined`（未通过，`reviewNote` 是管理员给的理由；其余状态都是 `null`——手动开通时管理员填的说明是内部备注，不给学员）；`source` 为 `request` / `admin` / `purchase`（个人积分开通时 `creditsSpent` 为实付积分数）。已开通的排最前，然后是审核中、未通过。只列现在仍是付费档的已发布课程。
- `favorites`（收藏）：`{ course, progress, favoritedAt }[]`，按收藏时间倒序；不按权限过滤，没开通的付费课收藏了也在。
- `course` 都是 `LearnCourseCard`，`progress` 是 `LearnProgressState`（没学过为 `null`）。

### `ech learn open <slug> [--lesson <lessonId>] [--series] [--site <地址>] [--url-only]`

用系统默认浏览器打开学习站课程页 / 课时页 / 系列页，同时打印 URL。
- `--series`：把 `<slug>` 当系列地址，打开 `/series/<slug>`。
- `--url-only`：只打印地址，不打开浏览器。
- `--site`：覆盖默认站点地址（非 local / prod 环境必须给）。

## 常见错误

| 现象 | 原因与处理 |
|---|---|
| 401 / 「请先登录」 | `login` 课读课时需要登录；`ech auth login` 后再试 |
| 403 / 「这是付费课程，开通后才能学习」 | 付费课还没开通：`ech learn course <slug>` 看 `accessRequest`——没申请过就 `ech learn apply <slug>`，`pending` 等审核，`declined` 把 `reviewNote` 告诉用户、可以重新申请；不要反复重试 |
| 400 / 「这门课不是付费课程，不需要开通」 | 对非付费课执行了 `apply`，不需要开通，直接学 |
| 400 / 「这门课你已经开通了」 | `apply` 时已经开通，直接学 |
| 403 / 「没有权限学习这门课程」 | 当前账号不能学这门课 |
| 404 / 「这门课程不存在」 | slug 不对，或课程未发布 |
| 404 / 「这个系列不存在」 | 系列 slug 不对，或系列未发布 |
| 「这个课时不存在」 | lessonId 不对，或课时不属于这门课 |
| 「还没登录，先运行 ech auth login」 | `done`、`favorite`、`apply` 需要登录 |
| `--page` 越界 | 服务端回落到最后一页，返回的 `page` 是实际页 |

## 直接调接口（写程序时参考）

公开接口前缀 `/api/learn`（API 根地址：线上 `https://api-ech.davincat.com`，本地 `http://localhost:27801`）：

- `GET /api/learn/categories`
- `GET /api/learn/home`（聚合 + 服务端缓存；匿名响应带公共缓存头，登录响应按需叠加进度）
- `GET /api/learn/series`
- `GET /api/learn/series/:slug`
- `GET /api/learn/courses?category=&page=&pageSize=`
- `GET /api/learn/courses/:slug`
- `GET /api/learn/courses/:slug/lessons/:lessonId`
- `GET /api/learn/resume`
- `GET /api/learn/my-courses`（未登录三组为空）
- `PUT /api/learn/lessons/:lessonId/progress`，JSON `{ "completed": true | false }`（需登录，带 Bearer token）
- `POST /api/learn/progress/merge`（需登录；学习站把本机的匿名进度并进账号，命令行没有对应子命令）
- `PUT /api/learn/courses/:slug/favorite`，JSON `{ "favorited": true | false }`（需登录；幂等）
- `POST /api/learn/courses/:slug/access-request`，JSON `{ "note": "选填" }`（需登录；对付费课申请开通）
- `POST /api/learn/courses/:slug/purchase`（需登录；强制扣个人积分池，忽略 `X-Org-Id`）
- `GET /api/me/credits?page=1&pageSize=1`（需登录；查个人积分余额与流水，忽略 `X-Org-Id`）

返回统一信封 `{ ok: true, data }` 或 `{ ok: false, code, message }`。

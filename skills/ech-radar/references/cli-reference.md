# `ech radar` CLI 完整命令参考

所有命令复用客户凭据槽（`ech auth login`，设备码确认），全部要登录。任意子命令加 `--json` 输出结构化数据。没装全局命令时把 `ech` 换成 `npx @niklauslu/ech-cli`。

## 环境与登录

- `ech env use prod` 切线上（默认 `local`）；`ech auth whoami` 看是否已登录。
- 401 / 「请先登录」→ `ech auth login`。普通用户（没有管理角色）就能用；管理账号请用客户身份登录，不要 `--admin`。

## 子命令

### `ech radar overview`

概览：雷达开关、上一轮与下一轮扫描时间、时间窗内三档条数、各行业、各话题标签与各来源的条数。

| 参数 | 说明 |
|---|---|
| `--hours <n>` | 时间窗（小时），默认 24 |
| `--json` | 输出 `RadarOverview` |

`RadarOverview`：

```jsonc
{
  "enabled": true,              // 总开关（后台运行设置）
  "lastRunAt": "…",             // 上一轮扫描结束时间；没跑过是 null
  "nextRunAt": "…",             // 按频率推的下一轮；关着或没跑过是 null
  "tierCounts": { "breaking": 1, "important": 3, "normal": 12, "none": 2 },  // none = 未评
  "sourceCounts": [{ "id": "…", "name": "量子位", "type": "rss", "count": 4 }],   // 按条数从多到少
  "industryCounts": [{ "slug": "ai", "name": "AI 业界", "count": 18 }],          // 一条关联了几个行业就各计一次
  "tagCounts": [{ "tag": "大模型", "count": 5 }]                                 // 话题标签，按条数从多到少；没有标签时是空数组
}
```

### `ech radar list`

热点列表，带分页。

| 参数 | 说明 |
|---|---|
| `--hours <n>` | 时间窗（小时），默认 24，1–720 |
| `--date YYYY-MM-DD` | 按北京时间自然日筛选（传了它时忽略 `--hours`；非法日期直接报错） |
| `--tier <t>` | `breaking` / `important` / `normal` / `none` |
| `--industry <slug>` | 行业标识，如 `ai`；主行业或关联行业里有它都算 |
| `--tag <标签>` | 话题标签，如 `大模型`（有哪些看 `overview` 的 `tagCounts`） |
| `--source <id>` | 只看某个来源 |
| `--sort <s>` | `score`（默认，按分数）/ `time`（按出现时间）/ `heat`（按来源热度） |
| `--page <n>`、`--page-size <n>` | 默认第 1 页、每页 30，最多 100 |
| `--json` | 输出 `{ items, page, pageSize, total }` |

文本输出每条两到三行：`分数 档位  |  标题  |  来源  |  #标签 #标签  |  热度  |  国家码 地名`（没有标签、热度或地点的那几段省略），下一行链接，再下一行摘要与理由。

### `ech radar get <id>`

单条详情，字段同列表里的 `items[]`，另带 `excerpt`（正文摘录，列表不带）、`discussion`（高分 HN 等公开源的顶层评论摘要，没有时为 `null`）和 `relatedItems`（同题其他来源列表）。ID 必须是 UUID。

### `ech radar brief [YYYY-MM-DD]`

查看每日简报。不给日期时列出最近 10 份；给日期（北京时间 `YYYY-MM-DD`）时输出该日完整简报与 Markdown 正文。

| 参数 | 说明 |
|---|---|
| `--industry <slug>` | 行业标识，默认 `ai` |
| `--json` | 输出 `RadarBrief` 或 `RadarBrief[]` |

### `ech radar brief asset <id>`

导出指定每日简报的 Agent 信息素材包（含简报标题、摘要、正文、重点动态、当日该行业高分条目与地理坐标、配套套图/快闪提示与建议剪辑脚本提示词）。

- `ech radar brief asset <id>`：输出可读 Markdown（默认）
- `--format json` / `--json`：输出 `RadarBriefAsset`（`schemaVersion: "1"`）
- `--out <dir>`：保存 `radar-brief-asset-<shortId>.json` 与 `.md` 到指定目录

## 条目字段（`RadarItem`）

```jsonc
{
  "id": "UUID",
  "source": { "id": "…", "name": "…", "type": "rss" },   // type：rss 订阅源 / json 接口
  "industry": "ai",                    // 主行业标识
  "industries": ["ai"],                // 关联的全部行业（模型复核过的结果，含主行业）
  "tags": ["大模型", "产品发布"],        // 话题标签，0–3 个，来自行业的标签词表
  "title": "…",
  "url": "https://…",                  // 归一化后的链接（去掉了跟踪参数）
  "heat": 6910000,                     // 来源自带的热度；来源没有就是 null
  "publishedAt": "…",                  // 发布时间；没有就是 null
  "firstSeenAt": "…",
  "score": 9.2,                        // 0–10；没评是 null
  "tier": "breaking",                  // breaking / important / normal；没评是 null
  "summary": "一句话说清发生了什么",
  "reason": "给这个分数的理由",
  "countryCode": "US",                 // ISO 3166-1 两位码；没有地点时下面几项都是 null
  "place": "旧金山",                    // 中文地名
  "lat": 37.77, "lng": -122.42,
  "geoSource": "llm",                  // llm 模型抽的 / admin 人工改的
  "geoConfidence": 0.9,                // 0–1；只到国家的不超过 0.5
  "clusterId": "UUID 或 null",         // 同题聚类主条目 id；无同题为 null
  "clusterCount": 2,                   // 同题报道数（含自身，>= 1）
  "discussionSummary": "…",            // 社区讨论一句话摘要；没有时为 null
  "discussion": { "platform": "Hacker News", "url": "…", "commentCount": 6, "summary": "…", "points": ["…"], "fetchedAt": "…" }, // 只有 get 带
  "relatedItems": [{ "id": "…", "sourceName": "…", "title": "…", "url": "…", "score": 8.5, "shownAt": "…" }], // 只有 get 带
  "excerpt": "…"                       // 只有 get 带
}
```

文本输出 `list`/`get` 在有同题条目时追加 `同题 N 源`，有讨论摘要时追加 `讨论：…`；`get` 另列出社区讨论要点与同题其他来源。

## 错误含义

| 现象 | 原因与处理 |
|---|---|
| 401 | 没登录，`ech auth login` |
| 400「最多回看 7 天」之类 | 参数超范围，按提示改 |
| 404 | ID 不对（条目不存在） |
| 列表是空的 | 该时间窗内没有条目：拉大 `--hours`，或问运营雷达是否开着、来源是否启用（`ech admin radar settings get` / `source list`） |
| 很多条「未评」 | 先看是不是老条目：出现时间比评分窗口（默认 48 小时）早的不会再评。新条目也一直未评，才是模型没配好或一直调用失败，让运营看 `ech admin radar model test` 与 `runs` |
| 按标签筛不出来 | 标签要和 `overview` 里 `tagCounts` 的写法完全一致；那里是空的说明模型还没评出新条目，或运营还没给行业配标签词表 |

## `ech radar asset <id>`

导出单条热点的 Agent 信息素材包（含标题、摘要、评分理由、标签、地点、讨论观点、同题来源、`coverUrl`、配套画面提示与建议剪辑脚本提示词）。

- `ech radar asset <id>`：输出可读 Markdown（默认）
- `--format json` / `--json`：输出 `RadarAsset`（`schemaVersion: "1"`）
- `--out <dir>`：保存 `radar-asset-<shortId>.json` 与 `.md` 到指定目录

## 行业目录与积分开通/续费/升级

- `ech radar industries`：列出全部启用行业、开通状态、有效期与可用价格档位（`plans[]`）。
- `ech radar buy <slug> [--plan <code|id>] --expected-price <积分>`：支持按 `planCode` 或 `planId` 选择档位；未传 `--plan` 时回退至启用的永久买断档位。返回结果含 `action`（`purchase` / `renew` / `upgrade`）、档位快照与 `expiresAt`。

## `ech radar open`

在浏览器打开容易雷达网页（不调后端接口）。

- `ech radar open`：打开地图首页（`prod` 为 `https://radar.davincat.com/`，`local` 为 `http://localhost:27811/`）
- `ech radar open --tab map|list|briefs`：打开对应视图（非法值报错退出）
- `ech radar open --industry <slug>`：打开指定行业页 `/industry/<slug>`
- `ech radar open --item <id>`：打开单条新闻媒体模式 `/studio?item=<id>`
- `ech radar open --brief <id>`：打开每日简报媒体模式 `/studio?brief=<id>`
- `--site <url>`：手动指定雷达站地址（未知环境必传）
- `--url-only`：只打印地址，不打开浏览器

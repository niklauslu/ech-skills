# 容易雷达（`ech admin radar …`）

与后台「容易雷达」页共用同一套接口，要管理员身份（`ech auth login --admin`）；写操作要写权限（只读角色只能看），并且都写审计。

## 它怎么运转

- **管道**：采集 → 去重（按链接算指纹）→ 按行业关键词归档 → 模型打分（顺带抽地点、复核行业归属、从标签词表里挑 0–3 个话题标签）→ 入库。
- **谁在跑**：单独一个后台服务（`apps/radar-worker`，Cloudflare Worker 的定时任务，每 5 分钟唤醒检查一次：有后台排队请求优先消费执行；无排队请求时仍按 `frequencyMinutes` 默认 30 分钟闸门扫描，空闲唤醒分支顺带执行高分 HN 顶层评论摘要与昨日每日简报）。总开关关着就不动。接口服务（`ech-api`）只管配置与查询。
- **采集并发**：所有启用的来源并发抓（同时 6 个，**同一域名最多同时 1 个请求**），单个来源 10 秒超时。
- **增量采集**：每个来源记着上游的 `ETag` / `Last-Modified` 和上一次内容的哈希。下一轮带着它们去问，上游回 304 或内容一模一样就跳过，不再解析、不存快照，运行记录里记成「未变跳过」。改了来源的地址、类型或字段映射，这三样自动作废。地址里带 `{date-N}` 的来源每天换地址，不带 `ETag` / `Last-Modified`，只比内容。
- **采集时间窗**：来源第一次被抓到的那一轮（首采）只收 **48 小时内**发布的稿子，没有发布时间的最多 15 条；之后每轮（日常）收 **72 小时内**的。更早的稿子不会补进来。打分同样只评 48 小时内出现的条目，超过的一直是「未评」。三个数都能在运行设置里改。
- **数据保留分层**：原始抓取响应 gzip 压缩后存现有 R2（`ech-files` 的 `radar/raw/YYYY-MM-DD/` 前缀），默认保留 **7 天**（`rawRetentionDays` 可配，0 关闭保存）；**清洗后的条目作为历史存档暂不自动删除**；运行记录保留 30 天；模型每轮最多评 200 条，同一条连续失败 3 次后不再评。
- 全平台一套配置、一份条目，不分组织。

## 标准工作流：新来源从加到用

```bash
ech admin radar industry list                          # 拿行业 ID（预置「AI 业界」slug=ai）
ech admin radar source add --name "名字" --type rss --url <订阅地址> --industry <行业ID>
ech admin radar source test <来源ID>                   # 试抓取：抓一次看解析出几条，记一笔
ech admin radar source update <来源ID> --enabled       # 试通了再启用（默认就是启用，加 --disabled 才停用）
ech admin radar run                                    # 立即扫一轮，等它跑完
ech admin radar runs                                   # 看每轮抓了多少、失败来源是谁
```

预置了 31 个默认来源，全部**停用**。上线后逐个 `source test`，通的再 `--enabled`。

## 行业（`industry`）

行业是「AI 业界 / 餐饮」这一层；关键词决定一条稿子算不算这个行业的热点。每个行业还可以配一组**受控标签**：打分时模型只能从启用行业的标签合起来的词表里挑 0–3 个给条目打上，词表外的一律丢掉。预置的「AI 业界」带 10 个：大模型、智能体、多模态、开源、芯片算力、具身智能、产品发布、研究论文、融资并购、监管政策。

- `industry list`：名称、标识、关键词、标签词表、启停。
- `industry add --slug ai --name "AI 业界" --keywords "AI,大模型,OpenAI,智能体" [--tags "大模型,产品发布"] [--prompt-override-file <文件>] [--disabled]`：关键词和标签都逗号分开。**只含英文数字的关键词按整词、不分大小写匹配**（`AI` 不会命中 said），带中文等的按包含。标签每个不超过 20 个字，每个行业最多 50 个。`--prompt-override-file` 给这个行业配专属选稿/打分标准（留空沿用全局提示词）。
- `industry update <id> [--slug] [--name] [--keywords] [--tags] [--prompt-override-file <文件>] [--enabled|--disabled]`：`--tags ""` 清空标签词表，传空文件给 `--prompt-override-file` 恢复沿用全局提示词。改标识时，条目上的行业归属跟着改。
- `industry remove <id>`：还有来源关联着时拒删，先改来源。
- **行业开通台账**：后台「开通管理」支持申请审核、人工开通、延期与撤销；用户通过个人积分自助开通/续费/升级的记录来源为 `credits`（积分开通），列表与详情抽屉会显示开通形式（档位快照）、实付积分（`creditsSpent`）与流水单号（`ledgerRefId`），并可通过 `历史` 抽屉查看追加式历史流水。
- **价格档位（`plan`）**：
  - `ech admin radar plan list <industryId>`：列出某行业全部档位。
  - `ech admin radar plan add <industryId> --code <code> --name <名称> --price <积分> [--days <天数>] [--original-price <原价>] [--badge <角标>] [--sort <排序>] [--disabled]`：留空 `--days` 表示永久买断。
  - `ech admin radar plan update <planId> [--name] [--price] [--days] [--original-price] [--badge] [--sort] [--enabled|--disabled]`：局部修改，已发生的快照不受后续调价影响。
  - `ech admin radar plan delete <planId>`：仅允许删除未被开通记录或历史流水引用的档位；已被引用请改用 `--disabled` 停用。
- **开通历史流水（`access events`）**：`ech admin radar access events <recordId>` 查看追加式历史流水。

## 来源（`source`）

两种类型：`rss`（RSS 2.0 与 Atom 订阅，不用配映射）、`json`（通用接口，必须配字段映射 `--mapping`）。

- `source list`：名称、类型、启停、健康状态（连续失败几次 + 最后一次的错误）、上次抓取时间、最近一次试抓取。
- `source add --name <名称> --type rss|json --url <地址> --industry <行业ID,行业ID> [--mapping '<json>'] [--disabled]`
  - 地址里可以用 `{date-N}` 表示 N 天前（`YYYY-MM-DD`），如 GitHub 搜索的 `created:>{date-3}`。
  - 一个来源可以关联多个行业（逗号分开），至少一个。
- `source update <id> [--name] [--type] [--url] [--industry] [--mapping] [--enabled|--disabled]`
  - 从订阅源换成接口类型时，要连 `--mapping` 一起传。
  - 改了地址、类型或字段映射，这个来源的增量缓存（`ETag` / `Last-Modified` / 内容哈希）自动作废，下一轮重新下载。
- `source remove <id>`：已入库的条目保留。
- `source test <id>`：试抓取，不动健康状态；每个来源保留最近 20 次记录。
- `source tests <id>`：看这些记录。

### 字段映射（`--mapping`）怎么写

```json
{
  "listPath": "hits",
  "titleField": "title",
  "urlField": "url",
  "timeField": "created_at_i",
  "heatField": "points",
  "descField": "excerpt",
  "headers": { "user-agent": "Mozilla/5.0 …" }
}
```

| 字段 | 说明 |
|---|---|
| `listPath` | 列表在哪个字段，点号路径（`paper.title` 这种）；空或不写 = 整个返回就是数组 |
| `titleField` / `titleTemplate` | 标题取哪个字段；或者模板，`{字段}` 占位（`{full_name}`）。二选一必填 |
| `urlField` / `urlTemplate` | 链接同理；模板常用来拼详情页：`https://huggingface.co/papers/{paper.id}`。二选一必填 |
| `timeField` | 发布时间；自动认 ISO 字符串、Unix 秒、常见日期写法 |
| `heatField` | 热度；认纯数字，也认「691 万热度」「1.2k」「3.4M」 |
| `descField` | 摘要 |
| `urlRewrite` | `{ "pattern": "正则", "replace": "https://…/$1" }`：接口给的是内部地址时改写成能打开的地址（第一组用 `$1` 代回） |
| `headers` | 附加请求头（有的接口认浏览器类的 User-Agent）。**请求头里可能有 key：保存时仍然明文返回给管理员，但不会进审计** |

预置来源里有几种写法可照抄：Hacker News（`hits` + 字段）、Hugging Face 论文（模板拼链接）、知乎热榜（`target.url` + `urlRewrite`）、哔哩哔哩排行（`urlTemplate` + 嵌套热度 `stat.view`）。

## 打分模型（`model`）

OpenAI 兼容接口，后台配三项：接口地址、模型名、API Key。**Key 加密存库**（密钥是 Worker Secret `RADAR_MODEL_KEY`），读出来只有尾 4 位。

- `model get`
- `model set --base-url https://api.example.com/v1 --model <模型名> [--api-key <key>]`
  - 不给 `--api-key` 时读环境变量 `RADAR_MODEL_API_KEY`，再没有就沿用已存的 key。**优先用环境变量，不要把 key 写在命令行里**（会进 shell 历史）。
  - 接口地址要带版本前缀（一般是 `/v1`），系统在后面拼 `/chat/completions`。
- `model test`：发一句最短的话看能不能回。

没配模型时雷达照样采集入库，只是条目全是「未评」。

## 运行设置（`settings`）

- `settings get`：总开关、频率、档位阈值、每源条数、采集时间窗、原始数据保留、简报时间、排队中的手动扫描请求、提示词。
- `settings set [--enabled|--disabled] [--frequency 30] [--breaking 9] [--important 7] [--limit 30] [--raw-days 7] [--initial-hours 48] [--daily-hours 72] [--undated-limit 15] [--brief-hour 8] [--prompt-file <文件>]`
  - 改哪项传哪项，没传的保持原值。频率 30–1440 分钟；突发线 5–10；重要线要比突发线低；每源条数 5–100；原始快照保留 0–90 天（0 = 关闭保存，默认 7 天）；`--brief-hour` 为每日简报自动生成小时（北京时间 0–23，默认 8，覆盖昨天完整 24 小时）。
  - 采集时间窗：`--initial-hours` 首采窗口（1–168 小时，默认 48），同时也是评分窗口；`--daily-hours` 日常窗口（1–336 小时，默认 72）；`--undated-limit` 没有发布时间的来源首采最多取几条（1–100，默认 15）。
  - 打分提示词默认用系统内置的；要自定义就写进文件用 `--prompt-file`，传空文件恢复默认。提示词里要写明「只输出 JSON」和 `results` 的字段格式（`index / score / summary / reason / countryCode / place / geoConfidence`），否则解析不了。默认提示词还会让模型输出 `industries`（从启用行业里复核）和 `tags`（0–3 个受控标签）；自定义提示词不写这两项也能用，只是条目不打标签、行业沿用关键词的结果。
  - 改阈值后，已评分的条目会跟着换档。

## 排队扫描、运行记录与每日简报（`run` / `runs` / `brief`）

- `run`：登记一次手动扫描排队请求并立即返回，由后台服务 `ech-radar-worker` 在 5 分钟内接手执行（避免长耗时打分在接口服务中被回收）；排队状态可在 `settings get` 查看，结果稍后用 `runs` 查看。
- `runs`（或 `runs list`）：最近 20 轮；`runs <运行ID>` 看某一轮。
- `brief generate [--date YYYY-MM-DD] [--industry ai]`：立即生成指定日期（默认**昨天**，北京时间完整 24 小时）的每日简报。
- 一轮的数字：`抓到 N`（这一轮真的解析了的来源解析出的条数）→ `过滤后 N`（命中行业关键词的）→ `新增 N`（这一轮真正新插进去的）→ `评了 N`（这一轮评上分的，含补评）→ `未变跳过 N`（内容没变、没再解析的来源数）→ `失败来源 N`。失败来源的名字和原因列在下面。

## 地点校正（`geo`）

模型没认出地点的条目可以人工标。

- `geo list`：还没有地点的条目。
- `geo set <条目ID> --country US --place "旧金山"`：按国家码与地名自动查落点；或直接 `--lat 37.77 --lng -122.42`；`--clear` 去掉地点。人工标的记为 `admin`、置信度 1，之后打分不会覆盖它。

## 上线与排障

| 现象 | 处理 |
|---|---|
| `settings set` / 保存模型报「还没有配置加密密钥」 | 接口服务没配 `RADAR_MODEL_KEY`，按 `docs/DEPLOY.md` 配上（与后台服务里是同一个值） |
| 「模型 key 解不开」 | `RADAR_MODEL_KEY` 换过，重新 `model set` 一遍 |
| 一直没新条目 | `settings get` 看开关与上一轮时间；`runs` 看每轮结果；`source list` 看来源是不是都失败了 |
| 来源连续失败 | `source test <id>` 看报错：HTTP 4xx/5xx 多半是被挡或地址变了；「没有解析出条目」多半是格式变了、要改映射 |
| 某个来源一直「未变化（跳过）」，但明明有新内容 | 先 `source test <id>`（它不带条件请求头，每次都真下载）确认上游确实有新内容；要强制重下，把地址或映射随便改一下再改回来（每次保存都会让增量缓存作废） |
| 新条目一直「未评」 | 这条出现的时间是不是超过了评分窗口（`settings get` 看 `首采 N 小时`）；临时把 `--initial-hours` 调大跑一轮 `run` 可以补评，评完再改回（调大期间别启用新来源，否则它们会按放大后的窗口灌旧稿） |
| 后台定时任务不跑 | 后台服务（`ech-radar-worker`）是单独部署的，见 `docs/DEPLOY.md`；本地验证用 `run` 手动触发 |

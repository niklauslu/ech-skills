# `ech short` 命令参考

所有命令支持 `--json` 输出结构化数据；组织取当前登录环境记住的组织（`ech org use <组织 ID>`）。ID 都是 UUID。错误信息中文：401 未登录；403 无权限；404 不存在或不属于当前组织；400 参数 / 文件不合规；409 镜码冲突。

## project

| 命令 | 说明 |
|---|---|
| `ech short project list` | 列出本组织的剧（id、标题、状态、集数、分镜进度） |
| `ech short project create --title <剧名> [--genre …] [--spec …] [--logline …]` | 新建一部剧 |
| `ech short project get <剧ID>` | 剧基本信息 + 五类文字资料 + 统计 |
| `ech short project update <剧ID> [--title …] [--genre …] [--spec …] [--logline …] [--status planning\|scripting\|producing\|done\|archived]` | 修改剧；归档用 `--status archived` |

## doc（剧级文字资料）

`kind`：`background`（背景）、`outline`（故事大纲 / 总弧线）、`characters`（角色设定）、`scenes`（场景设定）、`style`（风格：视觉 / 叙事 / 对白）。

| 命令 | 说明 |
|---|---|
| `ech short doc get <剧ID> <kind>` | 读取某类资料正文 |
| `ech short doc set <剧ID> <kind> --text <内容>` / `--file <路径>` | 保存某类资料 |

## episode

| 命令 | 说明 |
|---|---|
| `ech short episode list <剧ID>` | 分集列表（自动编号 EP01…） |
| `ech short episode add <剧ID> --title <标题> [--synopsis …] [--status outline\|script\|storyboard\|producing\|published]` | 新增一集 |
| `ech short episode get <集ID>` | 集详情（含所属剧、剧本与分镜统计） |
| `ech short episode update <集ID> [--title …] [--synopsis …] [--status …]` | 修改标题 / 梗概 / 阶段 |
| `ech short episode script get <集ID>` | 读剧本（不加 `--json` 时输出纯正文） |
| `ech short episode script set <集ID> --text <内容>` / `--file <路径>` | 保存剧本，版本号自动 +1 |

## asset

分类：`character`（角色）、`scene`（场景）、`prop`（道具）、`style`（风格）、`storyboard`（分镜）、`other`。

| 命令 | 说明 |
|---|---|
| `ech short asset list <剧ID> [--category <分类>]` | 素材列表（含文件 MIME） |
| `ech short asset add <剧ID> --category <分类> --name <名称> --file <路径> [--note …]` | 上传文件并加入素材库（`short-file`，≤ 200 MiB） |
| `ech short asset update <素材ID> [--name …] [--note …] [--category …]` | 修改素材 |
| `ech short asset remove <素材ID>` | 删除素材并解除分镜引用 |

## shot

状态：`pending` 待生成 / `generating` 生成中 / `review` 待审 / `approved` 已通过 / `rejected` 打回。

| 命令 | 说明 |
|---|---|
| `ech short shot list <集ID> [--status <状态>]` | 分镜列表（含参考、产物、打回原因） |
| `ech short shot add <集ID> --title <标题> [--code E01] [--dur 10] [--content …] [--content-file …] [--camera …] [--dialogue …] [--prompt …] [--prompt-file …]` | 新增分镜；镜码不传自动递增 |
| `ech short shot update <分镜ID> [--code …] [--title …] [--dur …] [--content …] [--content-file …] [--camera …] [--dialogue …] [--prompt …] [--prompt-file …]` | 修改分镜字段 |
| `ech short shot remove <分镜ID>` | 删除分镜（连同引用与产物记录） |
| `ech short shot refs <分镜ID> --assets <素材ID1,素材ID2>` | 设置参考素材（有序；空字符串清空；必须属于同一部剧） |
| `ech short shot generating <分镜ID>` | 标记生成中 |
| `ech short shot approve <分镜ID>` | 通过（人工审核动作） |
| `ech short shot reject <分镜ID> --reason <原因>` | 打回，必须填原因 |
| `ech short shot reopen <分镜ID>` | 改回待审 |

## render

| 命令 | 说明 |
|---|---|
| `ech short render list <分镜ID>` | 列出该分镜的产物版本 |
| `ech short render upload <分镜ID> --file <路径> --source <来源说明> [--source-ref …] [--dur <秒>] [--note …]` | 上传产物；版本号自增并自动选用；分镜从待生成 / 生成中 / 打回转为待审 |
| `ech short render select <产物ID>` | 切换选用版本 |
| `ech short render remove <产物ID>` | 删除产物记录（不删文件本体的清理任务另说） |

## publish

发布包就绪 = 成片 + 三比例封面 + 三平台文案全部非空（`publish get` 会列出 `missing`）。发布记录只记链接与备注，不自动分发。

| 命令 | 说明 |
|---|---|
| `ech short publish get <集ID>` | 发布包内容、缺项、发布记录 |
| `ech short publish set-final <集ID> --file <路径>` / `--file-id <短片文件ID>` | 设置成片 |
| `ech short publish set-cover <集ID> vertical\|landscape\|square --file <路径>` / `--file-id …` | 设置 9:16 / 16:9 / 1:1 封面 |
| `ech short publish set-copy <集ID> douyin\|xiaohongshu\|shipinhao --text <文案>` / `--file …` | 设置平台文案 |
| `ech short publish record add <集ID> --platform douyin\|xiaohongshu\|shipinhao\|other --url <链接> [--at <时间>] [--note <数据备注>]` | 添加发布记录 |
| `ech short publish record remove <记录ID>` | 删除发布记录 |

## 常见错误

- `401` / `还没登录，先运行 ech auth login`：未登录。
- `404 剧不存在 / 集不存在 / 分镜不存在`：ID 不对，或不属于当前组织（先 `ech org current` 确认组织）。
- `400 只能使用本组织已启用的短片文件`：文件不是用 `short-file` 上传到当前组织的。
- `400 打回必须填写原因`：`shot reject` 必须带 `--reason`。
- `409 这一集已经有同镜码的分镜了`：换一个 `--code`。

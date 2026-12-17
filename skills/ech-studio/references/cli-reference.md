# `ech studio` CLI 完整命令参考与排查

所有命令均复用当前登录的客户凭据槽与当前组织（未显式 `ech org use` 时默认使用账号的第一个组织），并支持 `--json` 输出结构化 JSON。

---

## 1. 模型与估价

### `ech studio models`

列出当前组织可用的全部启用模型，展示定价区间/每秒单价、支持方式、分辨率/时长与扩展参数键名。

```bash
ech studio models
ech studio models --json
```

### `ech studio model <标识>`

查看单个模型的完整规格卡：上游模型名、支持方式、比例清单、分辨率清单、时长清单、参考图上限、**逐档积分价目表**、**每个扩展参数的类型/可选值/默认值**，以及可直接复制的调用示例。

```bash
ech studio model nb3
ech studio model omni --json
```

### `ech studio estimate`

提交前零扣费预估积分（含参考资源加价拆项）。未传 `--resolution` 或 `--duration` 时按模型默认首档计算。

```bash
ech studio estimate --model nb3 --resolution 4K --ref-images 6
# 输出：闪象 Pro（nb3） · 4K → 预计消耗 18 积分（基础 17 + 参考图 +1）

ech studio estimate --model omni --resolution 720p --duration 6 --ref-video-sec 5 --json
# 输出：{"model":"omni",...,"costCredits":70,"breakdown":{"baseCredits":60,"imageSurcharge":0,"audioSurcharge":0,"videoSurcharge":10,"totalCredits":70}}

ech studio estimate --model lyria-pro
# 输出：Lyria 3 Pro 完整歌曲（lyria-pro） → 预计消耗 10 积分
```

---

## 2. 创建任务：`ech studio create`

| 参数                        | 必填   | 说明                                                                                                                      |
| --------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------- |
| `--model <标识>`            | 是     | 模型标识（如 `nb3`、`omni`、`lyria-pro`、`lyria-clip`）                                                                   |
| `--mode <模式>`             | 否     | 不传自动推断：有 `--ref`/`--ref-file` 选 `image_to_image` / `image_to_video` / `image_to_music`，否则选 `text_to_*`       |
| `--prompt <文本>`           | 二选一 | 提示词文本（最长 4000 字）                                                                                                |
| `--prompt-file <路径>`      | 二选一 | 从 UTF-8 文件读取提示词，适合长提示词或多镜头脚本                                                                         |
| `--negative-prompt <文本>`  | 否     | 反向提示词（仅当模型声明 `supportsNegativePrompt: true` 时生效）                                                          |
| `--ratio <比例>`            | 否     | 画面比例，如 `1:1`、`4:3`、`3:4`、`16:9`、`9:16`、`21:9`                                                                  |
| `--resolution <分辨率>`     | 否     | 分辨率，如 `1K`/`2K`/`4K` 或 `360p`/`720p`/`1080p`（不传取首档）                                                          |
| `--duration <秒数>`         | 否     | 视频或音乐时长秒数，如视频 `4`/`6`/`8`（3–15s）、音乐 `30` 或 `30–184`（不传取首档）                                      |
| `--ref <文件ID,...>`        | 否     | 已上传到本组织的参考素材文件 ID（26 位 ULID，图片/视频/音频混合，逗号分隔，服务端按 MIME 自动归类）                       |
| `--ref-file <本地路径,...>` | 否     | 本地参考素材路径（图片/视频/音频，逗号分隔），CLI 自动以 `studio-ref` 用途上传到当前组织并解析 MP4 时长（单文件 ≤ 15 MB） |
| `--param <k=v,...>`         | 否     | 扩展参数键值对，逗号分隔，CLI 自动按模型声明将 `boolean`/`number` 转类型                                                  |
| `--extra '<JSON>'`          | 否     | 扩展参数 JSON 对象（与 `--param` 并用时 `--param` 优先）                                                                  |
| `--wait`                    | 否     | 阻塞轮询直到任务进入终态（`succeeded` / `failed` / `canceled`）；失败时退出码为 `1`                                       |
| `--out <目录>`              | 否     | 配合 `--wait` 使用，任务成功后自动下载全部产物到该目录                                                                    |
| `--timeout <秒>`            | 否     | 配合 `--wait` 的最长等待秒数（默认生图 `180` 秒、音乐 `240` 秒、生视频 `900` 秒）                                         |
| `--json`                    | 否     | 不带 `--wait` 输出 `CreationTask`；带 `--wait` 输出 `{ task, downloaded }`                                                |

---

## 3. 等待、查询、下载与取消

### `ech studio wait <任务ID>`

持续轮询已提交的任务直至完成，可选自动下载。

```bash
ech studio wait <任务ID> --interval 15 --timeout 900 --out ./videos
ech studio wait <任务ID> --out ./outputs --json
```

### `ech studio list`

查看本组织最近的创作任务列表（先新后旧）。

```bash
ech studio list
ech studio list --json
```

### `ech studio info <任务ID>`

查看任务详情、参数快照、耗时与产物文件 ID。若任务处于 `running` 且距上次轮询超过 60 秒防并发冷却窗口，本次查询会同步推进一次上游状态轮询。

```bash
ech studio info <任务ID>
```

### `ech studio download <任务ID>`

从平台 R2 鉴权下载该任务的全部产物到本地目录（默认当前目录 `.`）。

```bash
ech studio download <任务ID> --dir ./outputs
```

### `ech studio cancel <任务ID>`

仅当任务仍处于「排队中（`queued`）」时可取消，取消后立即全额退回预扣积分。

```bash
ech studio cancel <任务ID>
```

---

## 4. 常见报错与排查

| 报错 / 现象                            | 原因                                                                      | 解决方法                                                                            |
| -------------------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `组织积分余额不足`                     | 当前组织积分池余额低于本次扣费                                            | 跑 `ech org billing` 查余额，联系管理员充值或切换更低档位（如 `1K`、`360p`）        |
| `生成参数不在模型支持范围内`           | `--ratio` / `--resolution` / `--duration` 超出该模型配置                  | 跑 `ech studio model <标识>` 核对合法取值                                           |
| `该模型不支持扩展参数「xxx」`          | 传入了未在后台 `extraParams` 声明的参数键                                 | 跑 `ech studio model <标识>` 查看允许的扩展参数键与可选值                           |
| `所选分辨率或时长档位暂未配置积分定价` | 所选档位在后台未配价                                                      | 换已配价档位，或联系管理员在后台补齐定价                                            |
| `请先上传参考图`                       | 指定了 `image_to_image` / `image_to_video` 但未传 `--ref` 或 `--ref-file` | 传 `--ref-file ./img.png`，或省略 `--mode` 让 CLI 自动推断                          |
| 任务失败并显示`（已退）`               | 上游报错或内容安全拦截                                                    | 积分已自动全额退回；查看 `errorMessage` 调整提示词后重试                            |
| 视频长时间 `running`                   | 上游高峰期排队渲染；服务端懒轮询有 60 秒冷却窗口                          | 使用 `ech studio wait` 耐心等待；超过 30 分钟服务端定时扫尾会自动超时并全额退回积分 |

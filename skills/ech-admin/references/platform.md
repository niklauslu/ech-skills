# OAuth 客户端、站点配置、日志与文件

## OAuth 客户端（后台「OAuth 客户端」页）

独立应用接入平台登录（授权码 + PKCE），0.6 起平台对外提供统一 OAuth 2.1：

```
ech admin oauth list / show <ID>
ech admin oauth create --name <名称> --redirect <地址;地址2> --scopes openid,profile,org:read,apps:use \
    --type public|confidential [--first-party] [--app <应用ID>]
ech admin oauth update <ID> [--name --redirect <整组替换> --scopes <整组替换> --first-party --status active|disabled --app <应用ID|空串解除>]
ech admin oauth rotate-secret <ID>    # 机密客户端重置 secret；明文只显示一次
ech admin oauth delete <ID>
```

- 公开客户端（public）给纯前端应用（如 studio）；机密客户端（confidential）有自有后端，签发 client_secret。
- 回调地址精确匹配（协议、路径、末尾斜杠都要一致），不支持通配符。
- `--first-party` 只给自研应用勾：已登录用户静默同意；第三方必须展示授权确认页。
- 机密客户端的 secret 明文只在创建 / 重置时显示一次，库里只存哈希。

## 站点配置（后台「站点配置」页）

```
ech admin setting list
ech admin setting set <键@zh|@en=值>      # 双语言键：contact.email@zh=…；单语言键（如 contact.phone）不能带 @zh
                                          # 布尔直接 home.faq=false
ech admin content list [case|team|faq]
ech admin content add / update / remove / order
```

- 保存成功只代表数据进了库；**官网是构建时把配置打进去的，要重新构建并发布官网才对外生效**（只有开发服务器是现取）。
- 站点内容三组：客户案例 case、团队 team、常见问题 faq。

## 日志与文件

```
ech admin log list [--action <动作>] [--actor <ID>]     # 审计日志，只读
ech file upload <路径>                                  # 三步直传（客户身份），输出文件 ID
ech admin files upload <路径> --purpose <用途>          # 管理员上传平台文件：site-logo | case-cover | team-photo | share-image | lesson-video | lesson-image
ech admin files list [--purpose <用途>] [--status <状态>] [--owner <类型:ID>] [--q <关键词>]   # 全库文件列表（后台「文件」页同款），含归属与上传人
ech admin files restore <文件ID>                        # 恢复回收站里的文件
ech admin files cleanup                                 # 手动触发清理（平时定时任务每天跑）
```

- `ech admin files upload` 走管理凭据槽，文件归属平台站点；课程封面用 `case-cover`，课时讲解视频用 `lesson-video`（MP4，≤ 200 MiB），课时正文配图用 `lesson-image`（PNG/JPEG/WebP，≤ 5 MiB，输出可直接写进 Markdown 的地址）。
- `ech admin files list` 管全部文件（含客户上传的）：`--status deleted` 看回收站，`--sort sizeBytes` 找大文件，`--owner site` 只看平台自有；`--json` 拿完整元数据。
- 删除是软删：先移进回收站，30 天后随清理任务物理删除，期间 `ech admin files restore` 可恢复；恢复后公开地址的版本号会变。

审计动作覆盖后台每个写操作（`user.create`、`oauth_client.update`、`ai_provider.update`、`studio_task.create`、`prospect.prompt.update`、`prospect.price.update` …），排查「谁改了什么」先查这里。

## 容易获客（后台「容易获客」页）

```bash
ech admin prospect runs [--page 1] [--pageSize 20] [--json]   # 逐轮采集记录（只读，跨组织）
ech admin prospect run show <运行ID> [--json]                 # 单轮详情：原始信号 + 机会版本 + 人工标注 + 历史影子评测
ech admin prospect run shadow <运行ID> [--json]               # 运行影子评测（结果持久落库并记审计，调用上游模型有少量费用）
ech admin prospect shadow list [--run <运行ID>] [--json]      # 历史影子评测记录
ech admin prospect shadow show <评测ID> [--json]              # 单次影子评测详情（结合最新人工标注回算一致率）
ech admin prospect label list [--label S|A|B|C|none] [--json] # 人工标注集
ech admin prospect label set <信号ID> --label S|A|B|C|none [--note 备注]  # 写入/更新人工标注（写审计）
ech admin prospect label rm <信号ID>                          # 删除人工标注（写审计）
ech admin prospect eval config [--json]                       # 查看评测与切换阈值配置
ech admin prospect eval set [--sample-limit 20] [--min-labels 100] [--min-agreement 0.85] \
    [--max-llm-gap 0.02] [--max-abstain 0.15] [--low-conf 0.7] [--mode llm_only|shadow|hybrid]
ech admin prospect eval summary [--json]                      # 切换阈值达标状态汇总
ech admin prospect prompts [--json]                           # 判断提示词版本列表
ech admin prospect prompt save --version v1 --kind judge \
    --prompt-file ./prompt.txt [--schema '{}'] [--enabled]     # 新增/更新提示词（写审计）
ech admin prospect price [--json]                             # 单价与试用额度
ech admin prospect price set --unlock 1 [--judge 0] [--reply 0] [--trial 10]  # 改单价（写审计）
```

- 提示词、单价、评测阈值、人工标注与影子评测运行的每次写入都会记审计（`prospect.prompt.update` / `prospect.price.update` / `prospect.eval_config.update` / `prospect.label.upsert` / `prospect.label.delete` / `prospect.shadow.run`），可用 `ech admin log list --action <动作>` 查操作人和前后值。
- `prospect-judge` 是平台侧判断用的**文本模型**，不是客户 Agent 用的浏览器模型；在 AI 配置页建 openai_compat 渠道与模型、code 填 `prospect-judge`。未配时信号仍入库，但不会生成机会、运行标失败、不扣积分。
- 运行记录详情能定位误判属于哪一轮、哪个提示词版本与模型，影子评测/切换决策都靠它留痕。
- 影子评测走 Cloudflare AI 渠道（`cf_ai`，凭据填 JSON `{"accountId":"...","apiToken":"..."}`）：后台模型目录里可登记 `prospect-decision`（code）指向 Clef 模型，未登记时默认用 `@cf/cloudflare/clef-flash`；采样条数由 `eval config` 的 `sampleLimit` 控制，每次结果持久化到 `prospect_shadow_runs` / `prospect_shadow_items`，兼容 Cloudflare REST 外层 `result` 信封。
- 平台侧文本判断模型（`prospect-judge`）在 AI 配置页新建时，类型选「文本判断」（`text`），渠道用 `openai_compat`；创作任务不接受 text 模型。

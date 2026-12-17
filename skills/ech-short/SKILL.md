---
name: ech-short
description: 「容易创造 · 容易短片」（short.davincat.com，ech short CLI）的短剧 / 短片制作管理技能：剧 → 集 → 分镜，读剧级设定（背景 / 故事大纲 / 角色 / 场景 / 风格）与剧本、写分镜、回传产物（生成通道三选一：平台 studio / gflow CLI / Seedance，也可本地工具）、按模型写提示词（MiniMax H3 六段规范 / Seedance / Veo / omni 各有写法）、审核与发布包。用户提到「做短剧 / 短片」「建一部剧」「写分集 / 剧本」「拆分镜」「回传成片」「打回分镜」「发布包」「容易短片」「给分镜写提示词」时使用。
---

# 容易短片 · 短剧 / 短片制作管理（`ech short`）

容易短片 `short.davincat.com` 是「容易创造」的短剧 / 短片制作管理独立站：层级固定为 **剧 → 集 → 分镜**。短片站只存资料、素材、分镜、产物文件与发布包，**不直接调用生成能力、不扣积分**：生成可以用平台创作中心（`ech studio`，按平台规则扣组织积分），也可以用第三方或本地工具，产物统一用 `ech short render upload` 回传并标注来源。

## 按需读取参考手册

| 当前场景 | 读取这份文档 |
|---|---|
| 查完整子命令、参数、`--json` 字段、错误含义 | `references/cli-reference.md` |
| 生成产物：用平台 studio 还是 gflow / Seedance，各要装什么 | `references/generation-backends.md` |
| 给分镜写提示词：MiniMax H3 六段规范 / Seedance / Veo / omni 各模型写法 | `references/prompt-guides.md` |

## 标准工作流（Agent 驱动）

1. **确认命令与身份**：运行 `ech short …`；本机没装时用 `npx @niklauslu/ech-cli`。先 `ech auth login`，`ech auth whoami` 确认身份，`ech org current` / `ech org use <组织 ID>` 确认组织——短剧挂在当前组织下，跨组织一律 404。
2. **读剧与剧级资料**：
   - `ech short project list` 找剧；`ech short project get <剧ID>` 拿基本信息 + 五类文字资料（background 背景 / outline 故事大纲 / characters 角色设定 / scenes 场景设定 / style 风格）。
   - 缺哪类就用 `ech short doc set <剧ID> <类型> --text/--file` 补；`ech short doc get <剧ID> <类型>` 单独读。
3. **读集与剧本**：`ech short episode list <剧ID>` → `ech short episode get <集ID>`（含梗概与剧本）→ 写 / 改剧本 `ech short episode script set <集ID> --file 剧本.md`（每次保存版本号 +1）。
4. **看素材**：`ech short asset list <剧ID> [--category character|scene|prop|style|storyboard|other]`；缺素材 `ech short asset add <剧ID> --category … --name … --file …`（文件走 `short-file`，≤ 200 MiB）。
5. **写分镜**：`ech short shot list <集ID>`；新增 `ech short shot add <集ID> --title … [--code E01] [--dur 10] --content … --camera … --dialogue … --prompt-file 提示词.txt`；关联参考素材 `ech short shot refs <分镜ID> --assets 素材ID1,素材ID2`。
6. **生成并回传产物**（生成路线与提示词写法按 `references/generation-backends.md` 与 `references/prompt-guides.md`）：
   - 平台路径：`ech studio` 生图 / 生视频（扣组织积分；用法见 `ech-studio` skill），产物下载后回传。
   - gflow / Seedance / 本地路径：各自生成后 `ech short render upload <分镜ID> --file 产物.mp4 --source <来源> --dur 10.1 [--note …]`；开始生成前可 `ech short shot generating <分镜ID>`。
   - 分镜的 `prompt` 字段按目标模型写法落提示词文件，`ech short shot add/update --prompt-file 提示词.txt` 存档。
   - 上传成功会新增一个产物版本（v1、v2…，自动选用最新）并把分镜状态置为「待审」；改选 `ech short render select <产物ID>`。
7. **等人工审核**：分镜状态 `pending 待生成 / generating 生成中 / review 待审 / approved 已通过 / rejected 打回`。**不要自己替客户通过**；被打回时 `ech short shot list` 会显示 `打回原因`，据此重做再回传。客户动作：`ech short shot approve <分镜ID>` / `ech short shot reject <分镜ID> --reason "…"` / `ech short shot reopen <分镜ID>`。
8. **发布包**（成片、三比例封面、三平台文案与发布记录，不自动分发）：
   - `ech short publish get <集ID>` 看已填项与还缺什么；
   - `ech short publish set-final <集ID> --file 成片.mp4`、`ech short publish set-cover <集ID> vertical|landscape|square --file 封面.png`、`ech short publish set-copy <集ID> douyin|xiaohongshu|shipinhao --text 文案`；
   - `ech short publish record add <集ID> --platform douyin --url … [--at 2026-12-17] [--note "播放 1.2 万"]`。

## 规则

- **数据以接口为准**：剧、集、分镜、产物与发布包都来自 `ech short …` 返回；需要结构化加 `--json`。不要编造 ID 或状态。
- **生成解耦**：产物必须有真实文件和来源说明（`--source`）；不要伪造成生成结果。平台 studio 生成才扣积分，短片站本身不扣积分。
- **审核是流程状态**：打回必须带 `--reason`；重做后回传产物会自动回到「待审」。
- **文件用途**：短片素材 / 产物 / 成片统一 `short-file`（图片 / 视频 / 音频，≤ 200 MiB，本组织成员可传可读）。
- **网页入口**：`https://short.davincat.com/projects/<剧ID>`（剧页）与 `/projects/<剧ID>/episodes/<集序号>`（集工作台）；给人看进度、审分镜、改设定时把链接给用户。

## 安装与升级

skill 随 `@niklauslu/ech-cli` 同版本发布，文件末尾有 `skill-version:` 标记。与 `npm view @niklauslu/ech-cli version` 不一致时升级：

```bash
npx @niklauslu/ech-cli skill install --short   # 或重跑 npx skills add niklauslu/ech-skills
```

装完重启会话加载新版。

<!-- skill-version: 0.9.1 -->

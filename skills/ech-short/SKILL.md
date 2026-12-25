---
name: ech-short
description: 「容易创造 · 容易短片」（short.davincat.com，ech short CLI）的短剧 / 短片制作全流程技能：建剧、写剧级设定与剧本、拆分镜、按模型写分镜提示词（MiniMax H3 六段规范 / Seedance / Veo / omni 各有完整写法与模板）、选生成通道出片（平台 studio / gflow / Seedance / 本地）、回传产物、审核流转与发布包。用户提到「做短剧 / 短片」「建一部剧」「写分集 / 剧本」「拆分镜」「给分镜写提示词」「生成这一镜」「回传成片」「打回分镜」「发布包」「容易短片」时使用。
---

# 容易短片 · 短剧制作全流程（`ech short`）

容易短片 `short.davincat.com` 是「容易创造」的短剧制作独立站。核心概念只有一条链：

**剧 → 集 → 分镜 → 产物 → 发布包**

短片站只管存资料、素材、分镜、产物与发布包，**不调模型、不扣积分**；生成解耦——用平台创作中心（扣组织积分）、gflow、Seedance 或本地工具都行，产物统一回传并标注来源。你（Agent）驱动整条流水线，人只做两件事：**建剧给需求** 与 **审片**。

## 前置（第一次才需要）

```bash
npx @niklauslu/ech-cli skill install --short   # 装本 skill（重跑即升级）
ech auth login                                  # 客户账号，设备码授权
ech org current                                 # 确认组织（短剧挂组织，跨组织一律 404）
```

没装 CLI 时所有 `ech` 命令可用 `npx @niklauslu/ech-cli` 代替。

## 流水线（五阶段，按当前所处阶段读对应手册）

### 阶段〇 · 本地工作区
制作素材保存在本地标准目录（`bible/` + `episodes/epXX/` + `assets/` + `out/`），**不上传 R2**；只有管理数据与交付产物写平台。目录规范、上传边界与「网页看本地数据」的说明见 `references/local-workspace.md`。

### 阶段一 · 建剧与设定
`ech short project create` → 用 `ech short doc set` 补齐五类剧级资料：**background 背景 / outline 故事大纲 / characters 角色设定 / scenes 场景设定 / style 风格**。
角色设定是后面一切提示词的措辞源头，写到「每件服饰有材质纹样」的粒度。命令细节见 `references/cli-reference.md`。

### 阶段二 · 集与剧本
`ech short episode add` 建集（自动编号）→ `ech short episode script set <集ID> --file 剧本.md`（每次保存版本号 +1）。

### 阶段三 · 素材与分镜
1. 备料（先人后景、人景分离）：
   - **人物设定图（必做）**：先为每个主要角色（及不同年龄段）生成标准设定板——包含 **脸部特写 + 正/侧/背三视图 + 关键服饰/配饰/表情等其他设定**（16:9 纯暖灰底、无文字）；
   - **场景单独生成（必做）**：人物设定定稿后，对每个核心空间**单独生成无人宽景空镜图**，并严格按不同时空/叙事层的色调基调区分（如现实清冷 / 闪回复古 / 穿越温暖活力）；
   - **道具板**：核心道具合并或单独出图；全部经 `ech short asset add --path` 登记进素材库（生图规范见 `references/production-playbook.md` 与 `references/prompt-image-nb3.md`，模板 `assets/prompt-templates/image-template.txt`）。
2. 拆分镜与运镜草图：
   - 文字分镜：`ech short shot add <集ID> --title … --content 画面 --camera 运镜 --dialogue 台词 [--dur 10]`；
   - **运镜草图（推荐必做）**：正式生视频前，先输出分镜构图与**运镜草图**（黑白/单色线稿分镜板，标明人物站位、景别与推/拉/摇/移/跟运镜箭头），经人确认构图和镜头调度后再消耗积分出片，大幅降低废片率。
3. **写分镜提示词**（本 skill 的核心价值——**每个模型有自己的提示词手册**，按目标模型读对应一册）：
   - **MiniMax H3** → `references/prompt-h3.md`（六段规范 + 运镜词库 100 招 + 生产纪律 + 实战样例），模板 `assets/prompt-templates/h3-ref2va-template.txt`；
   - **Seedance（即梦）** → `references/prompt-video-seedance.md`（中文一段成稿 + 首帧控制 + 模板）；
   - **Veo（gflow）** → `references/prompt-video-veo.md`（英文一段 + 负面控制 + 对白策略）；
   - **omni（平台星流）** → `references/prompt-video-omni.md`（中文 + 原生中文配音 + 参考图顺序语义）；
   - **NB3 生图**（立绘 / 场景 / 分层 / 视差物料）→ `references/prompt-image-nb3.md`（八要素 + 三模式 + 形象锁 + 多图分工禁区），模板 `assets/prompt-templates/image-template.txt`；
   - **本地 / 其他模型**（WanGP / Pika / ComfyUI）→ `references/prompt-other.md`；
   - 存档：`ech short shot update <分镜ID> --prompt-file 提示词.txt`。
4. 挂参考素材：`ech short shot refs <分镜ID> --assets 素材ID1,素材ID2`。

### 阶段四 · 生成与回传
选生成路线（对比与各自要装什么见 `references/generation-backends.md`）：
- **平台 studio**：`ech studio`（nb3 生图 / omni 生视频 / lyria 音乐），扣组织积分，用法见 `ech-studio` skill；
- **gflow CLI**（Google Flow/Veo）或 **Seedance**（即梦）或 **本地工具**：按各自提示词写法生成；
- 统一回传：`ech short shot generating <分镜ID>` → 生成 → `ech short render upload <分镜ID> --file 产物.mp4 --source <来源> --dur <秒>`（自动成为新版本并置「待审」）。

### 阶段五 · 剪辑、审核与发布
状态机 `pending → generating → review → approved / rejected`（打回必填原因，可 reopen）。**审核是人的动作，不要替客户通过**：`ech short shot approve / reject --reason / reopen`。
全部分镜 `approved` 后进入剪辑：两条路线（HyperFrames 推荐路线 / ffmpeg 轻量管线）与响度母带硬标准见 `references/editing-guide.md`；封面规格与叙事/设定板/配乐等制作 SOP 见 `references/production-playbook.md`。
发布包（成片 + 9:16/3:4/4:3 三封面 + 抖音/小红书/视频号三平台文案，只登记不自动分发）：`ech short publish get/set-final/set-cover/set-copy/record`。

## 硬规则

- **数据以接口为准**：一切状态来自 `ech short …`（结构化加 `--json`），不编造 ID 与状态。
- **措辞同源**：角色外观、画风关键词在 角色设定 / 生图 / 分镜提示词 三处必须同一套措辞——连戏的生命线。
- **生成解耦**：产物必须有真实文件与 `--source` 来源；平台 studio 扣组织积分，短片站本身不扣。
- **审核是人的动作**：打回必带 `--reason`；被打回的分镜按原因重做再回传，自动回「待审」。
- **零中文字**：任何模型不生成中文字（血字 / 条文让模型出留白，字卡后期叠加）。
- **文件**：素材 / 产物 / 成片统一 `short-file` 用途（图片 / 视频 / 音频，≤ 200 MiB）。
- **网页**：`https://short.davincat.com/projects/<剧ID>`（剧页）、`/projects/<剧ID>/episodes/<集序号>`（集工作台）——审片与看进度给用户这个链接。

## 相关 skill

- `ech-studio`：平台生图 / 生视频 / 音乐的详细用法（阶段四的平台路线）。
- `ech-console`：客户面的接活循环与任务管理；短片需求也可以由客户下成任务。

## 安装与升级

skill 随 `@niklauslu/ech-cli` 同版本发布，文件末尾有 `skill-version:` 标记。与 `npm view @niklauslu/ech-cli version` 不一致时升级：

```bash
npx @niklauslu/ech-cli skill install --short   # 或重跑 npx skills add niklauslu/ech-skills
```

装完重启会话加载新版。

<!-- skill-version: 0.12.1 -->

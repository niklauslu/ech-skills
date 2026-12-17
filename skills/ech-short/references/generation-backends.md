# 分镜产物的生成路线（三选一，产物统一回传）

分镜卡定了「要什么」（画面 / 运镜 / 台词 / 提示词），本篇讲「用什么生成」。三条路线随便混用（同一集不同分镜可以用不同后端），产物一律 `ech short render upload <分镜ID> --file <文件> --source <来源名>` 回传，来源写清工具与模型（如 `studio-nb3`、`gflow-veo`、`seedance-pro`、`本地WanGP`）。开始生成前先 `ech short shot generating <分镜ID>`。

## 路线一：平台创作中心 studio（扣组织积分）

- **装什么**：CLI 自带 `ech studio` 命令；Agent 读 `ech-studio` skill（`npx @niklauslu/ech-cli skill install --studio`）。
- **模型**：生图 `nb3` 闪象 Pro（1K/2K/4K，参考图 ≤14）、生视频 `omni` 星流（720p/1080p，3–15 秒，带原生配音）、音乐 `lyria-pro` / `lyria-clip`。积分按模型价目从当前组织池扣。
- **用法**：`ech studio create --model omni --prompt-file 提示词.txt [--ref 素材ID...]`（参考素材用 `ech short shot refs` 挂的分镜素材 ID，经 `ech file` 直传）。任务异步，`ech studio status` 轮询，完成后下载产物再回传短片站。
- **提示词**：omni / nb3 吃自然语言 + 参考图；H3 六段规范对 omni 过重，提炼 summary + detailed_description 即可（见 `prompt-guides.md` 的「各模型适配」）。

## 路线二：gflow CLI（Google Flow / Veo）

- **装什么**：本机 `gflow` 命令（Google Agent Stack 工具链，`gflow --version` ≥ 0.117 可用）；登录态由 `gas auth` 管理。
- **用法**：`gflow` 生成视频（Veo 系模型），走 Flow credits 计费；具体子命令以 `gflow --help` 为准。产物落地后 `ech short render upload` 回传，`--source gflow-veo`。
- **提示词**：Veo 吃自然语言段落（场景 + 主体动作 + 镜头 + 音频描述），不需要 H3 的六段结构；把 detailed_description 直译成一段流畅英文通常就够，首尾帧控制用图生视频模式。

## 路线三：Seedance（即梦 / Seedance API）

- **装什么**：ZCode 环境用 `video-generation` 插件的 `generate_video`（即梦 Seedance 模型，首帧/尾帧/参考图 9 张以内、4–30 秒）；外部脚本可直接调即梦开放 API。
- **计费**：按成功生成的秒数 × 分辨率计费（720P 一档约 4.8 元 / 5 秒起），失败不扣。
- **提示词**：Seedance 吃中文自然语言（主体 + 动作 + 场景 + 镜头运动 + 风格），支持首帧图（图生视频，最稳的构图控制法）与 1–9 张参考图；H3 六段结构同样过重，用 summary 一段 + 首帧参考图效果最好。
- 产物回传 `--source seedance-<档位>`。

## 通用纪律（三条路线都适用）

1. **生成前**：分镜卡填全（画面 / 运镜 / 台词 / prompt），参考素材挂 `shot refs`；提示词写法看 `prompt-guides.md`。
2. **生成中**：`ech short shot generating <分镜ID>` 置生成中；失败重试不换分镜 ID。
3. **回传**：`ech short render upload <分镜ID> --file <文件> --source <来源> --dur <实际秒数> [--note "要点"]`——产物只存「文件 + 版本 + 来源元数据」，缺来源的回传会被客户当来路不明打回。
4. **多版本**：同一分镜可以多条路线各出一版（v1/v2…自动排），客户 `render select` 选用的那版才算数；别自己删别家版本。

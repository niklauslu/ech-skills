# 剪辑路线与推荐经验（成片 → 发布包）

分镜产物全部 `approved` 后进入剪辑：把各镜源片按剧本顺序精剪成一条成片，回传 `ech short publish set-final <集ID> --file 成片.mp4`。两条路线按工程复杂度选；无论哪条，响度与质检标准（第五节）是硬性的。

## 路线一：HyperFrames（推荐，复杂短剧 / 定制转场）

网页化剪辑引擎（`hyperframes check / snapshot / preview`），AIDuanJu 十一集实战验证：

1. **严格非重叠排布 + 0.50–0.55s 独立转场呼吸**：每处镜间切换定制贴合剧情的特效转场（碎裂 / 光束 / 雾团 / 爆闪高光多层质感），禁用平淡纯色渐隐与「几根干直细线」的简笔画感。
2. **转场必须 1:1 挂定制拟音**：离线合成 48kHz 立体声 SFX（破风、重门反锁、冰镜碎裂、银刃出鞘…），精准对齐每个转场起点 `t0`——声画张力翻倍。
3. **两道质检门 + 实时预览**：
   - `hyperframes check`：消灭字幕/卡片遮挡（`text_occluded`）与音轨时长不匹配；
   - `hyperframes snapshot`：一次性抽全部转场中点与结尾分屏的 Contact Sheet，逐格肉眼验收（重点防分屏按钮压脸 / 压眼）；
   - `hyperframes preview` 让用户逐帧指问题并热重载精修；**交付定稿前关闭后台预览进程**。
4. 配乐进剪辑工程（`<audio>` 标签），保证网页预览与导出 MP4 听感一致。

## 路线二：ffmpeg 轻量管线（简单拼接 / 快速交付）

1. 拼接用 concat demuxer（`file list` + `-c copy` 同参源片免重编码）；跨参数源片先统一转码再拼。
2. 480p 源片上 1080×1920 时加极轻锐化：`unsharp=5:5:0.45:5:5:0.0`（手机端清晰度明显提升、无白边伪影）。
3. 只调音频电平不改画面：`-c:v copy` 无损重封装，秒级完成。

## 响度母带与对白闪避（两条路线通用，硬标准）

1. **BGM 对白闪避**：BGM 先轻度动态塑形（`acompressor=threshold=-27dB:ratio=2.4:makeup=5.5dB`），在 `2.2kHz` 切 `-3.5dB` 人声避让凹槽；侧链输入**先带通滤波至 `280Hz–3600Hz` 真实人声频段**再进 `sidechaincompress=threshold=0.055:ratio=3.0`——防止源片环境底噪误触发过度压低配乐。
2. **限幅预留编码余量**：混音终端 `alimiter=level=disabled:limit=0.77`（预留 AAC 真峰值余量）。
3. **闭环校验**：`ffmpeg -af ebur128=peak=true` 分段检查无静音死区，锁定 **`I = −13.5 ± 0.5 LUFS` / `True Peak ≤ −1.2 dBFS`**——防止平台二次压限失真。

## 发布包对接

- 成片：`ech short publish set-final <集ID> --file 成片.mp4`（≤200MB；超限时出轻量化发布版 + 母带两档，母带留本地）。
- 封面三比例与文案规格见 `production-playbook.md` 第六节；封面可直接取自高光特写镜头。
- 定制配乐管线的工程级经验（多轨合成 / 混响总线 / 热身防静音）较深，目前沉淀在 AIDuanJu 生产仓 `shared/specs/short-drama-playbook.md`，需要时参考。

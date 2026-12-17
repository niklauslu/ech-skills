# Nano Banana 3（`nb3`）生图与编辑指南

底层模型：`gemini-nano-banana-3`（Google Cloud Gemini Platform GA 正式版）。
官方模型参考页：<https://docs.cloud.google.com/gemini/platform/models/gemini/nano-banana-3?hl=zh-cn>

---

## 1. 核心规格与档位选型

- **支持模式**：文生图（`text_to_image`）、图生图 / 多图编辑（`image_to_image`）
- **参考图上限与阶梯加价**：最多 **14 张**（支持 PNG / JPEG / WebP，单文件 ≤ 15 MB）；平台参考图加价规则：**1–4 张免费 / 5–9 张 +1 积分 / 10–14 张 +2 积分**（实际以 `ech studio model nb3` 为准）
- **常用比例**：`1:1`、`4:3`、`3:4`、`16:9`、`9:16`、`21:9`（官方最高支持 `1:8` 至 `8:1` 共 14 种比例，以 `ech studio model nb3` 当前开放列表为准）
- **档位与成本建议**：

| 分辨率 | 像素量级              |    参考积分 | 什么时候选这档                                               |
| ------ | --------------------- | ----------: | ------------------------------------------------------------ |
| `1K`   | 约 1024×1024（1 MP）  |  **5 积分** | 创意试稿、多版构图对比、UI 图标、贴纸、透明底素材            |
| `2K`   | 约 2048×2048（4 MP）  |  **8 积分** | **主力推荐**：公众号封面、电商主图、详情页、PPT 商业配图     |
| `4K`   | 约 4096×4096（16 MP） | **17 积分** | 线下印刷海报、高清 KV 主视觉、需要精细纹理与小号文字清晰可读 |

---

## 2. 扩展参数详解

通过 `--param key=value` 传入（多组用逗号分隔）：

### `background`（背景模式）

- `AUTO`（默认）：由模型根据画面自然决定背景。
- `OPAQUE`：强制实底不透明画面。
- `TRANSPARENT`：**原生输出带 Alpha 透明通道的 RGBA PNG**，边缘干净，无需后期抠图。非常适合 Logo、品牌吉祥物、App 图标、表情包贴纸、电商白底/透明底商品元素。

### `thinkingLevel`（思考强度）

- `minimal`：出图最快（约 10–15 秒），适合简单主体、图标、快速探索构图。
- `medium`（默认）：速度与构图精度均衡，适合大多数日常生图。
- `high`：内部推理更充分，**含中英文精确文字排版、复杂多物体空间关系、多参考图一致性融合**时强烈推荐。

---

## 3. 高频场景命令模板

### 场景 A：商业海报（带准确中文文字排版）

用双引号写死精确字样，明确字体风格、层级和留白，并开启 `thinkingLevel=high`：

```bash
ech studio create \
  --model nb3 --ratio 3:4 --resolution 2K \
  --param thinkingLevel=high \
  --prompt "现代极简平面设计海报，柔和暖米白纸纹背景，画面中央是一杯精致的手冲琥珀色咖啡俯拍，顶部居中是优雅的深棕色衬线大字\"秋日手冲季\"，下方小字\"限定单一产地 · 每日现烘\"，整体留白克制、版式高级" \
  --wait --out ./outputs
```

### 场景 B：透明底 PNG 图标 / 贴纸 / Mascot

指定 `background=TRANSPARENT`，在提示词里强调轮廓干净、无投影：

```bash
ech studio create \
  --model nb3 --ratio 1:1 --resolution 1K \
  --param background=TRANSPARENT,thinkingLevel=minimal \
  --prompt "一只可爱的极简扁平矢量风橘猫徽章图标，柔和暖橙配色，干净锐利的外轮廓，无背景阴影，独立居中，透明背景" \
  --wait --out ./outputs
```

### 场景 C：电商商品换场景（保持原图商品不变）

用 `--ref-file` 直接传本地原图，明确约束「不要改动主体外形与文字」：

```bash
ech studio create \
  --model nb3 --ratio 4:3 --resolution 2K \
  --ref-file ./bottle.png \
  --param thinkingLevel=high \
  --prompt "严格保留图 1 护肤品瓶身的外形、配色与瓶身所有文字，将其放置在清晨洒满阳光的浅色洞石台面上，旁边点缀一枝尤加利叶，浅景深商业产品摄影，自然柔和阴影" \
  --wait --out ./outputs
```

### 场景 D：多图融合（人物 + 服装 / 风格迁移）

最多可传 14 张参考图，在提示词中用「图 1」「图 2」清楚分工：

```bash
ech studio create \
  --model nb3 --ratio 3:4 --resolution 2K \
  --ref-file ./character.png,./coat.png,./street.jpg \
  --param thinkingLevel=high \
  --prompt "保持图 1 人物的五官、发型和神态一致，穿上参照图 2 的卡其色长款风衣，置身于图 3 傍晚微雨的城市街角，电影级 50mm 人像镜头，暖色街灯反光" \
  --wait --out ./outputs
```

---

## 4. 提示词与避坑清单

1. **用完整自然语言描述，别堆标签词**：写清「主体 + 动作/状态 + 场景环境 + 光线 + 镜头视角 + 材质/画风」，效果远好于“best quality, 8k, ultra detailed”。
2. **文字渲染要加引号**：需要画面里出现中英文标题或 Logo 文字时，用双引号准确写出，不要让模型自由发挥乱码。
3. **透明底场景避免写复杂环境光晕**：选 `background=TRANSPARENT` 时，提示词里避免写“地面投影、背景光斑、烟雾弥漫”，以免边缘出现半透明脏边。
4. **先 1K 试构图再 2K/4K 定稿**：复杂创意可先花 5 积分出 1K 确认构图和版式，满意后再用同一套提示词切 `2K`（8 积分）或 `4K`（17 积分）出终稿。

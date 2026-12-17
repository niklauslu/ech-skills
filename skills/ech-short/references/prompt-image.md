# 生图提示词（立绘 / 道具板 / 场景图 / 分镜草图）

生图产物是 H3 Ref2VA 的**原料**，质量决定视频连戏上限。空模板见 `assets/prompt-templates/image-template.txt`。

## 四类参考图

| 类型 | 用途 | 要点 |
| --- | --- | --- |
| 角色立绘 | Ref2VA 的人物一致性来源 | 半身 + 全身各一套；9:16；纯色 / 简化背景；服装逐件与角色设定一致 |
| 道具板 | 关键道具的一致性 | 同一道具多角度拼一张图（板式布局） |
| 场景图 | 环境锚定 | 全景 + 光源方向明确；写进 prompt 的光源词要与场景图一致 |
| 分镜草图 | 构图控制（首选第一参考图） | 每张 4–5 格的火柴人分镜，代码画或手画都行——出片构图跟它最紧 |

## 提示词模式

**模式 A · 已有形象升格**（参考已有立绘出更精版本）：锚定「同一人脸 / 发型 / 服装」+ 升格光影构图：

> Using the exact facial structure, identity, … hair … and … eyes of the young East Asian
> woman in the reference image, elevate her into an opulent, high-impact vertical
> dark-fantasy CG illustration… Dress her in …（逐件复述服装）… The lighting is theatrical:
> sapphire-blue moonlight rays slice from the left…, clashing with a radiant ruby-red neon
> rim glow from behind…

**模式 B · 全新形象**：从零完整描述（脸型 / 发型 / 瞳色 / 每件服饰材质纹样 / 姿态 / 背景 / 光源方向与颜色），一次写足——后面所有分镜与 H3 六段全部复用这段措辞。

**模式 C · 补缺料**（素材盘点后补图，如「黑袍三视图、镜中火海」）：三视图类注明「front / side / back views of the same outfit, character sheet layout」。

## 硬规则

1. **措辞同源**：生图里的服装描述 = 角色设定原文 = H3 六段的 subject_definitions。三处不一致连戏必崩。
2. **去水印**：生成的参考图入库前检查并去除水印杂质。
3. **竖屏意识**：一切按 9:16 走（发布另有 3:4 / 4:3 封面，见发布流程）。
4. **零中文字**：生图同样不让模型画中文字（标题字卡后期做）。

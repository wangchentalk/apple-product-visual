---
name: apple-product-visual
description: 用"苹果风"（apple.com 首屏 / Keynote 主视觉）生成克制、留白、影棚质感的产品宣传图。当用户要做苹果风产品海报、官网首屏图、发布会主视觉、电商产品主图、材质微距图、多配色排列图、结构拆解图或 "Shot on iPhone" 生活场景图，或提到"苹果风""Apple style""高级感产品图""产品宣传图"时使用。用户上传产品照片、要求参照苹果官网的光线与构图重做背景和留白时同样适用。
---

# Apple 风产品宣传图

苹果风不是滤镜，是取舍：**一个产品、一句话、一束光**，其余全部拿掉。AI 生图的默认倾向是把画面填满（光斑、粒子、渐变、反光），所以这个技能的核心动作是**用提示词做减法**，而不是堆形容词。

## 工作流程

1. **收齐三个信息**：产品是什么（形态、材质、颜色）、图用在哪（官网首屏 / 电商主图 / 发布会 / 社媒）、要不要带字。用途没说时按"官网首屏竖版"默认，直接开工，不要反复追问。
2. **选模板**：按用途从 `references/prompt-templates.md` 取对应模板，不要从零手写。
3. **填主体**：把方括号替换成中性产品描述，例如 `a sleek minimalist wireless speaker without any logo`。绝不写苹果产品名，也不要求出现苹果 Logo。
4. **生图**：见"工具映射"。
5. **验收**：逐字检查图上文字，检查是否有多余装饰 / 边缘发光 / 颜色过艳。不合格按"迭代"只改一个变量重生成。
6. **交付**：图片直接以图片卡片给用户，文字说明不超过 3 行（用了哪套模板、画幅、文字走 A 还是 B 路线）。

## 工具映射

- **用户没给产品图**：用文生图，宽高按画幅换算（2:3 → 1024×1536，3:2 → 1536×1024，16:9 → 1536×864，1:1 → 1024×1024，9:16 → 864×1536）。
- **用户给了产品照片**：用参考图编辑，用户照片作参考图，提示词写成"保留该产品的形状、颜色与材质，背景换成纯白 / 浅灰 #F5F5F7 / 纯黑，重新打光并留白"，并明确 `keep the product exactly as in the reference`。
- **要透明底产品图**：走文生图并开启透明背景，背景描述改为无背景。
- 一次只出一张；用户要多配色或多角度时再按模板 4 批量出。

## 苹果感的 5 个要素（写进提示词的骨架）

1. **背景只有三种**：纯白、浅灰 `#F5F5F7`、纯黑。没有场景、纹理、花哨渐变。日常类产品用浅色，Pro / 性能类用黑色。
2. **光柔但有方向**：影棚柔光，影子很淡，产品底部可有一点倒影；深色背景加一圈很细的轮廓光勾边。
3. **产品是唯一主角**：一张图一个产品（最多同款多色），占画面 40%–70%，四周大量留白。
4. **材质要拍出来**：钛金属拉丝、铝喷砂、玻璃通透，必要时只拍一个局部（一圈边框、一个镜头）。
5. **克制**：不发光、不描边、不加粒子、不加镜头光晕、颜色不过饱和。

## 提示词公式

**主体 + 摆放位置 + 背景 + 光线 + 材质 + 留白 + 风格锚点 + 画幅 + 反向约束**

三条硬规则：

- **画面描述用英文**；图上要出现的中文单独用中文引号写进 `Typography:` 段。
- **必须写不要什么**，固定尾句：
  `Avoid: no text, no logo, no watermark, no clutter, no extra objects, no neon glow, no outline stroke, no heavy drop shadow, no lens flare, no oversaturated colors, no busy background.`
- **风格锚点别只写 Apple style**，否则容易直接画一台 iPhone 带 Logo。改用语境描述：`Apple product marketing style`、`apple.com hero image aesthetic`、`Apple keynote aesthetic`、`generous negative space`、`premium materials, precise details`。

## 文字处理

- **路线 A：图内直接出字**。主标题 ≤8 字，放引号里并附 `Exact characters only`；标题近黑 `#1D1D1F`，副标题灰 `#6E6E73`；字体写 `clean modern sans-serif similar to PingFang SC`。出图后逐字核对，错字即重生成。
- **路线 B：无字底图 + 后期加字**（排版要求高时优先）。底图必须预留文字区：`Leave the top 35% of the frame completely empty.` 后期规则：一种字体两种字重，标题约副标题 2 倍大，四周留白 ≥8%，中英文之间加空格。

## 迭代

第一张不满意时**不要重写整段提示词**，只改一处：光线再柔一点、产品缩小 20% 并下移、背景换 `#F5F5F7`、去掉边缘反光。一次一个变量，才知道哪个词起作用。

用户提供参考截图时，只学光线、构图、留白，不照搬画面内容。

## 常见翻车与修法

| 症状 | 修法 |
| --- | --- |
| 画面太满、到处装饰 | Avoid 加 `no extra objects, no decorations`，正文加 `generous negative space, minimalist` |
| 产品在发光、像游戏海报 | 加 `no glow, no glowing edges, no neon`，光线改 `soft diffused lighting` |
| 直接画成 iPhone 还带 Logo | 主体换成 `a sleek minimalist device without any logo`；商用图不出现苹果 Logo 与产品名 |
| 颜色太艳、像廉价广告 | 颜色词前加 `soft / pale / muted`，Avoid 加 `no oversaturated colors` |
| 没地方放标题 | 明确写 `Leave the top 35% of the frame completely empty` |
| 真人场景塑料感 | 加 `candid, natural light, real skin texture`，Avoid 加 `no plastic skin, no heavy retouching, no HDR look` |

## 参考文件

`references/prompt-templates.md`：6 套可直接套用的完整提示词（浅色主视觉、深色 Pro、材质微距、多色排列、悬浮拆解、生活场景）+ 排版段落模板。生成前先读它。
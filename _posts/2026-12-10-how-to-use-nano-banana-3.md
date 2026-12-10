---
layout:     post
title:      nano-banana-3 正式发布了！实测六组提示词+GPT Image 2.6 同题对比+搭配干活方案，各档位额度与 API 价格一文讲清（附 Gemini Pro/Ultra 代充）
subtitle:   图层时代来了：3-6 层拆分/原生透明底/8K；直出画质 GPT 略强、编辑拆层 NB3 断层；免费用户能用每批 4 张、Pro/Ultra 每批 10 张；国内自助代充 2-5 分钟到账
date:       2026-12-10
author:     aicygg888
header-img: img/post-bg-cook.jpg
catalog: true
tags:
    - Gemini
    - NanoBanana
    - GeminiAPI
    - GeminiPro代充
---

Google DeepMind 在 12 月 8 日官宣：**nano-banana-3 正式 GA（全量可用）**，模型 ID `gemini-nano-banana-3`，同时支持 **Interactions API** 和 **generateContent** 两套调用方式。上一代 `gemini-nano-banana-2.1` 继续可用，**没有公布下线日期**，老项目不用急着迁移。

官方给这一代的定位是「迄今最精准的图像模型」，但真正有杀伤力的不是精度数字，而是它把图像模型带进了**图层时代**：一张平面图能拆成 3-6 个可复用图层、原生输出透明底 PNG、放大直上 8K、分层 SVG 里的文字可以本地直接改。设计师圈的评价是——**一个简化版的自然语言 Photoshop**。

![Nano Banana 3 官方发布主视觉：透明底球鞋拆出 Layer 1/2/3、MOTION 文字独立成层、三色音箱按 HEX 色码变体](/img/2026-12-10-how-to-use-nano-banana-3/hero.png)

这篇按顺序讲：新在哪 → 六组可直接抄的实测提示词 → 和 GPT Image 2.6 的同题对比 → 各有千秋怎么搭配干活 → API 代码和价格表 → 哪些用户能用、各档位多少额度（文末附国内不上号的 Gemini Pro/Ultra 自助代充入口）。

> 
>
> **Gemini 自助代充入口**：[https://littlemagic8.github.io/gptplus/purchase-gemini.html](https://littlemagic8.github.io/gptplus/purchase-gemini.html)（浏览器打开），客服微信：**aicygg888**（备注 **Gemini代充**）

## 一、nano-banana-3 有哪些更新

基于 Gemini 3.6 Flash 构建，六个核心新能力一张表看全：

| 能力 | 干什么 | 关键细节 |
| :--- | :--- | :--- |
| **图层拆分** | 平面图拆成 3-6 个全画布图层（背景/图形/图像/文字） | 隐藏背景层会自动补全；移动物体自动重算光照、阴影、反射 |
| **点选编辑** | 选中图中单个元素替换、调整、删除 | 支持草图、标注定位；mask 保护未标记区域不动 |
| **原生透明底** | 直接输出 RGBA 透明 PNG | 生成和编辑都保留透明通道，抠图出 cutout |
| **放大到 8K** | 原生 1K/2K 生成，直接上采样 4K/8K | 保留构图与宽高比 |
| **分层 SVG** | 输出带 live text 的可编辑 SVG + 扁平 PNG 预览 | 改文案、做本地化**不用再调模型**，阴影反射实时联动 |
| **颜色/字体控制** | HEX 色码重上色、指定字体名重排文字 | 多参考图保持风格统一，`@样式名` 复用品牌视觉 |

![官方样片墙：耳机、家居、人像、商品图全部由 nano-banana-3 生成，右侧红衣为参考图换装](/img/2026-12-10-how-to-use-nano-banana-3/feature-demo.png)

相对上一代的整体改进：多轮编辑更稳、产品和角色一致性更强（跨姿势/变体保持可识别）、光照纹理细节更丰富、指令遵循更好、文字渲染更清晰（**中文渲染改善明显**）、还支持在已有图里直接翻译文案。

另外两个工程向的能力值得关注：**密集视觉感知**（输出实例分割、单目深度、3D 法线这类像素对齐图）和 **Grounding with Google Search**（生成时联网检索真实世界信息）。

**2.1 用户不用慌**：新模型和 2.1 同价，2.1 继续可用，官方没给下线时间表。

## 二、实测

模型刚 GA 几天，Arena 榜还没收录（2.1 目前的成绩是生成 #9、编辑 #10），但官方模型页和国内外实测已经跑出不少例子。先放六组能直接抄的提示词，覆盖它最有代表性的六个场景：

**① 物理科普图（考真实世界知识，官方示例）**

> 一支黄色铅笔斜插进玻璃水杯，用摄影真实感呈现斯涅尔定律（Snell's Law）的光线折射，水面上下铅笔错位清晰可见，浅景深，影棚布光。

官方页同类示例还有：胡椒粉水面的马拉高尼效应微距、叶片气孔荧光显微图、红洋葱质壁分离显微图。这类「考物理常识」的科普配图是它的舒适区——背后接着 Google 搜索的知识，图表、信息图也在这档。

官方模型页的折射演示（下图）更能看出物理功力：文字图层藏在玻璃骑士后面，透过玻璃的折射、色散全部按真实光路呈现，不是「画个大概」：

![官方折射演示：文字透过玻璃骑士的折射与色散按真实光路渲染](/img/2026-12-10-how-to-use-nano-banana-3/demo-refraction.png)

**② 密集文字+数据的 UI（CodexDesign 对比测试原题）**

> 为一家咖啡烘焙坊生成一个真实感的网页后台界面：左侧导航栏，四张指标卡片，分别为 "Active subscriptions 1,284"、"Bags shipped 642"、"Churn 2.1%"、"Revenue $38.4k"，附每周发货柱状图，柱上标注数值 410、455、480、520、498、560、601、642，温暖配色、层级清晰、16:9。

验收三要点：数字全对、柱高和数值对得上、最小字号清晰。实测结论：**柱状图数值它比 GPT 2.6 标得准，但 1K 档小字发虚，干这种活直接 2K 起步**。

UI 生成有官方实例佐证：下面这张创作者演示里的「捏人」界面，左侧流程卡、右侧皮肤/发型/服装选择面板、底部按钮，全部由模型直接渲染，最小字号的选项文字也清晰锐利：

![官方创作者演示：模型直接渲染的完整交互式 UI](/img/2026-12-10-how-to-use-nano-banana-3/demo-ui.png)

图内文字渲染是同一能力的另一面。官方演示里这张导视墙，大号数字「01」、三行小字路标（HALL 01 / MARKET & FORUM / DOWN TO MARKET HALL）一笔都没错——这在上一代是想都不敢想的：

![官方演示：图内大字与多行小字文字渲染全对](/img/2026-12-10-how-to-use-nano-banana-3/demo-signage.jpg)

**③ 图层玩法（招牌能力，创作者演示同款）**

> 生成一个迷你爪娃娃机风格的捏人界面：一个 Q 版小人，头发、上衣、裤子、配饰各自独立分层，每层可在透明背景上单独移动和替换，背景是街机厅。

官方页收录的同类玩法还有「分层数字博物馆」（铅笔草图拆成可探索图层）和「115 种果蔬转盘」（同一风格批量生成再拼转盘）。图层是 nano-banana-3 的招牌——生成完可以直接补一句「把头发单独导出一张透明 PNG」。

官方创作者演示的「Mini-Me 捏人」（下图）就是提示词所指的那种爪娃娃机界面——Q 版小人逐项捏脸换装，衣服、头发、鞋分开处理，替换任何一层都不碰其他部位：

![官方创作者演示：爪娃娃机风格的 Mini-Me 捏人界面](/img/2026-12-10-how-to-use-nano-banana-3/demo-clawmachine.png)

**④ 品牌物料改版（考 HEX 色和字体控制）**

> 参考图中的海报版式，把主色改为 #FF6B35，标题字体改为 Montserrat Bold，正文文案替换为「冬季新品上市」，其余构图、光影、装饰元素全部保留。

改色、换字体、换文案一步到位且不动版式。官方页还有一个更极客的玩法：从单个细节构建整套字母表（Found Type），还能整体重新上色。

**⑤ 超大图交付**

> （生成或上传图后）将这张图放大到 8K，保持构图和宽高比不变，锐化细节。

实测 8K 单张约 1,650 万像素，GPT Image 2.6 最大的图只有约 830 万——喷绘、展板、印刷背景这类场景，只有 nano-banana-3 能直接交付。

**⑥ 透明底图标**

见第五节代码示例——提示词里 `zero white outline, zero outer glow, zero drop shadow` 这三连负向约束是干净边缘的关键。

## 三、对比 GPT Image 2.6：同题对决看看谁更好

11 月 4 日发的 [ChatGPT Images 2.6](https://littlemagic8.github.io/2026/11/06/how-about-gpt-image-2-6/) 正好是最直接的对照组。把国内外几轮实测的结论汇总（CellCog 12 项横评、卡兹克四组同题对决、OSCHINA/爱范儿上手）：

**直出画质：GPT 2.6 赢。** 卡兹克用四组同提示词对决（香港夜拍、蓝橙时装大片、动画滑板少年、VERTIGO 海报），GPT 全部更好——张力和氛围都占优；OSCHINA 的评价更直接：NB3「画面偏脏、材质有塑料感、构图不够讲究」。单看「一句提示词出一张图」，nano-banana-3 追不上 2.6。

**编辑精度：nano-banana-3 赢面大。** CellCog 12 项测试 NB3 拿下 5 项、GPT 拿 2 项、5 项平；最有说服力的是「只改一处」测试——NB3 画面变动像素仅 **0.8%**，GPT 是 **2.7%**，「指哪改哪不伤别的」断层领先。

官方也放了编辑能力的 Elo 横评（对照Nano Banana 2.1 和 GPT-Image-2.5 Sunburst，注意对照组是 2.5 不是 2.6，参考即可）：

![官方编辑能力 Elo 横评：Nano Banana 3 在角色一致性、遮罩编辑、图层拆分、产品一致性四项领先](/img/2026-12-10-how-to-use-nano-banana-3/eval.png)

| 评测项 | Nano Banana 3 | Nano Banana 2.1 | GPT-Image-2.5 Sunburst |
| :--- | :--- | :--- | :--- |
| 角色一致性 | **1053** | 960 | 1016 |
| 遮罩/涂鸦编辑 | **1072** | 972 | 1065 |
| 图层拆分 | **1109** | 未参测 | 997 |
| 产品一致性 | **1053** | 979 | 1003 |
| 风格化 | 1040 | **1098** | 970 |

有意思的是最后一行：**风格化这一项 2.1 反而是最高的**——NB3 并没有全面碾压自家上一代，纯风格化出图的需求继续用 2.1 也完全合理。综合下来，官方 Precise Edit Score：NB3 0.824 > GPT-Image-2.5 Sunburst 0.794 > 2.1 0.701。

**独占能力互有攻防：**

| 能力 | nano-banana-3 | GPT Image 2.6 |
| :--- | :--- | :--- |
| 图层拆分导出 | ✅ 3-6 层独立 PNG | ❌ |
| 8K 超大图 | ✅ 约 1,650 万像素 | ❌ 最高约 830 万 |
| GIF 循环动图 | ❌ | ✅ 一句话生成 |
| 平面排版（菜单/价目表） | 价格条容易排歪 | ✅ 对齐工整 |
| 纯白底商品图 | 偏浅灰 | ✅ 纯白标准 |
| 圈画/点选改图 | ✅ 点选、涂画、拖拽 | ✅ markup 标注层 |

**速度与成本：**

| 维度 | nano-banana-3 | GPT Image 2.6 |
| :--- | :--- | :--- |
| 出图速度（实测中位数） | 14.3 秒 | Flare 10.7 秒（低质量档最快约 6 秒） |
| 图像输出 | $30/百万 token | $30/百万 token |
| 文本输入 | $1.50/百万 | $5/百万 |
| 图像输入（参考图） | $1.50/百万 | $8/百万 |
| 400 万像素新图实测 | 约 $0.057/张 | Flare 高质量约 $0.079/张 |

> ps：CellCog 那组实测里 GPT 的 Sunburst 慢得离谱（三张 64 秒，NB3 同任务 31 秒）——要快用 Flare，要细节也别开 Sunburst 硬等。参考图传得多的场景，NB3 的输入价格优势会越滚越大。

一句话总结：**「画」GPT 2.6 仍然略强，「改」和「拆」nano-banana-3 断层领先。**

## 四、各有千秋，那就搭配干活：三个实战方案

两边最强的能力几乎不重叠，搭起来正好一条完整产线：

**方案一：营销主 KV（质感优先）**

1. 先用 GPT Image 2.6（ChatGPT 里直接出）生成主视觉底图——要的就是它的光感和构图张力；
2. 底图丢进 Gemini，用 nano-banana-3 拆图层：背景/主体/文案分层，HEX 精确改品牌色、换标题文案，反复迭代不伤画面；
3. 定稿后 8K 放大，直接交付印刷。

一张底图钱加几次图层编辑钱，拿到的是**带分层源文件**的成品，下次改版只动对应图层。

**方案二：电商 SKU 批量（成本优先）**

1. 商品白底图用 GPT 出——纯白背景是它的强项，参数标准化好批量复用；
2. 白底图转 nano-banana-3：抠成透明 PNG + 图层叠促销角标、价格标签，一套模板全 SKU 复用；
3. 上量走 nano-banana-3 的 Batch API，单价直接半价（1K 张 $0.0168 起）。

**方案三：多语言物料（本地化优先）**

1. 用 nano-banana-3 出分层 SVG（API / Flow 端）；
2. 文案组直接在 SVG 里改 `<text>` 节点，十几个语言版本**不调模型、不花钱、版式零漂移**；
3. 需要动效的物料（banner 动图、表情包）单独丢给 GPT 2.6 做 GIF——GIF 是它的独占牌。

分工口诀：**底图质感找 GPT，图层编辑、透明素材、超大图、多语言找 nano-banana-3，动图找 GPT。**

## 五、透明底 PNG：两套 API 的写法

**Interactions API（v1beta），生成透明底游戏图标：**

```python
from google import genai
import base64

client = genai.Client(http_options={"api_version": "v1beta"})

interaction = client.interactions.create(
    model="gemini-nano-banana-3",
    input="A brass steampunk compass game icon with crisp silhouette edges, zero white outline, zero outer glow, and zero drop shadow.",
    response_format={
        "type": "image",
        "background": "transparent",
        "mime_type": "image/png",
        "aspect_ratio": "1:1",
        "image_size": "2K",
    },
)

with open("compass_icon.png", "wb") as f:
    f.write(base64.b64decode(interaction.output_image.data))
```

`response_format.background` 三个值：`"auto"`（模型自己定）/ `"opaque"`（不透明）/ `"transparent"`（透明）。

**generateContent 的对应写法**：参数挪进 `imageConfig`，值用大写枚举：

```python
response = client.models.generate_content(
    model="gemini-nano-banana-3",
    contents="A brass steampunk compass game icon, crisp silhouette edges",
    config={
        "response_modalities": ["IMAGE"],
        "image_config": {
            "background": "TRANSPARENT",
            "image_size": "2K",
            "aspect_ratio": "1:1",
        },
    },
)
```

> ps：提示词里写清 `zero white outline / zero outer glow / zero drop shadow` 这种「负向约束」，透明图标边缘才干净，这是实测下来最影响成品质量的细节。

## 六、放大、图层、遮罩：参数对照表

两套 API 的功能一一对应，就是参数名和枚举大小写不一样：

| 功能 | Interactions API | generateContent |
| :--- | :--- | :--- |
| 透明背景 | `response_format.background`（`"auto"/"opaque"/"transparent"`） | `imageConfig.background`（大写枚举） |
| 放大任务 | `generation_config.image_config.task: "upscale"` | `imageConfig.task: "UPSCALE"` |
| 分层 SVG | `task: "svg_layering"` | `task: "SVG_LAYERING"` |
| 硬遮罩编辑 | `reference_type: "base_image"` / `"mask"` | `image_metadata.reference_type: "BASE_IMAGE"` / `"MASK"` |

**放大到 8K**（Interactions）：

```python
interaction = client.interactions.create(
    model="gemini-nano-banana-3",
    input="Upscale this image to 8K",
    generation_config={
        "image_config": {"task": "upscale", "image_size": "8K"}
    },
)
```

**分层 SVG**：把 `task` 换成 `"svg_layering"`，返回一个自包含的 `image/svg+xml`（里面带可编辑的 `<text>` 和 `<g>` 节点）外加一张扁平 PNG 预览。拿回设计工具里直接改字、改分组，**不用再花一次调用费**——本地化多语言物料时这个省得非常明显。

其他工程参数：Thinking 支持 `minimal` / `medium`（默认）/ `high`；输入上限 131,072 token；不支持函数调用、结构化输出、Live API 这些（本来也不是它的活）。

## 七、价格：和 2.1 持平，无免费层

**没有免费层**，付费层计费。单张图像价格全表：

| 分辨率 | 标准（每张） | Batch 半价（每张） | 图像 token 换算 |
| :--- | :--- | :--- | :--- |
| 1K | $0.0336 | $0.0168 | 1,120 |
| 2K | $0.0504 | $0.0252 | 1,680 |
| 4K | $0.113 | $0.0567 | 3,780 |
| 8K | $0.3402 | $0.1701 | 11,340 |

token 计费口径：输入 **$1.50/百万**，文本与思考输出 **$7.50/百万**，图像输出 **$30.00/百万**。批量跑图（Batch API）直接半价，跑商品目录这种上千张的任务优先走 Batch。

两个额外计费点：

- **Grounding 联网检索**：每月共享 5,000 次免费，之后 $14/千次，单日上限 1,500 次，检索到的上下文不计输入 token；
- 所有产出自动嵌 **SynthID 隐形水印 + C2PA 内容凭证**，商用合规场景这是加分项。

对比一下：nano-banana-3 和 2.1 的 1K 单价完全一样（$0.034/张），等于**图层、透明底、8K 这些新能力是白送的**，这也是这代口碑最稳的一点——加量不加价。

## 八、谁能用、各档位多少额度

**入口清单**（官方模型页列的）：Gemini 应用（app/网页端，图像 Tab 这次大改版）、Google AI Studio、Google Flow、搜索 AI 模式、Google Pics、NotebookLM、Antigravity。**分层 SVG 目前只在 API 和 Flow 里有**。

**各订阅档位的可用性和额度**（Gemini 应用端）：

| 档位 | 能否使用 | 每批张数 | 说明 |
| :--- | :--- | :--- | :--- |
| 免费（Free） | ✅ 能用 | **4 张/批** | 有每日生成次数限制，额度每天重置，刷超了要等 24 小时 |
| Google AI Pro | ✅ | **10 张/批** | 每日额度更宽裕，高分辨率随便选 |
| Ultra 5x / 20x | ✅ | **10 张/批** | 额度最宽裕，重度出图选这档 |
| Gemini API | 付费层才能调 | — | **无免费层**，按张计费（价格表见上一节） |

几个细节要注意：

- **8K 单次只能出 1 张**——4 张/10 张的批量在 8K 档不适用，模型卡里写明了的；
- 参考图最多传 **10 张**，多图保持风格统一是这代的强项；
- app 端是**逐步推送**，刷不到先更新 App 等几天；
- 免费档额度随时可能变动——Google 有需求激增就收紧免费档的前科（上一代 Nano Banana Pro 免费额度从每天 20 张一路收到 2 张），**想稳定干活，付费档才踏实**：日常出图 Pro 够用，天天批量跑的再上 Ultra。

没国际卡付款的，走我们的自助代充：支付宝/微信人民币付款，自己拿充值码、自己登录取 token、贴进充值页激活，**2-5 分钟到账，全程不上号、不交密码**。

> **Gemini 自助代充入口**：[https://littlemagic8.github.io/gptplus/purchase-gemini.html](https://littlemagic8.github.io/gptplus/purchase-gemini.html)（浏览器打开）
>
> 客服微信：**aicygg888**（备注 **Gemini代充**）

下单 → 取 token → 激活 → 到账确认的完整图文流程，之前写过一步步的教程：[Gemini Pro / Ultra 国内升级教程](https://littlemagic8.github.io/2026/11/30/how-sub-gemini/)。

## 九、不想折腾支付？Gemini Pro/Ultra 代充

配置和提示词都是自己的事，账号可以是我们的事。没国际卡、不想折腾的，走我们的 Gemini Pro/Ultra 代充：

- **支付宝/微信人民币付款**，无需境外信用卡，一般 **2-5 分钟到账**；
- **不用交账号密码**，自助下单拿充值码，自己登录取 token 自己激活；
- Pro 日常够用，重度出图上 Ultra 5x / 20x，充值失败原路退款。

## 总结

- **nano-banana-3 正式 GA**（12 月 8 日），模型 ID `gemini-nano-banana-3`，Interactions API 和 generateContent 双支持；2.1 继续可用、同价、无下线日期；
- 核心新能力：**3-6 层图层拆分、点选编辑（自动重算光影）、原生透明底 PNG、放大到 8K、带 live text 的分层 SVG、HEX 重上色/指定字体**；
- 对比 GPT Image 2.6 的结论：**「画」GPT 2.6 略强（直出质感、排版、纯白底、GIF），「改」和「拆」nano-banana-3 断层（局部修改变动像素 0.8% vs 2.7%、图层拆分独占、8K 独占）**；
- 搭配干活口诀：**底图质感找 GPT，图层编辑、透明素材、超大图、多语言找 nano-banana-3，动图找 GPT**；
- 价格：1K $0.0336/张、2K $0.0504、4K $0.113、8K $0.3402，Batch 半价，**API 无免费层**，与 2.1 持平属于加量不加价；
- 档位额度：**免费用户能用（4 张/批+每日上限），Pro/Ultra 每批 10 张**，8K 单次只能 1 张，参考图最多 10 张；
- 没国际卡走自助代充，2-5 分钟到账不交密码。

## 参考资料

- Google Cloud 官方公告：[Announcing Nano Banana 3](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3)
- DeepMind 官方模型页：[Nano Banana 3](https://deepmind.google/models/nano-banana/nano-banana-3)
- 官方模型文档：[Gemini Nano Banana 3 | Gemini API](https://aistudio.google.com/docs/models/gemini-nano-banana-3)
- 官方开发者指南：[Devs guide to Nano Banana 3](https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3)
- 企业版模型规格：[Gemini Nano Banana 3 | Gemini Platform](https://docs.cloud.google.com/gemini/platform/models/gemini/nano-banana-3)
- 第三方实测：[CodexDesign：Nano Banana 3 vs GPT Image 2.6 对比](https://codexdesign.io/zh/guides/nano-banana-3-vs-gpt-image-2-6)、[OSCHINA 上手实测](https://www.oschina.net/news/504153)、[AIBase：进入图层时代](https://www.aibase.com/news/32800)、[BenchLM 规格与价格](https://benchlm.ai/models/gemini-nano-banana-3)
- 本站相关：[GPT-image-2.6 测评](https://littlemagic8.github.io/2026/11/06/how-about-gpt-image-2-6/)、[GPT-image-2.5 测评](https://littlemagic8.github.io/2026/09/09/how-about-gpt-image-2-5/)、[Gemini Pro / Ultra 国内升级教程](https://littlemagic8.github.io/2026/11/30/how-sub-gemini/)

## 联系我们

充值过程中遇到任何问题，或有其他业务需求，请联系我们。

请保存网址 [https://littlemagic8.github.io/gptplus/](https://littlemagic8.github.io/gptplus/) ，并加上联系方式，防止失联。

防失联客服微信：

```
aicygg888
```

添加好友请备注：**Gemini代充**（加的人多，微信防频繁，请扫码）

## 小提示：想用更多 AI 产品，可以联系 V: aicygg888

> **如果不想开通信用卡，可参考：无需开通信用卡完成 ChatGPT 订阅教程。**
>
> ChatGPTplus 独享账号升级充值自助平台：[https://littlemagic8.github.io/gptplus/](https://littlemagic8.github.io/gptplus/)（网站下方有购买卡密和使用教程）
>
> Gemini Pro/Ultra 自助代充直达：[https://littlemagic8.github.io/gptplus/purchase-gemini.html](https://littlemagic8.github.io/gptplus/purchase-gemini.html)（支付宝/微信付款，几分钟到账，无需账密）
>
> **Claude Pro 代充直达**：[https://littlemagic8.github.io/gptplus/purchase-claude.html](https://littlemagic8.github.io/gptplus/purchase-claude.html)（支付宝/微信付款，2～10 分钟到账，支持 KYC 验证）
>
> GPT 代充直达：[https://littlemagic8.github.io/gptplus/purchase-gpt.html](https://littlemagic8.github.io/gptplus/purchase-gpt.html)（支付宝/微信付款，几分钟到账，无需账密）
>
> 开通自己的 ChatGPT Plus、Claude Pro 个人独享账号，可参考：[使用支付方式订阅开通 ChatGPT Plus、Claude Pro 教程](https://littlemagic8.github.io/2024/09/04/update-ChatGPT-Plus/)
>
> **国内使用 ChatGPT / Claude 镜像账号，有两种方式：**

**方式一：官网镜像（官网共享账号，国内网络可访问）按教程自行购买**

遇到问题联系微信：aicygg888

登录地址：https://chatshare.biz/ （复制到浏览器打开，用购买成功后的账号密码登录）
购买地址：https://littlemagic8.github.io/buychat/

- [ChatGPT Plus 独享账号教程](https://littlemagic8.github.io/2025/07/17/chatgptplus-auto-system/)
- [Claude Pro 订阅指南](https://littlemagic8.github.io/2026/08/16/how-to-sub-claudepro/)
- [镜像账号使用说明](https://littlemagic8.github.io/2025/07/17/chatgptplus-chatshare/)

**方式二：不想自己注册，添加微信购买**

微信：**aicygg888**（备注：镜像账号）

欢迎加微信：

![微信客服](/img/2026-08-02-x-premium-plus/wechat-qr.png)

公众号也可以哦：

![公众号](/img/v2-4e622b64238b20948a02e0c988ca5704_720w.png)

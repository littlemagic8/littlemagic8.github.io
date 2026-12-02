---
layout:     post
title:      Antigravity 科研插件实测：一句话提数据、查引文，官方跑了 1036 篇论文（附Gemini Pro/Ultra代充入口）
subtitle:   DeepMind Scientific Literature Plugin 三大技能+官方基准数据+安装教程；科研人员免费申请最高档权限；额度不够上 Gemini Pro/Ultra，国内自助代充 2-5 分钟到账
date:       2026-12-02
author:     aicygg888
header-img: img/post-bg-cook.jpg
catalog: true
tags:
    - Antigravity
    - Gemini
    - GoogleAI
    - GeminiPro代充
---

DeepMind 在 12 月 1 日官宣了一个对科研党相当有杀伤力的更新：**Antigravity 上线 Scientific Literature Plugin（科研文献插件）**。

一句话说清楚它干嘛的：把「下论文、读 PDF、提数据、核引用」这条科研里最磨人的流水线，整段交给 Agent 跑。你给个任务描述，它自己拆解、检索、提取、核对，最后给你一张能直接用的数据表。

官方不是光说不练，白皮书里放了 **1,036 篇论文、12 个基准**的实测：Gemini 4 Carbon 模型提取 F1 到 0.65，平均一篇论文成本约 1 美元；引文核查精准率 90.2%。另外科研人员还有 **1 万个免费最高档名额**可以申请。

这篇文章按顺序讲：插件三大技能 → 官方实测数据到底什么水平 → 一个真实案例 → 怎么安装 → 免费名额怎么申请 → 额度不够用了怎么办（文末附国内不上号的 Gemini Pro/Ultra 自助代充入口）。

![DeepMind：Antigravity 科研文献插件](/img/2026-12-02-antigravity-science-plugin/hero.webp)

> 赶时间的先记两个入口：
>
> **免费名额申请**：[https://antigravity.google/use-cases/science](https://antigravity.google/use-cases/science)
>
> **Gemini 自助代充入口**：[https://littlemagic8.github.io/gptplus/purchase-gemini.html](https://littlemagic8.github.io/gptplus/purchase-gemini.html)（浏览器打开），客服微信：**aicygg888**

## 一、三大技能：提数据、查引文、找论文

装上插件后，Antigravity 的 Agent 会多出三个技能，各管一段：

| 技能 | 干什么 | 关键能力 |
| :--- | :--- | :--- |
| **Dataset Curator** | 批量提取文献数据 | 跨 PDF 正文、图表、补充材料抓字段；每个数据点回链原文位置（带定位框）；导出 CSV / Excel |
| **Citation Checker** | 逐条核查参考文献 | 先查引文存不存在（CrossRef / OpenAlex / 网络检索），再查论点是否真被这篇文献支撑 |
| **Paper Finder** | 自动找全文 | 按 DOI / PMID / PMCID / arXiv 编号脚本化检索开放获取库，走 polite-pool，不给出版方添堵 |

最实用的是**溯源能力**。Dataset Curator 提出来的每个数据点都能点回原文——具体到 PDF 里的某个表格某个格子，还带可视化定位框。人工复核不用再一篇篇翻 PDF 对数字，点一下就跳到出处。

提取完的结果会生成一个 **Curated Dataset Viewer** 交互页面，表格里哪个字段有疑问，直接在页面上看它对应的原文位置；Citation Checker 也一样，核查结果在 **Citation Check Viewer** 里逐条列出：引文存不存在、论点有没有被支撑、证据是哪句原文。

![Agent 任务效果：提取结果带原文溯源和可视化](/img/2026-12-02-antigravity-science-plugin/visualizations-artifacts.png)

官方博文里还附了一个**林业碳汇**文献的完整示例 prompt：让 Agent 从一批 PDF 里提取树种、林龄、碳储量、测量方法这类字段，交叉核对图表和补充材料，最后导出成表格。想抄作业的直接去博文里复制就行，链接在文末参考资料。

![官方示例 prompt](/img/2026-12-02-antigravity-science-plugin/prompt-light.svg)

## 二、官方实测：到底准不准，多少钱

先说结论：**模型选对，提取准确率能到 0.65 F1，成本压到一篇几毛钱美元。**

提取能力这块，官方跑了 12 个基准、共 1,036 篇论文的横向对比：

![官方基准：各模型数据提取 F1 对比](/img/2026-12-02-antigravity-science-plugin/f1-chart.svg)

- **Gemini 4 Carbon**：F1 0.65，平均成本约 **$1.05/篇**——准确率天花板；
- **Gemini 4 Neon**：F1 0.63，平均成本约 **$0.38/篇**——和 Carbon 差距很小，价格不到一半，批量跑数据的性价比之选；
- 榜尾的 Gemini 3.5 Flash 只有 0.12，老模型干这活确实不行。

![官方基准：批量提取成本对比](/img/2026-12-02-antigravity-science-plugin/cost-chart.svg)

> ps：上面的成本按 **12 月 1 日公开 API 标价**计算（含提示缓存和思考 token），**不含** Antigravity、Claude Code、Codex 这些 harness 的费用。换句话说，你在 Antigravity 会员额度里跑，消耗的就是订阅额度本身，不按这个单价另外扣钱。

引文核查这块单独测过：测试集是 17 篇论文（8 篇经 GPTZero 标记、9 篇 ICLR 2026 论文做对照）、共 969 条参考文献，用 Gemini 4 Argon 跑 Citation Checker：

| 指标 | 成绩 |
| :--- | :--- |
| 引文核查精准率 | **90.2%** ±0.7% |
| 引文核查召回率 | 70.1% ±1.8% |
| 论点识别精准率 / 召回率 | 74.1% / 90.8% |
| 确认论点正确标记「有原文支撑」 | 89.1% |
| 逐条核验精准率 / 召回率 / 准确率 | 95.1% / 76.2% / 86.0% |

说人话：**它报出来的问题引用，九成是真有问题**，可以放心按它的清单去人工复核；但也有一小部分问题引用它没抓到（召回 70% 出头），重要场景别完全甩手，最后过一遍人眼。

## 三、真实案例：一条指令，从 706 篇论文筛到 31 个候选基因

光看跑分不够，白皮书里还有个从头跑到尾的实例——非洲 Bambara groundnut（班巴拉花生）的「煮豆时间」基因挖掘。

**背景**：这种豆营养接近全价、耐旱耐贫瘠，但有个致命短板——种子要煮 3-4 个小时。想靠育种把煮豆时间打下来，得先找到控制这个性状的基因。麻烦的是，相关研究散落在豇豆、普通豆这些近缘物种的论文里：性状术语不统一（煮豆时间/吸水率/种皮通透性……），基因坐标拆在密集表格、补充材料和正文叙述各处，人工整理就是苦役。

**先看和人类专家的对决**。斯里兰卡 SUSL 大学 4 位农业专家，2 人一组独立整理 6 篇交叉物种论文做「标准答案」，前后花了 **382 小时**——平均一篇 60 多个小时。Agent 跑同样的活：

| 对比 | 召回率 | 精准率 |
| :--- | :--- | :--- |
| Agent vs 专家标准答案 | **0.80–0.91** | 0.66–0.78 |
| 两位人类专家互相之间 | 0.66 | 0.66 |

说人话：**Agent 找得比两位人类专家互相核对还全**。白皮书里有个扎眼细节：一篇绿豆综述的候选基因表共 25 行，Agent 全部提出来了，人工那遍只抓到 10 行——不是专家不认真，是这活太熬人。Agent 的「错误」也查过：不是瞎编，而是倾向多收（把作者排查过但没下结论的位置基因也列了进来），人工过一遍筛掉就行。

**再看完整流水线**。整个项目在 Antigravity 里就是一条 `/goal` 指令：「Execute an end-to-end literature discovery, genetic association curation, and comparative genomics workflow for legume cookability」。Agent 自己跑下来：

1. 数据库检索圈定 **245 篇**论文（含全文扫描共 706 篇）→ 自动筛出 **8 篇**带全文数据表的开放获取研究；
2. 提出 **299 个基因、902 条**基因-性状关联记录，每条都带原文溯源；
3. 按高置信标准筛出 **33 个**候选基因；
4. 对照 Bambara 基因组做共线性比对，锁定 **31 个**同源基因、**37 处**共线性/QTL 热点——直接可以送 CRISPR 实验验证。

原来「几周的苦读」，变成了「跑一遍任务 + 人工复核」。白皮书自己的评价也直白：这种文献优先、数据驱动的假设生成，严格优于直接让大模型开脑洞的路数。

## 四、怎么装：三步搞定

**第 1 步：下载 Antigravity**

官方下载地址：https://antigravity.google/download （Windows / macOS / Linux 都有）

**第 2 步：装插件**

打开应用，进 **Customizations Marketplace**，在 **Science Shelf** 里找到 **Scientific Literature Plugin**，一键安装。

![在 Customizations Marketplace 安装科研插件](/img/2026-12-02-antigravity-science-plugin/agent-customizations.png)

**第 3 步：登录**

个人账号直接用 Google 账号登录；企业用户在应用里选 **「Use Business Account」**，用 Google Cloud 凭据登录，数据走企业自己的云环境。

> ps：登录时被要求扫码/短信验证，或者直接 403 拒绝访问的，是风控问题不是插件问题，之前写过完整排查：[Google Antigravity 登录风控怎么办](https://littlemagic8.github.io/2026/11/15/how-to-solve-antigravity-login/)。

## 五、科研人员注意：1 万个免费名额

用例页挂了一个 **Apply for free access** 计划：**前 10,000 名通过审核的科研人员，免费拿到最高档权限 + Gemini 4 Argon 模型**。

申请入口：https://antigravity.google/use-cases/science

除了插件和模型，这个计划还附带一大波科研数据源直连：30 多个生命科学数据库（AlphaGenome Atlas、UniProt、PubChem、ChEMBL 等），AlphaGenome、AlphaFold DB 这些 DeepMind 自家模型也能在对话里直接查，出 Sashimi 图、PyMOL 三维结构渲染。

![直连 DeepMind 模型和科研数据库](/img/2026-12-02-antigravity-science-plugin/gdm-models.png)

符合条件的赶紧去申请，免费的最高档，申到就是赚到。

## 六、额度不够用？升级 Gemini Pro / Ultra

**插件没有单独的额度池**，装了也不额外收费，消耗的就是 Antigravity 统一的 agent 模型额度，按 agent 实际干活的量扣。官方那 $1.05/篇 是按 API 牌价折算给你看量级的，在订阅额度里跑不会按这个单价另外收钱。

得提前打个预防针：插件跑批量任务**很消耗额度**。Antigravity 的额度是「5 小时额度 + 周额度」双层限制，一次跑几十上百篇文献，额度很快见底；免费档更是只有 Hydrogen 一个模型，插件的 Carbon / Neon / Argon 压根用不了。

想正经拿它干活的，升级**正式付费的 Gemini Pro** 起步——Pro 就能在 Antigravity 里用 Carbon 和 Claude Opus 5.5，重度使用再上 Ultra 5x / 20x。

没法支付可以找走我们：支付宝/微信人民币付款，自己拿充值码、自己登录取 token，贴进充值页激活，**2-5 分钟到账，全程不上号、不交密码**。

> **Gemini 自助代充入口**：[https://littlemagic8.github.io/gptplus/purchase-gemini.html](https://littlemagic8.github.io/gptplus/purchase-gemini.html) （浏览器打开）
>
> 客服微信：**aicygg888**（备注 **Gemini代充**）

详细流程（下单 → 取 token → 激活 → 到账确认 → 高频问答）之前写过一步步的图文教程：[Gemini Pro / Ultra 国内升级教程｜Antigravity 反重力安装、使用及代充指南](https://littlemagic8.github.io/2026/11/30/how-sub-gemini/)。

## 总结

- **Scientific Literature Plugin** 让 Antigravity 多了三个科研技能：Dataset Curator 提数据（带原文溯源框）、Citation Checker 查引文（存在性+论点支撑双重校验）、Paper Finder 找全文；
- 官方实测 1,036 篇论文：Carbon F1 0.65 约 $1.05/篇，Neon F1 0.63 约 $0.38/篇；引文核查精准率 90.2%；
- 真实案例：一条 `/goal` 指令从 706 篇文献筛到 31 个候选基因，提取召回率超过两位人类专家互相核对的水平；
- 安装三步：下载 Antigravity → Customizations Marketplace 的 Science Shelf 装插件 → Google 账号或企业 Cloud 凭据登录；
- 科研人员可以申请 **1 万个免费最高档名额**（最高档权限 + Gemini 4 Argon）；
- 额度不够就上正式付费的 Pro / Ultra，国内没国际卡的走自助代充，2-5 分钟到账，不交账号密码。

## 参考资料

- DeepMind 官方博文：[Scientific data curation, citation verification with Google Antigravity](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)
- 技术白皮书（PDF）：[Accurate scientific dataset curation with Gemini](https://storage.googleapis.com/deepmind-media/papers/google_deepmind_science_accurate_scientific_dataset_curation_with_gemini.pdf)
- 官方用例页（免费名额申请）：https://antigravity.google/use-cases/science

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

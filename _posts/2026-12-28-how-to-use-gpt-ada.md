---
layout:     post
title:      GPT-Ada怎么样？6组官方实测数据带你看懂实力并教你3个官方渠道怎么申请（附ChatGPT Plus代充入口）
subtitle:   OpenAI Voyager 计划首个模型：RISC-V 芯片吞吐 5 倍于 GPT-6.3 Astra、2 天写完 38 万行代码；目前邀请制不公开售卖，订阅用户先把手里的 GPT-6.3 Astra 用满，想开通会员的走自助代充
date:       2026-12-28
author:     aiccps888
header-img: img/post-bg-cook.jpg
catalog: true
tags:
    - GPT-Ada
    - OpenAI
    - GPT6
    - GPT代充
---

12 月 21 日 OpenAI 一次放了两条大新闻：新的旗舰模型 **GPT-Ada**，和专门给它开门的 **Voyager 计划**——OpenAI 给企业和研究者提前接触能力跃迁级模型的通道，第一批合作者里就有 AMD、Epic Games、Shopify。跟以往发模型不一样的地方在于：**ChatGPT 网页版和 App 里没有新模型可选**，GPT-Ada 走邀请制，个人订阅暂时碰不到。

![OpenAI Voyager 计划官方主视觉，青绿色几何网格搭配 OpenAI Voyager 字样](/img/2026-12-28-how-to-use-gpt-ada/voyager-hero.jpg)

模型名字致敬人类历史上第一位程序员 **Ada Lovelace**。官方公告连参数和架构都没公开，直接甩出来的是一份实测成绩单——本文把这份成绩单整理成 6 组，看完就知道这模型强在哪、强多少；再把 3 个官方使用渠道的申请方式讲清楚，最后说说个人订阅用户现阶段该怎么办。

![人类历史上第一位程序员 Ada Lovelace 的肖像画，GPT-Ada 以她的名字命名](/img/2026-12-28-how-to-use-gpt-ada/ada-lovelace.jpg)

> **ChatGPT Plus 代充入口**：[https://littlemagic8.github.io/gptplus/purchase-gpt.html](https://littlemagic8.github.io/gptplus/purchase-gpt.html)（浏览器打开）
>
> 客服微信：**aiccps888**（备注 **GPT代充**）

## 一、GPT-Ada 是什么：Voyager 计划放出的首个模型

官方对 Voyager 的定义：让合作者提前用上 AI 能力的下一次大跳变，用真实场景的反馈帮 OpenAI 打磨安全防护。GPT-Ada 是计划里的第一个模型，官方对它的定位一句话：

**为常规方法已经失效的那类问题而生**——变量多、相互耦合、没有现成答案、需要长时间独立推进的硬问题。比如跨大型代码库追一个偶发故障的根因，或者从多篇论文和实验数据里交叉验证一个开放问题。

有几个基本信息先交代：

- **使用范围**：官方写的是「可在 Codex、OpenAI API 以及伙伴平台使用」，前提是通过 Voyager 资格审核——**不在 ChatGPT Plus/Pro 的订阅池里**；
- **安全评估**：按 Preparedness Framework 评过级，网络攻击能力 Critical、生物/化学/AI 自我改进 High，与 GPT-6.3 Astra 同级。

![OpenAI 官方预告片截图：接下来看到的一切全部由 GPT-Ada 创作](/img/2026-12-28-how-to-use-gpt-ada/voyager-announce-video.jpg)

## 二、GPT-Ada 实测成绩单：6 组官方数据

以下数据全部来自 OpenAI 官方公告页，引用第三方的地方单独注明。

### 1. 芯片设计：从零画出 64 位 RISC-V CPU

官方给一份参考核规格，让模型从零设计一颗 **64 位乱序执行 RISC-V CPU**：

- 最大推理努力档下，**90% 的设计通过全部功能与性能标准**；
- 平均估计吞吐达到参考核的 **5.0 倍**——对照组：GPT-6.3 Astra 是 2.1 倍、GPT-6.2 Astra 是 1.6 倍；
- SemiAnalysis 的 GDPx 芯片设计基准（persistent 模式）：GPT-Ada 拿到 **37.1**，对比 Claude Fable 5.2 的 **15.6**（两倍多的差距）。

### 2. 内核优化：给 GPT-6.3 Astra 自己提速 30%

官方让 agent 团队优化 GPT-6.3 Astra 跑 Codex 的底层内核，结果：**吞吐提升 30% 以上、时延保持相当**。开源侧的验证基于 Kimi K3.1-Pro（NVIDIA GB300 NVL72 + AMD MI355X，AgentX 1.0 框架）。SemiAnalysis 估算过这笔账：一套 1 亿美元的训练硬件，用这套优化能把账单压到 **2800 万美元**（省出来的都是真金白银）。

### 3. 游戏开发：两款 Unreal 引擎游戏直接能玩

- **CRITTERZ Island**：OpenAI 跟 Native Foreign、Amersia 的电影人合作，**约两周**做出 1.8GB 的可玩研究预览（Mac/Windows），角色 Skye 和 Lio；
- **Bite Size Town**：完全从零搭建，Unreal Engine 5.9 + Chaos 物理引擎，还配了一套 Character Studio 角色工具，Epic Games 团队全程指导。玩法设定很魔性：你扮演一个**小订书机**，一路啃比自己大的东西进化，最后把出生的那栋房子吞掉。

官方给了个对比：游戏里那只木鸭的破坏资产（拆成 16 + 37 块碎片），美术手工要做**一周**，GPT-Ada **4 小时**交付。Epic Games COO Daniel Vogel 的评价原话：「游戏开发将再也回不到从前」。

两款都可以下载试玩，地址见文末参考资料。

![GPT-Ada 从零搭建的 Unreal 游戏 Bite Size Town 实机画面：木质阁楼场景](/img/2026-12-28-how-to-use-gpt-ada/bite-size-town-video.jpg)

### 4. 机器人与物理工程

- **机器人**：内部 50 项任务 + BEHAVIOR-1K 基准的 100 项家务任务；演示里花瓶快倒了，机器人靠腕部相机判断倾斜角度把花瓶扶正；钢琴弹《胡桃夹子》糖梅仙子舞曲，从 59 个音只对 12 个开始，仿真练习**不到 20 分钟**练到 **59 个全对**；
- **物理工程**：马自达 CX-5 仿真风阻降低 **9.3%**；Diode PCB Gym 电路设计基准拿到最高分（超过第二名一倍）；官方还让它从零设计了一台笔记本。

### 5. 软件工程：2 天、38 万行代码、98% 测试通过

官方 demo：从零写一个安全 Rust 的 JavaScript 引擎 jillclimb——

- 约 **70 个并发 agent**、累计 **3000 agent-hours**、**2 天**交付 **37.5 万行以上**代码；
- 人类工程师的总输入：**2130 个单词、88 条消息**；
- 测试通过率曲线：57 分钟 8% → 2.5 小时 41% → 9.5 小时 97% → **98%+**（前期惨不忍睹，后期直接拉满）。

### 6. 事件预测：跑赢预测市场

ForecastBench 的 824 道真实预测题回测：GPT-Ada 的预测误差比**预测市场共识**还低 **14.5%**（Brier score 口径）。

### 各项数据汇总

| 实测项目 | GPT-Ada | 对照 |
| :--- | :--- | :--- |
| RISC-V CPU 设计（平均估计吞吐） | 参考核的 5.0 倍 | GPT-6.3 Astra 2.1 倍、GPT-6.2 Astra 1.6 倍 |
| SemiAnalysis GDPx（persistent） | 37.1 | Claude Fable 5.2 的 15.6 |
| 给 Astra 跑 Codex 提速 | +30% 以上（时延相当） | – |
| 钢琴曲目纠错 | 不到 20 分钟 59/59 全对 | 起点 12/59 |
| jillclimb 测试通过率 | 98%+ | 人类输入仅 2130 词 |
| 木鸭破坏资产 | 4 小时 | 美术手工约一周 |
| ForecastBench 预测误差 | 比预测市场共识低 14.5% | – |

## 三、GPT-Ada 怎么用上：3 个官方渠道，全是邀请制

| 渠道 | 预览类型 | 面向谁 | 怎么申请 |
| :--- | :--- | :--- | :--- |
| Microsoft Foundry | 私享预览 | 有生产级硬问题的企业组织 | 官网表单提交意向，逐案审核 |
| GitHub Copilot | 私享预览 | Copilot Business / Enterprise 客户 | 联系 GitHub 客户团队 |
| Amazon Bedrock | 门控预览 | 本轮参与者已全部内定 | 访问由 OpenAI 管理，暂无公开入口 |

### 1. Microsoft Foundry：企业申请制

微软同一天的公告：GPT-Ada 进入 Foundry **私享预览**，跟已经正式可用的 GPT-6.3 Astra 并排。要点：

- **逐案审核**：每个申请都审资格和 use case，官方原话「提交意向不保证获得访问」；
- **两种部署**：Global Standard（全球 Azure 区域可用）和 Data Zone Standard（美/欧数据区内处理）；
- 输入能力和 Astra 同一套（音频 + 视频 + 声轨一起看，细节处可以回看高分辨率帧），多的那层是对所见所闻的深度推理；
- 微软侧还过了一遍自家安全评估，跟 Azure 已有的身份、治理、监控控件打通。

![Microsoft Foundry 官方博客头图](/img/2026-12-28-how-to-use-gpt-ada/foundry-header.jpg)

经验之谈：申请 Foundry 别拿「我想试试模型」当用例，官方审的就是 use case——把要解决的硬问题（长周期科研、大型代码迁移、音视频深度分析）写具体，通过率高得多。

### 2. GitHub Copilot：Business / Enterprise 专属

GitHub 同步上线 GPT-Ada 私享预览：

- 只面向 **Copilot Business 和 Enterprise** 客户，名额有限；
- 想加入的联系 **GitHub 客户团队**表达意向，按 use case 审核；
- 拿到资格后，组织管理员在 Copilot 设置里用 **model policy** 给成员开权限；
- 覆盖入口很全：VS Code、Visual Studio、Copilot CLI、云端 agent、桌面 App、github.com、GitHub Mobile、JetBrains、Xcode、Eclipse。

![GitHub Copilot 模型选择器截图：GPT-Ada (private preview) 已出现在列表中](/img/2026-12-28-how-to-use-gpt-ada/github-copilot-changelog.jpg)

### 3. Amazon Bedrock：门控预览，本轮已内定

AWS 的公告最「高冷」：Voyager 以门控预览形式进入 Amazon Bedrock，GPT-Ada 是 Bedrock 上第一个 Voyager 模型——但**本轮参与者已全部通知到位**，访问由 OpenAI 管理、限定特定应用。想跟进的只能盯 OpenAI 的后续开放，AWS 侧没有额外申请入口。

### 个人用户现在能干什么

三个渠道全是企业向，个人订阅（Plus/Pro）里**看不到 GPT-Ada**。现阶段的最优解：

- **把 GPT-6.3 Astra 用满**——官方对它的定位就是「目前公开可用的最强模型」，ChatGPT 和 Codex 都在跑，编码、长任务、音视频理解都在线（还没订阅需要开通的可以联系客服微信：**aiccps888**（备注 GPT代充））；Astra 具体能干什么可以看笔者之前的盘点：[GPT-6.3 Astra 实例盘点](https://littlemagic8.github.io/2026/12/21/how-to-use-gpt-6-3/)；
- 顺带把 Codex 玩明白：GPT-Ada 公开之后大概率也是先从 Codex 这类 agent 场景落地，提前熟悉工作流不亏；
- 蹲官方的公开物料：两款游戏的研究预览就是这类，后面 Voyager 再有公开 demo 笔者也会第一时间写。

经验之谈：从 Foundry 的「Astra 正式版 + Ada 私享预览」双轨能看出 OpenAI 的节奏——新旗舰先给企业攻坚，成熟一档再下沉到订阅。个人用户与其蹲 GPT-Ada 的邀请，不如先把手里的 Astra 用顺手，真到开放那天上手也快。

## 四、常见问题

### 1. GPT-Ada 能直接充值购买么？

不能。GPT-Ada 走 Voyager 邀请制，不对外售卖、不进任何订阅套餐，充值 ChatGPT Plus/Pro 也看不到这个模型。现阶段能充值用到的是 GPT-6.3 Astra。

### 2. GPT-Ada 和 GPT-6.3 Astra 是什么关系？

同一代家族里更高一档的模型：Astra 是「公开可用里最强」，Ada 是「企业攻坚用的下一跳」。微软 Foundry 里两者并排（Astra 正式版 + Ada 私享预览），官方实测数据也基本都拿 Astra 当对照组。

### 3. ChatGPT Plus 订阅里什么时候会出现 GPT-Ada？

官方没给时间表，只说等「容量和安全防护能同步扩展」之后逐步放开。参照 Astra 的节奏（Foundry 正式可用之后订阅端很快跟上），平时多瞄一眼 ChatGPT 的模型选择器就行。

### 4. GPT-Ada 的 API 价格是多少？

还没公布。可以参考 GPT-6.3 Astra 的 API 定价找感觉：每百万 token 输入 $8、输出 $40。Ada 定位更高一档，价格大概率只高不低。

### 5. 两款游戏在哪下载？

官方页面：https://openai.com/index/next-generation-game-development/#play-bite-size-town 。Bite Size Town 要求 Windows 11 或 macOS 14+；CRITTERZ Island 研究预览约 1.8GB，Mac/Windows 都有。

### 6. 企业申请三个渠道分别要准备什么？

- Foundry：官网表单写清楚生产级 use case（长周期科研、工程攻坚、音视频深度推理）；
- Copilot：确认订阅是 Business 或 Enterprise 档位，联系 GitHub 客户团队；
- Bedrock：暂无公开申请入口，等 OpenAI 下一轮通知。

## 总结

- GPT-Ada 是 OpenAI Voyager 计划的首个模型，名字致敬第一位程序员 Ada Lovelace；定位是为常规方法失效的硬问题而生，安全评级与 GPT-6.3 Astra 同级；
- 实测数据记住几个数：**RISC-V 芯片吞吐 5.0 倍（Astra 2.1 倍）、GDPx 37.1（Claude Fable 15.6）、给 Astra 提速 30%+、木鸭资产 4 小时对美术一周、jillclimb 2 天 37.5 万行代码 98% 通过、ForecastBench 误差比预测市场共识低 14.5%**；
- 使用渠道 3 个全是邀请制：**Microsoft Foundry 私享预览（表单逐案审核）、GitHub Copilot 私享预览（Business/Enterprise 联系客户团队）、Amazon Bedrock 门控预览（本轮已内定）**；
- 个人订阅暂时用不到 GPT-Ada，现阶段把 **GPT-6.3 Astra** 用满就是最优解：https://littlemagic8.github.io/gptplus/purchase-gpt.html ，不想折腾的走自助代充。

## 参考资料

- OpenAI：[Introducing OpenAI Voyager](https://openai.com/index/voyager)
- OpenAI：[Next-generation game development（含两款游戏下载）](https://openai.com/index/next-generation-game-development)
- Microsoft：[GPT-Ada joins GPT-6.3 Astra in Microsoft Foundry](https://azure.microsoft.com/en-us/blog/gpt-ada-joins-6-3-astra-in-microsoft-foundry-frontier-intelligence-for-the-worlds-hardest-problems-from-the-cloud-customers-trust)
- GitHub：[GPT-Ada is now in private preview for GitHub Copilot](https://blog.github.com/changelog/2026-12-21-gpt-ada-is-now-in-private-preview-for-github-copilot)
- AWS：[OpenAI Voyager program is now available to AWS customers in gated preview](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-voyager-program-gpt-ada-amazon-bedrock)
- 本站相关：[GPT-6.3 Astra 实例盘点](https://littlemagic8.github.io/2026/12/21/how-to-use-gpt-6-3/)、[GPT-6 Astra 充值与使用教程](https://littlemagic8.github.io/2026/09/15/how-to-use-gpt6/)、[如何充值 GPT Plus 并使用 Codex](https://littlemagic8.github.io/2026/06/04/how-to-recharge-gptplus-and-use-codex/)

## 联系我们

充值过程中遇到任何问题，或有其他业务需求，请联系我们。

请保存网址 [https://littlemagic8.github.io/gptplus/](https://littlemagic8.github.io/gptplus/) ，并加上联系方式，防止失联。

防失联客服微信：

```
aiccps888
```

添加好友请备注：**GPT代充**（加的人多，微信防频繁，请扫码）

欢迎加微信：

![微信客服](/img/wechat-aiccps888.png)

公众号也可以哦：

![公众号](/img/v2-4e622b64238b20948a02e0c988ca5704_720w.png)

## 小提示：想用更多 AI 产品，可以联系 V: aiccps888

> **如果不想开通信用卡，可参考：无需开通信用卡完成 ChatGPT 订阅教程。**
>
> ChatGPTplus 独享账号升级充值自助平台：[https://littlemagic8.github.io/gptplus/](https://littlemagic8.github.io/gptplus/)（网站下方有购买卡密和使用教程）
>
> **GPT 代充直达**：[https://littlemagic8.github.io/gptplus/purchase-gpt.html](https://littlemagic8.github.io/gptplus/purchase-gpt.html)（支付宝/微信付款，几分钟到账，无需账密）
>
> **Claude Pro 代充直达**：[https://littlemagic8.github.io/gptplus/purchase-claude.html](https://littlemagic8.github.io/gptplus/purchase-claude.html)（支付宝/微信付款，2～10 分钟到账，支持 KYC 验证）
>
> Gemini Pro/Ultra 自助代充直达：[https://littlemagic8.github.io/gptplus/purchase-gemini.html](https://littlemagic8.github.io/gptplus/purchase-gemini.html)（支付宝/微信付款，几分钟到账，无需账密）
>
> 开通自己的 ChatGPT Plus、Claude Pro 个人独享账号，可参考：[使用支付方式订阅开通 ChatGPT Plus、Claude Pro 教程](https://littlemagic8.github.io/2024/09/04/update-ChatGPT-Plus/)
>
> **国内使用 ChatGPT / Claude 镜像账号，有两种方式：**

**方式一：官网镜像（官网共享账号，国内网络可访问）按教程自行购买**

遇到问题联系微信：aiccps888

登录地址：https://chatshare.biz/ （复制到浏览器打开，用购买成功后的账号密码登录）
购买地址：https://littlemagic8.github.io/buychat/

- [ChatGPT Plus 独享账号教程](https://littlemagic8.github.io/2025/07/17/chatgptplus-auto-system/)
- [Claude Pro 订阅指南](https://littlemagic8.github.io/2026/08/16/how-to-sub-claudepro/)
- [镜像账号使用说明](https://littlemagic8.github.io/2025/07/17/chatgptplus-chatshare/)

**方式二：不想自己注册，添加微信购买**

微信：**aiccps888**（备注：镜像账号）

欢迎加微信：

![微信客服](/img/wechat-aiccps888.png)

公众号也可以哦：

![公众号](/img/v2-4e622b64238b20948a02e0c988ca5704_720w.png)

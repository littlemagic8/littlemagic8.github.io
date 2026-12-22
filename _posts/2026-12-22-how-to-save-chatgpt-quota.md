---
layout:     post
title:      ChatGPT 6.3Astra额度不够用/用完怎么办？官方 5 个方法实测：买 credits 不如升 Plus，省钱就搞个小号（附ChatGPT 6.3Astra代充入口）
subtitle:   12 月共享额度机制全解读：5 小时+每周双重限制、credits 不退不结转 12 个月过期、付费即时重置已暂停；算完账你会发现 $20 买点数不如 $20 升个 Plus，账号不想折腾的走自助代充
date:       2026-12-22
author:     aicygg888
header-img: img/post-bg-cook.jpg
catalog: true
tags:
    - ChatGPT
    - ChatGPT额度
    - GPT6
    - GPT代充
---

GPT-6.3 Astra 上线之后，后台被问得最多的问题从「怎么订阅」变成了「**额度怎么烧得这么快**」——上午还是满的，跑两个 Codex 长任务、开一会儿 Skydive，中午就提示本周额度见底了。

12 月起 OpenAI 把 Plus、Pro、Business 的额度在 **ChatGPT 和 Codex 之间合并成一份共享池**，按 token 计量，高推理、Voice、图像生成全都在消耗这份额度。本文把官方帮助中心和 Codex 文档里关于额度的内容整理出来，让童鞋们弄清楚：**额度怎么计算的、额度用完之后官方的 5 个方法分别怎么操作、以及哪个方法最划算**

经验之谈：$20 买 credits，真不如 $20 升个 Plus（20刀的点数，太不耐用了）。

> **ChatGPT Plus 代充入口**：[https://littlemagic8.github.io/gptplus/purchase-gpt.html](https://littlemagic8.github.io/gptplus/purchase-gpt.html)（浏览器打开）
>
> 客服微信：**aicygg888**（备注 **GPT代充**）

## 一、Codex额度是怎么算的

官方《理解 ChatGPT 与 Codex 共享额度》文档核心内容如下：

| 计划/席位 | 限制类型 | 额度来源 |
| :--- | :--- | :--- |
| Plus | **5 小时 + 每周** 双重限制 | 个人 credits |
| Pro 100 / 200 / 500 | 仅每周 | 个人 credits |
| Business Standard | 5 小时 + 每周 双重限制 | workspace credits |
| Business Premium | 仅每周 | workspace credits |

新用户容易踩的坑：

- **「5 小时重置不会补足每周额度」**——5 小时窗口刷新了，但周额度烧完，只剩ChatGPT Instant 网页对话能顶着：高级模型、高推理强度、Codex 全都还是不能用；
- 用量按 **token 计量**，官方明确指出「更高级的模型、更复杂的任务一般消耗更多额度」，所以 Settings 里的百分比**不对应固定的消息条数或图片张数**。

什么任务最烧额度？官方 rate card 给了参考值（Standard 速度）：

| 行为 | 消耗 |
| :--- | :--- |
| Codex 跑一次 GPT-6.2 Sol 任务 | 约 2–15 credits |
| Excel / Sheets 每条消息 | 5–20 credits |
| PowerPoint 生成 | 10–50 credits |
| Voice 桌面端 | 1.25 credits/分钟 |
| **Skydive Default** | **50 credits/分钟** |
| **Skydive Fastest（仅 Pro 500）** | **500 credits/分钟** |
| Fast 速度 | 约 2× |
| Ultrafast 速度 | 3×（2027/2/28 前）→ 之后 6× |

GPT-6.3 Astra 属于费率第一梯队（每百万 token 输入 200 credits / 输出 1000 credits），再叠加 Fast 速度的 2 倍率，长任务烧起来自然最快。顺带一提：**GPT-6.3 Astra 只支持 Fast、没有 Ultrafast**。

## 二、额度用完了，官方给了 5 个方法

### 1. 买 credits

入口：登录 ChatGPT，点头像进 **设置 → 用量**（Settings → Usage），账号支持购买时页面里会出现购买选项；Codex 侧的直达页是：https://chatgpt.com/codex/settings/usage，登录 Plus 或 Pro 账号就能看剩余额度和买 credits。

> tips: 笔者不是很建议买codex点数，不如新开一个plus账号划算

但 rate card 里写得很清楚的四个限制要记牢：

- **不可退款**（法定/合同例外除外）；
- **12 个月过期**、不结转、无现金价值、不可转让（日本地区 2026/11/13 之后购买的是 180 天过期）；
- **只补用量，不解锁任何东西**——「购买 credits 不会解锁额外的速度档，也不等于获得模型访问权限」，买多少都开不了 Ultrafast、解锁不了高档模型；
- **它不是 OpenAI API 余额**

### 2.查看账号是否有重置卡

如果 OpenAI 做过活动或者补偿，banked reset 会**保存在账号里，直到你使用它或者过期**，使用条件是「只有当它能成功刷新至少一个符合条件的用量窗口时才会被消耗」，账号里有重置次数的话，等周额度使用完了用重置卡比较划算。

用在哪：**桌面应用的 Settings → Usage** 里，看到「1 reset available」或「Full reset」字样，点下去确认前会显示它恢复哪部分额度、什么时候过期。

### 3. 升级套餐（Plus → Pro / Business Premium）

Plus 的痛点是**双重限制**：5 小时和每周都得有剩。官方的升级路径：

| 档位 | 月费 | 限制 |
| :--- | :--- | :--- |
| Plus | $20 | 5 小时 + 每周 |
| **Pro 100** | **$100** | 仅每周（三者中最低的周额度） |
| **Pro 200** | **$200** | 仅每周（高于 Pro 100） |
| **Pro 500** | **$500** | 仅每周（三者中最高） |
| Business Premium | 按席位 | 仅每周 |

Pro 三档**都没有 5 小时限制**，只有每周额度，额度多得多；10 月更新后 Pro 100 和 Pro 500 的 Work/Codex 额度还翻过倍。Ultrafast 是 Pro 200/500 的专属——Pro 100 买 credits 也开不了。Pro 仅按月计费、不支持年付。

### 4. 切 API Key 跑本地任务（重度 Codex 用户，对环境要求高，价格也高普通订阅用户不用考虑）

Codex 支持两种登录方式——「Sign in with ChatGPT」走订阅额度，或者 **Sign in with an API key**。CLI、桌面端本地对话、IDE 扩展里都可以改用自己的 API Key，首次运行 `codex` 时选「Use your own API key」即可（也可提前设好 `OPENAI_API_KEY` 环境变量）。

关键区别：

- **按标准 API 价格按量付费，不占 ChatGPT 套餐额度**——额度独立互不影响；
- **云端任务走不了 API Key**：Codex 云任务、GitHub 自动代码审查这类云功能仍然需要订阅登录，API Key 只管本地任务；
- GPT-6.3 Astra 的 API 价是每百万 token 输入 $8 / 输出 $40，重度使用前自己估一下量。

适合谁：本来就有 API 余额的开发者，本地 CLI 干活不想跟订阅额度抢池子。

### 5. 用 Instant 兜底，等窗口刷新

共享额度见底后，**ChatGPT 里的 Instant 纯文字对话依然不限量**，官方文档明确「即使达到限额也能继续用」（有反滥用机制），联网搜索、上传文件问答、跑 Python 都不计入共享额度。所以见底不代表完全没法干活：查资料、写草稿、整理思路这些轻活都可以先丢给 Instant 顶着，等 5 小时窗口或每周额度刷新再上主力模型。

查重置时间就在 **Settings → Usage**，剩余额度百分比和两个窗口的重置时间都在那一页；Codex 用户看更细的数据（按模型分列的用量、credits 历史）可以进桌面端 Settings → Usage & billing → Analytics。

## 三、买 credits 不划算，还有其它方式么

官方 rate card 的费率表和 API 定价是可以互相印证的：GPT-6.2 Sol 在 API 上是每百万 token 输入 $2，rate card 里同模型是 50 credits——**1 credit ≈ $0.04 美元**，$20 的 credits 就是 **500 credits**。

500 credits 在各场景下能干什么：

| 场景 | 500 credits 够用多久 |
| :--- | :--- |
| Skydive Fastest（500/分钟） | **1 分钟** |
| Skydive Default（50/分钟） | 10 分钟 |
| Voice（1.25/分钟） | 400 分钟 |
| Excel/Sheets 对话（5–20/条） | 25–100 条消息 |
| Codex 跑 GPT-6.2 Sol 任务（2–15/次） | 约 30–250 次任务 |
| Codex 跑 GPT-6.3 Astra 重型任务 | **几个长任务就见底** |

看到问题了吗？$20 的 credits，在 Skydive 最快档面前只够**烧一分钟**；对付 GPT-6.3 Astra 的长任务，也就两三个回合的事。而且这 $20 还有过期时间（12 个月）、不退不换、不解锁任何档位。

再算另一边：**$20 买的是一个月的 Plus 订阅**——完整的共享额度池（5 小时 + 每周双重限制）、GPT-6.3 Astra 在内的全模型访问、外加见底之后**依然不限量的 Instant 文字对话**兜底。

| 对比 | $20 买 credits | $20 升 Plus |
| :--- | :--- | :--- |
| 有效期 | 12 个月过期，不结转 | 整月有效，月月刷新 |
| 能解锁什么 | 只补用量，速度档/模型一律不解锁 | 全模型 + 完整速度档 |
| 用完了 | 真没了，接着掏钱 | Instant 还能不限量顶着 |
| 适合谁 | 偶尔超量一点的存量订阅用户 | 所有正常使用者 |

所以笔者的建议：**日常用度下，不太建议直接购买点数。** 与其 $20 买一把一烧就空的 credits，不如同样 $20 上一个 Plus——手里已经有主力号的，再搞一个小号升 Plus，两个号的额度池轮流用，比单号反复买 credits 划算得多。操作上也简单：小号用一个独立的浏览器环境登录，跟主号分开，别混着用就行。

> tips：
>
> **成本方面**，credits 的定位是「偶尔超量时的补充包」，适合 Plus/Pro 存量用户一个月就超那么一小回的场景；**持续方面**，只要是月月都嫌不够用的，升级套餐或加一个小号才是正解，买 credits 属于往无底洞里扔钱。

## 四、小号升 Plus 怎么操作最顺

走我们的 **ChatGPT Plus 自助代充**，小号当天就能用上：

> **ChatGPT Plus 代充入口**：[https://littlemagic8.github.io/gptplus/purchase-gpt.html](https://littlemagic8.github.io/gptplus/purchase-gpt.html)（浏览器打开）
>
> 客服微信：**aicygg888**（备注 **GPT代充**）

- **支付宝/微信人民币付款**，无需境外信用卡，几分钟到账；
- **不上号**，自助下单拿卡密，自己在小号上操作升级；
- 升级完成后小号的共享额度池、GPT-6.3 Astra 访问权限立即生效；
- 充值失败原路退款。

三个实用提醒：

- **小号单独环境用**：独立的浏览器配置文件（或独立设备），别和大号混登录，减少账号之间的关联；
- **升级前自查账号资格**：账号信息完整、能正常登录，避免升级环节卡壳；
- **两号分摊负载**：重活（Codex 长任务、Skydive）集中在一个号跑，另一个号留给日常对话，别两个号同时打满，配合第五节的省额度技巧一起用效果最好。

## 五、日常省额度：五个官方推荐技巧

额度管理是日常功夫，官方文档里点过名的省额度技巧：

1. **推理强度降档**——「Lower effort 是想让额度更耐用的首选起步档」，Medium 平衡速度和深度；官方还有句大实话：「更高的推理强度并不总能带来更好的结果」；
2. **跨模型选档**——「Lower effort 不代表能力更差」：Astra Light 档可能赢过 Sol High 档，习惯用高强档的可以先试试轻量模型的 Medium；
3. **轻活全丢 Instant**——纯文字对话不限量不扣额度，先在 Instant 里把资料查完、草稿写好，再开共享额度的对话干活；
4. **Fast/Ultrafast 慎开**——2× 起步的倍率，日常对话完全没必要，留给真正赶时间的场景；
5. **每周盯一眼 Settings → Usage**——百分比随时看，重置时间心里有数，别等到提示弹出来才发现周额度早烧完了。

行为层面再补一条我们自己的观察：Codex 长任务别一口气开一堆并行会话同时烧，任务拆小、跑完一批再开下一批，同样的活消耗能差出一截。

## 总结

- 12 月起 ChatGPT 和 Codex 合并共享额度，按 token 计量；Plus 是 **5 小时 + 每周**双重限制，Pro 100/200/500 和 Business Premium 只有每周限制（$100/$200/$500 三档）；
- 额度用完官方给了 5 个方法：**买 credits、用重置卡、升级套餐、API Key 跑本地任务、Instant 兜底**；
- credits 四个限制记住：**不退款、12 个月过期、只补用量不解锁任何新模型、不是 API 余额**；购买入口在 Settings → Usage，是否开放因账号和地区而异；
- 算账结论：1 credit ≈ $0.04，$20 买 500 credits，Skydive 最快档一分钟烧完；同样 $20 升 Plus 是整月额度池 + 不限量 Instant——**买点数不如搞个小号升 Plus**；
- 日常省额度：推理强度降档、轻活丢 Instant、Fast 慎开、每周自查 Usage；
- 小号升级不想折腾的走 [ChatGPT Plus 代充](https://littlemagic8.github.io/gptplus/purchase-gpt.html)，支付宝/微信付款，不上号不交密码。

## 参考资料

- OpenAI 帮助中心：[Understanding ChatGPT and Codex shared usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)
- OpenAI 帮助中心：[ChatGPT rate card for Plus, Pro, and Business](https://help.openai.com/en/articles/12642688-chatgpt-rate-card-for-plus-pro-and-business)
- OpenAI 帮助中心：[Managing usage with GPT-6 Astra in ChatGPT and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-chatgpt-and-codex)
- OpenAI 帮助中心：[About ChatGPT Pro tiers](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)
- 官方 Codex 仓库：[openai/codex（API Key 登录说明）](https://github.com/openai/codex)
- 本站相关：[GPT-6.3 Astra 实例盘点](https://littlemagic8.github.io/2026/12/21/how-to-use-gpt-6-3/)、[GPT-6 Astra 充值与使用教程](https://littlemagic8.github.io/2026/09/15/how-to-use-gpt6/)、[如何充值 GPT Plus 并使用 Codex](https://littlemagic8.github.io/2026/06/04/how-to-recharge-gptplus-and-use-codex/)

## 联系我们

充值过程中遇到任何问题，或有其他业务需求，请联系我们。

请保存网址 [https://littlemagic8.github.io/gptplus/](https://littlemagic8.github.io/gptplus/) ，并加上联系方式，防止失联。

防失联客服微信：

```
aicygg888
```

添加好友请备注：**GPT代充**（加的人多，微信防频繁，请扫码）

欢迎加微信：

![微信客服](/img/2026-08-02-x-premium-plus/wechat-qr.png)

公众号也可以哦：

![公众号](/img/v2-4e622b64238b20948a02e0c988ca5704_720w.png)

## 小提示：想用更多 AI 产品，可以联系 V: aicygg888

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

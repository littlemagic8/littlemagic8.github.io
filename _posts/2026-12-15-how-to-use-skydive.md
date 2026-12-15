---
layout:     post
title:      ChatGPT Skydive 怎么样？动口不动手操控 Mac 的桌面 Agent：如何使用、谁能体验、如何订阅（附国内 Pro 代充）
subtitle:   响应最快 26 倍提速、OSWorld 2.1 任务 11 分钟缩到 2 分钟；Pro 100/200/500 和 Business Premium 专属、Plus 无缘；权限配置+快捷键+额度表一篇讲全；国内没国际卡走 ChatGPT 代充
date:       2026-12-15
author:     aicygg888
header-img: img/post-bg-cook.jpg
catalog: true
tags:
    - ChatGPT
    - Skydive
    - GPT-6
    - ChatGPT代充
---

12 月 14 日 OpenAI 官宣了一个 让 Mac 用户直呼「未来来了」的产品：**Skydive**——内建在 ChatGPT 桌面应用里的全新电脑操控界面，一句话概括：**你说一句话，它替你操作电脑，而且你能眼睁睁看着它点哪、打字、切应用，全程实时直播**。

官方给的数据很凶：响应速度比原来的 computer use 快 **17-26 倍**，OSWorld 2.1 基准上单个任务从约 11 分钟干到约 2 分钟——而人类自己做中位数要 **1.6 小时**。语音说到一半鼠标就已经在动了，中途还能随时插话改需求。

这篇文章按顺序讲清楚四件事：Skydive 到底怎么样 → 怎么用 → 哪些用户能体验 → 如何订阅。文末附国内支付手段 ChatGPT Pro代充入口。

> 需要订阅的童鞋传送门：
>
> **ChatGPT Pro自助充值入口**：[https://littlemagic8.github.io/gptplus/purchase-gpt.html](https://littlemagic8.github.io/gptplus/purchase-gpt.html)（浏览器打开），客服微信：**aicygg888**（备注 **GPT代充**）
>
> Skydive 的使用门槛是 **ChatGPT Pro 起步（Plus 用不了）**，详见第五节。

## 一、Skydive 是什么：把「话」直接变成「操作」

Skydive 的官方定位是「a new interface for your computer that turns words into actions」——一个把你说的话直接变成电脑操作的新界面。它内建在 **ChatGPT macOS 桌面应用**里（侧边栏一个入口 + 程序坞一个独立图标 + 屏幕上悬浮一个蓝色圆球），底层由 GPT-6 模型家族驱动（官方基准基于 GPT-6.1 Terra）。

说人话：它有自己的**光标**，看得见你的屏幕，自己会点、会打字、会切应用。你在旁边用嘴指挥，它上手干活，全程实时直播给你看。官方口号就叫 **「You speak. Skydive does.」**——你开口，它动手。

跟以前的 computer use 有什么本质区别？以前的模式是「截图 → 发给模型 → 模型给一个动作 → 再截图」一圈一圈轮询，每一步都在等；Skydive 换成了**实时视频流**——你的桌面画面连续不断推给模型，语音也作为音频流实时输入，模型边看边听边动手：

![官方架构对比：旧模型截图轮询 vs Skydive 实时视频流+语音流](/img/2026-12-15-how-to-use-skydive/architecture.png)

体验上的直接变化：

- **零延迟感**：语音还没说完，鼠标已经开始动了；文字输入也一样，边打边执行；
- **随时插话**：任务跑到一半可以口头改需求，它当场调整，不用停下重来；
- **语音/文字无缝切换**：一个快捷键（⌘D）来回切，中午戴耳机用语音、办公室静音打字；
- **屏幕标注**：它会在你的屏幕上画圈、写字、标注要点的位置——用它学习软件操作时特别直观；
- **人永远优先**：你的鼠标和键盘输入永远覆盖它，双击 Esc 或者按 Stop 按钮随时叫停。

说白了，这就是从「你操作电脑、AI 出主意」到 **「AI 直接上手、你动口监督」** 的切换。

## 二、实测怎么样：快，是真的快

先看官方跑分（注意都是官方口径，参考即可）：

| 指标 | 旧 computer use | Skydive | 提升 |
| :--- | :--- | :--- | :--- |
| 响应速度（Default 档） | — | — | **17 倍** |
| 响应速度（Fastest 档） | — | — | **26 倍** |
| OSWorld 2.1 单任务耗时 | 约 11 分钟 | **约 2 分钟** | 5 倍 |
| 人类中位数（同任务） | — | 约 1.6 小时 | — |

Fastest 档的点击速度最高能到每分钟 300 次——这个数字意味着批量填表、重复性文件整理这类活，它比你亲手干快一个数量级。

国内媒体的实测反馈也印证了速度：IT之家的标题直接写「速度比现有语音功能快 17 倍」，知乎实测讨论里普遍认可「话没说完鼠标已经在动、中途语音插话打断改需求」的体验是质变。

也要说两句短板，别把它当神：

- **慢应用它只能干等**——遇到加载慢的网页或软件，它也得转圈等，这部分时间照常扣额度；
- **部分应用会限制输入速度**——系统级节流它绕不开；
- **风控类操作要盯紧**——发消息、永久删除文件这类动作它自己会先暂停确认，但复杂任务还是建议人在旁边看着。

## 三、大家拿它干什么：X 和社区里的真实用例

发布没几天，X 上和 OpenAI 社区已经被各种玩法刷屏了。挑一波有代表性的，按场景分四类：

**① 指挥别的 AI 干活（意外地热门）**

X 博主 [@Mileson07 超级峰](https://x.com/Mileson07/status/2132704898563371235)的开场实测就很有代表性：对着麦克风说「Codex 这边这张效果图不太好，你帮我安排它重新生成一张」——Skydive 自己切到 Codex、把改写好的指令打进输入框、点发送，Codex 开始重画。全程手没碰键盘。**Codex 成了工具，Skydive 成了指挥 Codex 的 Agent**——写提示词的活都省了。

![实拍：语音让 Skydive 指挥 Codex 重新生成效果图（图源：超级峰）](/img/2026-12-15-how-to-use-skydive/case-codex.png)

**② 把屏幕当画布**

OpenAI 官方直播里，工程师 Luke 让它在 Illustrator 里画一个教室挂钟——**时针分针指着当下真实时间**，画完一句「换成瑞士铁路钟的风格」当场重画：

![实拍：官方直播中 Skydive 在 Illustrator 里画出的挂钟，时针分针对应真实时间](/img/2026-12-15-how-to-use-skydive/case-clock.png)

更离谱的是让它在 Photo Booth 里当石头剪刀布裁判：识别双方手势、屏幕上标名字记分（下图里 Ryan 0 比 1 暂时落后 Luke）、给赢家拍照，全程没人碰鼠标。国内博主让它「画一张今天的天气图，就画在我屏幕上」，桌面直接出现太阳、云朵和「东京·今天，晴 8°C」。Peter Yang 更狠：让它一笔一笔画梵高风格的夜景，还用它打赢了星际争霸 2（人族 SCV 加枪兵 rush 电脑）。

![实拍：官方直播中 Skydive 在 Photo Booth 里当石头剪刀布裁判，屏幕上自动标注人名和比分](/img/2026-12-15-how-to-use-skydive/case-rps.png)

**③ 软件里的跑腿活（最实用的一类）**

| 谁 | 干了什么 |
| :--- | :--- |
| MacStories 主编 Viticci | 语音口述需求，Skydive 从零搭好一个抓 RSS 的 Shortcuts 快捷指令，全程只在权限弹窗停了一下 |
| X 用户 shaunralston | 一次亚马逊下单、三条 iMessage、一份医疗表格，全程动嘴 |
| Florian Gallwitz | 操作 Audacity 剪音频、订歌剧票，评价是「速度远超人类」 |
| 中文 YouTube 实测 | 语音添加谷歌日历事件、让它自己开浏览器查新闻再整理成摘要 |
| 国内博主 | 让它在 1 小时的 QuickTime 录像里找到「戴墨镜的那个人」，快进扫描、精准暂停在他出场那一帧 |
| Gmail 写信演示 | 给 Andrew 写一封主题为 Skydive 的邮件，然后一句一句口头改：加首诗、给每个 Skydive 划下划线、换 Comic Sans 大字——边说边变 |

Reddit 上 r/OpenAI 的[主讨论帖](https://www.reddit.com/r/OpenAI/comments/1ykvcc8/meet_skydive_use_your_computer_at_the_speed_of)（1.5K 赞、600+ 评论）里，最高频的总结就一句：**重复性的桌面杂务，从此不用亲手干了**。

表格里的「录像里找人」长这样——让它在一小时发布会录像里找「戴墨镜的那个人」，它自己快进扫描，屏幕上挂着任务气泡，找到后精准暂停在他出场：

![实拍：Skydive 在 QuickTime 里按指令找「戴墨镜的人」，快进扫描中](/img/2026-12-15-how-to-use-skydive/case-quicktime.png)

**④ 以前用不了电脑的人**

这条最动人：肌肉萎缩症患者 Steve Way（无法使用鼠标键盘）在 Premiere 里**纯语音剪片**——「播放头到 15:15」「把这段往左挪」「曝光加 2」，最后导出一个叫「I Love Me」的成片。Reddit 无障碍讨论区一片「game changer」。

![实拍：Steve Way 语音指挥 Skydive 在 Premiere 里剪片](/img/2026-12-15-how-to-use-skydive/case-premiere.png)

**也别说没有翻车**。AI 创业者 Matt Shumer 的[热帖](https://x.com/GitTrend0x/status/2132656995199070434)（17.8 万浏览）实测让它打开 Codex，结果它通过 Spotlight 启动了一个旧版本，他反复打断纠正了好几轮。他的结论很中肯：**「非常 v1——但快起来的时候，真像钢铁侠里的贾维斯。」**快到出错也是一瞬间的事，所以刹车（双击 Esc）一定要练熟。

## 四、怎么用：五步上手

前提：一台 Mac（Windows 版官方说「coming soon」，还没上），ChatGPT 桌面应用升到最新版。

![Skydive 入口：ChatGPT 桌面应用侧边栏左下角](/img/2026-12-15-how-to-use-skydive/entry-point.png)

**第 1 步：更新 ChatGPT 桌面应用**。应用菜单里检查更新，旧版本看不到 Skydive。

**第 2 步：打开 Skydive**。三个入口任选：侧边栏左下角的 Skydive 图标、程序坞（Dock）里的 Skydive 图标、或者快捷键 **Control + Space**（默认，可在设置里改）。

![程序坞里的 Skydive 独立图标](/img/2026-12-15-how-to-use-skydive/dock-hover.jpg)

**第 3 步：授权两项系统权限**（首次使用会引导）：

- **屏幕录制**——让它看见你的屏幕；
- **辅助功能（Accessibility）**——让它能点击和打字；如果权限列表里没有它，把引导窗口里的图标拖进列表即可。
- 麦克风权限可选，用语音才需要。

**第 4 步：说话或打字**。文本框直接输入，或者点麦克风说话。⌘D 随时切换语音/打字模式。权限可以事后在「系统设置 > 隐私与安全性」里改。

**第 5 步：学会「缰绳」操作**：

| 操作 | 效果 |
| :--- | :--- |
| **Esc 按两下**（1 秒内） | 立即停止当前任务 |
| **Stop 按钮** | 结束任务但保留 Skydive 窗口（文本框光标闪的时候用这个） |
| 直接动鼠标/键盘 | 你的输入永远优先，它会暂停让位 |
| 右键程序坞图标 | 退出或发送反馈 |

另外两个实用设置：**动作速度**三档可调（Deliberate 稳 / Balanced 默认 / Fast 快），管的是它点击打字的节奏；**自定义指令**里可以写偏好，比如「邮件一律用 Apple Mail 处理」，它以后就照办。

> ps：Skydive 在侧边栏找不到？先确认账号是 Pro 或 Business Premium（见下节），再检查更新、彻底退出重开应用。

## 五、哪些用户能体验：Pro 起步，Plus 无缘

这是最多人关心的问题，一张表说清楚：

| 套餐 | 能否使用 Skydive |
| :--- | :--- |
| Free / Go | ❌ |
| **Plus（$20/月）** | ❌ **用不了** |
| **Pro 100（$100/月）** | ✅ 每周 5 小时额度 |
| **Pro 200（$200/月）** | ✅ 每周 10 小时额度 |
| **Pro 500（$500/月）** | ✅ 每周 25 小时（Default）/ 2.7 小时（Fastest） |
| Business Standard 席位 | ❌ 可联系管理员升级 |
| **Business Premium 席位** | ✅ 每周 5 小时额度 |

两个容易踩的坑：

- **地区限制**：Pro 用户要在 EEA（欧洲经济区）、英国、瑞士**之外**才能用；Business Premium 席位全球可用（含上述地区）。国内 Pro 用户目前不受影响。
- **平台限制**：只有 macOS 桌面应用，Windows 和网页版都没有。

## 六、额度怎么算：和 ChatGPT / Codex 共用一个池子

Skydive **没有独立的额度池**，消耗的就是套餐里 ChatGPT 和 Codex 共用的那份额度。上表的周小时数是「把额度全部花在 Skydive 上」的理论上限——你又聊天又跑 Codex 的话，Skydive 可用时间相应变短。

几条规则提前知道，用起来不慌：

- **后台监听也计数**：开着 Skydive 待命（即使你不说话）也在消耗额度，不用的时候建议 ⌘+Space 收起或退出；
- **50% 暂停点**：用到一半它会停下来问你「要不要继续」，每个额度周期问一次；
- **10%-40%、60%-90% 的提示只是提醒**，不额外扣费；
- **100% 不会立刻掐断正在跑的任务**，会显示「Limit reached / Using credits」警告——Pro 用户可以在 Settings > Usage 里买 credit 续命，超量部分按 credit 扣；
- **额度真耗尽**（Out of usage）才会结束会话。

> tips：Fastest 档是 Pro 500 独占，同样的额度只够跑 2.7 小时——除非你的任务真的对延迟极敏感，否则 Default 档的 25 小时实用性高得多。

## 七、如何订阅：想用 Skydive，最低 Pro 100 起步

梳理一下订阅路径：

1. **已有 Plus**：Plus 看不到 Skydive，需要升级到 Pro 100 及以上（Settings 里直接升，按差价补）；
2. **新订阅**：chatgpt.com/pricing 选 Pro 档位绑卡付款，三档按月费和额度选——轻度尝鲜 Pro 100 够用，日常重度工作流 Pro 200 是官方推荐的「持续工作档」，Skydive 拉满 + 全家桶高强度才考虑 Pro 500；
3. **企业用户**：让管理员把席位升到 Business Premium，全球可用还不受地区限制。

**国内用户没国际卡怎么办？** 老路子：支付环节走代充——支付宝/微信人民币付款，无需境外信用卡，充值失败原路退款：

> **ChatGPT 自助充值入口**：[https://littlemagic8.github.io/gptplus/purchase-gpt.html](https://littlemagic8.github.io/gptplus/purchase-gpt.html)（浏览器打开）
>
> 客服微信：**aicygg888**（备注 **GPT代充**）

- Plus / Pro 均可咨询代充，自助平台下单拿卡密自己操作，**不用交账号密码**，一般 **2-10 分钟到账**；
- 想先低成本体验 ChatGPT 本体的，官网镜像共享账号国内网络直连可用：登录地址 https://chatshare.biz/ ，购买地址 https://littlemagic8.github.io/buychat/ （镜像账号不含 Skydive，桌面 Agent 这类功能必须 Pro 起步的正式订阅）。

## 八、隐私与安全：这件事 OpenAI 说得比较实

电脑操控类产品大家最担心隐私，官方这次给的说法比较明确：

- **屏幕视频和语音不存储**——实时流用完即弃，不留档；
- **不用 Skydive 数据训练模型**；
- **它只看见当前屏幕**、只在监听模式下听见声音；
- 但注意一个例外：**如果安全系统标记了可疑操作，文字记录、屏幕摘要和动作记录可能会被保留审查**；
- 危险动作有双保险：实时安全检查可以拦截操作，发消息、永久删文件这类动作会先暂停等你确认。

所以日常用没问题，但**涉及财务、密码、敏感文件的场景，别让它无人监督地跑**——这也是官方建议。

## 总结

- Skydive 是内建在 ChatGPT Mac 桌面应用里的实时电脑操控 Agent，GPT-6 家族驱动，实时视频流替代了旧的截图轮询——你开口，它动手；
- 官方数据：响应快 17-26 倍，OSWorld 2.1 单任务 11 分钟缩到 2 分钟（人类中位数 1.6 小时）；
- 真实用例已经跑遍四大场景：指挥 Codex 干活、屏幕当画布（画挂钟/当裁判）、软件跑腿（订票/填表/搭快捷指令/剪视频）、无障碍辅助（肌肉萎缩症患者纯语音剪片）；
- 语音/文字随时切换、话没说完就动手、中途可插话改需求、双击 Esc 随时叫停；
- **使用门槛：Pro 100（$100/月）起步，Plus 用不了**；Business Premium 全球可用；仅 macOS，EEA/英国/瑞士的 Pro 用户暂缓；
- 额度和 ChatGPT/Codex 共用：Pro 100 每周 5h / Pro 200 每周 10h / Pro 500 每周 25h（Fastest 2.7h）；
- 国内没国际卡的，Plus/Pro 代充走 [自助平台](https://littlemagic8.github.io/gptplus/purchase-gpt.html)，支付宝/微信付款，2-10 分钟到账。

## 参考资料

- OpenAI 官方公告：[Meet Skydive](https://openai.com/index/meet-skydive/)
- 官方帮助中心：[Skydive on Mac](https://help.openai.com/articles/20001745)
- Pro 档位说明：[About ChatGPT Pro tiers](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)
- 安全细节：[Skydive safety](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)
- IT之家：[OpenAI 推出 Skydive：语音操控电脑，速度比现有语音功能快 17 倍](https://www.ithome.com/1/041/825.htm)
- 小互：[OpenAI 发布 Skydive：开口就能操控整台 Mac](https://xiaohu.ai/article/openai-skydive)
- X 实测：[@Mileson07 超级峰——Skydive 保姆级教程与四大场景实测](https://x.com/Mileson07/status/2132704898563371235)、[Matt Shumer 首发实测（via GitTrend）](https://x.com/GitTrend0x/status/2132656995199070434)
- 社区讨论：[r/OpenAI 主帖（1.5K 赞）](https://www.reddit.com/r/OpenAI/comments/1ykvcc8/meet_skydive_use_your_computer_at_the_speed_of)、[MacStories 深度评测](https://www.macstories.net/stories/openais-skydive-redefines-computer-use-again)
- 本站相关：[ChatGPT Plus 限额与额度机制](https://littlemagic8.github.io/2025/05/12/chatgptplus-limit/)、[导出 ChatGPT 数据备份](https://littlemagic8.github.io/2025/08/14/how-to-export-gpt-data/)、[GPT-6 上手指南](https://littlemagic8.github.io/2026/09/23/how-to-use-gpt6/)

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
> GPT 代充直达：[https://littlemagic8.github.io/gptplus/purchase-gpt.html](https://littlemagic8.github.io/gptplus/purchase-gpt.html)（支付宝/微信付款，几分钟到账，无需账密）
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

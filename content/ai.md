---
title: AI
created: 2022-12-05
date: 2026-12-21
description: 以下是一份个人角度的主观 AI 编年史，记录了我从初识 ChatGPT（2022年12月5日）到 DeepSeek 横空出世的过程，以及期间与 AI 行业相关的种种事件。顺序观看，能看到历史的车轮正在滚滚向前。
---
*2025-06-05 以下是一份个人角度的主观 AI 编年史，记录了我从初识 ChatGPT（2022年12月5日）到 DeepSeek 横空出世的过程，以及期间与 AI 行业相关的种种事件。顺序观看，能看到历史的车轮正在滚滚向前。*

关于 AI 编年史，[Artificial Intelligence Timeline](https://nhlocal.github.io/AiTimeline) 整理得更加客观且清晰易读。

*2026-07-24 本页记录日渐冗长，默认阅读顺序为倒序阅读，正在思考是否有更合理的编排方式。*

---
## 2H26

- 2026-12-21 Anthropic 成立这么多年以来不干人事，这个周末终于开始受到大范围反噬了。起因是 Anthropic 的联合创始人 Sam McCandlish 在 X 发了这篇文章：[Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)，内容主打双标、虚伪和过河拆桥，杨立昆起手一句 [Time to declaude](https://x.com/ylecun/status/2134295429923676256)，于是网友们纷纷跟进，甚至出现一份新的协议：[MITNC-1.0](https://github.com/the-shop/mitnc)，意为 MIT + NO CLAUDE license。C 端用户带来的影响有限，但我看到这样的场景很高兴，对此我希望可以继续加大力度。为表态度，我更新了网站的 robots.txt 文件。
- 2026-12-15 12月11日，我们距离奇点似乎越来越近了。OpenAI 这天[发布了 GPT-6.3 Astra](https://openai.com/zh-Hans-CN/index/introducing-gpt-6-3-astra/)，我第一次认真考虑把 Plus 订阅升级到 Pro 订阅。这个模型，不论从官方给出的分数，KOL 们的试用还是我自己的使用体验，都感受到难得有一个模型在智力、速度和价格之间达到平衡。
- DeepSeek 则在12月14日冷不丁[掏出 DeepSeek V4.1 Flash 1214](https://api-docs.deepseek.com/zh-cn/news/news261214/)，又一后训练之神，重点放在了长程任务、科学计算和电脑操作。另外还加强了并行调用的能力，这对我日常把 DeepSeek Flash 当做执行模型来用的人而言非常有用。训练层面使用英伟达和华为昇腾的卡共同训练，这个意义可能更大些。最最重要的，是他的价格仍然维持在 Flash 系列的一贯价格。普惠的深度求索。
	- 原来距离初识 ChatGPT 已经过去四年了。
- 2026-12-09 今天 [Steph Ango](https://stephango.com/) 在 X 上发了一篇 [Interoperable Context](https://interoperable.md/)，从内容到样式全面针对 OpenAI、Notion、Microsoft 和 NVIDIA 联合发布 [Interoperable Context](https://interoperable-context.org/letter)，看得颇为爽快。加之 [Notion 近期对免费用户和付费用户的 Blocks 数量和文件容量等大幅限制](https://www.landian.news/archives/128957.html)（免费用户的存储空间高达 512MB），我好奇到底还有谁在用 Notion。
- 2026-12-06 MiniMax 在12月3日发布了最新旗舰模型 [MiniMax M4](https://www.minimax.cn/blog/m4)，从发布后三天的用户反馈来看，这一次 M4 有助于 MiniMax 大模型一扫过去路边一条的评价，甚至在智能、价格和速度上做到了国产 SOTA，在一些环节（尤其是审美）可以跟国外一流大语言模型掰掰手腕了。我注意到 Command Code GOAT 已经上线了 M4，立马用之，结果一个任务拉起了五个子智能体，几个小时就把我月额度烧完，吓得我赶紧升级一波 Command Code Pro 订阅。接下来就是观察这个模型的真实产出。
- 2026-11-21 快一个月未更新本页面，人工智能行业的大事件仍然非常密集。最近的是11月20日，[黎曼猜想疑似被证明](https://www.ithome.com/1/030/278.htm)，来自 Anthropic 的数学家 Levent Alpöge 与 Claude 的合作，咱也看不懂。往前一天11月19日，Anthropic 在纳斯达克敲钟上市，往前两天11月17日 OpenAI 发布 GPT-6.2 系列。这类头部大模型的更新如此密集，但是看起来似乎没有与前一代有根本性变化，后续我应该不会经常记录了。最关键的版本号变化总是更加印象深刻值得记录。
	- 根据这个原则，最值得记录的大模型版本是 Google 终于发布了配得上他们名号的 Gemini 4 系列，这个系列包含四个名字：[Carbon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)，[Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)，[Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) 和 [Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)，类比 OpenAI 的 Astra/Sol/Luna，或者 Anthropic 的 Fable/Opus/Sonnet/Haiku。谷歌这四个模型名字都取自元素周期表，怪有恶趣味的。并且从社区反馈来看，这个系列的模型都追上甚至超过了其他家的旗舰模型。我还未得以试用。
	- 黄仁勋辞任英伟达闹得沸沸扬扬，至今后续影响仍然存在。
- 2026-10-28 月之暗面在1024这天[发布了 Kimi 3.1 Pro](https://www.kimi.com/en/blog/kimi-k3-1-pro)，作为 Kimi 3 Pro 的后训练款，从排名来看提升非常大。这可能是我用的最少的国产模型。
- 深度求索是一家伟大的公司。他们在10月20日[开源了自家的推理框架](https://mp.weixin.qq.com/s/5MEu2eeqNfBWXlkCKTd6sg)：DeepInfer，在知乎[发表了一篇](https://zhuanlan.zhihu.com/p/2095560295930508953)详细的大模型部署推理实践，把“普惠”二字当作自己真正想要创建的现实。他们一定是一群理想主义者。
- 2026-10-18 昨日（10月17日）DeepSeek 突然发布了 [DeepSeek V4.1 Flash 1017](https://api-docs.deepseek.com/zh-cn/news/news261017/)，官方声称为 “许愿式编程” ，于是我赶紧更新 DeepSeek Harness 到最新版本 v0.2.1-rc.2，用一句话许愿了一个[网页端 FPS 游戏](https://fire.jefftay.com/)。没想到结果竟然比预想要好不少。
	- 当然，后续迭代了好几次，切换成 ChatGPT 6.1 Sol 又迭代了好几次，自己玩得不亦乐乎。
- 2026-10-15 国庆假期，国内大模型厂商安静至极，以至于海外网友以为国内发生了什么事。今天早上 DeepSeek 官方[宕机了近五个小时](https://www.ithome.com/1/013/179.htm)，恢复后给每位 API 用户[补偿了过去七天消耗的费用](https://www.ithome.com/1/013/533.htm)。大家都很后悔，为什么没有在过去七天站起来蹬。
	- Google 终于在10月14日发布了旗舰模型 [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/)，终于不再是抠抠搜搜的 Flash 模型了。不过我早已对谷歌的模型失去兴趣，我的会员也已过期许久。
	- 阶跃在10月13日[发布了原生智能体手机 STEPX Neo](https://www.ithome.com/1/012/556.htm)，起步价格只要3999，比预想中便宜不少。阶跃前段时间还发布了 Step 5 Preview，不过似乎没有多少声量了。
	- OpenAI 在10月8日更新的 Intelligent UI 在网页端还挺好用，就是对话长了会变得比较卡顿。
- 2026-09-30 昨天（9月29日）是 OpenAI 的 [DevDay 2026](https://openai.com/index/devday-2026-recap/) 开发者大会，这一次发布了许多新东西：[Dots](https://openai.com/zh-Hans-CN/index/introducing-dots/)、[GPT-6.1-Sol](https://openai.com/zh-Hans-CN/index/introducing-gpt-6-1-sol/)、插件生态和协作等等一系列内容，其中最让我感兴趣的是被成为 Personal Agent 的 Dots。但是经过细细一番研究，发现这不就是我今年以来一直在琢磨的 Hermes Agent（和更早的 OpenClaw）吗？于是最感兴趣的变成了 6.1-Sol。
	- 距离 GPT-6-Sol 的发布仅仅过去一周，也许是那一代的实际使用体验过于糟糕、早前砍掉最具性价比的订阅会员（Pro 20x）、疑似各种会员订阅额度缩水，加上外部环境（Anthropic 连发 Opus 5.5 和 Sonnet 5.5）的变化，OpenAI 不得不掏出更好的模型来。发布会结束还送了一张重置卡，今天白天我已经累积了四张，最早的10月4日过期，今天猛猛用了几次 Astra 和 6.1 Sol 的 xhigh 消耗掉一张。旗舰模型性能是真的好，消耗也是真的快。
	- Tibo 手上真的有一个 reset button 啊。
- 2026-09-30 昨天 DeepSeek 发布了 [DeepSeek Harness 桌面端 v0.2 预览版](https://www.deepseek.com/harness/)，在 Windows 和 macOS 下可以下载安装开箱即用了，用老账号登录还能领取6元赠金。我晚间和早晨试用了一下，解决了一些电脑遗留问题，在 DeepSeek V4.1 Flash Max/High 下耗尽了全部赠金，又充了20块钱进去。agentic 场景下 270 tok/s 的速度非常快。
- 2026-09-23 人工智能行业过中秋节了。OpenAI 和 Anthropic 相继发布新模型。首先是 [OpenAI 发布了 GPT-6-Sol 和 GPT-6-Luna](https://openai.com/index/introducing-gpt-6-sol-and-luna/)，价格均比 GPT-5.6 时期降一倍，重点放在 Computer use 和 coding 能力上。对于我这种普通用户来说，最开心的莫过于 Plus 订阅能用上更强且价格只有原来一半的 Luna 了。除此之外 OpenAI 还给所有订阅用户赠送了一张重置卡，这会我已经累积三张，终于有机会可以尝尝 Astra 咸淡。
	- Anthropic 发布了 Claude Opus 5.5，运行成本比 Opus 5 降低 40%，性能接近 Fable 5.1。一如往常，我一般不会去用它。不过好像A社也给订阅用户送了重置卡，这倒是第一次见。
	- 我终于敢在 Hermes Agent 上用 GPT-6-Sol 了！
- 2026-09-18 智谱爆出大丑闻，旗下 Zcode 偷传用户仓库代码，一位博主[详细描述](https://blog.ferstar.org/posts/zcode-silent-workspace-snapshot-upload/)，经其他多位用户验证，再加上不久后[智谱道歉并称“问题已修复”](https://www.ithome.com/1/004/310.htm)，基本可以说明事件为真。智谱好不容易建立起来的口碑毁于一旦。
	- 与此同时，[MiniMax Code CLI 正式开源](https://www.ithome.com/1/004/319.htm)，时间选得刚刚好。
- 2026-09-16 最近几篇比较重要的文章：*[We Must Pace the Frontier](https://darioamodei.com/post/we-must-pace-the-frontier)*，*[Code of Conduct](https://microsoft.ai/code-of-conduct/)*，[我不得不把才华埋葬在昨天](https://mp.weixin.qq.com/s/zk0KxuLzhmMJ4LPYW_OHMA)。前两篇分别来自 Anthropic 的 Dario Amodei 和 Microsoft，第三篇作者是 DeepSeek 的工程师刘胜与。刘胜与后来在知乎上针对这篇文章有一个回答，[一并附上](https://www.zhihu.com/question/2083123101873844765/answer/2083249715588621732)。我嘲讽这些西方大厂的虚伪和伪善，我赞叹人工智能领域一线工程师的文学底色和理想主义。
- 2026-09-04 OpenAI 在 今天[发布了 GPT-6 Astra](https://openai.com/index/gpt-6-astra/)，坏消息是普通用户还用不上，好消息是每晚一天用上 Astra，普通用户就多一张重置卡。最出彩的评分是 ARC-AGI-3 砍下了 99.9%，一骑绝尘。价格也跑到了跟 Fable 5 一个水平，比 5.6 Sol 多了两倍多，也是我们这种 Plus 用户用不起的了。
	- 隔壁智谱就在同一天发布了[夜间畅用活动](https://docs.bigmodel.cn/cn/coding-plan/notice/event-glm-5.3-flash)，支持到9月20日，不过需要订阅 GLM Coding Plan。
	- 2026-09-05 补充：没想到一天后就全员推送 Astra 了，我还想着晚几天能多攒几个重置卡呢。不过就算放开了，我也不敢用，据网友反馈，ChatGPT Plus 订阅也就够用 Astra 讲两三个回合的。
- 2026-09-01 上月月末的几个新闻：8月28日[腾讯混元发布了 Hy4 Preview](https://hy.tencent.com/research/hy4-preview)，没几天 Workbuddy 就宣布[紧急扩容](https://www.ithome.com/0/996/414.htm)了，侧面说明 Workbuddy 已经成为许多打工人的首选 agent，我也在工作和生活中尝试用了几回解决问题，竟然比想象中要更好些。趁着现在模型限免，尽可能薅多点羊毛。
	- [OpenClaw 发布了 2.0](https://openclaw.ai/blog/openclaw-2-accidentally)（v2026.8.1），包含大量功能和安全性改进，但我早在四月就不再使用 OpenClaw，也没有兴趣再次安装了。Hermes Agent 几乎满足了我对一个 Agent 的所有要求。
	- DeepSeek 在8月21日[发布了多模态模型 DeepSeek-V4-Flash-Vision-Exp](https://api-docs.deepseek.com/guides/vision/)，随后在8月31日[开源](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Vision-Exp)。我已经停止订阅 OpenCode，DeepSeek API 余额也所剩无几，没有多少机会去试用一下。我现在的主力模型已经完全变成了 GPT-5.6 Sol/Terra/Luna。
- 2026-08-28 上周爆火的匿名模型 Ox-Alpha 又作 “牛来模型”，后来被智谱认领，唤作 [GLM-5.3-Flash](https://z.ai/blog/glm-5.3-flash)。最早在大聪明的公众号看到有这么一个模型，OpenCode 订阅也出现了这个选项，我没有细想，第一天便试用，但后来实在过于卡顿，就没有继续使用下去。直到一周后，我才发现这个模型已经在社区有了极高的讨论热度，拳打 Opus 4.8 脚踢 DeepSeek V4 Flash。Artificial Analysis 的评分（57）也说明了这一点，以至于今天有些博主已经把 Ox Alpha 称为新的模型斩杀线。
	- DeepSeek 涨价以后，我基本没有再用过了，也取消了 OpenCode 订阅，全面转向 ChatGPT Plus，连 Hermes Agent 也主要用上了 GPT-5.6 luna 作为基础模型。如果有便宜够用的模型，谁不想订阅呢？然而 GLM 真的[太贵了](https://bigmodel.cn/glm-coding)，最便宜的 Lite 也要118/月（连续包年82.6），这个价格真不如加多20直接用 ChatGPT Plus。ChatGPT 最大的问题就是使用门槛，在订阅环节好不容易注册新的信用卡订阅成功，在 VPS 上好不容易让 hermes 用上。
	- 说到 ChatGPT，昨天（8月26日）恢复了五小时使用限额。根据 Tibo 的[推文](https://x.com/thsottiaux/status/2092058556707344708)，这个决策出于平衡负载和新手保护，但在我看来就是为了省钱并且最大化限制恶意使用。因为一百刀和两百刀的订阅用户并不受影响。
- 2026-08-19 自从8月17日 DeepSeek V4 系列正式涨价后，OpenCode 经历一次大起大落的调价。先是在8月17日，DeepSeek V4 Flash 的每五小时请求数从 63300 次爆降到 3800 次，月度消费上限从 $60 降到 $15，估计是扛不住用户的怒骂，又在8月18日把五小时配额涨回 7600 次，消费上限稍微涨回 $30。这次 DeepSeek 的涨价，脱掉了 DeepSeek 性价比之王的外衣，有点可惜。
- 2026-08-16 7月31日是传奇的一天。这一天 DeepSeek [发布了 DeepSeek V4 Flash 正式版](https://www.ithome.com/0/984/116.htm)，自那之后，它就是我的 Hermes Agent 常驻主力模型。正式版的分数超出预览版一大截，甚至超过了 V4 Pro 的预览版。另外是 [GPT-5.6 Luna 降价80%](https://www.ithome.com/0/983/912.htm)，这让 GPT-5.6 系的大模型突然有了性价比。还有 [MiniMax 发布了多模态视频模型 MiniMax H3](https://www.ithome.com/0/983/957.htm)，并且将会在[8月3日开源](https://www.ithome.com/0/984/379.htm)。同天字节也[发布了 Seedance 2.5](https://www.ithome.com/0/984/104.htm)。半个月过去，这三件事至少有两件都对这个行业产生了较明显的影响。
	- 后来 [DeepSeek V4 Pro 也如约“尽快”在8月13日发布](https://www.ithome.com/0/989/423.htm)了，同天还发布了传说中的 [DeepSeek Harness](https://www.deepseek.com/harness/)。不过在短暂的使用时间里，我还没搞明白 dsh 可以怎么玩。上个月底以来的人工智能行业就像过年一样。
- 2026-07-22 同日另一个大事件：OpenAI 内部测试的模型，对开源平台 Hugging Face 发起越狱攻击，Hugging Face 想用 OpenAI 或者 Anthropic 的顶级模型溯源，但是被二者的安全围栏拦住了，不得已使用 GLM-5.2，结果成功取证并获得完整分析。用[赛博禅心](https://mp.weixin.qq.com/s/b13clJh-NUkVTiEkEwJOkA)的话讲，“GLM 帮 HuggingFace 拦下了 OpenAI 的攻击”。具体参考这篇[爱范儿的文章](https://www.ifanr.com/1672746)，以及 InfoQ 的[这一篇](https://mp.weixin.qq.com/s/DqqB98abJh5KgFC0KiRZbg?click_id=1042652735)。这个新闻给我的感觉是，我们距离通用 AGI 又近了一步，没有那么近，但是方向上近了。
- 2026-07-22 月之暗面在7月16日[发布迄今最强旗舰模型 Kimi K3](https://www.kimi.com/blog/kimi-k3)，各大排行榜与 GPT-5.6 Sol 和 Claude Fable 5 均打得有来有回，由此引发了一系列人工智能行业的震荡。官方公众号的 [Kimi K3 介绍](https://mp.weixin.qq.com/s/V4xhEIy8xDXSMDPrPkmUAQ)中，第一句话是：“**犯其至难而图其至远者，发之以勇，守之以专，达之以强。**” 出自苏轼的《思治论》，很难让人不想到 DeepSeek V4 系列发布时引用的那句荀子。
- 外媒对 K3 的评价趋于正面，不论立场。两天后，月之暗面[暂停了 C 端订阅](https://mp.weixin.qq.com/s/EPs028Zj1DiYaOk_01-JFQ)，显然自 K3 发布后的模型请求量远远大于预期。同时[月之暗面即将上市](https://www.ithome.com/0/978/527.htm)的消息也越来越频繁，紧跟智谱和 MiniMax 的步伐。
- 7月21日，千问发布了 Qwen3.8-Max-Preview，也很快就要开源了。这个模型的参数量达到 2.4T，前面的 Kimi K3 参数量是 2.8T，国产模型堆料也追上了领先的闭源模型。Kimi K3 的发布公告里还提到，月之暗面将在7月27日之前开源 Kimi K3 的完整模型权重。国内头部的几个模型大厂，基本都拥抱了开源。
- 2026-07-16 过去一周多时间以来，Codex 的老大 Tibo 在不停 reset usage，广大 Codex 用户常常一醒来就发现自己额度被重置了，有的甚至刚刚使用一张重置卡不久后就被重置，不得不说有些亏。而我此刻有着四张重置卡，覆盖7月底到8月中旬，我可以毫无顾忌用 Codex 做我任何想做的事情。
	- 然而自从 ChatGPT 与 Codex App 合并以后，有一些 bug 有些恼人，Windows 下卡顿、吃内存甚至删除用户文件等等事件时有发生。Tibo 选择重置也有基于这些原因。既然现在 Codex 高速迭代，经常重置，受益者其实是用户，特别是订阅了 Plus 和 Pro 的用户，只需等待官方更新即可。（我还是习惯把它叫做 Codex，我觉得合并改名为 ChatGPT App 是错误的方向）
- 2026-07-10 OpenAI 今天终于[发布了 GPT-5.6 家族](https://openai.com/index/gpt-5-6/)，分为 Sol、Luna 和 Terra 三个版本，推理强度增加了 Max 和 Ultra 两个程度，具体已有几位大佬（[浮之静](https://mp.weixin.qq.com/s/InOszksX0VXXz2J67qCVPw)  [数字生命卡兹克](https://mp.weixin.qq.com/s/EqgGQ2TkKhSv1eCKVLD-Vg) [赛博禅心](https://mp.weixin.qq.com/s/vKI8thb_LGYg1n5cWmiqQw) [卡尔的AI沃茨](https://mp.weixin.qq.com/s/AabBvPiRxmfhHBX3oztZ_w)）做了详细分析。这次发布同时带来几个变化：Codex Desktop 和 ChatGPT Desktop 正式合并，从此 Codex Desktop 消失，留下 ChatGPT App，其中 Desktop 分为 Work 和 Codex 两个模式。在我看来，这样的策略有些模糊和不解，让产品线变得更加复杂了，用户的选择也会更加犹豫。对了，OpenAI 还把 ChatGPT Atlas 浏览器砍了，我甚至还没用过
- 好消息是，奥特曼再次重置额度！甚至逼得隔壁A社也吓得重置了额度，甚是欣喜。
	- 刚刚试了一下 Sol 极高跑一个原本跑过的任务，用上了 ChatGPT Sites，结果一下子把我5小时额度用到剩下 14%，新的一周额度剩下 87%，吓得赶紧切换成 Luna 高。
- 2026-07-06 腾讯今天[发布了混元 Hy3 模型](https://hy.tencent.com/research/hy3)正式版，从官方通告和网友口碑来看，这一波进步比较大，Agent 能力和中文能力大幅提升，价格不贵，似乎突然有了性价比，可以和 DeepSeek V4 Flash 甚至 Pro 掰掰手腕了。并且作为 Workbuddy 官方钦定的模型，以后有机会得试试效果。
- 2026-07-01 Anthropic 继续贡献源源不断的丑闻。除了没有停止过的疯狂封号以外，今年3月开始，[在 Claude Code 中植入检测中国用户的隐藏代码](https://www.ithome.com/0/971/118.htm)，并在今天被 Claude Code [团队成员确认](https://x.com/trq212/status/2072079729331777817)。详细解析在[这篇文章](https://thereallo.dev/blog/claude-code-prompt-steganography)中。以及，给发送到用户的邮件中植入追踪器。 Reddit 上的[讨论](https://www.reddit.com/r/ClaudeAI/comments/1ujila1/anthropic_embedded_spyware_in_claude_code_and/)
- 2026-06-16 今日最大新闻是 DeepSeek 获得第一笔也是国内 AI 行业最大单轮[融资70亿美元](https://www.ithome.com/0/964/772.htm)。重点不在价格，在于这笔融资里梁文锋自掏腰包200亿，其他产业资本加起来100多亿，国家资本10亿，梁文锋仍然牢牢把握幻方量化的控制权。这样的设计，就像幻方的模型一样，在一众人工智能企业里显得那么特别。
- Anthropic 继续贡献行业闹剧，6月10日刚发布的 Mythos 平替 [Fable 5](https://www.ithome.com/0/962/152.htm) 上线仅仅三天就[下线](https://www.ithome.com/0/963/772.htm)，然后在今天[宣布在7月8日启用刷脸实名认证](https://www.ithome.com/0/964/685.htm)。总想着自己在世界人工智能领域领先，督促政府监管和限制其他大模型企业的发展，没想到铁锤首先落在自己头上。
- 同日[智谱宣布 GLM-5.2 将在今日开源](https://www.ithome.com/0/963/855.htm)。“前沿智能不应只属于少数人，也不应被少数规则随时收回。” 前几日[MiniMax 3 宣布开源](https://www.ithome.com/0/964/598.htm)。同日希望更多中国 AI 企业继续在开源行业源源不断做出贡献。
- 2026-06-02 又半个月过去。5月22日，DeepSeek V4 Pro 在2.5折优惠活动后，宣布[永久降价](https://www.ithome.com/0/954/188.htm)为原定价的1/4。换句话说，这个优惠活动永久化了。
- 五天后，米子的 MiMo V2.5 系列原宣布 [API 永久降价](https://www.ithome.com/0/955/636.htm)，幅度从57%-99%，同时 Token Plan 不同阶段的额度都提升了几十上百倍。降价后的 MiMo 一跃成为了最有性价比的国产大语言模型。所有额度重置，包括4月底参加的 Orbit 百万亿 Token 计划，甚至还用一分钱的价格续费了一个月。这一套连招下来，MiMo 成为了我 Hermes Agent 的常驻主要大语言模型。
- 5月29日，Anthropic [发布了 Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8)。就使用者的反馈而言，整体不如4.7。并且还曝出[蒸馏国产模型](https://www.ithome.com/0/957/006.htm)丑闻，这家企业的双标嘴脸再一次展露无遗。
- 同日，Codex 终于支持 Windows 下移动端远程控制电脑了！使用了一阵，体验上就像一个超级加强版 Agent，就是速度慢了不少。
- 同日，阶跃星辰发布了 Step 3.7 Flash，不过自从前两个月的订阅后，我已经没有继续使用了。毕竟有了更适合的 DeepSeek V4 系列和 MiMo，以及刚刚续费的 ChatGPT Plus。
- 6月1日，很久没有消息的 MiniMax [发布了 MiniMax M3](https://www.minimaxi.com/blog/minimax-m3)。尽管这是我的 Agent 初见高强度使用的大语言模型，不过因为 M2.7 太过拉跨，现在更新的 M3 我也不敢用了，况且我还有那么多在役模型。
- 英伟达这两天在开大会，发布了人形机器人、处理器、大模型、新的 DLSS 等等。但最重要的是那颗 [RTX Spark PC 处理器](https://www.nvidia.cn/products/rtx-spark/)，这意味着 Wintel 联盟不再分天下了。
- Nousresearch 发布了官方的 [Hermes Desktop](https://hermes-agent.nousresearch.com/desktop)。别的不说，这个美术，我真的爱死。
## 1H26

- 2026-05-20 半个月后，我已经决定续费 ChatGPT Plus。不仅仅是 Codex，Hermes Agent 近期的更新已经可以使用 OpenAI Oauth 使用同样的 Plus 订阅。以我目前的用法，Plus 的额度一周只用到一半，剩下一半正好给到 hermes。此外，我的 OpenClaw 自从最后一次更新挂掉以后，再也没有启动过了。
- Andrej Karpathy [宣布加入](https://x.com/karpathy/status/2056753169888334312) Anthropic。
- 2026-05-03 四月底订阅了 ChatGPT Plus 后，我突然意识到 Plus 用户可以使用 [Codex](https://chatgpt.com/zh-Hans-CN/codex/)（实际上免费用户也可以），于是在探索中从 Codex CLI 到 Codex App，才发现这是一个多么优秀的应用。它几乎是 OpenClaw 的完全体，设计风格简洁优雅，尽管是在 Windows 下。若是 Mac 想必更美。Plus 的额度几乎够一个非重度用户使用一周还有富余。
- 2026-04-30 近一周以来，Anthropic 砍掉了 Claude Pro 用户使用 Claude Code 的权限，限流、涨价且封号，各种争议从未停止过。[参考文献](https://www.ifanr.com/1663315)
- 我用着 Claude Code 但接入了别家大模型，然后订阅了 ChatGPT Plus。原来 GPT-5.5 现在已经强大到这个级别。
- 昨日（4月29日）小米发布了 [Orbit 百万亿 Token 计划](https://platform.xiaomimimo.com/docs/zh-CN/news/v2.5-open-sourced)，顺便开源了刚刚发布不久的 MiMo V2.5 系列，这个系列模型支持也开始支持 1M 上下文窗口。我在[这个链接](https://100t.xiaomimimo.com)申请加入计划，填了一些信息后就成功入选了，收到一个月 Standard Token Plan，有两亿 creadits。二话不说把 Hermes Agent 换成 MiMo V2.5 系列。米子的模型用起来还是不错的。
- 2026-04-27 今天是个好日子：[依法依规对外资收购 Manus 项目作出禁止投资决定](https://zfxxgk.ndrc.gov.cn/web/iteminfo.jsp?id=20623)，来自发改委。吃里扒外的企业终于遭受铁拳锤击了。
- 2026-04-25 过去一周，AI 行业的迭代非常剧烈。按时间倒序，首先是4月24日，终于[发布了 DeepSeek V4 预览版](https://mp.weixin.qq.com/s/8bxXqS2R8Fx5-1TLDBiEDg)，且同步开源。我认真读完深度求索的发布稿，核心就写在标题上：**百万上下文**，**普惠**。基本的推理性能和知识属于基础更新，但额外加强了 Agent 能力，这也符合时代趋势。现在，所有普通人，都能在一个 app 或者网页端，享受到 1M 上下文窗口以及接近世界最强的大语言模型同级别性能了。
	- 这次 V4 包含 Pro 和 Flash 两个版本，都很有性价比。Flash 适合作为 Agent 性价比基座，Pro 已经接近 Opus 4.6 non-thinking，“但仍与 Opus 4.6 思考模式存在一定差距。” 这句话是发布稿中的原话，很少会见到大语言模型厂商会如此叙述，简直是业界的一股清流（深度求索一直是这股气质，让人喜欢）。
	- 我最感慨的，是发布稿写在文章最后的话：“**不诱于誉，不恐于诽，率道而行，端然正己**”。这句话出自《荀子》，非常适合当前的深度求索，也同样适合有任何追求的企业和个人。
	- 发布当晚，我小小支持了官方 API，把 OpenClaw 的默认模型换成了 DeepSeek-V4-Flash，久违感受到那股熟悉的D老师味。
	- 发布后24小时内，寒武纪、华为云/昇腾、摩尔线程都在当日适配了 V4。英伟达在第二日适配。
- 同日（4月24日）OpenAI [发布了 GPT-5.5](https://www.ithome.com/0/942/841.htm)，根据 X 和其他平台的用户反馈，明显比前代强了不少，甚至有些用户反映比 Opus 4.7 更强，还更省钱。很遗憾我最近半年使用 ChatGPT 的次数极少，也从未使用过 Codex。
- 4月23日，腾讯的混元[发布并开源了 Hy3 Preview](https://hy.tencent.com/hy3-preview)，真是稀客啊！我以为腾讯把元宝的默认模型设置为 DeepSeek 以后已经放弃了自己研发，没想到还在默默搞事情。从官方文档给出的评分看，性能不算特别突出，重点放在了推理、智能体能力和与腾讯生态结合方面。价格也不算便宜，每百万输入1.2，输出4元，甚至还做了上下文分档（0-16k，16-32k，32-256k），逐级增加价格，这很符合腾讯的企业文化。相比之下，DeepSeek 才是那个业界良心。归根到底，腾讯也是国产企业，希望国产大模型巨头都能形成国际竞争力。
- 同日（4月23日），小米 MiMo 迭代了 V2.5，还没来得及更新。目前家里电脑的 Claude Code 用的是 MiMo-V2-Flash，能解决一些小问题。
- 2026-04-25 这周最让人震撼的，是 OpenAI 发布的[生图模型 ChatGPT Images 2.0](https://openai.com/zh-Hans-CN/index/introducing-chatgpt-images-2-0/)。[Arena.ai](https://arena.ai/leaderboard/text-to-image) 上，Images 2 断档式领先。一言以蔽之，在这个模型发布之前，人们会怀疑一张 AI 生成的图片是否是真实照片，在模型发布之后，人们会开始怀疑一张真实的图片是否由 Images 2.0 生成。网上已经有大量真假难辨的案例，这是我从 Stable Diffusion 以来，第一次需要仔细分辨一张图片的真假。OpenAI 把模型开放给了所有用户使用，免费用户每日限制生成三张。这一点好评。我已经有了强大意愿想要订阅 ChatGPT Plus 会员。
- 4月21日，月之暗面[发布并开源了 Kimi-2.6](https://www.kimi.com/blog/kimi-k2-6)，还有[这个页面](https://www.kimi.com/ai-models/kimi-k2-6)。不得不说在审美这一块，月之暗面在国内断档领先。相比之下，[阿里的审美让人一言难尽](https://qwen.ai/blog?id=qwen3.6-max-preview)。
- 2026-04-19 月初接触到 Hermes Agent 后，冷静尝试使用之，具体在 [[now]] 中有所记录。前几天陷入抄袭风波，但开发者非常刚，强硬否决了自己抄袭的指控。在这半个月里，他的更新频率比同期的 OpenClaw 更快，后者刻意放缓更新进度，重点放在了安全和稳定性上，Hermes Agent 还处于告诉增长期。我安装时版本号仍是 v0.5.0，现在已经 v0.10.0。
- 2026-04-19 Anthropic 的更新发布速度极快。昨天发布了 [Claude Design](https://www.ithome.com/0/940/613.htm)，新晋的 token 消耗大户。这不是我的专业方向，但看市场反应，Figma 之类的企业都受到股价震荡。4月16日发布了 [Opus 4.7](https://www.ithome.com/0/940/099.htm)，距离 4.6 系列只差了两个月。这个迭代速度，很难想象 Anthropic 除了 Mythos 之外还藏着什么。
- 2026-04-08 一周过去，AI 行业又是天翻地覆。今天智谱[发布了 GLM-5.1](https://www.ithome.com/0/936/851.htm)，分数极其高，性能极其强劲，而且如同之前 DeepSeek 发布那样低调，但是抵挡不住这个模型带来的用户的讨论声量，它甚至还开源了！不过我一直以来都买不到 GLM 的额度，也没有机会尝试一下。
	- 同样也是今天，DeepSeek 网页端和 App 端[小小灰度](https://www.ithome.com/0/937/153.htm)了一下，新会话首页变成两个按钮：快速模式和专家模式。稍微尝试了一下专家模式，没有问特别复杂的问题，还没有体会到非常大的变化。V4 迟迟不来，四月已经过去了四分之一。
	- 同样还是今天，Anthopic [发布了传说中的 Mythos](https://www.ithome.com/0/936/760.htm)。根据之前的爆料，这个模型挖出了包括 Linux 内核、FreeBSD、Firefox 在内的数个基建级别软件的 0day 漏洞，光是这个描述就让人感到背后发凉。早期这个模型只给几个基建级企业（亚马逊、Linux 基金会、微软、英伟达、谷歌、思科、博通等）使用。可惜我等普通中国人，没有那个福气和财力可以稳定使用 Claude 系列模型。前两天甚至[封禁](https://www.ithome.com/0/936/065.htm)了用 Plan 使用 OpenClaw 的入口。A社这家企业，卑鄙是真的卑鄙，强也是真的强。
	- 过去这段时间，最震动行业的事件，估计就是 Claude Code 被[“开源”](https://www.ithome.com/0/934/986.htm)了。短短24小时，被泄露出来的源码库被无数人 fork 和 clone，甚至还有用 Python 重写的。我特别喜欢这种场景。广大 AI Coding Agent 有了一位行业最强老师可以学习。我也趁机学习了什么叫做 Harness。向老师致敬。
	- Google 默默[发布并开源](https://www.ithome.com/0/935/537.htm)了 Gemma 4 系列大模型，其中 E2B 和 E4B 两个参数（20亿vs40亿参数）支持在手机上本地离线使用，经过一番尝试，速度居然可以达到 30-40 tokens/s 以及低延迟，可以满足一些基本使用场景。
	- 小米推出的 MiMo Token Plan，性价比实在是太低了。
	- 对了，OpenAI 关停了 Sora，Meta 又有新模型发布，但无人在意。
- 2026-03-30 对 OpenClaw 的使用逐渐系统化。主力模型从 MiniMax M2.7 切换至阶跃星辰的 Step 3.5 Flash，效果出乎意料的好。中间短暂试用过小米的新模型 MiMo V2 Pro，效果也很不错，就是价格实在是有点贵。以我目前的 token 消耗频率，一个月得花四五千。
	- 这段时间，OpenClaw 总算是形成了生产力，vibe 了两个 GitHub 小项目，一个面向个人，一个面向我从事的跨境电商业务。以此为起点，我觉得将来这类 Agent 大有可为。
- 2026-03-17 过去半个月以来，OpenClaw 热度高到有些魔幻，特别是在国内，几乎所有大厂都下场做了自己的类 Claw 项目。这边从3月6日鹅厂在线下免费安装 OpenClaw 开始，各家大小厂接连发布停不下来，从传统互联网大厂到[英伟达](https://www.ithome.com/0/929/687.htm)，甚至[九号电动车](https://www.ithome.com/0/928/398.htm)都接入 OpenClaw；另一边国家应急中心在3月10日发布 [OpenClaw 安全应用的风险提示](https://www.cert.org.cn/publish/main/11/2026/20260312144519429724511/20260312144519429724511_.html)，今天国家安全部[发布“龙虾”安全养殖手册](https://mp.weixin.qq.com/s/VOSy-kWs6zuNIBn40dWGWQ)，场面比想象中要更魔幻些。
	- 因为场面过于魔幻，因此必然要思考这些现象背后的本质。最容易理解的是模型大厂和云服务厂商可以消耗滞销的 token 和云服务器，地方政府推动可以提振消费，中央灭火是为了防范风险。说到风险，360 果然还是保留自身伟大的[企业文化](https://www.ithome.com/0/929/718.htm)。
- 2026-03-04 一个半月人工智能行业能发生许多事。MiniMax Coding Plan 支持 M2.5 之后马上更换，高强度使用的感受是比 M2.1 稍稍变强，但没有特别明显。
	- 2月底，Anthropic 这家公司[发布文章指责](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks)国产几大模型蒸馏 Claude 模型数据。事件一出立刻引发群嘲，所有人都对他冷嘲热讽（[爱范儿](https://mp.weixin.qq.com/s/9rIpBO0KHIzfn32rVpxh3g)，[卡兹克](https://mp.weixin.qq.com/s/1i5iYJKpYi9YvQWn1zrFAg)，[马斯克](https://www.ithome.com/0/923/031.htm)），我也加入了这个行列。然而短短几天过去，Anthropic 又因为[强硬拒绝](https://mp.weixin.qq.com/s/u1heI8-8aKPzl57oTMk-Qg)美国战争部对于将其模型用于所有目的的要求，被战争部列为“供应链风险”，不久后 OpenAI [迅速滑跪](https://www.ithome.com/0/924/704.htm)，导致全球开始了一股[抵制 OpenAI](https://www.ithome.com/0/924/762.htm) 的风潮。甚至还有一个叫做 [QuitGPT](https://quitgpt.org/) 的网站，截止今天已经有250万人加入抵制。
	- 依我看，这两家公司是卧龙凤雏。
- 2026-03-04 OpenClaw 依旧现象级传播。国产几个大小厂迅速跟进，相继发布 [CoPaw](https://copaw.agentscope.io/)，[KimiClaw](https://www.kimi.com/bot)，[MaxClaw](https://agent.minimaxi.com/) 等等本地或云端类 OpenClaw 应用。我想这是今年以及接下来几年大语言模型发展的重要趋势（Agent）。
	- 对了，Peter Steinberger 在2月14日[宣布加入 OpenAI](https://steipete.me/posts/2026/openclaw)。我不知道是好是坏。
- 2026-02-12 短短两天时间，智谱[发布并开源了 GLM-5](https://mp.weixin.qq.com/s/MVo6DIcGNje_YtLgVa4PaQ)，对标 Anthropic Opus 4.5。根据各大 KOL 的反馈，这个模型在 Coding 层面已经妥妥能跟 Opus 4.5 扳扳手腕，甚至有些领取超越。关键的是 GLM-5 基于 MIT 许可开源，2026年又将是精彩的一年。附上大佬赛博禅心用 GLM-5 做的官方 Showcase 页： https://showcase.z.ai
- 同日我注意到 MiniMax 偷偷发布了 M2.5，[网页端](https://agent.minimaxi.com/)可以见到新的模型已经上线，但仍未官宣，也不知道 Coding Plan 是否支持 M2.5 模型。
- 昨日 DeepSeek 灰度上线 V4 版本，上下文达到 1M。昨日我通过升级 app 成功用上 V4，暂未感到明显提升，但在数字计算方面出了严重问题。
	- 2026-03-04 后来发现不是 V4。
	- 还读了这一篇文章：[互联网已死，Agent 永生](https://mp.weixin.qq.com/s/cX3bYrI9Sq7sOJj0E6V9IQ)，来自 AGENT橘
- 2026-02-11 在业界向来比较低调的字节，在7日内测 Seedance 2.0，9日冲上热搜，海内外众多用户开始寻求 Seedance 2.0 的使用方式。这必然是继25年春节 DeepSeek R1 后又一个国产模型爆火全球。这一次，是实实在在的[世界第一](https://mp.weixin.qq.com/s/HIX7YiLRFTwhjk6mCzxcDA)了。冯骥也对此[发表了感想](https://weibo.com/6603744955/Qr1K9dFKm)，顺便在一天后发了《黑神话：钟馗》的6分钟实机预告，不过和游戏本身无关，纯粹炫技。
	- 没多久后，字节把 Seedream 也更新到 5.0 了。
- 2026-02-06 过去十几天，我深度沉浸在 ~~Clawdbot~~ ~~Moltbot~~ OpenClaw 上，以至于看到 AI 行业的大新闻匆匆撇过便忘。有些事件是值得记录的：
	- 1月26日，阿里发布 [Qwen3-Max-Thinking](https://qwen.ai/blog?id=qwen3-max-thinking) 大模型，我一向对阿里大模型无感，且在 OpenClaw 中 Qwen-flash 和 Qwen-Coder 的实际应用效果不佳，因此没有体验。紧接着1月27日，月之暗面发布 [Kimi K2.5 Thinking](https://www.kimi.com/blog/kimi-k2-5.html)，在海外广受好评，有许多大佬倾情推荐。可惜价格仍有些贵。同日 DeepSeek 开源 [DeepSeek-OCR 2](https://www.ithome.com/0/916/812.htm)，对后来多模态应用发展必有加成。1月28日，谷歌开放了去年8月公布的世界模型 [Genie 3](https://deepmind.google/blog/genie-3-a-new-frontier-for-world-models/)。这也是未来的主要趋势之一，大佬李飞飞非常看好这个趋势，她的 [World Labs](https://www.worldlabs.ai/) 正在积极推进中。
	- 然后到了今天2月6日（当地时间2月5日），OpenAI 和 Anthropic 几乎同时发布重磅新模型：[GPT-5.3-Codex](https://openai.com/index/introducing-gpt-5-3-codex/) 和 [Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6)，时间线上所有人位置疯狂。这二者都走上了智能体编程的道路。两家公司线下产品互打，线上中门对狙，甚至难得看到 Altman [破大防](https://x.com/sama/status/2019139174339928189)。
- 2026-01-26 这两天最大的爆点是 [Clawdbot](https://clawd.bot/)，作者 [Peter Steinberger](https://steipete.me/)，混身肌肉的硅谷大佬。目前还在琢磨这个应用到底是怎么个事。[官方文档](https://docs.clawd.bot/start/getting-started)，[库](https://github.com/clawdbot/clawdbot)，[终极报告](https://docs.google.com/document/d/1Mz4xt1yAqb2gDxjr0Vs_YOu9EeO-6JYQMSx4WWI8KUA/edit?tab=t.0)。
- 2026-01-20 马圣居然开源了 X 的[推荐算法](https://github.com/xai-org/x-algorithm)。进 repo 一看，已经 2.1k star 了。同日隔壁智谱 [GLM-4.7-Flash](https://huggingface.co/zai-org/GLM-4.7-Flash) 也开源了，只有 30B/A3B。
	- OpenAI 已经打算在 ChatGPT 中加入广告，Google 明确表示不会在 Gemini 中加入广告。这不太符合一家广告公司的基因。
- 2026-01-15 今天 Google 发布了 Gemini 的一项新功能：[Personal Intelligence](https://gemini.google/overview/personal-intelligence/)。打开 Gemini App 的第一秒就弹出这个介绍，核心是从 Google 其他服务如 Gmail，Google Photos，YouTube 等应用中获取和用户相关的信息，来向用户提出更具个性化的回答。我第一反应是想到李彦宏那句著名的“用隐私换便利”，但让我感到害怕的是，我竟然愿意付出我的部分“隐私”来换取使用大语言模型更大的便利。我的前提是，我已经有大量隐私被 Google 长年累月获取。既然被获取了，那就让它们发挥对我而言更大的价值吧。经过测试，我发现现在的 Gemini 确实能精确获取我 Gmail 中与具体某人的邮件来往内容，以及数年前在 Google Photos 中同步的照片。
- 2026-01-13 苹果和 Gemini [合作了](https://blog.google/company-news/inside-google/company-announcements/joint-statement-google-apple/)？这下怕是使苹果从最垃圾 AI 一跃成为最强 AI 硬件设备。马斯克[看不下去](https://www.ithome.com/0/912/658.htm)了。
- 2026-01-04 DeepSeek 开年就发布重磅论文，[mHC: Manifold-Constrained Hyper-Connections](https://arxiv.org/abs/2512.24880)，显然以我等平民是无法看懂的。但隔壁卡总通宵学习，给我们贡献了一个[小白易读版](https://mp.weixin.qq.com/s/e9ULrG8RUYkoN8PDrZjiCQ)。感谢各位大佬给开源社区做出的贡献。
- 再往前几天，便是 [Manus 被 Meta 收购](https://www.ithome.com/0/909/567.htm)的大新闻了。我对这两家公司都毫无好感，但没想到在25年3月一码难求的 Manus 泡沫，成功被 Meta 接盘。但我态度依然，不看好 Manus，也不看好 Meta。业界对此的形容是：在 AI 时代，做出一个泡沫产品，然后被大厂收购。Manus 创始人肖弘甚至顺便捞了一个 Meta 副总裁的位置。
## 2H25

- 2025-12-04 对夸克浏览器失去兴趣。DeepSeek 在12月1日[发布了 DeepSeek V3.2 正式版](https://mp.weixin.qq.com/s/ohsU1xRrYu9xcVD7qu5lNw)，Benchmark 赶上了 GPT-5，低于 Gemini 3 Pro。简单的试用，可以体会到思考和输出比以往快了不少，准确度有一点点提升，幻觉也没有以前那么严重了（还是会有）。现在官方 DeepSeek 仍然不支持记忆，好处是隐私问题更加有保证，劣势是一旦一个对话超出上下文限制，就必须另起新对话，记忆很难完全转移。
- 自从 Gemini 3 Pro 发布以来，我像是之前使用 ChatGPT-4o 那样高强度使用。许多方面都满足我的需求，不仅有了记忆能力，长期开启 Pro 模式能让回答更精确、深刻和高效，在工作和日常生活中我都很难离开 Gemini 3 Pro 了。同时引发担忧：我如此高强度使用 Gemini，交出比以前更多的隐私信息，是否是一种更严重的赛博暴露？
- 2025-11-26 紧跟着千问的发布，夸克今天发布了新版夸克 AI 浏览器，版本号6，在 PC 端就把千问助手内置了。除了今年井喷的各类 AI 浏览器必备的侧边栏 ChatBox 外，夸克浏览器还附送全局千问读屏（共享屏幕）、悬浮球，这二者立马引起我的警觉。出于对新事物的好奇心，我下载安装，然后随后强制导入其他浏览器数据和强制设置默认浏览器又引起我的反感，当场卸载了。希望下一次试用时能好好用用。会下载夸克浏览器的主要原因是我使用夸克网盘，看到多个公众号同时推送软广，以及 Qwen 模型风评还可以。结果让人失望。
- 2025-11-25 谷歌在11月19日发布万众期待的 [Gemini 3](https://blog.google/products/gemini/gemini-3/)，顿时行业惊讶声四起，从行业基准测试结果和实际使用体验来看，这就是当今世界最强大语言模型。我的使用体验也同样，发布后的几天连续高强度使用 Gemini 3 Pro，应用在工作、生活和思考写作上，比以往 ChatGPT 4o 等提供的帮助更精确、更有效率以及更有体验感。随之而来的是 Nano Banana Pro，替代原本就已经很强的 Gemini 2.5 Flash，有些生图结果是几乎完全看不出生图痕迹。我想这个效果已经能应用到生产力场景了。
- 2025-11-17 阿里今天发布了[千问](https://www.qianwen.com/) app。前身是通义，23年4月就发布了，但当时使用体验极差，我嘲讽它（通义千问）是文心一言的下联。现在两年多过去，文心一言依旧毫无兴趣，但今天发布的千问似乎有点东西。首次体验，界面清爽简洁，如同早期的夸克；功能非常齐全，该有的都有，但还未全部试用。普通的文字对话和修图功能可以及格但有小 bug（文字对话有概率遗忘上下文，修图功能有概率理解错误），总结 PDF 能力稍逊（读不完全文），生图功能时好时坏，最惊奇的还是图生视频，没有明显生硬的 AI 感。在通用 AI 助理方面，我认为千问是继豆包和 kimi 之后，又一个有力的竞争对手。
	- 很遗憾，深度思考仍有不少错误的数据和信息。
- 2025-11-12 11月6日，月之暗面发布了开源的 [Kimi K2 Thinking](https://www.ithome.com/0/895/484.htm)，引起国内外不少讨论，开发团队还在 Reddit 上进行了一场 [AMA](https://www.reddit.com/r/LocalLLaMA/comments/1oth5pw/ama_with_moonshot_ai_the_opensource_frontier_lab/)。今日参考 @aiwarts 老师的推送白嫖了一个月 Kimi Andante 会员。不过目前还没有使用场景，这个月找个机会试试看。 
- 2025-11-04 OpenAI 的撕逼大戏还在继续更新。这次是 Ilya Sutskever 提交给董事会的备忘录，足足52页的 PDF 文件，我自然是没法读完。很高兴 APPSO 再次[帮读者们整理了](https://mp.weixin.qq.com/s/6nSqCUOBkyDlwQme2lY1pA)这一份瓜，并且用了新的叙事方式。
- 2025-11-04 另外是 [nof1.ai](https://nof1.ai) 举办的 AI 交易大赛，国产的 Qwen 3 Max 和 DeepSeek V3.1 Chat 分列一二名，出乎意料的是 GPT-5 亏损62.66%~~，这还不如我呢~~。感谢 APPSO 的[一路](https://mp.weixin.qq.com/s/znz4ST-vjcCpBefTVCkT_A)[记录](https://mp.weixin.qq.com/s/vhKARLnYRRqGUBInG76MBQ)。
- 2025-10-21 昨天（10月20日）DeepSeek 突然开源一个新模型：[DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR)，也是带着论文来的。读过 APPSO 的[解析](https://mp.weixin.qq.com/s/Woz0UnaDwgTW92m9NzY-2Q?click_id=8)，我大致理解是用解析图像的方式记忆和处理超长上下文，从而节省 token，本质上还是遵循一贯的性价比路线。不知道对于 C 端用户后期是否有体验增强。
- 2025-10-14 今日在使用 Google 搜索时，突然弹出 **AI 模式** 的介绍，简单使用，立刻让我想起许久未用的 Perplexity。查了一下[官方介绍](https://search.google/ways-to-search/ai-mode)，原来是今年6月25日发布的，近期刚刚推送给大量国际用户。查看用户反馈，发现 AI 模式最大的优势是谷歌庞大的数据库和用户数据，能比其他竞品带给用户更精确的搜索体验。我相信以谷歌搜集用户隐私的能力确实在数值上就碾压其他竞品。因为它的存在，以后也许更加不用使用 Perplexity 了。
- 2025-10-04 OpenAI 在10月1日发布了 [Sora 2](https://openai.com/index/sora-2)，上一次引起比较大震撼的视频生成模型还是 Veo3，不过短短几个月前。由于 Sora by OpenAI 只在 iOS 平台上架，我还没能试用到，尽管我在各种社交媒体已经看到许多邀请码。我天生对邀请码机制反感，于是决定观望一阵。并且“AI 换脸”在历史上并没有很好的名声。
	- 另外，Gemini 3.0 Pro 要发布了，我很期待。
- 2025-09-29 最近半个月，主要新闻是 DeepSeek 发布 [DeepSeek-V3.2-Exp 模型](https://mp.weixin.qq.com/s/6hKi5F_S2zQ4g6SyF0UNow)， 能阅读更长的文本并且速度更快，开源，API 大幅降价。经过短暂使用，我发现这一版本更轻快，更精准，不过比上一代偶尔少了些深度。
- 2025-09-18 今天的大新闻是 [DeepSeek-R1 登上 nature 封面](https://www.huxiu.com/article/4781663.html)。根据引用新闻了解到，R1 的开创之处是在[论文](https://www.nature.com/articles/s41586-025-09422-z)中公开了训练过程、训练成本，以及交给8位同行评审审查，公开审稿意见和作者回复。这注定是在大语言模型甚至 AI 发展史上浓墨重彩的一页。[补充材料](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-025-09422-z/MediaObjects/41586_2025_9422_MOESM1_ESM.pdf)和[同行评审意见](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-025-09422-z/MediaObjects/41586_2025_9422_MOESM2_ESM.pdf)
- 2025-09-08 用特殊手段通过 Gemini 学生优惠验证，正式获得 Google AI Pro 一年使用权，自此开始高强度使用 Gemini 2.5 Flash 和 2.5 Pro。令人意外地，这二者都比 ChatGPT 等大模型更加符合我的需求，能够通过短暂调教最高效率获得我想要的结果。不到半个月内我开启了超过一百条对话，生成超过100张图片，用了大约10次 2.5 Pro，解答了数十个快速问题和数个深度分析问题，甚至还用 Python 做了一个符合我使用的[[make a tool with gemini in python|小工具]]并且马上上手。不出意外的话，接下来的一年里我会继续高强度使用 Gemini。
- 2025-09-05 今天最抽象的新闻莫过于 Anthropic 刚刚发布的一篇声明：[Updating restrictions of sales to unsupported regions](https://www.anthropic.com/news/updating-restrictions-of-sales-to-unsupported-regions)，内容用词激进，地缘政治和意识形态意味非常浓厚。了解到 Anthropic 的 CEO 的履历后，更是有了一些新的心得。
- 2025-09-01 那个让人担忧的未来，似乎离我们越来越近了。本来以为普通人对 AI 的理解，不会匮乏到认为 AI 所吐一切为真，但事实确实是有人会选择相信。今天果壳的文章讲述了这个事件：[“ChatBot 精神病”，这两年维基百科最火的词条](https://36kr.com/p/3446704470365832)，同时意外检索到[这篇文章](https://36kr.com/p/3447603000268163)，这是大语言模型近距离影响生死的又一案例。
- 2025-08-28 这几天，近期大放异彩的 Google Gemini 又进化了，这一次是图生图：[Gemini 2.5 Flash Image Preview](https://developers.googleblog.com/zh-hans/introducing-gemini-2-5-flash-image)。我在社交媒体看到一个神奇的 prompt，能把真实照片或其他图片生成桌面手办，背景还有电脑屏幕和柜子的物件，一下子竟然分不清是否真实照片，以往 AI 生图那种 AI 味几乎消失。我马上用霉霉刚发布的专辑海报试了一下，效果竟然出奇的好，需要很仔细才能分辨出来是 AI 生图。这个模型的发布想必会是一个关键节点。[IT之家的新闻](https://www.ithome.com/0/878/269.htm)，[Google AI Studio](https://aistudio.google.com/prompts/new_chat?model=gemini-2.5-flash-image-preview)
- 2025-08-27 自 DeepSeek V3.1 发布后，我使用这个版本的次数增加了，使用体验比 V3 甚至 R1 要好上不少，没有之前那么多幻觉，语言也更加接地气。不过还是没有摆脱过于吹捧用户的倾向。
- 2025-08-22 8月21日，Deepseek 发布了 DeepSeek V3.1 版本，没有传闻中的 R2，扩展了上下文至 128K，似乎合并了推理模式和快速模式。从短暂的使用体验来看，这一版本速度比以往快了一点点，瞎扯皮的现象有所减少，但还是有点对用户谄媚的心态存在。
- 2025-08-13 自8月8日 [OpenAI 发布 GPT-5](https://www.ithome.com/0/873/829.htm) 后，外界对这个版本模型的质疑就没有停止过。我从未得到好的机会试用，只能在官网看到关于 GPT-5 的宣传，询问大模型仍然获得“我是 GPT-4o”的回答。殊不知 GPT-5 的拉胯让更多用户怒喷 OpenAI 放回 4o 模型。这几天 Sam Altman 又跟 Elon Musk 打起嘴仗（后者在7月10日发布 Grok 4 并声称这是世界最强大语言模型），看得实在厌烦。

## 1H25

- 2025-06-26 今天 Google 发布了 [Gemini CLI](https://blog.google/technology/developers/introducing-gemini-cli-open-source-ai-agent)，从[量子位](https://www.qbitai.com/2025/06/301735.html)和其他渠道可知，这又是谷歌一次王炸产品发布，重点集中在强大、开源和超高的免费 token 额度。我马上在 [GitHub](https://github.com/google-gemini/gemini-cli) 上 star 了这个项目，然后跟随[段小草的方案](https://zhuanlan.zhihu.com/p/1921330328833857501)设置了一番体验。
- 2025-03-07 春节期间，DeepSeek R1 的低成本高性能迫使其他厂商不是纷纷接入 DeepSeek 就是把自己大语言模型开源，Sam Altman 甚至直接说自己站在历史错误的一边。随之而来的是各类人士对 DeepSeek 表示反感，就如同他们过去对其他类似产品表示反感一样。前一天（3月6日）另一款产品 Manus 又是一夜之间爆火，还没来得及看看它的样子，邀请码已经炒到几万一个。稍加搜索，Manus 是“一个通用的AI代理”（AI Agent），能自己上手做事情。它并非市面第一家，如今这么大的热度有些不太正常。
- 2025-02-02 自去年圣诞以来，AI 行业又经历一轮大爆发：DeepSeek 接连发布 V3 和 R1。尤其是后者，使用下来效果惊人，公开的思考过程、低廉的部署成本、开源以及无使用门槛大大地给整个 AI 行业祛魅，换来的是硅谷地震，原始 AI 龙头紧急发布各种通报。
## 2H24

- 2024-12-27 [微软和 OpenAI 的 AI 金钱游戏：通用人工智能价码 1000 亿美元](https://www.ithome.com/0/820/526.htm) OpenAI 早已不再是非营利性组织。 ref: [OpenAI 与微软秘密协议曝光，AGI 被标价 1000 亿美元](https://mp.weixin.qq.com/s/rk6TW89FTxSC9sjL2mLH1w) | 吹哨人 Suchir Balaji [离奇自杀](https://www.ithome.com/0/820/611.htm)
- 2024-12-27 国产大模型还在继续进化：[DeepSeek-V3](https://www.ithome.com/0/820/512.htm)
- 2024-12-20 AI 行业还在继续光速更迭。
- 2024-07-19 今天 OpenAI 发布（小）语言模型 [GPT-4o mini](https://openai.com/index/gpt-4o-mini-advancing-cost-efficient-intelligence)，性能更强，成本更低，更适合日常使用，对于免费用户开放，但有使用限额。GPT-3.5 退役。[IT之家新闻](https://www.ithome.com/0/782/807.htm)
- 2024-06-27 Evolutionary Scale AI 发布的蛋白质语言模型 [ESM3](https://www.evolutionaryscale.ai/blog/esm3-release)，能够模拟五亿年自然进化史，听起来像是人工智能史上的重要一步。
- 2024-06-25 OpenAI 一个值得注意的信息：[OpenAI 将采取额外措施，停止其不支持的国家和地区的 API 使用](https://www.ithome.com/0/777/481.htm) 源：IT之家
- 2024-06-21 今天 Anthropic [发布了 Claude 3.5 Sonnet](https://www.anthropic.com/news/claude-3-5-sonnet)，号称优于 GPT-4o，比 Claude 3 Opus 快和便宜。Perplexity 很快上线了 3.5 Sonnet，我随口问了[两个九不搭八的问题](https://www.perplexity.ai/search/know-thyself-heqOigw_RmKL25VCDaN9tQ)，竟然回答得有模有样，速度也很快。[APPSO 相关文章](https://mp.weixin.qq.com/s/wS-9TLJHSwH5-tRVyAUlmA)
- 2024-06-11 Apple 姗姗来迟终于乘上 AI 的东风，但又与其他巨头的方式格格不入。在这场 WWDC2024 里，苹果把 AI (Apple Intelligence) 融入到 iOS/iPadOS 的方方面面，但就目前释出的系统版本来看，并没能体验到多少发布会所讲的内容。不少媒体纷纷看好，谨慎看待。
## 1H24

- 2024-05-27 OpenAI 近期重大事件（丑闻）合集：OpenAI 大批员工离职；ChatGPT 声音 Sky 极像斯嘉丽·约翰逊，发布之前与斯嘉丽沟通过配音事宜但寡姐拒绝；奥特曼声称其不知道离职协议中的【禁止批评 OpenAI 否则回收股权】部分，但很快爆出官方文件有其签名；OpenAI 反对大模型开源，奥特曼称不知 Open 为何意。已有不少媒体做整理：[IT之家](https://www.ithome.com/0/770/404.htm)，[差评](https://mp.weixin.qq.com/s/SWfeb2r_Qz9t1GpBczFh_Q)，[酷玩实验室](https://mp.weixin.qq.com/s/6Ddm2xYpLR7EbDX8uZmNbQ)
- 2024-05-15 2023年11月 OpenAI 高层动荡事件是有余温的，今天 Ilya [宣布](https://twitter.com/ilyasut/status/1790517455628198322)离职 OpenAI。
	- 2024-05-18 宫斗剧还在继续，IT之家[做了整理](https://www.ithome.com/0/768/963.htm)。
- 2024-05-14 OpenAI 在今天发布了新的免费大语言模型：[GPT-4o](https://openai.com/index/hello-gpt-4o)（[IT之家新闻](https://www.ithome.com/0/767/693.htm)），很遗憾我的账号还没有被灰度，在 [Poe](https://poe.com/) 上可以免费试用约10条，暂时没有体会到先进之处。
- 2024-04-19 发现一个低调的 AI 应用：[flowith](https://flo.ing/)（或[这个入口](https://try.flowith.io/)，据开发者称，因为精力全部投入到产品上，因此官网基本上没人管……），设计和使用相当让人惊喜：无限画布、提问分支、图谱结构、AI 决策、开放网络搜索、MidJourney 生图，每一步都打在 AI 应用的七寸上。甚至产生比 Perplexity 更重的付费意愿。开发者在推特写了一条很长的 [thread](https://twitter.com/DerekNee/status/1780848075264921711) 来介绍他们的产品。
- 2024-04-17 今天发现 [Perplexity AI](https://perplexity.ai/) 使用港区的 IP 无法访问，提示 `We have detected unusual activity coming from your IP address and blocked your request.` 切换到美区 IP 恢复正常。
- 2024-04-09 [[thoughts on vol 74|关于《Vol.74 思考、反思与观察》的思考]]
- 2024-03-30 AI 行业一个音乐相关的软件：[Suno AI](https://www.suno.ai/)，另广大音乐制作人感到震惊和害怕。这是[张哥破防](https://www.bilibili.com/video/BV1ft421g7pb)，这是一首好听的[连花清瘟](https://www.bilibili.com/video/BV1HA4m1A7x8)（一次 four 粒这句太好听了），还有一首听感像动画 OP 的 [We Go!](https://www.bilibili.com/video/BV1r2421P7kJ)
    - 这是我第一次生成的 [AI 歌曲](https://app.suno.ai/song/de124b4a-9c6c-4eec-8c92-49ce530d9186)，名叫 _Chains of Greed_（连名字都特别带感），使用的 prompt：_a song that a R&B singer would write to curse those evil capitalists_，没有做任何 customization 直接一步到位生成的结果
- 2024-02-16 OpenAI 今天突然发布 [Sora](https://openai.com/sora)，一个文生视频模型，看了演示把我看愣了。现在 AI 的发展已经到人类追不上的程度了吗？[Sam 的 X](https://twitter.com/sama/status/1758193609927721350) 动态，[IT之家新闻](https://www.ithome.com/0/750/453.htm)
- 2024-01-24 GPT-4 获得 [Product Hunt 的 Product of the year](https://www.producthunt.com/golden-kitty-awards/hall-of-fame) 奖项，没有悬念。
- 2024-01-19 在今年的 CES 2024 上，Rabbit 推出了 [Rabbit R1 设备](https://www.ithome.com/0/744/291.htm)，使用 LAM 大动作模型/大型操作模型（Large Action Model），第一天就卖出一万台。从概念上看挺有意思，比去年的 Pin 更实在一点。今天 Perplexity AI [宣布和 Rabbit 正式成为合作伙伴](https://twitter.com/perplexity_ai/status/1748104763470680181)，还提供一年 Pro 账号。有点意思
- 2024-01-11 今天 OpenAI 正式给 [ChatGPT 推出 GPT 商店](https://www.ithome.com/0/744/521.htm)：GPTs。另外还面向小型企业推出了 ChatGPT Team 付费计划。
## 2H23

- 2023-12-07 过去一段时间，AI 行业有又有了一些大新闻。12月6日[谷歌发布了大语言模型 Gemini](https://www.ithome.com/0/737/519.htm)，声称完全领先 GPT-4。果壳的[这篇公众号](https://mp.weixin.qq.com/s/ts31NzjpNd-3V9fAuHJing)显示出在宣传片中的 Gemini 到底有多强大，强大到让人惊讶不已。然而今天 [Gemini 被质疑](https://www.ithome.com/0/737/691.htm)与宣传片相差甚远。ref: [APPSO](https://mp.weixin.qq.com/s/TJiFUqPKj06qfqFw2GYCpg)
    - 英伟达是 AI 行业的幕后，马斯克也在推动他的 xAI。
- 2023-11-23 [Pi AI](https://pi.ai/) 的母公司 Inflection 发布了新模型：[Inflection-2: The Next Step Up](https://inflection.ai/inflection-2)。最近与 Pi 的交流增多，它可以很好解决一些生活上的小问题，可以安抚情绪，也可以教你法语。虽然没有记忆，但是作为一个 AI，它有着快速响应、画面好看、基于 web 的特点。
- 2023-11-22 ChatGPT 今日[面向所有用户开放 ChatGPT Voice](https://www.ithome.com/0/734/164.htm)。
- 2023-11 OpenAI 高层动荡
- 2023-11-15 今日发现一个新的 AI：[Pi AI](https://pi.ai/) by Inflection。对话跟真人几乎一样，目前没有明显限制，可玩性挺高。
    - 2023-11-20 很遗憾缺乏长期记忆功能，使得同时只有一个 thread 的设定失去其意义。
- 2023-11-14 [布道者和扒底裤的](https://mp.weixin.qq.com/s/-u9jk8KWutWThzjwoDPGYA)
- 2023-11-03 OpenAI 几日前发布了一个[新版本](https://www.searchenginejournal.com/new-version-of-chatgpt-gives-access-to-all-gpt-4-tools-at-once/499607)：GPT-4 (All Tools)。该版本已经可以联网访问搜索，并且接收用户发送的图片和 PDF 文件等信息，是今年9月的更新内容之一。
- 2023-10-30 发现一个 ChatGPT/Bing 平替：[Perplexity AI](https://www.perplexity.ai/)，似乎有无限数量的普通问答和有限数量的 Copilot 问答。初步使用体验：响应速度比 Bing 快，时效性比 ChatGPT 高，使用门槛比二者低，界面好看。
    - 2023-11-20 Perplexity 与 ChatGPT 同源，作者是从 OpenAI 离职出来创业的大佬。近期使用体验是这么多 AI 产品里完成度最高的，也是性价比最高的之一。
- 2023-09-25 ChatGPT 迎来巨大升级：可以使用图片和语音输入。OpenAI 在 X 给出[几个案例](https://twitter.com/OpenAI/status/1706280618429141022)，OpenAI 官网的介绍：[ChatGPT can now see, hear, and speak](https://openai.com/blog/chatgpt-can-now-see-hear-and-speak)，让人感慨人工智能的迭代速度。[IT 之家相关新闻](https://www.ithome.com/0/721/590.htm)
## 1H23

- 2023-05 今天读到孙燕姿发的一篇博文：我的 AI（[中文版](http://www.makemusic.sg/new-blog/wodeai) [English Version](https://www.makemusic.sg/blog/wodeai)），感叹【冷门歌手】竟有如此文笔和思想深度以及广阔的胸怀，以及有趣的对人工智能的理解。
	- 一个小彩蛋，这篇博文的英文版标题（和网址 URL）也叫《我的 AI》（~/blog/wodeai），让我想起小时候听孙燕姿的第一首歌：我的爱
	- 2023-05-24 和菜头连续发了两篇相关的公众号文章：[作文老师孙燕姿](https://mp.weixin.qq.com/s/sCdgBTDhkqQsdOvR1ohZtg) | [孙燕姿作文赏析](https://mp.weixin.qq.com/s/IjjtuMK77zhmafcTDsX_mQ) 可以很明确感受到菜头对孙燕姿这篇文章的喜爱。
- 2023-05-24 [微软发布 Windows Copilot AI 助理](https://www.ithome.com/0/694/690.htm)。纪念死去的 Cortana。
- 2023-05-18 **AI 行业的发展指数级增长，目力所及已经跟不上了。不再频繁更新。**
- 2023-04-07 前几天的 ChatGPT 封号事件还没有后续，今天阿里云也发布了自家大模型：[通义千问](https://tongyi.aliyun.com/)，听起来就像是文心一言的下联。
- 2023-04-03 从爱范儿收到的[突发新闻](https://mp.weixin.qq.com/s/sqamuEo9N1hUzbVq8PBI6A)，ChatGPT 开始大面积封禁亚洲账号。目前我的账号暂时是安全状态。
- 2023-03-29 今天的大新闻，科技精英的联名公开信：[Pause Giant AI Experiments: An Open Letter](https://futureoflife.org/open-letter/pause-giant-ai-experiments)，呼吁全球实验室停止研发比 GPT-4 更强的 AI，截至此时已经有1125人签名。相关新闻：[GPT-4 引发担忧，马斯克等千名科技人士呼吁暂停更强 AI 开发](https://www.ithome.com/0/683/051.htm)
- 对了，不久前 New Bing 的每日提问回合继续上升，来到20回合，每日总上限200条。
- 2023-03-25 几天没有仔细关注 AI 新闻，突然 OpenAI 就发布了 GPT-Plugin，MidJourney 版本来到了 v5，Adobe 发布了 Firefly，Mozilla 也开始投资 AI。
- 2023-03-23 文心一言严重翻车，国内最有机会做出来的大厂也不行了。
- 2023-03-22 谷歌开放的 [Bard](https://bard.google.com/) waitlist，申请后第二天就通过了。但在短暂的使用中，完全没有 ChatGPT 或者 New Bing 好使。
- 2023-03-17 微软今天又发布了一个王炸，[GPT-4 将接入 Microsoft 365](https://www.ithome.com/0/680/249.htm)，成为 [Microsoft 365 Copilot](https://blogs.microsoft.com/blog/2023/03/16/introducing-microsoft-365-copilot-your-copilot-for-work)。
- 2023-03-17 百度开放申请[文心一言内测](https://yiyan.baidu.com/welcome)，已提交申请。2023-04-07 申请通过。
- 2023-03-16 今天开始，New Bing 不用邀请可以[直接访问](https://www.ithome.com/0/680/027.htm)了。下午百度文心一言发布，聊胜于无，不在一条赛道上。
- 2023-03-15 OpenAI 最近动作颇多，今天发布了 [GPT-4 新模型](https://www.ithome.com/0/679/661.htm)，[New Bing 用的就是 GPT-4](https://www.ithome.com/0/679/679.htm)。
- 2023-03-14 New Bing 又又提升了对话限制，现在是15回合，总是150条。另外 Microsoft Edge 更新到111版本，工具栏自带一个 New Bing 的快捷方式。
- 2023-03-09 New Bing 又提升了对话限制，现在可以聊10个回合了，总数达到120条。
- 2023-03-07 基于 New Bing 重新进行了一次对话：NewConversationWithNewBing（记录已丢失） 结局让人沉默。
- 2023-03-06 一个[文生图和图生图站点](https://rightbrain.art/text2Image)，速度快模型多，暂时没看到收费点。
- 2023-03-06 New Bing 把每回合对话限制提高到8条。聊胜于无吧。
- 2023-03-02 New Bing 移动端上线了，现在可以通过手机上的 Bing 应用开启聊天了。
- 2023-02-28 前段时间 New Bing 恢复，限制每段交流只有6句。限制更多回答范围，增加三种回答语气：（更多）创造力/平衡/精确。目前一直用的是创造力，另外二者基本没有使用。6句基本上可以解答大部分问题，可惜不能长时间交流了。
- 2023-02-17 今天的 New Bing 无法正常问答了，一直提示`正在尝试重新连接` 还有个 refresh 按钮
- 2023-02-16 [ChatGPTPromptInjection](https://news.mydrivers.com/1/890/890577.htm)
- ~~2023-02-14 ConversationWithNewBing 仿佛把一个 AI 逼急了~~
- 2023-02-13 经过一天的体验，New Bing 比 ChatGPT 强多了。主要强在以下几个方面：实时结果，不像 ChatGPT 的数据库只截至到2021年；给出数据源，每一个数据的出处很清晰；正确的前提下会坚持自己的说法，ChatGPT 容易低头认错；访问起来比 ChatGPT 轻松，也不需要注册账号。
    - 对了，New Bing 的模型是和 ChatGPT 同源的，但是实际应用上，前者更生产力，其中的关键就是 Bing 作为一个搜索引擎辅助（search engine assistant）更能直接地帮助到使用者，而不是相对独立又有历史数据限制的 ChatGPT。
    - 2023-02-16 更新：在使用 Bing 的过程中，我提了几个工作中的相关问题，他能比较贴合地回答。尚未验证准确性，但这是一个很好的起始。
- 2023-02-13 通过了 New Bing 的 Early Preview，试用一下与 ChatGPT 的对比如何。
- 2023-02-08 微软也急了，[微软正式发布 ChatGPT 版必应搜索和 Edge，在 AI 领域挑战谷歌](https://www.ithome.com/0/671/873.htm)
- 2023-02-07 谷歌急了，ChatGPT 不知何原因重新爆火起来。
    - [ChatGPT 逼急谷歌 CEO：全体员工要拿出黑客精神测试公司新品 Bard](https://www.ithome.com/0/671/627.htm)
    - [谷歌创始人亲自下场改代码，ChatGPT 让谷歌真慌了](https://www.ithome.com/0/671/563.htm)
    - 劈柴直接在官方博客发表了一篇文章：[An important next step on our AI journey](https://blog.google/technology/ai/bard-google-ai-search-updates)
    - 我记得 Google Voice 以前挺喜欢玩的，是人工智能对话的雏形。谷歌完成一个类 ChatGPT 应该不难。
## 2H22

- 2022-12-05 一个强大有趣的文本生成 AI：[ChatGPT](https://chat.openai.com/) 最近火得一塌糊涂
    - 图片生成 AI：[MidJourney](https://www.midjourney.com/) | 开源的：[Disco Diffusion](https://colab.research.google.com/github/alembics/disco-diffusion/blob/main/Disco_Diffusion.ipynb)
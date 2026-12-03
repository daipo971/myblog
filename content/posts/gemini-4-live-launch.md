---
title: "Gemini 4 Live 发布：0.39 秒开口，价没涨"
date: 2026-12-03T09:36:00+08:00
lastmod: 2026-12-03T09:36:00+08:00
draft: false
categories: ["AI工具实测"]
tags: ["快讯", "AI音频", "AI翻译", "Gemini", "Google"]
description: "Google 12 月 2 日发布 Gemini 4 Live 与 Live Translate：首音延迟 0.39 秒、同传 1.83 秒启动，API 价格未涨。本文讲清跑分、成本、与 Qwen 的对比及国内可用性。"
summary: "12 月 2 日，Google 发布 Gemini 4 Live 与 Live Translate：首音延迟降到 0.39 秒，任务准确率 79.6%；同传 70 多种语言、1.83 秒出声。两款 API 价格未涨。本文拆解跑分与成本，并说清国内能用什么。"
showtoc: true
---

先说结论：**Google 已于 2026 年 12 月 2 日发布两款实时语音模型 Gemini 4 Live 与 Gemini 4 Live Translate。**Gemini 4 Live 把语音对话的首音延迟压到 0.39 秒，比上一代快 3 倍以上，同时复杂任务准确率从 65.1% 升到 79.6%；Live Translate 覆盖 70 多种语言，开始出声的等待时间从 3 秒多降到 1.83 秒。更关键的是价格：两款模型的 API 单价都与上一代相同，没有跟随 Gemini 4 文本旗舰在 12 月 1 日的涨价。需要先说清的是，**国内普通用户目前没有官方直接入口**：Google 官方支持名单里，中国大陆对 Gemini 网页版只标注「Workspace only」，Gemini API 的可用区域名单也不含中国大陆。本文依据 Google 官方博客、API 定价页、模型卡与第三方评测整理，未做本站实测，核对日期为 2026 年 12 月 3 日。

![插画：戴智能眼镜的人开口说话，声波在空中变成不同形状和颜色的对话气泡，旁边的手机显示音频波纹与取景框，象征实时语音对话与同声传译](/images/gemini-4-live-launch/cover.webp)

## 1. 发生了什么：两个模型，一次发布

Google 在 12 月 2 日的官方博客中同时发布两款模型，它们同属 Gemini 4 Audio 家族，分别接替今年 9 月的 Gemini 3.8 Live 与更早的 Gemini 3.5 Live Translate。两个模型的分工很清楚：

| 项目 | Gemini 4 Live | Gemini 4 Live Translate |
| :--- | :--- | :--- |
| 用途 | 实时语音对话、语音智能体 | 实时语音到语音翻译 |
| 接替 | Gemini 3.8 Live（9 月发布） | Gemini 3.5 Live Translate |
| 输入 | 音频、图片、视频、文本 | 音频 |
| 输出 | 音频、文本 | 音频、文本 |
| 上下文 | 128K token（模型卡口径） | 128K token（模型卡口径） |
| 最大输出 | 64K token | 64K token |
| 上线入口 | Gemini 应用、Antigravity、AI Studio、Live API；Search Live 未来几周推送 | Google 翻译应用（安卓与 iOS）、Google Meet（符合资格的订阅用户）、Live API、AI Studio |
| 模型 ID | `gemini-4-live` | `gemini-4-live-translate` |

模型卡披露的底座信息也值得注意：Gemini 4 Audio 主要基于 Gemini 3 Pro，并扩展了 Gemini 4 Hydrogen 的能力，知识截止日期为 2025 年 1 月。也就是说，这次升级的主线是「实时交互层」的速度与自然度，而不是换了一颗全新的大脑；问它 2025 年 1 月之后的事，需要靠联网检索（API 支持 Google 搜索 grounding）或业务系统自己的数据，不能指望模型内记忆。

发布节奏上，这次发布离上一代只有约两个半月。Gemini 4 文本家族在 11 月刚补齐 Neon 等型号（见本站[Gemini 4 Neon 发布解读](/posts/gemini-4-neon-launch/)与[Gemini 完全指南](/posts/gemini-guide/)），语音线紧跟着换代，并且直接绑定 12 月 10 日上市的 Google 智能眼镜。语音从「应用里的一个功能」变成「眼镜、搜索、会议、编程工具共用的同一层」，这是这次发布真正的信号。

## 2. Gemini 4 Live：快 3 倍，还能边想边说

语音智能体过去有个死结：模型反应快，就容易在多步任务上出错；模型想得深，用户就得对着沉默干等。Gemini 4 Live 的做法是把「开口速度」和「思考深度」拆开：

- **首音延迟 0.39 秒。**Google 官方博客称，Gemini 4 Live 的首次出声时间从上一代的 1 秒多降到 0.39 秒，快 3 倍以上。第三方评测机构 Artificial Analysis 的 Big Bench Audio 测量给出更细的数字：上一代 Gemini 3.8 Live 标准模式 1.18 秒、延长思考 1.35 秒，新模型高思考档为 0.39 秒。0.39 秒是什么概念？真人对话里轮次间隔通常在 0.2 秒上下，1 秒以上的停顿就会被感知为「卡住了」；0.39 秒已经接近真人接话的体感区间。
- **思考档位可调。**开发者可以按场景调思考强度：简单寒暄用低档位秒回，查订单、核政策、协调预订这类多步任务调高档位。请求需要多步工具调用时，模型会先开口回应、保持对话，同时在后台并行执行工具调用，而不是让用户听着沉默等结果。
- **任务准确率升到 79.6%。**在 Artificial Analysis 的 Tau Voice v2 语音智能体评测（模拟客服类多步任务）中，Gemini 4 Live 高思考档得 79.6%，上一代为 65.1%。但要诚实看位置：它排第四，前面是语音创业公司 Phonic 的 1.1 版 87.1%、LingX-Live-1 的 80.7% 和 OpenAI GPT-Live-1 Astra 档的 80.4%。Google 赢在速度与价格的组合，不是准确率登顶，下文对比表会展开。
- **主动视频（Proactive Video）。**模型可以持续看摄像头或屏幕画面，在画面出现值得提醒的变化时主动开口，不必等用户提问。目前在 AI Studio 以开关形式提供、Live API 中为预览状态。官方举的例子是无障碍服务 Aira：为盲人及低视力用户做实时视觉解说的应用正在测试这一能力，让模型在画面出现新细节时主动播报。Google 公布的基准中，Gemini 4 Live 在 OmniInteract 得 0.620（高于 MiniCPM-o 4.5 的 0.368 与 Qwen3.5-Omni Flash RT 的 0.323），在 ProactiveVideoQA 得 49.8（高于 Thinking Machines 的 TML-Interaction-Small 33.5 与 Boson AI 的 Higgs Realtime Duplex 31.9）——这是 Google 自测口径，竞品数字来自其公布的图表，独立复测尚缺。
- **声音库与克隆门槛。**AI Studio 与 Live API 提供 2,000 多种预置声音；自定义声音克隆只对 Tier 3 等级的 API 项目开放，并要求语音同意验证。Gemini 应用里新增了美、英、印度、印尼、韩国、巴西口音的声音。所有输出音频都带 SynthID 水印，便于识别 AI 生成语音。

落地入口方面，Gemini 4 Live 已进入 Gemini 应用与编程工具 Antigravity（桌面与命令行均可语音指挥多文件任务、口头批准常规步骤，高影响操作仍需点击确认），Search Live 将在未来几周全球推送「语音回答加实时视觉卡片」，12 月 10 日上市的智能眼镜也以它为语音底座，企业版经 Gemini for business 随后提供。

## 3. Live Translate：1.83 秒开口的同声传译

Live Translate 做的是语音到语音的同声传译：你说中文，它直接用外语说出来（反之亦然），不需要先转文字再合成语音。这次的主要变化：

- **启动等待近乎减半。**Google 公布的基准显示，开始出声的等待（Start Offset）从上一代的 3.20 秒降到 1.83 秒，在参测模型中最快。3 秒和 1.83 秒的差别在对话里很明显：前者像对讲机，后者接近真人同传的跟随节奏。
- **翻译质量小幅提升，但没超过 Qwen。**在 Google 用 1,500 段语音、12 个语言对（来自 FLORAS、ACL 60/60、MCIF 三个公开基准）跑的自动化测试中，Gemini 4 Live Translate 的翻译质量分 S2S AutoMQM 从上一代 0.54 升到 0.64；阿里 Qwen 3.8 LiveTranslate 为 0.66，自然度 UTMOSv2 为 3.23 对 Google 的 3.08。Google 的优势在别处：启动快近一倍（1.83 秒对 3.41 秒），且输出声音与原说话人的相似度明显更高（WavLM 相似度 0.24 对 0.03），也就是译出来的声音更像你本人。需要提醒的是，这组竞品数字出自 Google 公布的基准图，经 VentureBeat 与 The Decoder 转述，属于「厂商自测加媒体转述」口径，不是第三方独立评测。
- **一个变差的指标要说清。**翻译进行中的持续滞后（S2S YAAL）为 4.81 秒，比上一代的 4.00 秒和 OpenAI GPT-Realtime-Translate 的 4.43 秒都高。也就是说它开口更快，但长句跟随的滞后反而略增。Google 的口径是它在「质量与延迟的组合」上处于最优前沿，读者应把这条理解为厂商结论，而非全指标第一。
- **回声消除。**外放或戴眼镜对话时，模型能识别并忽略自己扬声器播出的声音，避免把自己的译文再翻译一遍。这是眼镜和面对面场景的刚需。
- **语言覆盖。**官方称 70 多种语言。上一代的官方语言名单包含简体中文与繁体中文，本代完整名单以官方文档为准；中文具体质量官方未单独公布，本文不下结论。

入口上，Live Translate 已在全球 Google 翻译应用（安卓与 iOS，配任意耳机可用）推送，Google Meet 的语音翻译面向符合资格的 Google AI 订阅与 Workspace 用户，智能眼镜的翻译功能先在美国与韩国上线。翻译工具的整体选型背景见本站[AI 翻译工具横评](/posts/ai-translation-tools-comparison-2026/)。

## 4. 价格账：文本刚涨价，语音没涨

先把时间线对齐：12 月 1 日，Gemini 4 的文本旗舰 Argon 与 Carbon 结束入门价，API 价格翻倍到输入 4 美元、输出 20 美元（每百万 token）；本站核对的定价页现价与此一致，Argon 还将在 12 月 15 日起自动路由到 Carbon 并按 Carbon 计价。而 12 月 2 日发布的两款语音模型，单价与各自上一代完全相同。按官方定价页（2026 年 12 月 3 日核对）：

| 计费项（每百万 token） | Gemini 4 Live | Gemini 4 Live Translate |
| :--- | :--- | :--- |
| 音频输入 | $3.00（约 $0.005/分钟） | $3.50（约 $0.0053/分钟） |
| 音频输出 | $12.00（约 $0.018/分钟，含思考 token） | $21.00（约 $0.0315/分钟） |
| 文本输入 / 输出 | $0.75 / $4.50 | — |
| 图片、视频输入 | $1.00（约 $0.002/分钟） | — |
| 合成每分钟成本（官方换算口径） | 约 $0.023/分钟（活跃音频） | 约 $0.0368/分钟（按 25 token/秒折算） |
| 免费层 | 免费，但内容用于改进产品 | 免费，但内容用于改进产品 |
| 付费层数据 | 不用于改进产品 | 不用于改进产品 |

给一个可复算的例子（估算，实际以账单为准）：一个语音客服机器人每天接 1,000 通电话，每通平均活跃对话 3 分钟。按 Gemini 4 Live 约 $0.023/分钟估算，音频成本约 1,000 × 3 × 0.023 = $69/天；同等通话量若用下文 OpenAI 旗舰语音模型（约 $0.066–0.11/分钟，含缓存优化口径），约为 $198–330/天。差距主要来自音频 token 单价：OpenAI 旗舰档输入 32 美元、输出 64 美元，约为 Google 的 5–10 倍。但要注意计费结构差异：Gemini 按音频 token 计费，通话中的静音、等待与重发上下文都会影响实际账单，思考 token 也计入输出价；上表是活跃音频的近似换算，不是封顶价。

还有两个容易被忽略的价格点。一是免费层：两款模型在 AI Studio 与 API 免费层都可免费试用，但官方条款写明免费层输入输出用于改进产品，客服录音、客户资料这类敏感内容不要走免费层。二是搜索 grounding：每月 5,000 次免费搜索请求（Gemini 3 及更新模型共享），之后每 1,000 次 14 美元、每日上限 1,500 次；语音智能体频繁联网查证时，这笔费用要单独预算。

## 5. 横向对比：和 OpenAI、Qwen 比在哪

把主流语音模型放一张表里看（数据来自 Artificial Analysis 评测与各厂商定价，经 VentureBeat、The Decoder 汇总转述，2026 年 12 月 3 日核对）：

| 模型 | 首音延迟 | Tau Voice v2 | 每分钟成本（约） | 一句话位置 |
| :--- | :--- | :--- | :--- | :--- |
| Gemini 4 Live（Google） | 0.39 秒 | 79.6% | $0.023（活跃音频） | 最快、最便宜的旗舰档；准确率第四 |
| GPT-Live-1（OpenAI） | 1.24–1.34 秒 | 80.4%（Astra 档） | $0.055–0.07（全包，含静音计费） | 准确率略高，慢 3 倍、贵约 2.5 倍 |
| GPT-Realtime-2.1（OpenAI） | 1.21 秒 | 高可靠性（旗舰档） | $0.066–0.11（缓存优化后） | 旗舰贵在重发上下文，缓存没配好更贵 |
| Phonic 1.1（Phonic AI） | 0.61 秒 | 87.1% | $0.065–0.07（全包） | 准确率第一，医疗金融客服的稳妥选 |
| ElevenLabs Realtime v1 | 0.57 秒 | 接近前沿档 | $0.08 起（另加 LLM token） | 声音生态强，基础费最高 |
| Grok Voice 3.0（xAI） | 0.81 秒 | 66.9% | $0.08（固定价） | 价格可预测，任务准确率落后 |
| Qwen-Audio-3.1-Live（阿里） | 官方未公布 | FDB-V3 pass@1 58.0（自报） | 北京区 ¥0.00333/秒（约 ¥0.20/分钟，按连接时长） | 国内可直接接入，计费口径不同 |

翻译侧单独看：Gemini 4 Live Translate 以 1.83 秒启动、约 $0.0368/分钟、70 多种语言，对上 Qwen 3.8 LiveTranslate 的 3.41 秒启动、输入单价高一倍多（新加坡区 $7.50/$30 每百万 token，第三方汇总口径）、质量分 0.66 对 0.64。OpenAI 的 GPT-Realtime-Translate 约 $0.034/分钟、持续滞后 4.43 秒略优，但质量分 0.53 明显落后。

国内开发者更该看 Qwen-Audio-3.1-Live。它在 11 月下旬上架阿里云百炼（11 月 23 日上架、11 月 30 日对外发布，口径见参考来源），架构思路与 Google 相反：前端语音模型负责对话节奏，后台模型或业务智能体负责推理与工具调用，前台边聊边播报后台进度。官方文档口径：北京区 0.00333 元/秒（约 0.20 元/分钟、12 元/小时），新加坡区 0.005177 元/秒；按连接时长计费，静音与闲置也计费，每会话最低 3 秒，后台模型 token 另计；最多 5 个并发 WebSocket 连接。它的 FDB-V3 成绩（pass@1 58.0、Tool F1 92.1）为阿里自报，无独立评测、无官方延迟数字。两条路线的取舍很直白：Google 是单模型端到端、延迟数字公开且经第三方测量，但国内无官方接入区域；Qwen 是前后端分离、北京区人民币计费可直接落地，但延迟与可靠性要自己压测。国产模型的价格全景见本站[中国大模型 API 价格表](/posts/china-llm-api-pricing/)与[通义千问档案](/posts/qwen-guide/)。

结论先行地说：做海外语音产品、看重响应速度与单位成本，Gemini 4 Live 是当前性价比最高的旗舰档；做高可靠的医疗、金融客服，Phonic 的准确率优势值得多付的钱；做国内业务，Qwen-Audio-3.1-Live 是现在就能签约接入的一条，Google 这条线只能等官方区域扩展或经海外主体合规接入（本文不提供规避区域限制的方法）。

## 6. 国内用户怎么用：先说清口径

这一节只讲官方口径，不讲绕行方法。截至 2026 年 12 月 3 日核对：

- **Gemini 网页版**：Google 官方支持名单标注「Mainland China (Workspace only)」，即中国大陆仅面向 Workspace 企业与教育账号，个人 Google 账号不在支持范围；名单同时包含香港、澳门与台湾。
- **Gemini 手机应用**：官方移动端支持名单不含中国大陆。
- **Gemini API 与 AI Studio**：可用区域名单不含中国大陆，香港、澳门也不在 API 名单内（应用可用、开发者工具不可用，两份名单要分开看）。
- **Google 翻译应用与 Meet**：Live Translate 的推送以官方名单与订阅资格为准；Meet 语音翻译限符合资格的 Google AI 订阅与 Workspace 用户。国内用户能否用上，以应用内实际显示与官方名单为准，本文不承诺可用性。
- **智能眼镜**：12 月 10 日上市，翻译功能先在美国与韩国上线，国内上市信息官方未公布。

所以对国内读者的实际建议分三类。普通用户：短期内体验不到 Gemini 应用里的新语音（个人账号无官方入口），翻译需求先看国内可用的同类产品与本站[AI 翻译工具横评](/posts/ai-translation-tools-comparison-2026/)；已在用 Gemini 的海外用户，更新应用后在语音选择器里能看到新口音声音。国内开发者：语音智能体先用 Qwen-Audio-3.1-Live 北京区落地（人民币计费、官方文档齐全），同时把 Gemini 4 Live 的延迟与成本数字当作选型标尺，等官方区域变化再评估迁移。海外业务团队：AI Studio 免费层可直接试两款模型，生产环境切付费层并注意下文避坑。

语音克隆与配音的合规边界（同意验证、水印）与本站此前整理的口径一致，见[AI 语音克隆与 TTS 工具](/posts/ai-voice-clone-tts-tools-2026/)。

## 7. 避坑：五件先说清的事

**第一，免费层的数据条款。**两款模型免费层都标注内容用于改进产品。拿真实客户通话、内部会议录音去免费层测试，等于把数据送进训练改进流程；生产与敏感场景直接上付费层，付费层官方承诺不用于改进产品。

**第二，声音克隆不是人人能开。**自定义声音克隆只对 Tier 3 项目开放，要过消费门槛与语音同意验证。做品牌语音前先确认项目等级，别按「发布即开放」排期；未经同意克隆他人声音还涉及肖像与声音权益，官方的同意验证正是为此设置。

**第三，知识截止 2025 年 1 月，上下文 128K。**语音智能体答错最新信息多半是这个原因：要么接搜索 grounding（注意每月 5,000 次免费额度与超额单价），要么把业务数据经工具调用喂给它。128K 上下文对长通话加多轮工具结果并不宽裕，长会话要做摘要与截断策略。

**第四，发布伙伴的证言不是独立实测。**官方博客里的 Aira、LiveKit、Stream、Zoho 等评价来自发布合作方，经 Google 渠道发布；0.39 秒与 79.6% 有 Artificial Analysis 的第三方测量支撑，可信度更高；翻译竞品对比出自 Google 自测。真实电话线路的噪声、高并发下的稳定性，要等独立压测，选型时给这两项留验证时间。

**第五，价格「没涨」不等于账单不变。**单价与上一代相同，但思考 token 计入输出价：高思考档用得越多，单通成本越高；搜索 grounding 超额、视频输入（$1/百万 token）都是新增变量。上线前用真实话术跑一周影子流量，按实际 token 结构算账，再定档位策略。

## 常见问题

**Gemini 4 Live 和 Gemini 应用里的语音聊天是什么关系？**
Gemini 4 Live 是模型，Gemini 应用的 Live 语音对话是入口之一。12 月 2 日起，Gemini 应用里的语音对话已由 Gemini 4 Live 驱动（官方口径），新口音声音在应用的语音选择器里切换。开发者则通过 Live API 或 AI Studio 调用同一模型。

**国内用户现在能用上 Gemini 4 Live 吗？**
按官方名单：Gemini 网页版对中国大陆仅标注 Workspace 账号，个人账号无官方入口；手机应用名单不含中国大陆；API 区域名单不含中国大陆。香港、澳门在应用名单内但不在 API 名单内。本文只陈述官方口径，不提供规避区域限制的方法；国内开发者可先用阿里云百炼的 Qwen-Audio-3.1-Live 北京区（人民币计费）落地同类功能。

**Live Translate 支持中文吗？**
官方称覆盖 70 多种语言；上一代官方语言名单包含简体与繁体中文。本代完整名单以官方文档为准，中文翻译质量官方未单独公布，建议用自己的真实语料在 AI Studio 里先测再决定。

**每分钟成本到底怎么算？**
Gemini 4 Live 按音频 token 计费：输入 $3/百万 token（约 $0.005/分钟）、输出 $12/百万 token（约 $0.018/分钟，含思考 token），活跃对话合计约 $0.023/分钟。Live Translate 输入 $3.50、输出 $21，按 25 token/秒折算约 $0.0368/分钟。实际账单受静音、思考档位与搜索调用影响，以官方账单为准。

**它和 OpenAI 的语音模型选哪个？**
看重响应速度与单位成本选 Gemini 4 Live（0.39 秒、约 $0.023/分钟）；看重复杂任务准确率的上限，OpenAI GPT-Live-1 略高（80.4% 对 79.6%）但慢 3 倍、贵约 2.5 倍；医疗金融等高可靠场景，Phonic 的 87.1% 目前最高。国内业务则优先考虑可直接接入的 Qwen-Audio-3.1-Live。更多工具选型与对比见[AI工具实测](/categories/ai工具实测/)中心页。

## 参考来源

- Google，[Gemini 4 Live & Gemini 4 Live Translate: Real-time AI](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)，2026 年 12 月 2 日（发布宣告、0.39 秒与 79.6% 的官方口径、入口与眼镜 12 月 10 日上市的一手来源，2026 年 12 月 3 日核对）。
- Google，[Gemini Developer API pricing](https://ai.google.dev/gemini-api/docs/pricing/)（Gemini 4 Live 与 Live Translate 的单价、免费层数据条款、搜索 grounding 价格与 Carbon 现价的一手来源，2026 年 12 月 3 日核对）。
- Google DeepMind，[Gemini 4 Audio - Model Card](https://deepmind.google/models/model-cards/gemini-4-audio)，2026 年 12 月 2 日（底座构成、128K 上下文、知识截止 2025 年 1 月与已知限制的一手来源）。
- Google，[Where you can use the Gemini web app](https://support.google.com/gemini/answer/13575153)（中国大陆「Workspace only」标注与支持语言、国家名单的一手来源）。
- VentureBeat，[Google unveils Gemini 4 Live and Live Translate](https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x)，2026 年 12 月 2 日（Artificial Analysis 延迟测量、竞品价格与延迟汇总、翻译基准转述的来源）。
- The Decoder，[Google launches real-time audio models Gemini 4 Live and Gemini 4 Live Translate](https://the-decoder.com/google-launches-real-time-audio-models-gemini-4-live-and-gemini-4-live-translate/)，2026 年 12 月 2 日（Tau Voice 排名第四、翻译持续滞后 4.81 秒与价格未变的独立报道来源）。
- 阿里云，[qwen-audio-3.1-live 模型文档](https://help.aliyun.com/en/model-studio/qwen-audio-3-1-live)（北京区 0.00333 元/秒、按连接时长计费与并发上限的一手来源，2026 年 12 月 3 日核对）。
- MarkTechPost，[Alibaba Qwen Releases Qwen-Audio-3.1-Live](https://www.marktechpost.com/2026/12/02/alibaba-qwen-audio-3-1-live-full-duplex-speech-model/)，2026 年 12 月 2 日（Qwen 前后台架构与 FDB-V3 自报成绩的转述来源）。

## 更新记录

- 2026-12-03：首发。事实核对日期 2026-12-03；一手来源为 Google 官方博客、API 定价页、DeepMind 模型卡与阿里云官方文档，延迟与任务准确率数据来自 Artificial Analysis 第三方测量，翻译竞品对比为 Google 自测经媒体转述；文中标注「估算」处为本站计算，非实测结论。国内可用性按官方名单口径表述，官方区域名单变化后将更新本文与 Gemini 档案页。

---
title: "阶跃 Step 模型档案：Step 5 正式版规格、价格、权重状态与「1/8 成本」争议"
date: 2026-10-28T06:20:00+08:00
lastmod: 2026-12-08T09:40:00+08:00
draft: false
categories: ["中国与开源模型"]
tags: ["档案", "国产大模型", "开源模型", "阶跃星辰"]
description: "阶跃星辰 Step 大模型持续更新档案：Step 5 正式版 12 月 1 日发布（HungerG 揭晓）、五档推理与人民币价格、任务成本降 36% 的口径、正式版权重未放状态、Preview 权重与 StepFun 许可证 1.0 商用条款。"
showtoc: true
---

**阶跃星辰（StepFun）的最新旗舰是 Step 5 正式版：2026 年 12 月 1 日发布。** 它就是 11 月下旬在编程工具 Qoder 和 OpenCode 里匿名免费测试、被开发者称为 HungerG 的模型。正式版 API 单价与 9 月的预览版相同，但第三方评测机构 Artificial Analysis 的实测显示，它的综合智能指数从预览版的 29 分升到 40 分，完成同等任务的平均成本下降 36%。需要先说清：**正式版权重目前还没有放出**，现阶段只能通过 API 和合作编程工具使用；10 月 15 日放出的是预览版（Step 5 Preview）权重，许可证为阶跃自研的「StepFun 模型许可证 1.0」，对中小开发者基本无限制，对大厂和硬件预装有约束。

这一页是阶跃 Step 系列的档案页，每次有新版本或新消息都会更新。正式版的发布细节、跑分拆解与接入渠道见本站专篇《阶跃 Step 5 发布：HungerG 真身与价格用法》。

## 基本信息

| 项目 | 内容 |
| --- | --- |
| 公司 | 阶跃星辰（StepFun），上海 |
| 当前旗舰 | Step 5（2026-12-01 正式发布；Preview 于 2026-09-20 发布） |
| 模型 ID | `step-5`（阶跃开放平台）；OpenRouter 为 `stepfun/step-5` |
| 开源状态 | 正式版权重未放出（官方发布帖称「Open weights are coming」，无日期）；Preview 权重已于 2026-10-15 放出（BF16 / FP8） |
| 许可证 | Preview 权重为 StepFun 模型许可证 1.0（原 Apache 2.0）；正式版权重许可证待放出时确认 |
| 使用入口 | 阶跃开放平台 API、OpenRouter、Qoder / Qoder IDE、Command Code GOAT；Preview 另有 Step 5 Studio、Vercel AI Gateway |
| 国内可用 | 是（阶跃开放平台中国站已列人民币价格） |

## 版本时间线

| 时间 | 事件 | 要点 |
| --- | --- | --- |
| 2026-12-01 | Step 5 正式发布 | 官方发布帖宣布可用；同日上线 Command Code GOAT 档位，Qoder 给出限时 0.18 倍积分（四折）上线价 |
| 2026-11-30 | HungerG 揭晓 | Qoder 公布 HungerG 是 Step 5 早期版本并退役匿名版；OpenRouter 上架 `stepfun/step-5` |
| 2026-11-23 | HungerG 匿名上线 | Qoder 以「隐身模型」免费开放盲测 7 天（11 月 23–30 日），OpenCode 次日跟进 |
| 2026-10-15 | Step 5 Preview 权重开源 | 许可证从 Apache 2.0 改为自研 StepFun 模型许可证 1.0 |
| 2026-10-12 | 上线腾讯 WorkBuddy | 10 月 12–25 日独家限免（已结束） |
| 2026-10-10 | 登顶 OpenRouter Trending 榜 | 日榜全球第二 |
| 2026-09-20 | Step 5 Preview 发布 | 新一代旗舰基座模型 |
| 更早 | Step 3.5 Flash、Step 3.7 Flash | 同一条「把算力高效转化为智能」的路线 |

## Step 5 规格速查

| 项目 | 数据 |
| --- | --- |
| 架构 | 稀疏 MoE；「92 层窄深结构、Sparse GQA」为 Preview 技术博客口径，正式版介绍页未重述，是否沿用未见官方明示 |
| 参数 | 总参数约 600B，每 token 激活约 27B（阶跃 12 月 1 日发布帖与合作方口径；官网介绍页与开发者文档未写参数量） |
| 上下文 | 最高 100 万 token；单次最大输出 64,000 token |
| 输入模态 | 文本、图片、视频（官方文档口径，单次最多 60 张图）；Artificial Analysis 模型页只列文本与图片，视频支持范围以文档与控制台为准 |
| 推理档位 | 5 档：`low`、`medium`、`high`、`xhigh`、`max`（Preview 为 3 档） |
| API 格式 | OpenAI 兼容 Chat Completions、Anthropic 兼容 Messages、OpenAI Responses 兼容，共 3 种 |
| 主攻场景 | AI 编程、软件工程、专业知识工作、金融（官方定位为「面向智能体工作的旗舰模型」） |
| 官方仓库（Preview） | Hugging Face `stepfun-ai/Step-5-Preview-BF16`（另有 FP8 版） |

注意：Hugging Face 上有个 `SHSLab/Step-5-Preview-BF16` 镜像比官方早约 10 天出现，**它不是官方仓库**，下载认准 `stepfun-ai`。正式版权重未放出前，能下载的仍是 Preview 权重，两者成绩差距明显，不要混为一谈。

## 成绩与热度

- **Artificial Analysis 智能指数（v5.0.2）40 分**，Preview 同版本为 29 分，9 项子评测全部高于 Preview。注意版本陷阱：Preview 9 月曾报 44 分，那是旧版指数 v4.3.2 的成绩，指数换代重校准后不能与 40 分直接比。
- **关键子项（AA 实测）**：FrontierCode-AA 2.0 编程 25.1%（Preview 11.6%）、Terminal-Bench 4.1 为 44.4%（33.8%）、AutomationBench-AA 65.5%（51.0%）、HLE-Diamond 43.5%（约 24%）、AA-Briefcase 知识工作 Elo 1,479（1,421）。
- **横向位置**：40 分低于同价位模型中位数 43 分；国产模型里 Kimi K3.1 Pro 为 47 分、Qwen4 Max 为 43 分（BlockBeats 12 月 1 日查阅 AA 数据口径）。短板明确：文档处理评测 GDP.pdf 只有 17.8%，首个答案 token 平均 32.27 秒，交互式问答体感偏慢。
- **OpenRouter**：Preview 时期 Token 用量周榜、日榜全球第二；正式版 11 月 30 日上架。
- **daily.dev Kingbench 3 编程实测**（Preview 时期）：8 个任务 67/80（83.75%），高于 GLM 5.3 Flash。
- 官方真实任务演示（Preview 时期）：GPU Kernel 优化连续执行约 22 小时、ESP32 开发板自主改造连续执行 3 小时以上（官方公布，效果受工具环境影响）。

## 价格（API）

正式版与 Preview 同价（阶跃国际站与中国站价格页，2026-12-02 核对）：

| 计费项（每百万 token） | 美元价 | 人民币价 |
| --- | --- | --- |
| 输入 | $1.00 | ¥7.00 |
| 输入（缓存命中） | $0.10 | ¥0.70 |
| 输出（含推理过程） | $2.70 | ¥20.00 |

两个容易低估的点：输出价包含模型推理过程的 token，高推理档位跑长程任务时账单主要由推理长度决定；中国站价格页注明，10 月 14 日 00:30（北京时间）之前按量付费使用过 Preview 的用户，缓存命中价保留 ¥0.35，使用 Step 5 同样适用。按 Artificial Analysis 的混合口径（缓存命中、输入、输出按 7:2:1 加权），Step 5 混合单价约 $0.54/百万 token。

### 任务成本降 36% 的账

单价没变，任务成本却降了 36%，账出在 token 用量上：AA 实测显示 Step 5 完成评测任务的平均输出 token 比 Preview 少 53%，总输入量少 33%，加权平均任务成本降到 $2.53。智能体任务每轮都要重发上下文，输入费用占总账单九成以上，无效轮次减少会直接拉低总成本——「少说废话」比降单价更省钱。

### 「1/8 成本」怎么看

官方说法：按 Artificial Analysis 口径，Step 5 Preview 单任务成本 $0.71，Claude Opus 5 为 $5.86，约 1/8。

第三方质疑也很有道理：参照系选的是市面上最贵的模型之一；同一口径下 DeepSeek V4.1 Flash 单任务成本只有 $0.27，比 Step 5 更低。引用「1/8」时要同时写明参照系。正式版的新口径是与自家 Preview 比：任务成本 $2.53，降 36%（Preview 约 $3.95 为按降幅反推的估算值）。

## 许可证：StepFun 模型许可证 1.0（Preview 权重）

- 商业产品**任一自然月月活超 1 亿或收入超 2000 万美元**：须显著展示「Powered by StepFun AI」。
- **硬件厂商预装**（手机、汽车、眼镜、可穿戴、机器人、智能家居）：须另签商业许可。
- **MaaS 连续 12 个月总收入超 2000 万美元**：须另获商业许可。
- 「衍生成果」定义很宽：微调、蒸馏、合并、量化、剪枝，以及实质基于模型输出训练的模型都算。

对个人开发者和中小团队基本无感，限制主要针对手机厂商、云厂商和大型 MaaS 平台。正式版权重放出时是否沿用同一许可证，官方未公布，以放出时的条款为准。

## 怎么用

1. **阶跃开放平台 API**：模型 ID `step-5`，人民币 ¥7 / ¥0.70 / ¥20，3 种接口格式同时兼容 OpenAI 与 Anthropic 两套格式，已有代码迁移成本低（基于文档的推断，未做本站实测）。
2. **编程工具内直接选**：Qoder / Qoder IDE 限时 0.18 倍积分（四折）上线价，恢复原价时间官方未公布；Command Code GOAT 档位内含 Step 5。OpenCode Go 限时活动（北京时间 12 月 8 日零时至 12 月 22 日零时）：Step 5 额度由每月 $15 档升至 $60 档，$10 订阅两周可用，账目与避坑见[Step 5 升 $60 档：OpenCode Go 值不值](/posts/step5-opencode-go-promo/)。注意 HungerG 的免费期已于 11 月 30 日结束，现在不是免费。
3. **第三方平台**：OpenRouter `stepfun/step-5`（美元 $1.00 / $0.10 / $2.70）；Preview 另有 Vercel AI Gateway、腾讯 WorkBuddy（限免已结束）。
4. **自己部署**：正式版权重未放出，暂时不能本地部署。Preview 权重 BF16 体积约 1.2TB，官方 vLLM 镜像 `vllm/vllm-openai:step-5-preview`；FP8 单节点需 4×B300，BF16 需 8×B300 或 16×H200。个人工作站跑不动。
5. **社区量化（Preview）**：已有 GGUF 版（256GB 起），但 llama.cpp 主线暂不支持该架构，只能用 ik_llama.cpp 分支，还很早期。

推理档位选法（依据档位定义与计费结构推断，非本站实测）：日常问答、简单改码用 `low` 或 `medium`；常规开发任务用 `high`；跨多文件、多轮工具调用的长程任务再上 `xhigh` 或 `max`，并给单次任务设预算上限。三套接口里推理档位的参数名各不相同：Chat Completions 用 `reasoning_effort`、Messages 用 `output_config.effort`、Responses 用 `reasoning.effort`，迁移代码时别只改模型名。

## 和其他国产模型怎么选

- 长周期 Agent、编程智能体，想要性价比：Step 5（卖点是任务成本效率，AA 数据支撑；综合智能未登顶）。
- 要最强综合效果：[Kimi K3.1 Pro](/posts/kimi-guide/)（AA 47 分，任务成本比 Step 5 高约三成，BlockBeats 口径）。
- 要最低价格：[MiniMax M3.1 Flash](/posts/minimax-guide/) 或 DeepSeek V4.1 Flash。
- 办公文档处理：Step 5 的 GDP.pdf 只有 17.8%，现有数据不支持优先选它。

## 常见问题

**Step 5 正式版和 Preview 有什么区别？**
推理档位从 3 档扩到 5 档（新增 `xhigh`、`max`）；AA 智能指数同版本从 29 分升到 40 分，任务成本降 36%；API 单价不变。最大的区别在权重：Preview 权重已放出可下载，正式版权重未放出，只能用 API。

**Step 5 权重什么时候放出？**
官方未公布日期。阶跃在 X 发布帖中称「Open weights are coming」，官网介绍页未提权重开放计划，只表示计划开源其内部评测基准。需要本地部署的团队先用 Preview 权重，并留意两者成绩差距。

**Step 5 和 Step 3.5 Flash、3.7 Flash 是什么关系？**
Flash 系列是阶跃之前推出的轻量快速模型，Step 5 是新一代旗舰基座，参数更大、上下文更长，主攻长周期 Agent 和编程任务。追求低价和速度的场景，Flash 系列仍可以用。

**个人能免费试用吗？**
HungerG 的免费盲测期已于 11 月 30 日结束。可以走阶跃开放平台按量付费接入，或用 Qoder 的限时四折上线价先验证编程效果（恢复原价时间官方未公布）。腾讯 WorkBuddy 的独家限免期是 10 月 12–25 日，已经结束。

**新许可证对个人和小团队有影响吗？**
基本没有。StepFun 模型许可证 1.0 的额外义务只针对月活超 1 亿或收入超 2000 万美元的产品、硬件预装厂商和大型 MaaS 平台。个人项目和中小团队正常使用、微调都可以，但要注意「衍生成果」也受许可证约束。正式版权重放出时以新条款为准。

**下载权重要注意什么？**
认准 Hugging Face 上的官方组织 `stepfun-ai`。抢先出现的 `SHSLab` 镜像不是官方仓库，来源无法保证。目前可下载的是 Preview 权重，正式版权重未放出。

**「1/8 成本」可以直接引用吗？**
建议加上前提。这个数字是官方按 Artificial Analysis 口径、拿 Claude Opus 5 作参照算出来的；同一口径下 DeepSeek V4.1 Flash 的单任务成本更低。引用时写清参照对象，避免误导。正式版可引用的新口径是任务成本 $2.53、比 Preview 降 36%。

**Step 5 适合普通用户日常聊天吗？**
可以用，但它的强项在长周期 Agent 和编程任务，且首个答案 token 平均要等 32 秒（AA 实测），即时问答体感偏慢。只是日常聊天、写写文案，用阶跃的消费端产品或其他国产助手体验差别不大，不必专门去调 API。

## 相关报道

- [阶跃 Step 5 发布：HungerG 真身与价格用法](/posts/stepfun-step-5-launch/)
- [Step 5 升 $60 档：OpenCode Go 值不值](/posts/step5-opencode-go-promo/)
- [开源倒计时：Step 5 Preview 登顶 OpenRouter 趋势榜](/posts/2026-10-13-step-5-preview/)
- [Step 5 开源复盘：协议改了、量化来了，「1/8 成本」经不经得起算](/posts/2026-10-15-step-5-review/)
- 更多中国与开源模型：[/categories/中国与开源模型/](/categories/中国与开源模型/)

## 更新记录

- 2026-12-08：新增 OpenCode Go 限时活动——Step 5 额度 12 月 7 日起由每月 $15 档升至 $60 档（北京时间 12 月 8 日零时至 12 月 22 日零时），活动后档位官方未明示；专篇见[Step 5 升 $60 档：OpenCode Go 值不值](/posts/step5-opencode-go-promo/)，事实核对日期 2026-12-08。
- 2026-12-03：合并 Step 5 正式版要点——正式发布与 HungerG 时间线、五档推理与三套 API 格式、AA 智能指数 40 分（同版本口径，纠正旧 44 分的跨版本误读）、缓存价与任务成本降 36%、正式版权重未放状态与四条接入渠道；事实核对日期 2026-12-02。
- 2026-10-28：建立档案页，收录 Step 5 发布、开源、许可证和价格信息。
- 2026-10-28：补充常见问题

*资料来源：阶跃星辰 Step 5 官方介绍页、开发者文档与中国站价格页（2026-12-02 核对）；Artificial Analysis Step 5 评测页（智能指数 40、任务成本与延迟的独立实测）；BlockBeats、Dataconomy 2026-12-01 报道；环球网、上观新闻、澎湃新闻、IT之家 2026 年 9–10 月报道；Hugging Face 官方仓库与许可证原文（2026-10-15 人工核实）；daily.dev Kingbench。文中标注「推断」「估算」处为本站计算与推断，非实测结论。*

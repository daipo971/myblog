---
title: "中国与开源模型"
description: "DeepSeek、Kimi、MiniMax、阶跃 Step、智谱 GLM、可灵等中国与开源大模型的发布解读、价格、许可证和国内上手方法，按模型整理，持续更新。"
---

这里收录本站所有关于中国大模型和开源模型的文章：新模型发布当天的解读、价格和许可证怎么算、国内怎么用、开源权重怎么本地部署。按模型分组，新文章会持续补进来。

## 先从这里开始

- [DeepSeek 完全指南](/posts/deepseek-complete-guide-2026/)：最常用的免费国产模型，从注册到 API 一篇讲完。
- [本机运行大模型完整指南](/posts/ai-local-llm-guide-2026/)：用 Ollama 和 LM Studio 在自己电脑上跑开源模型。
- [中国大模型 API 价格表](/posts/china-llm-api-pricing/)：8 家旗舰模型输入输出价、缓存价对照，每月更新。

## 按模型看

**DeepSeek**
- [DeepSeek 完全指南与版本档案](/posts/deepseek-complete-guide-2026/)
- [DeepSeek-V4.1-Flash 发布与国内使用指南](/posts/2026-10-18-deepseek-v41-flash/)
- [六款中国模型被指用禁运芯片](/posts/blackwell-fingerprint-chinese-models/)：前 OpenAI 研究员的权重指纹报告，未证实违法，四家公司未回应
- [LobsterAI 3.0 怎么用？手机能远程给电脑派活](/posts/lobsterai-3-guide/)：国产 DeepSeek Harness 引擎，手机 App 远程给电脑派活，国内可直接下载的本地办公智能体。
- [AI操作电脑哪家国内能用？DeepSeek先行](/posts/deepseek-v41-flash-computer-use/)：12 月 14 日三家同日发，DeepSeek 1214 版 MIT 开源、Windows 与 Mac 都能接，Skydive 与 Gemini Agent 的门槛对照。
- DeepSeek 语音助手已上线（2026-12-18 核对，媒体转述）：App 内可直接语音陪聊、查信息、帮写帮分析，四种音色（贝壳、白浪、海星、暗潮）带「智能搜索」开关；iOS 接入灵动岛与实时活动，安卓接入荣耀灵动胶囊、小米超级岛，锁屏可挂断和静音。更新 App 后在对话页找语音入口，本站未实测，入口位置以你手机界面为准；来源：[IT之家实测](https://www.ithome.com/1/043/783.htm)。上手先看[DeepSeek 完全指南](/posts/deepseek-complete-guide-2026/)。

**Kimi（月之暗面）**
- [Kimi 模型档案](/posts/kimi-guide/)：全版本、价格、开源进度，先看这页
- [Kimi K3.1 Pro 发布：跑分与开源时间表](/posts/2026-10-24-kimi-k3-1-pro-launch/)
- [Kimi K3.1 Pro 普通人上手指南](/posts/kimi-guide/)
- [Kimi K3.1 Pro 权重开源了：本地部署完整教学](/posts/kimi-k3-1-pro-local-deploy/)：权重与授权已公开，8 卡集群 vLLM 部署步骤与硬件账）
- Kimi K3.2 Flash API 已上线（2026-12-29 核对官方文档，文档 12 月 28 日更新）：月之暗面 12 月 22 日首款 Flash 模型，100 万 token 上下文、原生图片与视频输入；`kimi-k3.2-flash` 现可在 Kimi 开放平台直接调用，最低充值 10 元，累计充值决定账户等级与限速。全上下文统一价输入 ¥2.00、输出 ¥8.00、缓存命中 ¥0.04／百万 token（官方说明，2026-12-29 核对），缓存写入另行计费，TTL 默认 5 分钟、可传 1 小时档。注意：思考模式始终开启、关不掉，`reasoning_effort` 五档默认 max，日常建议显式设 low／medium／high 压低延迟与思考长度；视觉输入不支持公网图片 URL，须用 base64 或 `ms://` 文件；联网搜索官方称正在更新、近期不建议用于生产。官方自列局限：易过度解释、max 档易过度思考、偶尔越界探索文件；本站未实测，开源权重仍未见开放。选型先看 [Kimi 模型档案](/posts/kimi-guide/) 与 [中国大模型 API 价格表](/posts/china-llm-api-pricing/)。来源：[Kimi 官方文档](https://platform.kimi.com/docs/guide/kimi-k3-2-flash-quickstart)、[Kimi 定价页](https://platform.kimi.com/docs/pricing/chat)。

**MiniMax**
- [MiniMax M4 发布：2.74 万亿参数登陆国产芯片](/posts/minimax-m4-launch/)

**阶跃 Step**
- [阶跃 Step 模型档案](/posts/stepfun-step-guide/)
- [Step 5 Preview 登顶 OpenRouter 趋势榜](/posts/stepfun-step-5-launch/)
- [Step 5 开源复盘：协议、量化与成本](/posts/2026-10-15-step-5-review/)
- [Step 5 正式发布：HungerG 真身与价格用法](/posts/stepfun-step-5-launch/)：12 月 1 日正式版，单价不变、任务成本降 36%，权重未放
- [Step 5 升 $60 档：OpenCode Go 值不值](/posts/step5-opencode-go-promo/)：12 月 7 日限时活动，10 美元换 60 美元计量用量，12 月 22 日零时结束

**智谱 GLM**
- [智谱 GLM 模型档案](/posts/glm-guide/)：从 4.5 到 5.3-Flash 全版本、价格、MIT 许可证与国内用法，先看这页
- [GLM-Legal：法律 agent 模型解读](/posts/2026-10-13-glm-legal/)
- [智谱 GLM-5.4 发布：28 层跑两遍的旗舰模型](/posts/glm-5-4-loop-transformer/)：首个 Loop Transformer 旗舰，750B 参数、视觉理解与 1M 上下文，Coding Plan 已上，API 与权重待定

**百度文心**
- [百度 ERNIE 5.5 Flash 权重开源了](/posts/ernie-5-5-flash-preview-open-weights/)：280B 总参数、每 token 激活 14B、100 万上下文，Apache 2.0 协议，11 月 24 日上架 Hugging Face 与 ModelScope

**美团 LongCat**
- [LongCat-2.5 权重开源：1.6 万亿参数能下载，3.56TB 却拦住大多数人](/posts/longcat-2-5-open-weights/)：MIT 可商用，终端编码榜 88.4 分，BF16 约 3.56TB、示例部署 194 块国产加速器

**通义千问 Qwen**
- [通义千问 Qwen 模型档案](/posts/qwen-guide/)：Qwen3.8 版本、价格、许可证与国内用法，先看这页
- [Qwen4-Max 预览上线：百万上下文、只开 15 天](/posts/qwen4-max-preview-launch/)：Qwen4 家族首个可用模型，11 月 25 日到期下线
- [Qwen4-Max 正式上线：2.4 万亿参数按量计费，$1.50/$4.50——但旗舰本身不开源](/posts/qwen4-max-launch/)：11 月 16 日 GA，Work360 任务成本降 62% 是自家口径，基准读数冲突
- [Qwen4-35B-A3B 开源：本地能跑吗，多少钱](/posts/qwen4-35b-a3b-open-weights/)：12 月 4 日 Qwen4 首款开放权重，Apache 2.0，API $0.06/$0.36，本地 Q4 量化约 35GB
- [Qwen-Image-3.5多少钱？国内能用吗](/posts/qwen-image-3-5-launch/)：12 月 30 日发布，百炼北京区已上线，生成与改图合一、最多 10 张参考图、原生透明图；输出降价但输入图单独收费，闭源无权重

**腾讯混元**
- [腾讯混元 Hy4 正式版发布：首次带视觉，还能操作电脑](/posts/hunyuan-hy4-launch/)
- Hy4.1 flash 已发布并开源权重（2026-12-25 核对官方模型卡）：腾讯混元 12 月 24 日发布，220B 总参数（含 64B Engram 参数）、每 token 激活约 12B、100 万 token 上下文，支持文本与图片输入；官方称日常办公、前端编程与电脑操作提升，OSWorld 2.1 任务成功率 74.9%（官方自报、无独立实测，本站未实测），跨应用协作与精细化专业任务仍是官方自列短板。价格维持 Hy4 flash：输入 ¥0.5、输出 ¥2、缓存命中 ¥0.02／百万 token（媒体转述腾讯定价，2026-12-24）；已接入 WorkBuddy（限免至 2027 年 1 月 31 日）、元宝、ima 等产品，API 同步上线腾讯云 TokenHub 等平台。权重已上 Hugging Face、ModelScope 与 AtomGit，许可证为 Tencent Hy License，不是 Apache 2.0 或 MIT；官方 vLLM／SGLang 部署示例中 INT4 版仍用 8 卡张量并行，普通电脑本地跑不现实，普通人先用 WorkBuddy 或 API。选型先看 [Hy4 Flash 权重开源](/posts/hy4-flash-open-weights/) 与 [中国大模型 API 价格表](/posts/china-llm-api-pricing/)。来源：[腾讯官方模型卡](https://huggingface.co/tencent/Hy4.1-flash)、[IT之家 12 月 24 日报道](https://www.ithome.com/1/046/799.htm)。

**豆包**
- [豆包大模型檔案](/posts/doubao-guide/)：從 1.8 到 Seed 2.1 全版本、價格、許可證與國內用法，先看這頁

**蚂蚁 Ling（inclusionAI）**
- Ling-3.3-flash 已开源权重（2026-12-26 核对官方模型卡）：蚂蚁 inclusionAI 12 月 25 日发布，560B 总参数、每 token 激活 25B、100 万 token 上下文，支持文本、图片与视频输入，权重采用 MIT 许可证（官方说明）。Artificial Analysis Intelligence Index v5.1.1 得分 41、较 Ling-3.2-flash 的 30 分高 11 分（官方模型卡口径，本站未实测、无独立复现）；官方 SGLang／vLLM 示例为 8×141GB 级 GPU（H200／B200）张量并行，普通电脑本地跑不现实。官方模型卡未公布托管 API 价格，普通人暂无一键可用入口（第三方网关未核实）。与同周 Hy4.1 flash 对比，Ling 的 MIT 许可证更宽松（Hy4.1 为 Tencent Hy License），但参数与硬件门槛更高。选型先看 [中国大模型 API 价格表](/posts/china-llm-api-pricing/)。来源：[inclusionAI 官方模型卡](https://huggingface.co/inclusionAI/Ling-3.3-flash)。

**视频模型：可灵、Seedance**
- [可灵 AI 模型档案](/posts/kling-guide/)：从 1.0 到 4.0 全版本、价格、许可证与国内外用法，先看这页
- [可灵 Kling 4.0 上手指南](/posts/2026-10-18-kling-4-guide/)
- [Seedance 在即梦里怎么用](/posts/2026-10-14-seedance/)

## 海外对标与开源格局

- Meta Muse Glimmer 1.5 已开源（2026-12-20 核对官方模型卡）：Meta 12 月 18 日发布约 29.6B 参数的稠密多模态模型，Apache 2.0 权重在 Hugging Face，含 BF16 与 INT4／NVFP4 两种 4-bit 量化版，官方称 4-bit 版面向 24／32GB 消费级硬件本地部署，上下文超过 100 万 token；跑分主要为 Meta 自报（官方说明），本站未实测，国内下载未核实。本地跑开源模型先看[本地运行大模型教程：Ollama 和 LM Studio 离线用 AI](/posts/ai-local-llm-guide-2026/)。来源：[Meta 官方模型卡](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)。
- Mistral 5 Nano／Flash 预览已发布（2026-12-17，官方说明）：与 NVIDIA 联合预训练的开源权重 MoE，Nano 95B、激活约 7B，单张 Hopper GPU 可跑；Flash 422B、激活 24B，官方称对标 DeepSeek、GLM、Qwen 最新模型，AA 智能指数 40.4 为官方转述，本站未实测。预览 API 价 Flash 输入 0.21 美元、输出 0.60 美元／百万 token，Nano 为其半价（2026-12-18 核对）；许可证为修正版 MIT，模型托管商与大企业商用需另行授权，权重在 Hugging Face，国内下载与 API 付款未核实。来源：[Mistral 官方](https://mistral.ai/news/mistral-5/)、[SiliconANGLE](https://siliconangle.com/2026/12/17/mistral-announces-nano-and-flash-the-first-two-mistral-5-ai-family-models/)。本地跑开源模型先看[本机运行大模型完整指南](/posts/ai-local-llm-guide-2026/)。

- [Reflection Beam 模型档案](/posts/reflection-beam-guide/)
- [Reflection Beam 解析：501B 的「西方 DeepSeek」](/posts/reflection-beam-guide/)
- [Beam 开源：Apache 2.0 许可证意味着什么](/posts/2026-10-18-reflection-beam/)

## 相关支柱

- 国行 iPhone 的 Apple Intelligence、OpenAI / Anthropic / Google / Meta 等海外闭源模型的动态，见 [AI工具实测](/categories/ai工具实测/)。

## 行业观察

- [腾讯云神秘 Agent 爬高德事件](/posts/2026-10-15-chinese-agent-fleet/)
- [DeepSeek 开源超级 Agent 原型](/posts/deepseek-superagent-prototype/)：内部同款 Agent 系统改版开源，两天近万星，研究原型限定先说清

下面是本分类全部文章，按发布时间倒序排列。

---
title: "机器学习平台怎么选？2026 主流平台对比"
description: "Google、AWS、Azure、Databricks 四大机器学习平台 2026 年实况对比：定位、核心能力、真实价格与免费额度逐项核对官方页面，附开源方案与国内可达的免费算力选择。"
date: 2026-07-12T08:00:00+08:00
lastmod: 2026-12-07T12:00:00+08:00
draft: false
categories: ["AI工具实测"]
tags: ["对比", "API", "本地部署", "Google"]
summary: "选机器学习平台先看三件事：数据在哪朵云、要不要自己运维、预算怎么花。本文按 2026 年 12 月官方页面逐项核对四大云平台与三大开源方案的价格、免费额度与国内可达性，删掉旧版未经核实的数字，给出按场景选型的结论与避坑清单。"
showtoc: true
---

**结论先说：机器学习平台没有「最好的」，只有「最匹配你现状的」。** 数据和业务已经在某朵云上，就用那朵云自家的 ML 平台，迁移成本最低；数据团队主导、想把数据工程和模型训练放在一处，选 Databricks；还没上云、预算有限，先用免费算力加开源工具把流程跑通，再谈平台。2026 年这四家都已经把 AutoML、自定义训练、模型部署和 MLOps 打包成全生命周期服务，功能差距远没有价格结构和免费规则的差距大——选错计费方式，账单能差出一个数量级。

**更新说明**：本文是 2026 年 12 月 2 日的重写版。旧版（2026 年 7 月）里的免费额度、小时成本和功能评分没有可核查的出处，本次重写已全部删除；下文每个价格和额度都按各厂商官方页面重新核对，并标注核对日期与区域。云厂商调价频繁，数字以你下单时官网显示为准。

![插画：机器学习平台仪表盘，训练曲线与数据管道节点相连](/images/machine-learning-platforms-2026/cover.webp)

## 1. 先分清三类选择

市面上的机器学习平台可以分成三类，选型先定类别，再比产品：

1. **云厂商托管平台**：Google 的 Vertex AI（现 Gemini Enterprise Agent Platform）、Amazon SageMaker AI、Microsoft Azure Machine Learning。开箱即用，训练、部署、监控全托管，按计算资源付费。前提是你有对应云的账号和付款方式。
2. **数据平台型**：Databricks。定位是数据与 AI 一体化的湖仓平台，ML 是其中一层（Mosaic AI），跑在你自己的 AWS、Azure 或 Google Cloud 账号上，按 DBU 加云资源双重计费。
3. **开源自建**：MLflow、Kubeflow、TFX。软件免费，但服务器、运维、升级都是自己的事。适合有 Kubernetes 团队、或对数据不出机房有硬性要求的场景。

另外还有一类常被混为一谈的**免费 Notebook 服务**（Kaggle、Google Colab、飞桨 AI Studio 等），它们是学习和实验环境，不是生产平台，第 8 节单独讲。

**核对口径**：下文价格为 2026 年 12 月 2 日查阅官方定价页的按需价，区域在各节标注；免费额度以各官网当日页面为准。没有一家给出「综合评分」——旧版的 9/10 式打分没有依据，本文只比可核查的事实。

## 2. Google：Vertex AI（现 Gemini Enterprise Agent Platform）

先说名字，因为它三年改了两次。Google 的 ML 平台 2021 年把 AI Platform 和 AutoML 合并为 Vertex AI；2026 年 4 月 Cloud Next 上又更名为 Gemini Enterprise Agent Platform（Google 文档里也称 Gemini platform）。底层 API 地址（aiplatform.googleapis.com）和 AutoML、自定义训练、端点、Pipelines 等能力都延续了下来，只是控制台和文档换了名字。搜教程时用 Vertex AI 能找到的资料更多，两个名字指的是同一套东西。

**核心能力：**

- **AutoML**：图像分类、目标检测、表格分类/回归、时间序列预测，不用写训练代码，上传数据即可训练。表格 AutoML 是 Google 的传统强项。
- **自定义训练**：自带 TensorFlow、PyTorch、scikit-learn 代码，托管分布式训练，支持 GPU 和 TPU（TPU 是 Google 独有项，适合大规模训练）。
- **Model Garden**：200+ 模型目录，含 Gemini、Gemma、Anthropic Claude 家族和开源模型，可一键部署或微调。
- **MLOps 全套**：Pipelines（工作流编排）、Feature Store、Model Registry、模型监控（数据漂移与倾斜检测）、在线与批量预测端点。
- **Notebook 环境**：Workbench 或 Colab Enterprise，与 BigQuery 原生打通，数据在 BigQuery 里的团队用起来顺手。

**价格（官方定价页，2026-12-02 查阅）：**

- AutoML 图像：训练 $3.465/小时，部署与在线预测 $1.375/小时（分类）或 $2.002/小时（目标检测），批量预测 $2.222/小时。
- AutoML 表格：训练 $21.252/节点小时——这是全场最容易超预算的一项，一次表格训练跑几小时就是上百美元。
- 自定义训练按机器类型计费（us-central1）：n1-standard-4 约 $0.2185/小时，单卡 A100 机型 a2-highgpu-1g 约 $4.425/小时，8 卡 H100 级机型 a4-highgpu-8g 为 $148.212/小时。按 30 秒粒度计费、无最低时长，训练失败（非用户取消）不收费，支持 Spot 虚拟机降本。
- Pipelines：每次运行 $0.03，另加组件消耗的计算资源费。
- 部署到端点的模型即使没有预测请求也持续计费，必须手动取消部署才停表——这是 Vertex 账单最常见的坑。

**免费额度（重要变化）**：Google Cloud 新用户有 $300 赠金、90 天有效期，但官方文档写明：**2026 年 11 月 16 日及之后注册或升级的账号，这笔赠金不能用于支付 Gemini platform（即 Vertex AI）的服务费用**；试用期账号也不能给虚拟机加 GPU。也就是说，新用户现在想免费试 Vertex AI 的训练和部署，基本走不通赠金这条路。旧版文章写的「免费额度 $300/月」是错的，本次已删除。

**适合谁**：已经在 Google Cloud 上、数据在 BigQuery 里的团队；需要 TPU 大规模训练的场景；想用 AutoML 快速上线表格与图像模型的团队。不适合：指望用新用户赠金免费跑训练的人（规则已变，见上）。

## 3. Amazon SageMaker AI

AWS 在 2024 年底把 SageMaker 拆成两层：**SageMaker AI** 是经典的 ML 计算层（训练、推理、Notebook），**SageMaker Unified Studio** 是新的数据与 AI 统一开发环境（目录治理、Lakehouse、内置 AI Agent）。看价格时要分清自己在用哪一层，两边各有计费项。

**核心能力：**

- **Studio 开发环境**：JupyterLab、Code Editor（VS Code 开源版）、RStudio 等托管 IDE，Studio 本身免费，只为底层计算和存储付费。
- **AutoML 两条路**：Autopilot 自动建模（面向数据科学家，过程可见）；Canvas 无代码界面（面向业务分析师）。
- **JumpStart**：预训练模型库，一键部署或微调，模型本身不额外收费，只收底层实例费。
- **训练与推理**：托管分布式训练、超参数调优、HyperPod（面向大模型训练的弹性集群）；推理有实时、异步、批量、无服务器四种模式。
- **MLOps**：Pipelines、Feature Store、Model Monitor、Clarify（可解释性与偏差检测）、实验跟踪，以及托管版 MLflow。

**价格（按秒计费，无最低费用）**：核心是实例小时价。据 AWS Price List（us-east-1，2026 年 11 月核对）：ml.t3.medium（2 vCPU、4 GiB，Notebook 常用）$0.05/小时，ml.m5.xlarge $0.23/小时，带 T4 的 ml.g4dn.xlarge 约 $0.736/小时，带 A10G 的 ml.g5.xlarge $1.41/小时。省钱手段：Savings Plans 承诺 1 或 3 年用量最高省 64%，训练可用 Spot 实例。Unified Studio 的 Data Agent 按 $0.04/credit 计费，目录治理（SageMaker Catalog）每月有免费额度（4000 次 API 请求、20 MB 元数据存储）。

**免费额度**：新用户前 2 个月，每月 250 小时 ml.t3.medium Notebook 用量免费。另有 SageMaker Studio Lab 免费学习环境（AWS 定价页仍在列出，新用户开放情况以官网当日页面为准）。

**适合谁**：已经在 AWS 上的团队（数据在 S3、业务在 AWS 区域里）；需要完整 MLOps 工具链且不想自建的人；推理模式多变（实时+批量+无服务器混用）的场景。代价：组件多、计费项细，新手容易被闲置的 Notebook 实例和端点悄悄扣费，务必设预算告警和空闲关机。

## 4. Microsoft Azure Machine Learning

Azure ML 的计费结构是四家里最直白的：**平台本身不收费**。官方定价页明示 Azure Machine Learning 服务附加费为 $0，你只付虚拟机计算费（按秒计费），外加工作区带出的配套服务（Blob Storage、Container Registry、Key Vault、Application Insights 等，各自按价计费，金额通常远小于 GPU 小时费）。

**核心能力：**

- **工作区为中心**：计算实例（Notebook）、计算集群（训练）、数据资产、环境、模型注册表统一管理。
- **AutoML**：表格、文本、图像的自动建模，与 SDK/CLI 代码流并行。
- **部署**：托管在线终结点（实时推理）与批处理终结点（离线打分）；模型监控、负责任 AI 工具（可解释性、公平性、错误分析）是微软的传统强项。
- **MLflow 兼容**：实验跟踪和模型注册可直接用 MLflow API，已有 MLflow 习惯的团队迁移成本低。
- **混合云**：计算目标可以挂到本地或其它云的机器上，适合数据不能出机房、但想用 Azure 管理面的企业。

**价格（官方定价页与零售价，East US，2026 年 11 月核对）**：官方 FAQ 给的算例是 DS14 v2 每台 $1.196/小时（US West 2），10 台跑 100 小时训练共 $1,196，Azure ML 服务费 $0。GPU 机型按需价：NC4as T4 v3（1×T4）$0.526/小时，NC6s v3（1×V100）$3.06/小时，ND96asr A100 v4（8×A100）$27.197/小时，ND96isr H100 v5（8×H100）$98.32/小时。省钱手段：Savings Plan（1/3 年承诺小时消费）与预留实例，3 年期折扣可达五成左右（以机型为准）。

**免费额度**：新 Azure 账号有 $200 额度、30 天有效（官方定价页明示），可用于 Azure ML 的计算消耗。

**一个成本坑**：托管在线终结点按底层虚拟机持续计费，**不缩到零**——一天只来几次请求的模型和每秒千次请求的模型，闲置成本一样。间歇性打分改用批处理终结点，只在作业运行时消耗计算，省很多。

**适合谁**：微软生态企业（Microsoft 365、Azure 已在用）；合规与审计要求高的行业；需要混合云部署的团队。不适合：只想轻量跑个 Notebook 的个人（工作区配套资源对个人偏重，免费算力见第 8 节）。

## 5. Databricks 与 Mosaic AI

Databricks 和前三家不是同一类产品：它先是数据平台（湖仓、Spark、SQL），ML 是叠在数据之上的能力层，品牌叫 Mosaic AI。它运行在你自己的 AWS、Azure 或 Google Cloud 账号里，数据不出你的云账号；Databricks 收软件费（DBU），云厂商收机器费，两张账单分开算——这是理解它价格的前提。

**核心能力：**

- **数据与 ML 一体**：Notebook、数据工程（Lakeflow）、SQL 仓库、ML 训练在同一个工作区，Unity Catalog 统一治理数据、特征、模型和权限。
- **ML 原生集成**：MLflow 是 Databricks 创始团队的开源项目，实验跟踪、模型注册在平台内原生可用；自带 AutoML 与特征工程（Feature Engineering）。
- **Mosaic AI（生成式 AI 层）**：Foundation Model APIs 按 token 调用开源大模型（Llama、Qwen、DeepSeek、Kimi 等）；Model Serving 托管模型端点（CPU/GPU，支持缩到零与预留并发）；Vector Search 做 RAG 检索；AI Functions 在 SQL 里直接调模型；模型微调与 Agent 评估工具。

**价格（DBU 按秒计费，AWS 美东 Premium 档，2026 年 11 月核对）**：

| 工作负载 | 价格 |
| --- | --- |
| Jobs（经典集群） | $0.15/DBU |
| Jobs（无服务器） | $0.35/DBU |
| 交互式 Notebook（经典） | $0.55/DBU |
| 交互式 Notebook（无服务器） | $0.75/DBU |
| SQL 仓库（Classic/Pro/Serverless） | $0.22 / $0.55 / $0.70 每 DBU |
| Model Serving | $0.07/DBU |

关键区别：经典模式的 DBU 价只是软件费，底下的虚拟机由云厂商另行计费；无服务器模式的 DBU 价包含机器。Foundation Model APIs 按 token 折算 DBU，例如 Llama 3.1 8B 为 2.143/6.429 DBU 每百万 token（输入/输出），按 $0.07/DBU 折合约 $0.15/$0.45 每百万 token。GPU Model Serving 从单卡 T4 的 10.48 DBU/小时到 8 卡 H100 的 800 DBU/小时。

**免费额度**：Free Edition 永久免费（面向学习与非商业用途，有每日用量上限，仅无服务器计算，替代了已退役的 Community Edition）；正式评估有 14 天试用，最高 $400 额度——但试用期底下的云机器费仍由你的云账号承担。

**适合谁**：数据团队主导、已经在用 Spark/湖仓的公司；想把数据工程、特征、训练、RAG 放在一个治理面下的团队；多云部署需求。不适合：只想跑几个模型的个人或小团队——DBU 加云机器的双层计费对轻量用户不友好，学习曲线也陡。

## 6. 四大平台对比表

| 维度 | Google Vertex AI（Gemini Enterprise Agent Platform） | Amazon SageMaker AI | Azure Machine Learning | Databricks（Mosaic AI） |
| --- | --- | --- | --- | --- |
| 定位 | Google Cloud 全托管 ML 平台 | AWS 全托管 ML 平台 | Azure 全托管 ML 平台 | 数据+AI 湖仓平台，跑在三大云账号上 |
| AutoML | 图像、表格、预测，表格强 | Autopilot + Canvas（无代码） | 表格、文本、图像 | 有，偏表格与时序 |
| 自定义训练 | GPU/TPU，Spot 可用 | GPU 集群、HyperPod、Spot | GPU 虚拟机、Savings Plan | GPU 集群与微调服务 |
| 部署 | 在线/批量端点，闲置也计费 | 实时/异步/批量/无服务器 | 在线终结点不缩到零，批处理省钱 | Model Serving 支持缩到零 |
| MLOps | Pipelines、Feature Store、监控 | Pipelines、Feature Store、Monitor、Clarify | Pipelines、注册表、负责任 AI | Unity Catalog 治理、MLflow 原生 |
| 计费方式 | 按机器小时（30 秒粒度）+ AutoML 固定档价 | 按实例秒级计费 | 平台 $0 附加费，只付 VM 与配套服务 | DBU 按秒 + 云机器费（经典模式） |
| 免费/试用 | $300/90 天赠金，但 2026-11-16 后新账号不能用于该平台服务 | 前 2 个月每月 250 小时 Notebook | 新账号 $200/30 天 | Free Edition 永久免费（学习用）；14 天试用最高 $400 |
| 最适合 | GCP/BigQuery 用户、TPU 需求 | AWS 用户、完整 MLOps | 微软生态、合规与混合云 | 数据团队、湖仓与 RAG |

一句话总结：三家云厂商平台的功能清单高度重叠，选哪家主要看你的数据和账号在哪朵云；Databricks 的差异不在 ML 功能本身，而在「数据工程与 ML 同一个治理面」。

## 7. 开源方案：MLflow、Kubeflow、TFX

开源方案的共同点：软件免费，成本转移到服务器和运维人力。三个项目的现状差别很大，逐个说清。

**MLflow（推荐优先考虑）**：2026 年 11 月已发布 3.18.0，迭代很快。它从实验跟踪起家，现在定位是「面向 Agent、LLM 与 ML 模型的 AI 工程平台」：实验与参数记录、模型注册表、GenAI 追踪（OpenTelemetry 兼容）、LLM 评估、提示词管理、AI Gateway。`pip install mlflow` 即可本地启动，团队版自建 Tracking Server。Databricks、SageMaker AI、Azure ML 都提供托管版 MLflow，所以先用开源版养成习惯，日后上云不换工具。它的边界：MLflow 管「记录、评估、注册」，不管训练调度与弹性计算，生产部署要另配服务层。

**Kubeflow（有 K8s 团队再考虑）**：CNCF 毕业项目，2026 年 11 月发布 Community Distribution 26.10.0，采用日历版本号、每年约两个大版本、社区支持约 6 个月。组件齐全：Pipelines 2.18（工作流）、Trainer 2.4（分布式训练，旧 Katib 超参调优已弃用、由 OptimizationJob 接替）、KServe 0.21（模型服务）、Workspaces 2.0（Notebook 环境）、Hub（模型注册）。它能拼出和云平台同级的 MLOps 栈，但升级节奏意味着每年至少跟进两次大版本升级——没有专职平台工程师的团队，运维负担会压过收益。

**TFX（仅适合存量 TensorFlow 栈）**：Google 的生产级 ML 流水线框架，最新版 1.21.0（2026 年 6 月发布），仓库 2026 年 11 月仍有提交，维护未停但节奏明显放缓。它强绑定 TensorFlow 生态（数据校验、特征变换、模型分析、TF Serving 一整套），且当前版本要求 Python <3.13。新项目用 PyTorch 或通用框架的，不建议从 TFX 起步；已有 TFX 流水线在跑的，继续维护即可，不必急着迁移。

开源路线的真实成本账：省下的是平台软件费，付出的是 GPU 服务器采购或云主机费、K8s 运维、升级与故障处理的人力。单人或小团队做实验，MLflow 加一台带 GPU 的云主机（或免费算力，见下节）通常比自建 Kubeflow 更划算。

## 8. 国内用户怎么选：先过账号与支付这一关

四大平台对国内用户最大的门槛不是技术，是账号与支付：

- **Google Cloud**：中国大陆不在其计费支持国家名单内，也没有大陆区域。注册需要海外账单地址与国际信用卡，国内个人基本走不通正规路径。
- **AWS / Azure 全球区**：同样需要国际信用卡。两家在中国大陆有独立运营的分区（AWS 中国由光环新网与西云数据运营，Azure 中国由世纪互联运营），账号、计费、服务目录与全球区互不相通，价格也另算——用中国区就按中国区的服务清单选型，别拿全球区的功能表对照。
- **Databricks**：依托三大云账号，没有大陆区域，门槛随底层云账号走。

所以对国内大多数个人与小团队，现实路径是「免费算力 + 开源工具」起步，企业项目再考虑阿里云 PAI 或云厂商中国区。已核对的国内可达选项：

**Kaggle Notebooks（免费首选）**：每周 30 GPU 小时（有时更高），2×T4 或 P100 或 TPU v3-8，单次会话最长 12 小时（TPU 9 小时），输出保存 20 GB，无需信用卡。额度公开可见、每周刷新，是目前最可预期的免费 GPU 来源。缺点：Notebook 环境定位是竞赛与实验，产出要自己搬走。

**Google Colab（免费档）**：有 Google 账号即可用，但免费 GPU 额度官方不公布、可用性随负载波动，单次运行最长约 12 小时，空闲会断开。付费档 Colab Pro $9.99/月（100 计算单位）、Pro+ $49.99/月（600 计算单位）。适合快速验证想法，不适合排产式训练。

**阿里云 PAI（国内企业正路）**：覆盖数据标注（iTAG）、交互式建模（DSW）、分布式训练（DLC）、在线推理（EAS）全链路，人民币计费、国内区域（北京、上海、杭州、深圳、乌兰察布、广州）、实名认证开通。新用户试用：DSW 免费额度共 750 计费小时（每月 250 小时、连发 3 个月，限免费档机型）；DSW 资源包首购 100 计费小时 59 元。适合国内团队把实验直接搬到生产链路。

**飞桨 AI Studio（学习向）**：百度账号加实名认证即可用，算力按「点」发放——每日运行项目得 8 点，新用户任务另有赠点。注意两点：一是点数换算时长的口径在平台不同页面不一致（算力卡文档与常见问题页说法不同），以启动环境时页面提示为准；二是官方协议写明现阶段仅支持飞桨（PaddlePaddle），PyTorch 项目要先迁移。它更适合学飞桨生态和跑课程项目，不是通用训练平台。

一条务实的国内学习路径：Kaggle/Colab 跑通实验 → MLflow 本地记录实验与注册模型 → 需要稳定 GPU 或上线时，再上 PAI 或自购云 GPU 主机。想先理解 AI Agent 与模型部署的完整概念，可看本站的[AI Agent 是什么：主流框架对比与入门搭建](/posts/ai-agent-complete-guide-2026/)；免费额度怎么叠加用，见[2026 免费 AI API 完整清单](/posts/free-ai-api-guide/)。

## 9. 按场景选型

把前面的事实收成五条可执行的结论：

1. **业务已在某朵云上**：用该云的 ML 平台。数据搬运和权限打通的成本，远大于平台间的功能差异。AWS 选 SageMaker AI，Azure 选 Azure ML，Google Cloud 选 Vertex AI（Gemini Enterprise Agent Platform）。
2. **数据团队主导、湖仓已成型**：Databricks。数据工程、特征、训练、RAG 在一个治理面里，代价是 DBU 加云机器的双层账单要算清。
3. **个人学习与小项目验证**：Kaggle（每周 30 GPU 小时）+ MLflow。零成本跑通「训练—记录—评估」闭环，别一上来就开云平台账号。
4. **国内团队要上生产**：阿里云 PAI，或 AWS/Azure 中国区（按中国区服务清单核对功能）。数据合规要求高、必须留在境内的，这是默认选项。
5. **自建生产 MLOps**：有 Kubernetes 专职团队选 Kubeflow；没有就用云平台的托管 MLOps，或 MLflow 加自有服务层。TFX 只推荐给已有 TensorFlow 流水线的存量系统。

动手前先问自己三个问题：数据现在在哪、未来两年会不会换云？谁负责半夜处理训练故障？每月 GPU 预算的量级是多少？答案基本决定选型，功能对比表反而是次要的。

## 10. 避坑清单

1. **端点闲置计费**：Vertex AI 部署的端点、Azure ML 托管在线终结点、SageMaker 实时端点，都在没人调用时继续烧钱。用完立刻取消部署，间歇打分改批量模式。
2. **赠金用错地方**：Google Cloud 的 $300 赠金自 2026 年 11 月 16 日起的新账号不能用于 Gemini platform 服务；试用账号也不能加 GPU。注册前先看官方免费计划页面的限制条款，别按旧教程的说法规划。
3. **AutoML 表格训练的单价**：Vertex AI 表格 AutoML 训练 $21.252/节点小时，数据量大时一次训练就是数百美元。先用小样本验证效果，再开全量训练，并给训练时长设上限。
4. **Databricks 双层账单**：经典模式下 DBU 只是软件费，云虚拟机另算一笔。估算总价时把两层都算进去，无服务器模式则已含机器费。
5. **Notebook 忘关机**：SageMaker、Azure ML、PAI-DSW 的 Notebook 实例按运行时长计费。开自动关机或空闲回收，并给账号设预算告警（四大平台都有预算与告警功能）。
6. **区域价差**：同一机型在不同区域价格不同，GPU 容量也不同。选型时以你实际部署区域的价目为准，本文数字均为美东/美中区域示例。
7. **把免费 Notebook 当生产环境**：Kaggle、Colab、AI Studio 的会话会回收、额度会波动，模型和数据要及时导出备份；正式服务迁到 PAI、云平台或自有主机。
8. **开源自建低估运维**：Kubeflow 每年约两次大版本升级，TFX 有 Python 版本上限。自建前先确认有人能长期维护，否则托管平台的总成本反而低。

## 常见问题

**Q1：四大平台哪个最便宜？**
没有统一答案，因为计费结构不同：Azure ML 平台本身 $0 附加费、只付虚拟机；SageMaker 按实例秒级计费、Savings Plans 最高省 64%；Vertex AI 的 AutoML 是固定档价、自定义训练按机器小时；Databricks 是 DBU 加云机器双层。正确比法是拿你自己的典型工作负载（一次训练几小时、端点每月跑多久）到各家官方计算器里算同一道题。

**Q2：AutoML 和自己写训练代码怎么选？**
表格、图像这类标准任务且团队缺 ML 工程师时，先用 AutoML 拿到基线（Vertex AI 表格、SageMaker Autopilot、Azure AutoML 都可）。需要自定义模型结构、特殊损失函数或大模型微调时，切到自定义训练。两者在同一平台内可并存，不必二选一站队。

**Q3：个人学习有必要开云平台账号吗？**
没必要。Kaggle 每周 30 GPU 小时加 MLflow 本地跟踪，足够完成学习与作品集项目。等到需要稳定 GPU、团队协作或上线服务时，再开 PAI 或云平台账号，并先用试用额度验证（PAI-DSW 新用户 750 计费小时、Azure 新账号 $200、SageMaker 前 2 个月每月 250 小时 Notebook）。

**Q4：国内能直接注册 Google Cloud 用 Vertex AI 吗？**
不能走正规路径：中国大陆不在 Google Cloud 计费支持名单内，也没有大陆区域。AWS、Azure 全球区需要国际信用卡；两家的中国区是独立分区，账号与全球区不互通。国内用户优先考虑 PAI、Kaggle、飞桨 AI Studio 这类可达选项。

**Q5：开源方案能用在生产环境吗？**
能，但成本在运维。MLflow 做实验跟踪与模型注册已是事实标准之一（三大云平台都提供托管版）；Kubeflow 能拼出完整 MLOps 栈，前提是有人维护 Kubernetes 与每年两次左右的大版本升级。没有专职平台工程师时，托管平台通常更划算。

**Q6：为什么不同网站写的价格互相矛盾？**
云价格按区域、机型、计费模式（按需/承诺/Spot）变化，厂商还会调价；很多文章抄的是过期数字或把赠金误写成月度免费额度。本文数字均标注了核对日期与区域，你下单前应以官网当日价目复核——旧版文章的「$300/月免费额度」就是典型错误，已删除。

## 核验记录

**核验记录（2026-12-02）：** 本文为旧版（2026-07-12 首发、2026-10-28 修订）的整体重写。旧版的免费额度（$300/月等）、小时成本与 9/10 评分无可核查出处，已全部删除。Google 部分核对自官方定价页（cloud.google.com/vertex-ai/pricing，2026-12-02 查阅）与官方免费计划文档（docs.cloud.google.com/free/docs/free-cloud-features）：AutoML 图像训练 $3.465/小时、表格训练 $21.252/节点小时、自定义训练机型价（us-central1）、Pipelines $0.03/次、$300 赠金 90 天及「2026-11-16 后新账号赠金不可用于 Gemini platform 服务」的限制，均与原文一致；更名链（AI Platform → Vertex AI 2021 → Gemini Enterprise Agent Platform 2026-04）据 Google 官方产品页与 Firebase 文档。SageMaker 部分核对自 AWS 官方定价页（aws.amazon.com/sagemaker/pricing 与 /sagemaker/ai/pricing，2026-12-02 查阅）：Unified Studio 与 SageMaker AI 双层结构、免费层 250 小时、Savings Plans 最高 64%；实例小时价据 AWS Price List（us-east-1，2026 年 11 月核对）。Azure ML 部分核对自微软官方定价页（azure.microsoft.com/pricing/details/machine-learning，2026-12-02 查阅）：服务附加费 $0、官方算例 DS14 v2 $1.196/小时、新账号 $200/30 天；GPU 机型价据官方定价页与零售价 API（East US，2026 年 11 月核对）。Databricks 部分据官方价目（AWS 美东 Premium 档，2026 年 11 月核对）：DBU 费率表、Model Serving $0.07/DBU、Free Edition 与 14 天试用最高 $400。开源部分据各项目官方发布信息：MLflow 3.18.0（2026-11-02，mlflow.org）、Kubeflow Community Distribution 26.10.0（2026-11-06，blog.kubeflow.org）、TFX 1.21.0（2026-06-18，GitHub tensorflow/tfx）。国内选项据阿里云帮助中心 PAI 计费指南（DSW 试用 750 计费小时等）与 Kaggle、Colab、飞桨 AI Studio 官方页面口径（2026 年 11 月核对）；AI Studio 点数换算在平台不同页面口径不一，文中已注明以页面提示为准。所有价格均为查阅当日按需价，会随厂商调价变化。分类单选「AI工具实测」，tags 4 个。

**站内链接：** [AI Agent 是什么：主流框架对比与入门搭建](/posts/ai-agent-complete-guide-2026/)、[从零手写一个会干活的 AI Agent：零框架完整教程](/posts/build-your-own-ai-agent-tutorial/)、[2026 免费 AI API 完整清单：从入门到实践](/posts/free-ai-api-guide/)、[Simular Box 教程：给 AI 配一台免费云电脑](/posts/simular-box-guide/)、[AI工具实测](/categories/ai工具实测/)。

## 参考来源

- [Vertex AI / Gemini platform 定价（Google Cloud 官方）](https://cloud.google.com/vertex-ai/pricing)
- [Google Cloud 免费计划与试用条款（官方文档）](https://docs.cloud.google.com/free/docs/free-cloud-features)
- [Gemini Enterprise Agent Platform 产品页（Google Cloud 官方）](https://cloud.google.com/automl?authuser=6&hl=ar)
- [Amazon SageMaker 定价（AWS 官方）](https://aws.amazon.com/sagemaker/pricing/)
- [Amazon SageMaker AI 定价与免费层（AWS 官方）](https://aws.amazon.com/sagemaker/ai/pricing/)
- [Azure Machine Learning 定价（Microsoft 官方）](https://azure.microsoft.com/pricing/details/machine-learning/)
- [Databricks 定价（官方）](https://www.databricks.com/product/pricing)
- [MLflow 发布记录（官方）](https://mlflow.org/releases)
- [Kubeflow Community Distribution 26.10 发布公告（官方博客）](https://blog.kubeflow.org/kubeflow-26.10-release/)
- [TFX 仓库（GitHub，tensorflow/tfx）](https://github.com/tensorflow/tfx)
- [PAI 产品规格与计费指南（阿里云帮助中心）](https://help.aliyun.com/en/pai/product-overview/pai-product-purchase-guidelines)

## 更新记录

- 2026-10-28：删除不实的联盟链接声明（本文没有联盟链接）
- 2026-12-02：整体重写。删除旧版未经核实的免费额度、小时成本与功能评分；按各厂商官方页面重新核对四大平台的定位、价格与免费规则（2026 年 12 月口径），新增开源方案现状、国内用户可达性与避坑清单；标题更新，网址不变

## 相关阅读

- [AI Agent 是什么：主流框架对比与入门搭建](/posts/ai-agent-complete-guide-2026/)
- [从零手写一个会干活的 AI Agent：零框架完整教程](/posts/build-your-own-ai-agent-tutorial/)
- [2026 免费 AI API 完整清单：从入门到实践](/posts/free-ai-api-guide/)
- [Simular Box 教程：给 AI 配一台免费云电脑](/posts/simular-box-guide/)
- 更多「AI工具实测」文章：[/categories/ai工具实测/](/categories/ai工具实测/)

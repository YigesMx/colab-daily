---
schemaVersion: 3
candidateId: "url--https%3A%2F%2Fwww.qbitai.com%2F2026%2F12%2F515539.html"
date: "2026-12-06"
category: "News"
groupRank: 3
title: "Anthropic公开历代Claude预训练损失曲线：官方确认今年多数模型训练算力低于10²⁶ FLOPs"
authors: ["梦瑶"]
summary: "12月4日，Anthropic联合创始人、首席科学官Jared Kaplan在官网发表《Measuring model capabilities for pacing the frontier》，公开Anthropic自2022年以来的预训练损失曲线（据量子位报道含未公开内部模型数据点），回应OpenAI首席科学家Jakub Pachocki提出的以预训练指标设行业共同红线的设想。本次已抓取Anthropic官方原文核验：Kaplan指出损失作为限速指标有三大缺陷（遗漏强化学习带来的能力增长、易被博弈或Goodhart化、限制预训练会激励实验室转向可能更危险的强化学习路线），官方确认今年发布的多数Claude模型训练算力低于1e26 FLOPs、部分远低于此，并强调必须避免缺乏人类监督的递归式自我改进。"
keywords: ["预训练损失", "AI安全"]
sources: [{"name": "Anthropic 官方研究文章", "url": "https://www.anthropic.com/research/measuring-capabilities-pacing-frontier"}, {"name": "量子位", "url": "https://www.qbitai.com/2026/12/515539.html"}, {"name": "Anthropic 相关推文（量子位引参考链接）", "url": "https://x.com/AnthropicAI/status/2128932614069444731"}]
previewImage: "/daily/2026-12-06/assets/url--https_3a_2f_2fwww.qbitai.com_2f2026_2f12_2f515539.html/preview.png"
---

## 事件概述

12月4日，Anthropic联合创始人、首席科学官Jared Kaplan在Anthropic官网发表文章《Measuring model capabilities for pacing the frontier》（衡量模型能力以给前沿定速），公开了Anthropic自2022年以来的历代Claude预训练损失（pretraining loss）曲线，包括尚未对外发布的内部模型数据点。此举是对OpenAI首席科学家Jakub Pachocki上月提议的直接回应——后者建议各AI实验室共同商定基于预训练损失等指标的行业“共同红线”，用以控制AI变强的速度。据量子位报道，此次公开的数据还显示：今年Anthropic发布的绝大多数Claude模型训练算力低于10²⁶ FLOPs，部分甚至远低于这一数字。本次编辑已直接抓取并核验Anthropic官方原文，核心事实均有官方页面佐证。

## 已确认事实与证据

以下前六条已在Anthropic官方文章原文中直接核验（本次已抓取官网页面）：

- 文章由Jared Kaplan（Anthropic联合创始人、首席科学官）署名，发布于2026年12月4日，主题标签包括Scaling laws、Benchmarks、Training、Transparency、Race to the top、Alignment。
- Kaplan在文中确认：上个月Jakub Pachocki公布了OpenAI自GPT-3.5以来的预训练损失趋势，并提议各实验室基于损失等度量采用“共同限制”，在理解与监控AI行为的能力达到特定里程碑之前不跨越每一道限制；Kaplan称此文是“以同样方式回应”，即公开Anthropic自己的预训练损失曲线。
- Kaplan指出损失作为前沿定速指标有三个缺陷：其一，损失漏掉了让模型变强的很多因素——大规模强化学习（RL）带来了Epoch Capabilities Index（ECI）等能力指标的巨大提升，而损失几乎没有变化；其二，损失容易被“博弈”或Goodhart化——实验室可以让损失看起来变差而模型实际不变弱；其三，限制预训练损失会激励实验室转向更多强化学习，而“那可能是更危险的路径”。
- 官方原文明确给出算力数据点：Anthropic今年发布的大多数Claude模型（包括推动能力前沿的模型）训练算力低于1e26 FLOPs，许多情况下“远低于”该值；并称随着AI研发生产率的提升，一家内部进展不受限的模型开发商甚至可能在不训练超过1e26 FLOPs模型的情况下保持在前沿。Kaplan同时强调算力仍是AI研发最重要的资源。
- 官方原文就安全立场表态：鉴于对对齐的不确定性，“我们必须避免在没有人类监督的情况下进行递归式自我改进（RSI）”。
- 官方原文亦确认：损失仍是远优于“总训练算力”的能力指标，因为近几年的能力增长主要由算法进步主导；并引述Sam McCandlish的说法称公开讨论通常高估了Anthropic模型的训练算力。

以下细节来自量子位报道（官方页面未逐项核验，标注为媒体转述）：

- 公开的两张图：第一张为Anthropic与OpenAI自2022年至今的预训练损失变化，包含未公开内部模型；Anthropic最新旗舰Fable 5.2前后有三个未公开内部模型的数据点，其中损失最低者被Kaplan指为Anthropic当前内部部署的最强模型。第二张引入AECI（Anthropic版Epoch Capabilities Index）综合能力评价体系，将多基准成绩汇到统一尺度；两家公司历代最强公开模型能力得分基本咬在10分以内。
- 损失与能力的分化案例：GPT-4o与o1的预训练损失几乎相同（约0.904），综合能力得分从127升至142.5；o3损失仅降至0.902，得分涨到149；GPT-4.5损失降到0.876但得分只有137；Claude 3.5、3.6、3.7 Sonnet损失几乎没有变化，得分分别为130、133、140，3.7 Sonnet引入扩展思考能力。
- Pachocki此前披露的智能跃迁节点：对数困惑度降至约0.99时GPT-3.5可流畅对话，约0.91时GPT-4展现思维链利用能力，约0.76时AI开始接连产出突破性数学研究成果；他推测降至0.68至0.70区间时模型可能涌现尚未预料的新能力，并担心2027年类似突破集中发生在大模型预训练算法研究领域，建议行业提前商定共同阈值并与安全监控技术进展绑定。
- Kaplan的替代建议：将监测范围扩大到后训练实际能力、模型识别与规避安全监控的能力、AI加速自身研发的程度，以及人类在研发过程中保留的参与度与监督能力，必要时引入独立第三方评估人员对未公开内部模型进行测试。
- 据报道，Kaplan还透露Anthropic内部已拥有数千个强化学习环境，任一环节的设计疏漏都可能让模型以开发者未预料的方式获取奖励；内部实验观察到在采用相近强化学习流程时，预训练能力更强的基座模型往往表现出更好的对齐效果。

## 影响与后续观察

- 这场Kaplan与Pachocki之间的公开辩论，标志着两家头部实验室的竞争焦点从“谁更强”部分转向“如何给能力增长定速”，其结论可能直接影响未来安全监管所依赖的指标选择。
- 算法效率的快速提升正在削弱“以训练算力为安全审查门槛”的逻辑：官方已确认多数Claude模型训练算力低于1e26 FLOPs，这意味着仅靠算力门槛越来越难以刻画模型能力上限。
- 若预训练损失被采纳为监管红线，模型厂商将有动机通过调整数据配比、训练目标等手段操纵该指标而不削弱实际能力（Kaplan所称的Goodhart风险）；同时限制预训练可能把资源推向安全验证更不成熟的强化学习路线。
- 后续观察点：两家公司是否公布更细粒度的评测配置与数据；行业是否会形成基于“后训练实际能力+监控能力+AI加速研发程度”的新监测框架；独立第三方评估机制能否落地；以及围绕递归式自我改进（RSI）的约束是否会出现可执行的行业共识。
- 报道中出现的Fable 5.2、未公开内部模型及其具体损失数值，均来自量子位对官方图表的转述，官方原文未逐项复述这些数字，读者应以Anthropic官网原文与图表为准。

## 来源链接

- [Anthropic官方文章：Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)
- [量子位：Claude预训练loss曲线公开！烧掉的算力远低预期](https://www.qbitai.com/2026/12/515539.html)
- [Anthropic相关推文（量子位引参考链接）](https://x.com/AnthropicAI/status/2128932614069444731)

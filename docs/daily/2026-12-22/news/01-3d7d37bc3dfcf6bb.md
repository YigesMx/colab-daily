---
schemaVersion: 3
candidateId: "url--azure.microsoft.com-aac28601f5be19b9897b9fb92a49f2c0"
date: "2026-12-22"
category: "News"
groupRank: 1
title: "OpenAI 发布 Voyager 计划：GPT-Ada 首次向外部伙伴开放，并同步进入 Microsoft Foundry 私密预览"
authors: []
summary: "12月21日 OpenAI 宣布 Voyager 计划，向筛选后的企业和研究机构开放未发布前沿模型，首发 GPT-Ada（Codex/API/合作平台可用）；微软同日宣布 GPT-Ada 进入 Microsoft Foundry 私密预览，GPT-6.3 Astra 正式商用。系统卡显示其网络安全能力达 Critical 阈值、生物/化学与自我改进达 High 阈值。"
keywords: ["前沿模型发布", "智能体安全"]
sources: [{"name": "OpenAI · Introducing OpenAI Voyager", "url": "https://openai.com/index/voyager"}, {"name": "Microsoft Azure Blog · GPT-Ada joins 6.3 Astra in Microsoft Foundry", "url": "https://azure.microsoft.com/en-us/blog/gpt-ada-joins-6-3-astra-in-microsoft-foundry-frontier-intelligence-for-the-worlds-hardest-problems-from-the-cloud-customers-trust/"}, {"name": "OpenAI Deployment Safety Hub · Addendum to GPT-6.3 Astra System Card: GPT-Ada", "url": "https://deploymentsafety.openai.com/gpt-ada"}, {"name": "OpenAI · GPT-Ada helps physicists make progress on decades-old problems", "url": "https://openai.com/index/gpt-ada-physics"}, {"name": "OpenAI · The next generation of game development", "url": "https://openai.com/index/next-generation-game-development"}, {"name": "CNBC · OpenAI launches Voyager, bringing advanced models and capabilities to select companies", "url": "https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html"}, {"name": "Engadget · OpenAI Just Announced A Program That Will Give Select Companies Access To Its Most Advanced Models", "url": "https://www.engadget.com/2352693/open-ai-voyager-will-give-select-companies-access-to-its-most-advanced-models/"}]
previewImage: "/daily/2026-12-22/assets/url--azure.microsoft.com-aac28601f5be19b9897b9fb92a49f2c0/preview.png"
---

## 事件概述

12 月 21 日，OpenAI 宣布推出 Voyager 计划，向经过筛选的企业和研究机构开放其尚未公开发布的前沿模型能力，首个开放模型为 GPT-Ada，可通过 Codex、OpenAI API 及合作平台使用。同日，微软 Azure 官方博客宣布 GPT-Ada 以私密预览（private preview）形式进入 Microsoft Foundry，与已正式商用的 GPT-6.3 Astra 并列，提供 Global Standard 与 Data Zone Standard 两种部署类型。OpenAI 以 19 世纪数学家 Ada Lovelace 为该模型命名。据系统卡附录，GPT-Ada 经邀请制、面向受信任企业的有限预览提供。

## 已确认事实与证据

OpenAI 官方 Voyager 页面列出了 GPT-Ada 在七个方向的能力演示（以下均来自官方自报结果）：

- **芯片设计**：从零设计 64 位乱序执行 RISC-V CPU 核心，最大推理力度下 90% 的设计同时满足功能正确、行为对齐与性能超越参考核三项标准；通过设计的平均估算吞吐为参考核的 5.0 倍（GPT-6.3 Astra 为 2.1 倍，GPT-6.2 Astra 为 1.6 倍）。在 SemiAnalysis 的 GDPx 芯片设计基准上，GPT-Ada 持久模式得分 37.1，是 Claude Fable 5.2（15.6）的两倍以上。
- **GPU 内核优化**：一个使用 GPT-Ada 的智能体团队将 Codex 中 GPT-6.3 Astra 的吞吐提升超过 30%（可比延迟下）；对 Moonshot AI Kimi K3.1-Pro 在 NVIDIA GB300 NVL72 与 AMD Instinct MI355X 上的内核改写，经 SemiAnalysis 验证的基准显示同样流量下可将约 1 亿美元硬件投入压缩至约 2800 万美元。
- **动画与游戏开发**：与 CRITTERZ 动画电影团队用 GPT-Ada 将 CRITTERZ Island 改造为 Unreal Engine 可玩游戏；OpenAI 官方 RSS 同日发布《The next generation of game development》，称两周内用 GPT-Ada 构建了两款游戏。
- **机器人**：内部基准覆盖 50 项常见任务，真实与仿真环境均超越 OpenAI 此前模型；示例包括从 3D 打印机取出花瓶时的自主调整、以及经反馈练习将钢琴曲从错 12/59 音改进到 59 音全对（20 分钟内）。
- **物理工程**：PCB Gym 电路板布局布线基准取得迄今最高分，超过竞品前沿模型两倍以上；与马自达合作中，候选模型找出令 CX-5 仿真风阻降低 9.3% 的设计。
- **预测**：在 ForecastBench 824 道知识截止后题目的回测中，预测误差较预测市场与社区共识降低 14.5%。
- **多智能体软件工程**：一名工程师以约 2130 词的提示监督约 70 个并行 GPT-Ada 智能体，两天、约 3000 累计智能体小时构建安全 Rust JavaScript 引擎 jillclimb，超过 37.5 万行代码，最终通过率接近 100%（所选测试集）。

安全方面，OpenAI 部署安全中心 12 月 21 日发布《GPT-6.3 Astra 系统卡附录：GPT-Ada》：GPT-Ada 达到其准备框架下网络安全（Cybersecurity）的 Critical 阈值，生物/化学与 AI 自我改进的 High 阈值；GPQA Diamond（无工具）96.97%；在 AAV 衣壳包装、SHP2 蛋白功能等 Critical 级生物评测上与 GPT-6.3 Astra 相当。官方称已应用迄今最强防护，并以内置防护与第三方评估作为扩大访问的前提。

独立报道方面，CNBC、Bloomberg、Engadget、Quartz 等当日均报道该计划。Engadget 援引 Sam Altman 的说法称 GPT-Ada 在 OpenAI 内部"已经带来变革性影响"（already been transformative）。

证据限制：OpenAI 官方页面仅给出日期、无精确发布时刻；合作伙伴名单、商业条款与 GPT-Ada 参数规模均未披露；上述基准成绩为 OpenAI 自报，其中芯片设计、内核优化部分标注经 SemiAnalysis 验证，其余尚待独立复现。GPT-Ada 在 Microsoft Foundry 的私密预览需申请审核，提交意向不保证获得访问。

## 影响与后续观察

Voyager 是 OpenAI 将未公开发布的前沿能力通过受控渠道向企业输出的新机制：伙伴可直接使用模型，也可由 OpenAI 研究人员代为在开发中模型上做实验，官方明确表示相关能力未来会进入公开发布的模型。这与 Anthropic 同期宣布限制外部用户用 Claude 做大模型预训练研究形成鲜明对照，两大实验室在"前沿能力如何对外"上走向相反方向。需要留意的风险点在于系统卡披露的网络安全 Critical 阈值——受控预览虽降低了滥用与蒸馏风险，但具体合作场景中的安全边界仍有待观察。后续关注：Voyager 首批合作伙伴与应用案例的披露、GPT-Ada 是否及何时进入公开模型序列、完整系统卡与第三方安全评估结论。

## 来源链接

- [OpenAI：Introducing OpenAI Voyager](https://openai.com/index/voyager)
- [Microsoft Azure 官方博客：GPT-Ada joins 6.3 Astra in Microsoft Foundry](https://azure.microsoft.com/en-us/blog/gpt-ada-joins-6-3-astra-in-microsoft-foundry-frontier-intelligence-for-the-worlds-hardest-problems-from-the-cloud-customers-trust/)
- [OpenAI 部署安全中心：Addendum to GPT-6.3 Astra System Card: GPT-Ada](https://deploymentsafety.openai.com/gpt-ada)
- [OpenAI：GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics)
- [OpenAI：The next generation of game development](https://openai.com/index/next-generation-game-development)
- [CNBC：OpenAI launches Voyager, bringing advanced models and capabilities to select companies](https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html)
- [Engadget：OpenAI Just Announced A Program That Will Give Select Companies Access To Its Most Advanced Models](https://www.engadget.com/2352693/open-ai-voyager-will-give-select-companies-access-to-its-most-advanced-models/)

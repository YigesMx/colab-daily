---
schemaVersion: 3
candidateId: "url--https%3A%2F%2Fblog.google%2Finnovation-and-ai%2Fmodels-and-research%2Fgemini-models%2Fintroducing-gemini-helium%2F"
date: "2026-12-19"
category: "News"
groupRank: 7
title: "Google 发布 Gemini Helium：匹配 Hydrogen 顶级智能且输出 token 少 40% 的高频档位"
authors: []
summary: "12 月 18 日 Google 发布 Gemini Helium（Koray Kavukcuoglu 署名）并在 API/AI Studio/Antigravity/Gemini app/AI Mode 全球推送，替代 Hydrogen 成为高频工作负载档位，Gemini 弃用数字版本号改用元素命名；官方称默认档匹配 Hydrogen 顶级智能且输出 token 少 40%+，内部实测编码成本降 20–30%，AutomationBench v1.5 得分 52.0%，AA Index v5.1 xhigh 55，定价 $1.50/$7.50 每百万 token。"
keywords: ["前沿模型发布", "智能体编程"]
sources: [{"name": "Google 官方博客", "url": "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"}, {"name": "官方模型卡", "url": "https://deepmind.google/models/model-cards/gemini-helium/"}]
previewImage: "/daily/2026-12-19/assets/url--https_3a_2f_2fblog.google_2finnovation-and-ai_2fmodels-and-research_2fgemini-models_2fintroducing-gemini-helium_2f/preview.png"
---

## 事件概述

12 月 18 日，Google 发布 Gemini Helium（由首席科学家 Koray Kavukcuoglu 署名），定位"为高频工作负载、并行子智能体与复杂日常任务带来同级最佳智能、速度与效率"，取代 Gemini Hydrogen 成为中高频工作档位；同时 Gemini 产品线弃用数字版本号，改用元素命名。模型即日起在全球开发者、企业与消费者各渠道推送。

## 已确认事实与证据

**官方博客全文已核验，要点如下。**

- **效率主张**：默认思考档位下匹配 Hydrogen 的最高智能得分，输出 token 减少 40% 以上；内部实时编码测试中，medium 档预估成本降低 20%–30%，xhigh 档编码回合完成速度快至 2 倍；开发者在内部编码测试中取消或回退编辑的次数减少 40%。
- **基准（官方自报，xhigh 为主）**：Zapier AutomationBench v1.5 得分 52.0%，超过部分更大的前沿模型；Artificial Analysis Intelligence Index v5.1 得分 55（Hydrogen 为 50）；Code Arena: WebDev 1755 分（较 Hydrogen +56，进入前十中最快）；SWE-sweep xhigh 达 18.9%（Antigravity CLI 并行子智能体口径）；AA-Briefcase 1753 Elo（第 4，超过更大模型）；HLE-Diamond 64.7%；Agents' Last Exam 74.3%；GraphWalks 256K–1M token 长上下文 86.8%（Hydrogen 58.5%）。
- **价格与接口**：每百万输入 token 1.50 美元、输出 7.50 美元，100 万 token 上下文；API 重新引入 minimal 思考档位，便于将时延敏感负载从早期 Flash 模型迁移。
- **可用渠道**：Gemini API、Google AI Studio、Google Antigravity、Gemini for business、Gemini app（全体用户）、Google 搜索 AI Mode（AI Pro/Ultra 订阅者）及部分 Google Workspace 功能；Helium 同时成为本周新发布的 Gemini agent 的默认模型。
- **安全（官方口径）**：Gray Swan 生物红队评测中成功攻击较 Hydrogen 减少约 3 倍；间接提示注入基准 2.0 上 15 次攻击仅 1.3% 成功（同级最优）；多步智能体运行中未对齐动作少于千分之一；配套模型卡与安全报告已公开。
- 官方展示的多为内部测试与第三方榜（Artificial Analysis、Arena）混合口径；Amplitude、Box、Astrocade 等企业给出了正面评价引述。

## 影响与后续观察

Helium 的叙事核心是 token 经济学：在不牺牲智能的前提下把高频、大规模工作负载的成本与延迟压下来，并明确把"并行子智能体"作为目标场景（配合更大的 Gemini Neon 做规划）。对正在大规模部署智能体工作流的企业，默认档位从 Hydrogen 切换到 Helium 可能直接带来 20%–40% 量级的成本变化，这是本期发布中最具直接经济影响的一点。元素命名也暗示了产品线将持续快速迭代。需要观察：第三方独立评测对官方效率主张的验证、Hydrogen 的退役与迁移节奏、以及 minimal 档位在真实时延敏感场景的表现。

## 来源链接

- https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ （Google 官方博客全文）
- https://deepmind.google/models/model-cards/gemini-helium/ （官方模型卡）

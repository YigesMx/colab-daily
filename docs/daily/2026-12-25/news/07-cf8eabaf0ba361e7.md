---
schemaVersion: 3
candidateId: "url--https%3A%2F%2Fhuggingface.co%2Fzai-org%2FGLM-5.4"
date: "2026-12-25"
category: "News"
groupRank: 7
title: "Z.ai 开放 GLM-5.4 权重：754B 参数 Loop Transformer，发布当日下调许可证审查门槛"
authors: ["Z.ai", "vLLM Team"]
summary: "12 月 23 日，Z.ai 在 Hugging Face 开放 GLM-5.4 权重：约 754B 总参数、1M 上下文的 Loop Transformer，MXFP8 权重约 780GB。同日一次提交把许可证中对大型 MaaS 企业的安全审查门槛从 100 亿美元降到 10 亿美元；Vals AI 的独立评测结果不支持官方“对标 2T–3T 参数模型”的说法。"
keywords: ["开源与开放权重", "模型架构与高效推理"]
sources: [{"name": "Hugging Face：zai-org/GLM-5.4", "url": "https://huggingface.co/zai-org/GLM-5.4"}, {"name": "Z.AI 开发者文档：GLM-5.4 - Overview", "url": "https://docs.z.ai/guides/llm/GLM-5.4"}, {"name": "vLLM Blog：GLM-5.4 on vLLM: Day-0 Support for Large Looped Model", "url": "https://vllm.ai/blog/2026-12-23-glm54-day0"}, {"name": "OpenTools：Z.ai releases GLM-5.4 open weights for its 754B Loop Transformer, then lowers the license review threshold to $1B", "url": "https://opentools.ai/news/zai-glm-5-4-open-weights-loop-transformer-license"}, {"name": "IAMagazine：GLM-5.4 open weights: Hugging Face release and license requirements", "url": "https://iamag.it/en/news/glm-5-4-open-weights-hugging-face-license-requirements"}, {"name": "Vals AI：GLM 5.4 Benchmarks, Cost and Capabilities", "url": "https://www.vals.ai/models/zai_glm-5.4"}]
previewImage: "/daily/2026-12-25/assets/url--https_3a_2f_2fhuggingface.co_2fzai-org_2fGLM-5.4/preview.png"
---

## 事件概述

12 月 23 日，Z.ai 在 Hugging Face 上传了旗舰模型 GLM-5.4 的权重（仓库 zai-org/GLM-5.4）。这是 Z.ai 首个基于 Loop Transformer 架构的旗舰模型，11 月 23 日已先行通过 API 和 Coding Plan 提供服务，一个月后开放权重。vLLM 官方博客同日发布了 Day-0 支持说明。

值得注意的一个细节是时间线：仓库的 Initial commit 发生在 11:21 UTC，约 4 小时后的 15:32 UTC 又有一次“Update LICENSE”提交。对比两个版本的许可证原文，这次更新把对大型“模型即服务”（MaaS）企业的安全审查营收门槛从 100 亿美元下调到了 10 亿美元。

## 已确认事实与证据

- **规模（Hugging Face API、vLLM）**：总参数约 754B（753,985,860,610），MXFP8 权重约 780GB，分为 282 个分片；上下文 1M token，最大输出 128K。激活参数数各家说法不一：vLLM 称约 32B，iMAG 报道称 SGLang 文档写的是约 42B 物理参数、折算双次循环为 56B。
- **架构（Z.ai 文档、vLLM）**：解码器存储 78 层，其中中间 28 层对每个 token 运行两次，实际计算 106 层，多出的深度只增加算力和 KV cache 开销，不增加参数。模型不是从头训练，而是在已预训练的 GLM-5 基座上通过继续训练改造而来；Z.ai 称在 1B、4B、30B 直到 750B 基座上逐步验证了这一架构。模型接受文本、图像、视频和文件输入，输出文本。
- **官方表述与自述局限**：模型卡称其“智能水平可与 2T–3T 参数模型相当”，并把它称作“泛化编码（Generalized Coding）”的起点，但没有给出旗舰基准分数表。Z.ai 文档也承认，模型“容易陷入过长的马拉松式思考循环”。
- **部署（vLLM 博客）**：vLLM 给出了 NVIDIA GB300/B300、AMD MI350X、华为昇腾和平头哥 Zhenwu 的上手方式；在 GB300 上以 MXFP8 检查点服务时，单智能体会话的 P90 为每用户 465 tokens/s。iMAG 12 月 23 日称，当时 vLLM 需要专用的 nightly 镜像，至少 4 张 GB300 或 8 张 B300、MI350X，SGLang 文档指向的 FP8 检查点尚不可访问。以上性能数字均为 vLLM 团队自述。
- **许可证（LICENSE 原文）**：GLM-5.4 使用自定义许可证，Hugging Face 标注为 license: other，不再是 GLM-5 的 MIT。首次提交的版本规定：若被许可方及其关联方运营 MaaS 业务，且任意连续 12 个月总收入超过 100 亿美元，则任何商业使用前须通过 Z.AI 的安全审查；更新后的版本把这一数字改为 10 亿美元。嵌入终端产品的功能与单纯转发请求不在此列。
- **独立评测（Vals AI）**：GLM 5.4 在 Vals Index 上得 56.09%，在 41 个模型中排第 28；Terminal-Bench 4.1 为 39.90%，排第 26（共 50 个）。Vals AI 12 月 8 日的更新称其总分低于 GLM 5.3 的 58.40%。iMAG 与 OpenTools 另援引 Artificial Analysis 智能指数 v5.1，GLM-5.4 得 37 分。

## 影响与后续观察

- **合规基线不稳**：许可证条款在发布当天即变动。对大多数开发者影响不大，但对营收在 10 亿到 100 亿美元之间的 MaaS 企业来说，审查义务从无到有。
- **“对标 2T–3T”待验证**：目前的独立结果不支持这一定位；Loop Transformer 在真实集群上的延迟和显存表现，还需要更多第三方实测。
- **访问门槛**：约 780GB 的检查点意味着只有多卡服务器才能自行部署，普通个人设备无缘。
- **下一步**：Z.ai 表示下一个“显著更大的模型”将延续这一路线，并称“很快就会就绪”。

## 来源链接

- [Hugging Face：zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)
- [Z.AI 开发者文档：GLM-5.4 - Overview](https://docs.z.ai/guides/llm/GLM-5.4)
- [vLLM Blog：GLM-5.4 on vLLM: Day-0 Support for Large Looped Model](https://vllm.ai/blog/2026-12-23-glm54-day0)
- [OpenTools：Z.ai releases GLM-5.4 open weights for its 754B Loop Transformer, then lowers the license review threshold to $1B](https://opentools.ai/news/zai-glm-5-4-open-weights-loop-transformer-license)
- [IAMagazine：GLM-5.4 open weights: Hugging Face release and license requirements](https://iamag.it/en/news/glm-5-4-open-weights-hugging-face-license-requirements)
- [Vals AI：GLM 5.4 Benchmarks, Cost and Capabilities](https://www.vals.ai/models/zai_glm-5.4)

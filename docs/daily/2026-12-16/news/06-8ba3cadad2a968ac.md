---
schemaVersion: 3
candidateId: "url--https%3A%2F%2Fwww.qbitai.com%2F2026%2F12%2F517336.html"
date: "2026-12-16"
category: "News"
groupRank: 6
title: "正行创新等开源实时具身模型 Lento 1.0：最小完备接口加纯仿真训练，真机闭环决策 0.89 秒"
authors: ["量子位的朋友们"]
summary: "12月14日，正行创新（Striding AI）联合清华大学、无问芯穹开源实时具身 System 2 模型 Lento 1.0（Hugging Face：RLinf/Lento-1.0，Apache-2.0，基于 Qwen3.8-27B）与推理基础设施 RUAInfer。官方模型卡确认：以仅含 ground、move_pose、move_delta、set_gripper、finish 五个原语的“最小完备智能体-机器人接口”运作，纯仿真闭环轨迹 SFT 训练（6,584 条轨迹、108,251 个 Python 单元，零强化学习、零真机示教）；8 大基准 10 划分统一均分 52.44（基座 7.04、GPT-6 Astra 54.40），已见划分均分 56.90 反超；Franka 真机零样本四类扰动任务平均成功率 82.5%、端到端时延 0.89 秒（GPT-6 Astra 97.5%、11.10 秒），同一权重零样本迁移 ARX X5 与 YAM 双臂平台；单卡 B300 仿真中位决策间隔 0.57 秒。配套 RUAInfer 解耦控制回路与 GPU 服务（LIBERO-Dynamic 榜单 49.17% 对 PEAR 36.67%、快 2.41 倍）。论文 arXiv:2612.18627 提出 ARI 层倒 U 型规律；发布方稿称较 GPT-6 Astra 真机提速 12.5 倍。"
keywords: ["机器人操作", "开源生态", "端侧部署"]
sources: [{"name": "Hugging Face 模型卡 RLinf/Lento-1.0", "url": "https://huggingface.co/RLinf/Lento-1.0"}, {"name": "arXiv:2612.18627（Lento 1.0 论文，2026-12-11 提交）", "url": "https://arxiv.org/abs/2612.18627"}, {"name": "RUAInfer 仓库（GitHub）", "url": "https://github.com/RLinf/RUAInfer"}, {"name": "Lento 项目主页", "url": "https://lento-1.github.io"}, {"name": "量子位刊发的发布方新闻稿（2026-12-15）", "url": "https://www.qbitai.com/2026/12/517336.html"}]
previewImage: "/daily/2026-12-16/assets/url--https_3a_2f_2fwww.qbitai.com_2f2026_2f12_2f517336.html/preview.png"
---

## 事件概述

2026年12月14日，正行创新（Striding AI）联合清华大学、无问芯穹开源了新一代实时具身"System 2"模型 Lento 1.0 与具身智能体推理基础设施 RUAInfer（发布方新闻稿由量子位于 12 月 15 日授权转载；模型权重已上传 Hugging Face，论文已发布 arXiv，代码与推理栈开放于 GitHub，上述官方材料本次均已抓取存档）。据官方模型卡，Lento 1.0 是基于 Qwen3.8-27B 的开放权重实时通用"机器人使用智能体"（Robot-Use Agent），核心设计是所谓"最小完备智能体-机器人接口"（Min ARI）——仅含视觉定位、目标到达、三维微调、夹爪控制、任务终止五个基础原语。官方数据称其纯仿真训练、零真机示教，在单卡 B300 上仿真中位决策间隔 0.57 秒，真机（8×H100）不含网络的端到端决策时延 0.89 秒，快于专有前沿机器人智能体十倍以上；发布方稿并称其真机闭环决策较闭源旗舰 GPT-6 Astra 提速 12.5 倍（按官方表格 GPT-6 Astra 同场景时延 11.10 秒对 0.89 秒，约 12.5 倍）。

## 已确认事实与证据

以下第一组事实来自官方材料（Hugging Face 模型卡、arXiv 论文页、GitHub 仓库，本次均已抓取存档）：

- 模型与接口：Lento 1.0 以 Qwen/Qwen3.8-27B 为基座，在"最小完备智能体-机器人接口"上运作，五个核心原语为 ground（视觉定位）、move_pose（目标到达）、move_delta（三维微调）、set_gripper（夹爪控制）、finish（任务终止），另含移动与双臂扩展（navigate_to、move_base、move_torso、arm）。arXiv 论文《Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces》（2026年12月11日提交，编号 2612.18627）提出智能体-机器人接口（ARI）层的偏差-方差权衡与"倒 U 型"规律，并给出最小完备区间的论证。
- 复合技术栈：Lento 1.0（27B 策略与共享权重观察器）+ 冻结的 Molmo2-8B（MolmoPoint 指点定位）+ FastSAM-x 与 SigLIP2（紧凑语义图）。
- 训练方式：纯仿真闭环轨迹监督微调，共 6,584 条经验证的仿真轨迹（108,251 个规范 Python 单元），覆盖 LIBERO-130、RoboTwin、RoboCasa、RoboPainter 四个仿真源，保留真实的失败-恢复转移；零强化学习、零真机示教数据。控制输出为"无思维链"的短规范 Python 单元（离散操作中位 54 至 97 token，整体约 80 token）。
- 基准成绩（官方表格，8 大基准 10 个划分、各 3 个随机种子）：十划分统一均分上，基座 Qwen 为 7.04，GPT-6 Astra（无约束）为 54.40，Lento 1.0 为 52.44；已见四划分均分 56.90（GPT-6 Astra 53.78）；LIBERO 84.87 对 80.00、RoboTwin 64.00 对 54.00 等项领先，RoboCasa-Seen、LIBERO-Pro、VLABench、RoboLab、RoboColiseum 等项落后于 GPT-6 Astra。
- 零样本真机部署（Franka FR3，每任务 10 轮，共四类扰动任务）：多物体杂乱 10/10、光照扰动 7/10、桌布扰动 8/10、指令跟随 8/10，平均成功率 82.5%，端到端时延 0.89 秒、单集平均 70.8 秒；同表 GPT-6 Astra 平均成功率 97.5%、时延 11.10 秒、单集 165.9 秒；基座 Qwen 平均 30.0%。同一权重零样本迁移至双臂 ARX X5 与双臂 YAM ABC Box 三类异构平台。
- 通用知识保留：官方称其保留基座多模态与推理能力（AIME 2026 得分 93.96% 等），可零样本执行白板书写/绘画、方程求解、4×4 数独、字母积木拼写与手势条件操作等物理世界任务。
- 推理基础设施：RUAInfer（GitHub 仓库 RLinf/RUAInfer，Apache-2.0）定位为多智能体机器人使用的推理基础设施，把机器人控制回路与智能体规划从 GPU 服务中解耦，接入 vLLM、SGLang、Strata9、PyTorch 等引擎；2026 年 12 月初始开源发布含 Lento 栈配置（A800/H100/B300）与中英文档。其官方评测榜单（LIBERO-Dynamic，3 种子、120 集、1×B300）显示 Lento-Async 成功率 49.17%、平均单集 194.9 秒，对照 PEAR 原生方案 36.67%、468.8 秒（快 2.41 倍）。模型许可为 Apache-2.0。
- 配套开源：智能体执行框架 RPent、云边重叠运行时 RLark 与项目主页 lento-1.github.io 均已开放。

以下第二组事实来自发布方新闻稿（正行创新提供给量子位的稿件）：

- 发布主体表述："12月14日，正行创新（Striding AI）联合清华大学、无问芯穹正式开源新一代实时具身 System 2 模型 Lento 1.0 及首个具身智能体推理基础设施 RUAInfer"。
- 稿件口径的性能表述：较闭源旗舰 GPT-6 Astra 在仿真与真机上分别提速 18.1 倍与 12.5 倍（真机倍数可由官方表格时延推得，仿真 18.1 倍未在官方材料中直接给出）；动态任务场景单任务平均时间从 1,336 秒降至 194.9 秒、提速近 7 倍（官方榜单仅给出 194.9 秒对 PEAR 基线 468.8 秒）；稿件并称在物体持续动态漂移的 LIBERO-Dynamic 测试中成功率超越 GPT-6 Astra（官方榜单该项对照为 PEAR 方案而非 GPT-6 Astra）。

未确认事项：官方 GitHub/Hugging Face 材料中未见"正行创新/Striding AI、清华大学、无问芯穹"署名，发布主体与联合方表述以发布方新闻稿为准；"11 项开放世界任务""1,336 秒基线"等计数为发布方口径；GPT-6 Astra 侧数据除官方表格所列外无独立来源，原文未报告 GPT-6 Astra 方面回应。

## 影响与后续观察

- Lento 1.0 以 27B 开放权重逼近闭源旗舰在仿真统一均分上的成绩（52.44 对 54.40），并以亚秒级闭环时延大幅领先，显示"最小完备接口 + 纯仿真闭环微调"路线在开源具身智能体上的可行性；接口层的"倒 U 型"规律若被后续工作复现，可能成为具身接口设计的通用准则。
- 零真机示教、零强化学习的训练配方（6,584 条仿真轨迹）大幅低于业界常见的真机数据量级，若在更多本体上验证成立，将显著压缩新任务、新机型的数据成本；其真机成功率目前由发布方自报，第三方复现结果值得跟踪。
- RUAInfer 将控制回路与 GPU 服务解耦并支持边缘运行时，与 RLark 云边重叠运行时（官方称将观测到策略等待从 1,380 毫秒压至 97 毫秒）共同构成端到端低时延链路；开源生态（RPent/RUAInfer/RLark）的社区采用与硬件适配进展是观察重点。
- 面向零售、工业场景的落地声明（发布方称有望降低机器人适配成本）目前尚无部署案例佐证；后续可关注真实产线或门店的公开部署数据。
- 与 GPT-6 Astra 的对比均为发布方与官方模型卡自报口径，缺乏中立评测机构复核；后续独立基准（如社区复现 LIBERO-Dynamic 与真机扰动测试）将检验其亚秒级闭环与成功率数据。

## 来源链接

- Hugging Face 模型卡：[RLinf/Lento-1.0](https://huggingface.co/RLinf/Lento-1.0)
- arXiv 论文页：[Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces（arXiv:2612.18627）](https://arxiv.org/abs/2612.18627)
- RUAInfer 仓库：[RLinf/RUAInfer（GitHub）](https://github.com/RLinf/RUAInfer)
- 项目主页：[lento-1.github.io](https://lento-1.github.io)
- 量子位刊发的发布方新闻稿（2026-12-15）：[正行创新开源Lento 1.0，真机端到端闭环决策比GPT-6 Astra快12.5倍](https://www.qbitai.com/2026/12/517336.html)

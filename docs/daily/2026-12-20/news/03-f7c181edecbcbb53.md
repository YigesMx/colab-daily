---
schemaVersion: 3
candidateId: "url--https%3A%2F%2Fnvlabs.github.io%2FSuperSONIC%2F"
date: "2026-12-20"
category: "News"
groupRank: 3
title: "NVIDIA SuperSONIC 项目页与技术报告"
authors: []
summary: "NVIDIA GEAR 12月18日公开SuperSONIC项目页与123页技术报告：单一策略驱动Unitree G1爬楼梯、开门、拾放，System 1含Qwen与GR00T 2 Lightning流匹配双版本并以GRPO/Flow-GRPO后训练；真机桌面拾取94%、开门类78%，代码与平板应用承诺开源但尚未发布。"
keywords: ["具身智能", "人形机器人", "强化学习"]
sources: [{"name": "NVIDIA GEAR 项目页", "url": "https://nvlabs.github.io/SuperSONIC/"}, {"name": "iholyshit", "url": "https://www.iholyshit.com/zh/usa-nvidia-supersonic-humanoid-unitree-g1-20261219"}]
previewImage: "/daily/2026-12-20/assets/url--https_3a_2f_2fnvlabs.github.io_2fSuperSONIC_2f/preview.png"
---

## 事件概述

NVIDIA GEAR团队12月18日公开SuperSONIC项目页与123页技术报告：一套单一策略驱动Unitree G1人形机器人在陌生建筑中爬楼梯、开门、拾放物品，完成长程移动操作任务。系统采用三层结构——System 0全身控制器、System 1感知策略（自回归与流匹配双版本）、System 2由GPT-6 Astra承担的agentic任务调度。项目承诺开源全部代码并发布平板操控应用，截至12月19日代码尚未放出。

## 已确认事实与证据

- 真机实测（官方项目页）：每个拾取场景测试100个物体，桌面拾取成功率94%、地面拾取78%、含沙发与抽屉在内的10个其他位置87%、视觉目标放置88%；开门/柜/抽屉105次试验成功率78%（覆盖5门、5柜、5抽屉）；每次试验允许最多两次无人协助重试。评级阶段对官方材料的观察记录显示：真机50上/50下楼梯严格测试成功率自88%提升，摔倒恢复40/40；中文技术媒体汇总另给出陌生房间导航97%。
- 数据规模：System 0以约3,328小时全身运动数据训练（含650小时BONES动捕与363.4小时遥操G1拾取），在256块GPU上并行运行524,288个仿真，每任务独立critic、PPO更新共享控制器且控制器不接收任务标签；System 1使用真实遥操数据1,467.5小时（VR操作、50Hz对齐、VLM划分技能）加仿真8,827.9小时（约335万episodes）。
- 机制：motion token描述身体运动，intention token以0.1秒间隔为14个身体部位提供未来0.9秒的压缩目标（32维），使机器人在漂移时仍能锚定目标落点；System 1前视80步（1.6秒），通过TAPNext++跟踪visual target，腕部相机在手部遮挡头部相机时接管视野。
- 后训练：GRPO/Flow-GRPO闭环RL（System 0固定）——流匹配版将拾取成功率从82.7%提升至86.8%，放置从77.7%提升至96.1%，宽楼梯/弯楼梯/路缘场景从78.5%提升至90.9%；共排定2,073,600次仿真rollout。
- System 2演示：GPT-6 Astra通过API指挥G1，单次7.5分钟运行中完成8段导航与5次递送，遇到沙发阻挡时自行改选路点，并在最后一次递送中开柜门、取瓶、放入柜内。
- 边界：代码与平板应用"承诺开源"但尚未发布；94%/78%等数字来自官方自报的真机测试。

## 影响与后续观察

SuperSONIC的意义在于把"单一策略+多技能"推到新高度：不切换任务模型、不给控制器任务标签，让一个策略覆盖楼梯、门、抽屉与拾放，并通过intention token这种紧凑接口把感知目标与全身控制解耦——这对跨任务泛化是一条可复制的工程路径。其Qwen与GR00T 2 Lightning双版本设计，等于同时押注自回归与流匹配两条技术路线，并以后训练RL显著拉高放置类任务。GPT-6 Astra作为System 2的接入，也展示了"基础模型API调度人形机器人"的形态。后续观察点：开源代码与平板应用的实际发布时间与许可、其他本体上的复现效果，以及这套层级接口能否成为社区事实标准。

## 来源链接

- NVIDIA SuperSONIC 项目页：https://nvlabs.github.io/SuperSONIC/
- iholyshit 真机测试汇总：https://www.iholyshit.com/zh/usa-nvidia-supersonic-humanoid-unitree-g1-20261219

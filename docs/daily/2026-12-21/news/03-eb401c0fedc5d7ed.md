---
schemaVersion: 3
candidateId: "url--https%3A%2F%2Fthe-decoder.com%2Fopenai-launches-skydive-to-let-chatgpt-control-computers-via-live-video%2F"
date: "2026-12-21"
category: "News"
groupRank: 3
title: "OpenAI launches Skydive to let ChatGPT control computers via live video"
authors: ["OpenAI（官方发布）", "The Decoder", "The Verge", "VentureBeat"]
summary: "Skydive 于 12 月 14 日首发 macOS 后，12 月 18 日官方更新扩展至 ChatGPT Windows 桌面端；Plus/Business Standard 免费试用至 1 月 2 日、每周 1 小时。由 GPT-6.1 Terra 驱动、实时视频流+语音操作，官方自报速度较既有 computer use 快 5 倍以上（任务时长 11 分钟到 2 分钟），音视频不存储。"
keywords: ["计算机操控", "智能体", "大语言模型"]
sources: [{"name": "OpenAI 官方博客", "url": "https://openai.com/index/meet-skydive/"}, {"name": "ChatGPT 官方文档", "url": "https://learn.chatgpt.com/docs/features/skydive"}, {"name": "The Decoder", "url": "https://the-decoder.com/openai-launches-skydive-to-let-chatgpt-control-computers-via-live-video/"}, {"name": "The Verge（12-14 首发）", "url": "https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use"}, {"name": "VentureBeat（12-14 首发）", "url": "https://venturebeat.com/orchestration/openai-unveils-skydive-a-persistent-audio-visual-agent-that-controls-your-entire-computer-by-voice-in-near-realtime"}]
previewImage: "/daily/2026-12-21/assets/url--https_3a_2f_2fthe-decoder.com_2fopenai-launches-skydive-to-let-chatgpt-control-computers-via-live-video_2f/preview.png"
---

## 事件概述

OpenAI 的 Skydive——让 ChatGPT 通过实时视频流和语音直接操作电脑的接口——在 2026 年 12 月 14 日首发于 macOS 后，于 12 月 18 日扩展到 ChatGPT Windows 桌面应用。官方页面在当日更新注明「Skydive is now available in the ChatGPT desktop app for Windows」，The Decoder 12 月 19 日的报道确认了 Windows 上线与免费试用安排：Plus 和 Business Standard 订阅者可在 Windows 与 macOS 上免费试用至 2027 年 1 月 2 日，每周最多 1 小时。因此本期事件的准确表述是「Windows 扩展上线」，而非产品首发。

## 已确认事实与证据

- 官方博客（meet-skydive）确认：Skydive 由 GPT-6 系列模型（GPT-6.1 Terra）驱动，以整桌面的实时视频流替代「截图-操作-再截图」循环，语音直接以音频 token 流输入模型；使用中的屏幕图像、视频与音频不存储不保留，仅当安全检查标记问题时可能保留提示转写、屏幕文字摘要与操作记录。
- 官方文档（ChatGPT Learn，features/skydive）确认桌面端系统要求：macOS 26 或更高、Windows 10 2004（build 19041）或更高含 Windows 11；语音模式下模型实时观看屏幕视频并可边听边操作；用户随时移动鼠标即可接管。
- 官方自报性能数据（属机构称，尚无独立复测）：相对既有 computer use（GPT-6.1 Terra Fast 档），Default 档响应时间快 17 倍、Fastest 档快 26 倍；在 OSWorld 2.1 基准上准确率与原方式相近，但单任务约 2 分钟对比此前约 11 分钟，快 5 倍以上。
- The Decoder 12 月 19 日报道与官方口径一致：Windows 可用、免费试用至 1 月 2 日、每周 1 小时；The Verge 与 VentureBeat 的首发报道均为 12 月 14 日（补报时间线，属窗口外首发）。
- 使用额度（官方）：Pro 100 每周 5 小时、Pro 200 为 10 小时、Pro 500 Default 25 小时（Fastest 2.7 小时）、Business Premium 5 小时；发布时面向 EEA、英国、瑞士以外地区的 Pro 用户和全球 Business Premium 用户。

## 影响与后续观察

Skydive 把 computer use 从「截图循环」推进到「连续视频流 + 实时语音」的交互范式，Windows 版上线将其可用面从 Pro 用户的小众设备扩展到主流桌面；对 Plus/Business 的限时免费意在拉高使用数据并收集真实负载。后续观察：独立实测能否复现官方速度数据；EEA/英国/瑞士的合规放行时间；与 Anthropic、Google 等同类电脑操作智能体的能力对比；企业环境中「实时屏幕流不落地」的隐私承诺如何在审计场景下兑现。

## 来源链接

- OpenAI 官方博客：https://openai.com/index/meet-skydive/
- ChatGPT 官方文档：https://learn.chatgpt.com/docs/features/skydive
- The Decoder 报道：https://the-decoder.com/openai-launches-skydive-to-let-chatgpt-control-computers-via-live-video/
- The Verge 首发报道（12 月 14 日）：https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use
- VentureBeat 首发报道（12 月 14 日）：https://venturebeat.com/orchestration/openai-unveils-skydive-a-persistent-audio-visual-agent-that-controls-your-entire-computer-by-voice-in-near-realtime

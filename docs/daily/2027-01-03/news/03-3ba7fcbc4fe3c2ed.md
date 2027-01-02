---
schemaVersion: 3
candidateId: "url--https%3A%2F%2Fwww.qbitai.com%2F2027%2F01%2F520658.html"
date: "2027-01-03"
category: "News"
groupRank: 3
title: "硅谷狂生翁家翌，道歉了"
authors: ["鱼也"]
summary: "OpenAI 研究工程师翁家翌为\"训神经网络的具身公司都是骗子\"等过激言论致歉（2027-01-01），并于 2026-12-31（太平洋时间）发起\"不用神经网络、随机初始条件下至少 10 次真机测试成功率不低于 90%\"的 locomotion 挑战；两天内其官方博客汇集 8 项真机 locomotion 与 15 项操作演示（浙大雷嘉晖、BXI Robotics 等），但尚无一项按规则正式打分，且部分演示使用了神经网络。"
keywords: ["具身智能", "编程智能体", "可复现性与独立验证", "开源社区动态"]
sources: [{"name": "量子位：硅谷狂生翁家翌，道歉了（2027-01-02）", "url": "https://www.qbitai.com/2027/01/520658.html"}, {"name": "翁家翌博客：Beating Neural Nets with Code（含 Dec 28 / Jan 1 更新）", "url": "https://trinkle23897.github.io/beating-neural-nets/"}, {"name": "翁家翌在 X 上的真机挑战征集帖", "url": "https://x.com/Trinkle23897/status/2138731170716414161"}, {"name": "具身智能之心专栏：被质疑\"根本不懂统计学\"，OpenAI 翁家翌最新回复（含挑战十条全文）", "url": "https://zhuanlan.zhihu.com/p/2121979223371954100"}, {"name": "雷嘉晖：Heuristic Mimic — REAL Humanoid Motion Tracking without a Neural Net", "url": "https://jiahuilei.com/blog/heuristic-mimic/"}, {"name": "GitHub：JiahuiLei/Heuristic-Mimic", "url": "https://github.com/JiahuiLei/Heuristic-Mimic"}, {"name": "硅星人（凤凰网）：AI 圈最新暴论之王：OpenAI 翁家翌（2027-01-02）", "url": "https://feng.ifeng.com/c/8zMFWM8l2Jd"}, {"name": "BlockBeats 动察：翁家翌路线上真机了：纯代码跑通宇树人形机与毫米级换槽，但省不掉真机反馈（2027-01-02）", "url": "https://www.theblockbeats.info/flash/385781"}, {"name": "arXiv:2612.48218 What Heuristic Learning Leaves Behind", "url": "https://arxiv.org/abs/2612.48218"}, {"name": "AI 前线（虎嗅）：OpenAI 翁家翌炮轰具身圈：训神经网络的都是\"骗钱公司\"？（2026-12-31）", "url": "https://www.huxiu.com/article/4918873.html"}]
previewImage: "/daily/2027-01-03/assets/url--https_3a_2f_2fwww.qbitai.com_2f2027_2f01_2f520658.html/preview.png"
---

## 事件概述

OpenAI 研究工程师翁家翌（Jiayi Weng，X 账号 @Trinkle23897）在 2026 年圣诞假期连续发布多组"启发式学习"（Heuristic Learning，HL）实验，其中最出圈的言论是称训练神经网络的具身智能公司都是"骗子"，在具身智能与强化学习社区引发激烈争论。据量子位 2027 年 1 月 2 日报道，假期临近结束时他发文为几日来的过激言论致歉（硅星人与 BlockBeats 记为 2027 年 1 月 1 日）；在此之前的美国太平洋时间 2026 年 12 月 31 日（北京时间 1 月 1 日凌晨），他在 X 上发起"真机运动控制挑战"：全程不使用任何神经网络，只靠公开可用的大模型在仿真中读反馈、改代码，做出在随机初始条件下连续至少 10 次独立真机测试、成功率不低于 90% 且开源可复现的 locomotion 演示。

挑战发出后两天内，翁家翌官方博客的"1 月 1 日更新"已整理出 8 项真机 locomotion 演示和 15 项操作演示（汇总表持续更新，最新条目为太平洋时间 1 月 1 日 07:53），提交者包括浙江大学助理教授雷嘉晖、机器人公司 BXI Robotics 以及多位独立开发者；但截至核验时，没有任何一项按"10 次随机测试、成功率≥90%"的规则完成正式打分，多数结果由作者自报。需要强调，这是翁家翌个人发起的技术路线验证倡议，他在博客中声明相关观点仅代表个人、不代表雇主立场。

## 已确认事实与证据

**言论与道歉**

- 量子位报道称，翁家翌最出圈的言论是"所有训神经网络的具身公司都是骗子"，并称他已亲自"册封"至少 20 位用 HL 刷新最短代码纪录的"人工智能先驱"；假期结束前，他"发文为自己这几天的过激言论道了歉"，但道歉之余仍提出两个待验证的猜想（见下文）。
- 硅星人（凤凰网，2027 年 1 月 2 日）引述的道歉原话为："我们不应该否定某条路线是错的，没有必要拉踩。大家其实都是对的，只是把对的快慢定义成了对错。即使有一天 HL 真的能解决所有机器人问题，也不意味着大家今天做的事情就没有价值。"BlockBeats 动察快讯同样记载他于 1 月 1 日凌晨"公开致歉收回"骗钱说法。量子位、硅星人与 BlockBeats 三家报道表述一致；X 原帖本身未能直接打开核对。
- 翁家翌的博客文末固定声明："These are my personal views. They do not represent my employer's position."

**挑战规则（翁家翌 X 帖文，具身智能之心专栏转发全文）**

十条要求的要点：时间不限；允许 HL 加上任何自己的归纳偏置、经典控制算法，"除了 NN"；不允许用任何神经网络完成 locomotion，包括套壳调用原厂 NN 控制器或硬编码权重，允许底层电机控制、PD 控制器、状态估计等基础设施，且要求递归审查（若 policy 只有一行 `robot.walk()`，须交出 `walk()` 的实现）；只能使用公开可用的 LLM；直接给一个 PID/MPC/轨迹优化不算解决，必须展示 agent 根据 feedback 修改 policy code 的有意义迭代过程；需提供真机视频，不允许遥控或用视频生成模型伪造；须在 GitHub 开源完整 policy、仿真环境 setup 与评测代码；冻结 policy 后在随机初始条件下至少 10 次独立真机测试成功率不低于 90%，并公开 commit、配置与含失败在内的完整记录；须记录 sim2real gap（zero-shot 成功率、依据真机反馈修改 policy 的次数）；欢迎借鉴但须注明出处；最后发 X 并 @Trinkle23897。

**HL 此前的实验数据（官方博客，2026 年 12 月 24 日发布，12 月 28 日与 1 月 1 日更新）**

- ImageNet-1K：GPT-6.3 Astra 写出的无神经网络、无梯度下降分类程序（Fisher 向量 + 岭回归，推理代码 237 行）取得 66.0% Top-1，高于 AlexNet 的 56.5%，低于 ResNet-18 的 69.8%；但在 Fashion-MNIST、Omniglot、CamVid、NYU Depth V2 四项视觉任务上仍不及从头训练的 CNN。
- Atari 与 MuJoCo：104 款 Atari 与 11 项 MuJoCo 任务的 HL 策略由 6.3 Astra 一次写成；与半年前相比 57 款游戏 53 胜 2 平 2 负，Montezuma's Revenge 平均 389,348 分（此前最高 400）；MuJoCo 11 任务对 Minari 神经网络策略 7 胜 1 平 3 负。
- 围棋：6.3 Astra 直接对弈 Pachi 500 32 局胜 6 局；它写出并迭代 300 轮、自我对弈 36,000 局后，约 2,000 行 C++ 程序独立对弈 512 局胜 384 局（75%），对 GNU Go 10 胜率 54.5%，对 KataGo S65M（1 visit）12.5%。
- 转笔：365 字节 Python 让宇树仿真灵巧手接住落笔并转一分钟，1,024 次落笔通过 913 次（89.2%）；宇树官方网络加参考选择器在同一批落笔中通过 71 次（6.9%）。笔加粗 10% 后原程序通过 869 次（84.9%），agent 用 1.3 秒调整握法后为 923 次（90.1%）。

**社区对真机挑战的回应（均来自官方博客 1 月 1 日更新的汇总表；博客注明"Results are from the authors. Some demos use neural nets."）**

- locomotion 8 项：BXI Robotics 的 43 公斤人形机器人 ELF3 行走（早期硬件测试需人工在旁保护，硬件视频只跑了旧版本策略，新版本在仿真留出集 27/48）；Mornight Lab 的 G1 人形机器人行走（9 次前进指令中有 2 次后退，最后一次扰动靠保护绳接住）；JetHexa 以 37 行 Python 写成的开环三足步态完成全部 10 组指令，但左漂从仿真的 0.8° 增至真机约 9°；宇树 Go2 避障（首次在第二个障碍停下，最终越过两个后在第三个停下）；Yutian Zhang 等人的 S10 上坡（键盘设定速度，六向运动与 30° 上下坡各 10/10，但 20 cm 台阶真机 0/10）；雷嘉晖的 Unitree R1 跳舞等。
- 雷嘉晖（Heuristic-Mimic）项目：控制器是一个在机载电脑实时运行的单 C++ 程序，三条异步线程（参考修正 25 Hz、MPC 25 Hz、状态估计与反馈 250 Hz），底层为 14 维误差状态卡尔曼滤波、iLQR 求解的模型预测控制（0.448 秒视界，中位求解约 17 毫秒）与逆动力学前馈；代码全部由 coding agent 在仿真闭环中编写与修改。V0.8 用同一策略在室内外不同摩擦地面复现同一段全身动作。项目 GitHub README 的"Limits"一节写明：真机"仍然经常摔倒"，26 支舞蹈完成 12 支，`dance_81` 两次均失败，仓库中的视频为仿真；发布页注明 V0.3 发布于 2026 年 12 月 30 日、从想法到可用不到一天，并称项目受翁家翌博客启发，即它早于 12 月 31 日的挑战帖。
- 操作 15 项：如 Aiden Novak 的 SO-ARM101 字母分拣（v1 仿真 20/20 但首次真机连续失败，修改后 v9 在新容差下 9/10）；sharp richard 的 SO-101 换槽（1 毫米间隙，早期演示 30/30 往返；近基座 10 个随机布局仿真 10/10、真机 9/10；肩肘关节摩擦约为估计值的 3 倍，把该摩擦写回仿真后新策略在仿真 416/416；BlockBeats 快讯另称，抓歪判断最终靠真实录像训练的 34 KB 分类器）；Jianibieke Adalibieke 的双臂试管插入（作者称冻结策略下随机布局 50/50，但未找到公开代码或试验记录）。
- BlockBeats 快讯转述独立 SO-101 开发者的话：连续 30 次零失误"在统计上只够证明成功率高于 90%，离 99% 还很远"；并引 Agility Robotics AI 负责人 Chris Paxton 的提醒，80%–90% 的演示级成功率远不够进工厂。两者均为媒体转述，未直接核实。

**质疑与反面材料**

- Skild AI 联合创始人兼 CEO Deepak Pathak 于 12 月 29 日发帖调侃：机器人界每隔几年就要重新发现一次运动规划，只不过这一次负责调控制器的研究生变成了 LLM（量子位转述并附帖文截图；X 原帖未直接打开）。
- 伯克利博士生 Yen-Jen Wang 通过改变摩擦系数破坏了 365 字节转笔策略，随后自己也用 coding agent 写闭环控制器（量子位报道，X 帖未直接打开）；AI 前线的报道称摩擦力降低 40% 时转笔成功率由约 89% 跌至 50%（转述）。
- 12 月 30 日提交的 arXiv 预印本《What Heuristic Learning Leaves Behind》（arXiv:2612.48218，Shuaizhi Cheng、Huawei Zhang、Jiayi Du、Siyuan Li，49 页）用机器人控制、规划、游戏与在线决策实验分析 HL 留下了什么；摘要显示这是一项实验研究，量子位将其称为"综述论文"并不准确。
- 官方博客自身的表格也记录了多处 sim2real 失败：JetHexa 左漂放大约 8°、S10 台阶 0/10、ELF3 新策略尚未上真机、LaViRA 原帖视频 0:51 处出现三次失败等。

**尚未确认的部分**

翁家翌的 X 原帖（挑战帖与道歉帖）未能直接打开，时间与原文依据其博客链接、量子位截图说明、硅星人引文与专栏转发；雷嘉晖与 SO-101 两项复现均未按 10 次随机规则打分，官方博客汇总的部分演示使用了神经网络。

## 影响与后续观察

**争论的实质是"反馈写到哪里"。** 翁家翌在博客中把 HL 与梯度下降对照：后者每次更新改神经网络权重，前者每次更新直接改 policy 的代码，并称大模型写代码是在"编译智能"——围棋程序对 Pachi 的 75% 胜率高于模型亲自对弈的 18.75%，且下棋时"一个 token 都不用"。Pathak 的调侃点出了另一面：这类方法重新发现的往往就是运动规划与经典控制，只不过这次负责调控制器的是 LLM；其长处是可解释、可维护、零推理成本，短处则是开环策略对摩擦、质量等物理变化的鲁棒性。

**对具身智能公司而言，争论并未证明"不用训练"，而是把成本从训练神经网络转移到反馈闭环上。** 两天内的 23 项演示里，真正起作用的是把真机失败日志回灌仿真（SO-101 的 3 倍摩擦、MicroDuck 44.6° 的漂移误差在重拟合仿真后降到 0.3°），以及卡尔曼滤波、MPC、逆动力学这些经典部件——它们此前受限于"人管不过来的规则数量"，现在由 coding agent 承担实现与重构。翁家翌在道歉后提出的两个猜想也正指向此处：随着 LLM 能力提升，弥合 sim2real 所需的真机反馈次数可能趋近于零；解决某个具体任务或许不需要完整的世界模型，"simulator 和真实世界差了十万八千里，但是离解决这个任务只差一行代码"。

**后续值得跟踪的四件事：**

1. 是否有个人、实验室或公司按规则完成"冻结策略 + 随机初始条件 + 至少 10 次真机测试≥90%"并完整开源 commit、配置与含失败的记录——这是挑战从"视频集锦"走向"可复现结论"的分界线。
2. 开环策略在笔的质量、摩擦、换手等扰动下的鲁棒性能否靠 agent 的秒级在线改写补齐，还是仍需闭环控制器；Yen-Jen Wang 等"踢馆者"的后续实验值得对照阅读。
3. HL 社区项目的工程化进度：雷嘉晖的 Heuristic-Mimic、Open Heuristic Lab（SO-ARM101 真机）等已公开仓库，其 README 中的"Limits"一节比演示视频更能说明当前边界。
4. 翁家翌道歉后的表述基调——他保留了"原则上所有机器人问题都可以不用训练 NN 来解决"的猜想，但明确表示没有必要"拉踩"；OpenAI 方面未以机构身份就此发布任何信息。

## 来源链接

- 量子位：《硅谷狂生翁家翌，道歉了》（2027-01-02） https://www.qbitai.com/2027/01/520658.html
- 翁家翌博客：Beating Neural Nets with Code（2026-12-24，含 Dec 28 / Jan 1 更新与真机演示汇总表） https://trinkle23897.github.io/beating-neural-nets/
- 翁家翌在 X 上的真机挑战征集帖 https://x.com/Trinkle23897/status/2138731170716414161
- 具身智能之心专栏：被质疑"根本不懂统计学"，OpenAI 翁家翌最新回复（含挑战十条全文） https://zhuanlan.zhihu.com/p/2121979223371954100
- 雷嘉晖：Heuristic Mimic — REAL Humanoid Motion Tracking without a Neural Net https://jiahuilei.com/blog/heuristic-mimic/ ；代码仓库 https://github.com/JiahuiLei/Heuristic-Mimic
- 硅星人（凤凰网）：AI 圈最新暴论之王：OpenAI 翁家翌（2027-01-02） https://feng.ifeng.com/c/8zMFWM8l2Jd
- BlockBeats 动察：翁家翌路线上真机了：纯代码跑通宇树人形机与毫米级换槽，但省不掉真机反馈（2027-01-02） https://www.theblockbeats.info/flash/385781
- arXiv:2612.48218 What Heuristic Learning Leaves Behind https://arxiv.org/abs/2612.48218
- AI 前线（虎嗅）：OpenAI 翁家翌炮轰具身圈：训神经网络的都是"骗钱公司"？（2026-12-31） https://www.huxiu.com/article/4918873.html

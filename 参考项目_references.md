# 各种参考项目和技术方案

## 移动操作机器人类似项目
- [Mobile ALOHA](https://mobile-aloha.github.io/cn.html)
- [YOR](https://www.yourownrobot.ai/)
- [XLeRobot](https://github.com/Vector-Wangel/XLeRobot)
- [OOMWOO](https://github.com/makerspet/oomwoo)
- [LeKiwi](https://hugging-face.cn/docs/lerobot/lekiwi#google_vignette)
- [dual-so101-mobile-manipulator](https://github.com/leo-zhu-agibot/dual-so101-mobile-manipulator)

## Agent Harness

- [earendil-works/pi](https://github.com/earendil-works/pi)
- [RoboHarness](https://github.com/BinceQu/RoboHarness)
- [MAESTRO: Orchestrating Robotics Modules with Coding Agents](https://arxiv.org/abs/2511.00917)
- [VLAs-as-Tools](https://arxiv.org/abs/2605.13119)
- [URAI: Frontier Agents Write, Call, and Evolve Robot Tools](https://arxiv.org/abs/2609.39018)
- [OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies](https://arxiv.org/abs/2610.02459)
- [RAX: Scaling Online Exploration for Robot Agents](https://arxiv.org/abs/2610.22496)
- [uni-robot-agent](https://arxiv.org/abs/2611.01560)

## Benchmark 评测与公开榜单（状态核查：2026-11-24）

### 在线评测或投稿

- （申报书已有）[RoboDojo](https://robodojo-benchmark.com/leaderboard?bench=sim)：有仿真、真机和 Agent Track 榜单，投稿需申请官方复核。
- （codex后续补充）[EBench](https://internrobotics.shlab.org.cn/eval)：26类具身任务含移动操作，并提供留出集在线评测。
- （申报书已有）[RoboCasa365](https://robocasa.ai/leaderboard.html)：365项厨房任务，当前榜单含 Agentic 评测并接受社区投稿。
- （codex后续补充）[RoboChallenge Table30 V2](https://robochallenge.ai/challenges)：30项真实操作任务覆盖四种机器人本体，官网提供榜单和提交入口。
- （codex后续补充）[RoboChallenge Zero](https://robochallenge.ai/docs/robochallenge_techreport_ZERO.pdf)：按月引入新条件，评测 VLA 与工具调用型 Agent；原生 VLA 投稿开放，Agent 投稿方式需确认。
- （codex后续补充）[RobotReplica](https://robot-replica.org/)：SO-101 站点接受10项桌面操作评测，其他站点仍在建设。
- （codex后续补充）[EmbodiedX](https://efficient-embodied-ai.github.io/challenge/)：评测推理延迟、吞吐和能效，Season 1 投稿截至 2026-12-18，不评任务成功率。

### 任务设计参考（赛事已结束或投稿状态未确认）

- （申报书已有）[RobotAgentBench](https://aetherlabsai.github.io/RobotAgentBench/)：包含家庭短程、长程及开放任务，官网有公开结果榜，外部投稿流程待确认。
- （申报书已有）[HomeRobot OVMM](https://aihabitat.org/challenge/)：移动取放任务和阶段指标贴近本项目寻物流程，公开榜单为 2023 年历史赛事。
- （申报书已有）[BEHAVIOR-1K](https://behavior.stanford.edu/challenge/index.html)：覆盖长程家居任务，2026 挑战赛已于 10 月 16 日截止。

项目优先借鉴 EBench/RoboDojo 的技能评测、RobotAgentBench 的 Agent 用例和 HomeRobot OVMM 的整机阶段拆分；技能接入成本与事件可靠性仍需自建用例。

## 语义地图

- [concept-graphs](https://github.com/concept-graphs/concept-graphs)
- [Kimera](https://github.com/MIT-SPARK/Kimera)

## SLAM建图

- [RTAB-Map](https://github.com/introlab/rtabmap)

## 通用抓取

- [tidybot](https://github.com/jimmyyhwu/tidybot)
- [anygrasp_sdk](https://github.com/graspnet/anygrasp_sdk)
- [robot](https://github.com/ok-robot/ok-robot)


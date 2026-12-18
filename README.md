# StreamRUA: Precision Without Fragility — 分层流式 Robot-Use Agent 的动态场景鲁棒性研究

> Hierarchical streaming harness that lets high-precision code policies survive dynamic scenes:
> a slow VLM supervision loop + a fast tracking/servo loop, evaluated under a live (non-pausing) protocol.

🚧 **Work in progress** — 方向调研完成，仿真原型搭建中。

---

## 1. 问题

LLM 生成的 code policy（Code-as-Policies 路线）在操作精度上显著优于 VLA / 端到端策略，
但本质是**开环**的：感知一次 → 解出目标坐标 → 执行轨迹。一旦执行中目标物体被移动，
机械臂仍按旧坐标抓空，不会跟随、不会修正。

反过来，VLA 每个 timestep 闭环推理，有一定反应性，但精度和可靠性差；
新兴的 Robot-Use Agent（RUA，类比 computer-use agent：VLM 在 agentic loop 里看图像、
发 tool call、由机器人控制器执行）能在**回合间**重新观察并恢复，但决策环路是秒级的，
做不到**运动中**的实时跟随。OpenAI Skydive 展示的全双工流式 agent（视频流进、动作流出）
让"跟随"看起来可行了，但目前只有社区 demo，没有严格的方法研究和评测。

**三个流派各缺一块：VLA 有反应性没精度；code policy 有精度没反应性；流式 VLM agent
有反应性但粒度粗（~5 Hz、厘米级步长）。**

## 2. 核心 Idea

**精度不降级的反应性**：分层流式 RUA harness ——

```
相机流 ──→ [快环 20-30 Hz] 物体跟踪器（SAM2 / FoundationPose）
                │ 目标位姿实时流
                ▼
          [执行层] code policy，目标参数 = 跟踪器句柄（不再是固定坐标）
                │ 事件上报                      ▲ 重新 grounding / 换计划
                ▼                              │
          [慢环 ~1 Hz / 事件触发] VLM supervision agent
```

三个关键机制：

1. **目标表征改造**：code policy 的 `grasp(pose)` 改为 `grasp(tracked_object)`，
   底层每个控制周期读跟踪器最新输出重算目标（笛卡尔伺服）——从开环到闭环的最小改动；
2. **分级响应**：目标位移 < A（~4cm）→ 伺服直接吸收；A~B → 中断当前段、回退阶段重新逼近；
   > B（~25cm）或跟踪丢失 → 上报 VLM agent 重新 grounding / 重规划；
3. **全双工异步**：观察流和动作流并行（Skydive 形态），运动期间感知不停，
   扰动触发中断，而不是"推理→执行→再看"的回合制。

## 3. 要验证的假设

- **H1**：开环 code policy 在执行中目标移动下恢复率 ≈ 0%；
- **H2**：仅把目标参数绑定到实时跟踪器，即可跟随慢速移动目标，且静态精度不损失（**命脉假设，最先验证**）；
- **H3**：回合制 VLM 监督能恢复准静态扰动（挪完才发现），但运动中扰动下显著劣于 H2 方案；
- **H4**：全双工流式相对回合制，修正延迟和快目标跟随有可量化优势。

## 4. 评测协议与指标

采用 **live protocol**（对齐 [RUABench](https://ruabench.github.io/)，arXiv
[2612.25287](https://arxiv.org/abs/2612.25287)）：仿真物理时间与推理墙钟时间绑定——
**模型思考时世界不暂停**。对照 offline 模式（思考时暂停）可暴露旧协议下的虚假鲁棒性。

扰动分档：

| 档位 | 设置 |
|---|---|
| D0 静态 | 对照组，验证精度不降级 |
| D1 准静态 | 执行间隙 / 抓空瞬间瞬移物体 10–20 cm |
| D2 动态 | 物体以 2 / 5 / 10 cm/s 移动（手拖、传送带） |

指标：成功率、静态抓取精度（D0）、扰动恢复率（D1）、按速度分档的跟随成功率（D2）、
**修正延迟**（扰动发生 → 末端轨迹开始向新目标收敛，核心区分指标）、agent 介入次数与 token 成本。

## 5. 对比方法

| # | 方法 | 预期 |
|---|---|---|
| 1 | 开环 code policy（现有系统） | D0 精度最高；D1/D2 ≈ 0% |
| 2 | 回合制 RUA（Fast-RUA / X-Harness watchdog 风格） | D1 可恢复，D2 恢复时目标已跑 |
| 3 | 端到端 VLA（π0 / OpenVLA 类 checkpoint） | 有反应性，精度低 |
| 4 | 纯流式 VLM、无底层快环（RoboDive 风格） | 慢目标可跟，快目标/精密任务不行 |
| 5 | **本方法：分层流式 harness** | D0 等于 #1，D2 接近 #6 |
| 6 | Oracle 跟踪 + 伺服（无语义层，上界） | 跟随上界 |

消融：去跟踪环（退化为 #2）、去 VLM 层（退化为 #6 非 oracle 版）、
决策频率扫描（0.2 / 1 / 5 Hz）、中断阈值 A/B 扫描、回合制 vs 全双工。

## 6. 路线图

- [ ] **M0**（1 周）：ManiSkill3 中实现 live protocol + 扰动调度；量化 H1
- [ ] **M1**（2 周）：oracle 跟踪器绑定执行层，验证 H2 —— *先用仿真真值位姿当跟踪器，把架构假设和感知质量解耦*
- [ ] **M2**（2 周）：分级中断 + 回合制 VLM 监督（事件触发重 grounding），验证 H3
- [ ] **M3**（2–3 周）：全双工异步（观察/动作并行），验证 H4
- [ ] **M4**（3–4 周）：全矩阵评测 + 换真实跟踪器（SAM2 / FoundationPose）+ 真机验证
- [ ] arXiv 占坑版（M1+M2 结果即可成文）

## 7. Related Work

**Robot-Use Agents（回合制）**：
[Toward Agentic Robotics / X-Harness](https://arxiv.org/abs/2611.34778)（harness 大规模研究，watchdog rescue）·
[JustRUA](https://arxiv.org/pdf/2611.16009) ·
[Fast-RUA](https://arxiv.org/pdf/2612.06021)（<1s 延迟，自列 high-frequency reactive control 为 future work）·
[Unified-RUA](https://arxiv.org/pdf/2612.16356) ·
[SpecRUA](https://arxiv.org/pdf/2612.14929)（投机执行藏延迟）·
[Emerge-Harness](https://arxiv.org/pdf/2612.22178)

**失败恢复 / 重规划（准静态，已解决）**：
[COME-robot](https://arxiv.org/pdf/2404.10220) ·
[RoboPilot](https://arxiv.org/html/2510.00154) ·
[VLCP](https://arxiv.org/pdf/2608.16978) ·
[Context-Aware Failure Recovery](https://arxiv.org/html/2612.06597)

**动态基准**：
[RUABench](https://ruabench.github.io/)（live protocol，2026.12）·
[RoboDyna](https://arxiv.org/pdf/2611.26969) ·
[DynamicVLA / DOM](https://arxiv.org/pdf/2601.22153) ·
[MotionForge](https://arxiv.org/pdf/2609.25689)

**流式 agent 控机器人（demo 级，本项目的直接动机）**：
OpenAI Skydive（2026.12.14 发布的实时 computer-use agent）及社区机器人 demo：
[Tutor Intelligence 双臂演示](https://www.tokenpost.com/news/technology/75414) ·
[零样本组装+自我纠错](https://x.com/nikhilabm/status/2132725993974743377) ·
[RoboDive](https://robodives.github.io/)（第三方全双工 harness 雏形）·
[RoboSky](https://github.com/phy17/RoboSky) ·
[Awesome-skydive-robotics](https://github.com/LambdaHumanoid/Awesome-skydive-robotics)（实测实时模式下指令到达时目标已移走）

**语义绑定 / 滚动重规划（思想最接近，但非 streaming agent 框架）**：
ReKep · VoxPoser ·
[VLA kinematic residuals for moving objects](https://arxiv.org/abs/2611.41679)

**经典移动物体抓取（底层快环直接复用，不创新）**：
视觉伺服 · [6D pose tracking + MPC](https://arxiv.org/html/2311.05344v1) ·
传送带抓取（[EXOT](https://arxiv.org/html/2306.05262) 等）

## 8. 本项目的空白定位

1. streaming agent + 高精度执行层的**系统性组合研究**（目前只有工程雏形，无论文级方法与消融）；
2. 任何 streaming/RUA 系统在**物理不暂停协议下的严格评测**（RUABench 2026.12 刚提出，尚无方法文章）；
3. **精度–反应性权衡**的量化（决策频率、中断阈值、分级响应各自的贡献）。

---

*README 基于 2026-12-18 的文献调研；Skydive 相关信息来自新闻与社区帖子，技术细节
OpenAI 尚未公开，架构描述含合理推断。*

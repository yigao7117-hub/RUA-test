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

而单纯的"跟踪 + 伺服"也不够：它能跟住一个几何目标，但目标被遮挡后重现、出现相似干扰物、
目标被调包、任务中途改指令时，它不知道**该跟谁**。快环解决"跟得上"，慢环解决"跟得对"，
两者如何分工、何时交接，是本项目要回答的问题。

## 2. 核心 Idea

**精度不降级的反应性**：分层流式 RUA harness ——

```
相机流 ──→ [快环 20-30 Hz] 物体跟踪器（SAM2 / FoundationPose）
                │ 目标位姿 + 速度实时流
                ▼
          [执行层] code policy，目标参数 = 跟踪器句柄（不再是固定坐标）
                │ 事件上报                      ▲ 重新 grounding / 换计划
                ▼                              │
          [慢环 ~1 Hz / 事件触发] VLM supervision agent
```

### 2.1 基础设施（复用，不主张创新）

**目标句柄化**：code policy 的 `grasp(pose)` 改为 `grasp(tracked_object)`，底层每个控制周期读
跟踪器最新输出重算目标（笛卡尔伺服），并加**速度前馈/短时预测**补偿感知与控制延迟
（10 cm/s 的目标在 100 ms 延迟下就是 1 cm 误差，足以让抓取失败）。
这一层就是经典视觉伺服，ReKep 等工作也已做过闭环跟踪 + 滚动重规划——它是底座，不是贡献。

### 2.2 贡献所在

1. **阶段感知的分级响应**：扰动交给谁处理，不由固定距离决定，而由**执行阶段**和
   **到接触的剩余时间**决定——同样 4 cm 的位移，在逼近阶段可由伺服直接吸收，在闭爪前则必须中止。
   三级：伺服吸收 → 中断当前段并回退阶段重新逼近 → 上报 VLM agent 重新 grounding / 重规划
   （位移过大、跟踪丢失、或跟踪置信度/身份一致性下降）。
2. **全双工异步中断**：观察流和动作流并行（Skydive 形态），运动期间感知不停，
   扰动触发中断，而不是"推理→执行→再看"的回合制。慢环的输出是对快环的**重新绑定**
   （换目标句柄、换阶段、换计划），而不是直接出动作。
3. **精度–反应性权衡的量化**：决策频率、中断阈值、分级响应、感知噪声/延迟各自对
   精度和恢复率的贡献，在物理不暂停协议下给出曲线而不是单点。

## 3. 要验证的假设

**Sanity check（结论无悬念，用来校准协议和基线）**

- **H1**：开环 code policy 在执行中目标移动下恢复率 ≈ 0%；
- **H2**：把目标参数绑定到实时跟踪器，即可跟随慢速移动目标，且静态精度不损失。
  用真值位姿时这必然成立，所以 H2 的实际内容是**敏感度曲线**：对 oracle 位姿注入
  噪声 / 延迟 / 丢帧后，静态精度和跟随成功率在什么水平开始崩——这决定了真实跟踪器需要多好。

**核心假设**

- **H3**：回合制 VLM 监督能恢复准静态扰动（挪完才发现），但运动中扰动下显著劣于分层方案；
- **H4**：全双工流式相对回合制，修正延迟和快目标跟随有可量化优势；
- **H5**：在语义扰动（D3）下，纯跟踪 + 伺服（#6）失败，分层方案靠慢环重新 grounding 恢复——
  **这是 VLM 层存在的理由**，没有它本方法只是"接近 oracle 伺服"。

## 4. 评测协议与指标

采用 **live protocol**（对齐 [RUABench](https://ruabench.github.io/)，arXiv
[2612.25287](https://arxiv.org/abs/2612.25287)）：仿真物理时间与推理墙钟时间绑定——
**模型思考时世界不暂停**。对照 offline 模式（思考时暂停）可暴露旧协议下的虚假鲁棒性。

**可复现性**：墙钟绑定使结果依赖硬件和 API 延迟。因此协议支持两种计时方式：
`wallclock`（真实推理耗时）和 `modeled`（从记录的延迟分布采样或取固定值，按此推进仿真）。
论文主结果用 `modeled`，同时公布每个方法实测的延迟分布；`wallclock` 作为真实性验证。

扰动分档：

| 档位 | 设置 | 考察 |
|---|---|---|
| D0 静态 | 对照组 | 精度不降级 |
| D1 准静态 | 执行间隙 / 抓空瞬间瞬移物体 10–20 cm | 回合间恢复 |
| D2 动态 | 物体以 2 / 5 / 10 cm/s 移动（手拖、传送带） | 运动中跟随 |
| D3 语义 | 目标被遮挡后在别处重现；插入外观相似的干扰物；目标被调包；任务中途改指令 | 重新 grounding（几何跟踪必败） |

指标：

- 成功率、静态抓取精度（D0）、扰动恢复率（D1）、按速度分档的跟随成功率（D2）、
  目标身份正确率（D3：抓到的是不是指令要的那个）；
- **修正延迟**（核心区分指标）：从扰动发生，到末端速度方向与"指向新目标"方向的夹角
  持续小于 30° 的首个时刻；
- agent 介入次数与 token 成本；
- 感知敏感度：成功率 vs 位姿噪声 σ / 感知延迟 / 丢帧率。

## 5. 对比方法

| # | 方法 | 预期 |
|---|---|---|
| 1 | 开环 code policy（现有系统） | D0 精度最高；D1/D2/D3 ≈ 0% |
| 2 | 回合制 RUA（Fast-RUA / X-Harness watchdog 风格） | D1 可恢复，D2 恢复时目标已跑 |
| 3 | 端到端 VLA（π0 / OpenVLA 类 checkpoint） | 有反应性，精度低 |
| 4 | 纯流式 VLM、无底层快环（RoboDive 风格） | 慢目标可跟，快目标/精密任务不行 |
| 5 | **本方法：分层流式 harness** | D0 等于 #1，D2 接近 #6，D3 显著优于 #6 |
| 6 | Oracle 跟踪 + 伺服（无语义层） | D2 上界；D3 跟错目标或丢失 |

> #3 需要在评测任务上微调过的 checkpoint，零样本接近 0 没有对比意义；微调成本计入 M4，
> 若来不及则只报告已有公开 checkpoint 覆盖的任务子集并明确说明。

消融：去跟踪环（退化为 #2）、去 VLM 层（退化为 #6 非 oracle 版）、
决策频率扫描（0.2 / 1 / 5 Hz）、固定距离阈值 vs 阶段感知阈值、有无速度前馈、回合制 vs 全双工。

## 6. 路线图

- [ ] **M0**（1 周）：ManiSkill3 中实现 live protocol（`wallclock` / `modeled`）+ D0–D2 扰动调度；量化 H1
- [ ] **M1**（2 周）：oracle 跟踪器绑定执行层 + 速度前馈；**同时注入噪声 / 延迟 / 丢帧扫 H2 敏感度曲线**
  —— *先用仿真真值位姿当跟踪器，把架构假设和感知质量解耦*
- [ ] **M2**（2 周）：回合制 RUA 基线（#2）+ D3 语义扰动场景；live vs offline 协议对照
- [ ] 📄 **arXiv v1（评测先行）**：现有范式（#1 / #2 / #6）在物理不暂停协议下的系统评测——
  offline 协议高估了多少鲁棒性、几何跟踪在语义扰动下如何失败。只依赖 M0–M2，不依赖本方法完成
- [ ] **M3**（2–3 周）：阶段感知分级中断 + 全双工异步（观察/动作并行），验证 H3 / H4 / H5 —— 方法核心
- [ ] **M4**（3–4 周）：全矩阵评测 + 换真实跟踪器（SAM2 / FoundationPose）+ VLA 基线 + 真机验证
- [ ] 📄 **方法论文**：M3 + M4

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

与 ReKep 的区别：ReKep 的闭环是单一频率的"跟踪 + 重优化"，没有独立的语义监督环，
也没有在物理不暂停协议下评测；本项目研究的是快慢两环的**分工与交接**。

**经典移动物体抓取（底层快环直接复用，不创新）**：
视觉伺服 · [6D pose tracking + MPC](https://arxiv.org/html/2311.05344v1) ·
传送带抓取（[EXOT](https://arxiv.org/html/2306.05262) 等）

## 8. 本项目的空白定位

1. 任何 streaming/RUA 系统在**物理不暂停协议下的严格评测**（RUABench 2026.12 刚提出，尚无方法文章）——
   arXiv v1 的内容；
2. 快环（几何跟踪）与慢环（语义监督）的**分工与交接**：哪类扰动该由谁处理、何时上报、
   慢环如何重新绑定快环——目前只有工程雏形，无论文级方法与消融；
3. **精度–反应性权衡**的量化（决策频率、中断阈值、分级响应、感知噪声各自的贡献）。

---

*README 基于 2026-12-18 的文献调研；Skydive 相关信息来自新闻与社区帖子，技术细节
OpenAI 尚未公开，架构描述含合理推断。*

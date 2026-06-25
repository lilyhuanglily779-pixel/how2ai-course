# Lec 1.2 - How to AI Research

> **课程**: MAS.S60 / How to AI (Almost) Anything
> **讲师**: Paul Liang（MIT Media Lab & MIT EECS）
> **主题**: 如何做 AI 研究

---

## 本讲概览

1. 如何产生研究想法（How to generate research ideas）
2. 如何阅读论文（How to read a paper）
3. 如何执行研究想法（How to execute research ideas）
4. 如何撰写论文（How to write a paper）

---

## 1. 科学研究流程（The Research Process）

科学方法是一个循环迭代的过程：

```
初步观察与想法
       ↓
   文献综述
       ↓
 研究问题与假设
       ↓
   实验验证
       ↓
   数据分析
       ↓
   报告结论
       ↓
（产生新的观察与想法，循环）
```

> Credit: Adapted from Wikipedia (Efbrazil)

---

## 2. 如何产生研究想法

### 两种路径对比

| 路径 | 方向 | 优势 | 局限 |
|------|------|------|------|
| **自底向上（Bottom-up）** | 从现有研究的不足 → 提炼高层实验问题 | 适合渐进式进展，接地气 | 可能难以产生重大突破 |
| **自顶向下（Top-down）** | 从高层问题 → 设计具体实验方案 | 有利于提出大胆想法 | 可能脱离现实 |

### 自底向上的发现过程

与课程项目的对应关系：

1. **Proposal report** — 识别现有方法（建立基线）
2. **Midterm assignment** — 实现底向上发现：
   - 在 SOTA 模型上做实验
   - 分析模型的成功与失败案例
   - 识别可改进的失败场景
3. **Final report** — 提出能超越基线的新想法

> 你的研究想法在整个学期中会不断演化！

### 自顶向下的设计过程

- **头脑风暴（Brainstorming）**：与队友、TA、导师充分讨论
  - 前 2 周：TA office hours
  - 接下来 1 个月：instructor project hours
- **文献综述（Literature review）**：第一个作业帮助你梳理与数据集和初始想法相关的近期工作
  - 探索数据集的同时，要同步扩展你的研究想法
- Midterm 与 Final report 聚焦于**逐步实现**所提出的能力

---

## 3. 研究问题与假设

### 研究问题（Research Questions）

- 对你想知道的事情提出**一个或多个明确问题**
- "是/否"型问题比"如何做"型问题更容易形成假设

**示例：**
- *"Are All Languages Equally Hard to Language-Model?"*（Cotterell et al., 2018）
- *"What makes a particular podcast broadly engaging?"*（Reddy et al., 2018）

### 假设（Hypothesis）

- 你对问题答案的**先验预判**
- 必须是**可证伪的（falsifiable）**：特定实验结果能验证或推翻假设

### 探索性研究问题（Exploratory Research Questions）

- 问题更加开放（open-ended）
- 是研究的合法组成部分，但要**谨慎声明结论的边界**
- 课程项目中，探索性问题同样是好的选择

### 警惕："X 能让 Y 更好吗？→ 能！"

> 这类问题/假设很自然，但过于间接。

- 如果实验结果是"不能"，你无法判断哪里出了问题
- 通常你对"为什么 X 能改善 Y"有直觉（而非随机猜测）
- 建议：进一步提出能**证实/证伪**底层假设的子问题

---

## 4. 文献综述与阅读论文

### 寻找论文的途径

1. **Google Scholar** — 学术搜索引擎
2. **Papers with Code / Github / Huggingface** — 附代码实现
3. **近期顶会论文集** — NeurIPS / ICML / ICLR / CVPR / ACL 等
4. **Blog posts** — 快速了解新进展
5. **综述论文 / 教程 / 课程** — 建立系统认知

---

## 5. 执行研究想法（Testing Research Ideas）

### 标准实验流程（8步）

1. **收集与处理数据集**：可视化数据、整理标注、划分 train/val/test
2. **实现最简单的 pipeline 并跑通**
   - Pipeline = 数据加载 + 基础模型 + 评估函数 + 损失/可视化/部署
3. **每次只改动模型的一个组件**，重复约 10 次（自顶向下或自底向上均可）
4. **找到最优方案，充分利用（exploit）**
5. **扩大实验规模**，在多个数据集上重复验证
6. **仔细的消融实验（ablation studies）**
7. **定性比较与可视化**
8. **持续迭代直到成功**

---

## 6. 如何撰写论文（How to Write a Paper）

### 两步写作法

1. 先准备一个 **15 分钟的演讲**（含图表、示例、表格等）
2. 再将演讲内容**转化为论文**

### 论文结构模板（以 8 页为例）

| 位置 | 内容 |
|------|------|
| **Abstract + Intro** | 广泛影响 → 现有缺口 → 核心洞察（intellectual metric）→ 我们提出… → 总结结果 → 贡献（1 个主要 + 若干次要） |
| **Related Work** | 按主题组织，每个主题末尾点出现有缺口 |
| **Page 1/2** | 面向初学者的总览图（overview figure） |
| **Page 3/4** | 含各组件的详细结构图 |
| **Methods** | 问题定义 → 核心组件 → 数据 → 训练 |
| **Experiments** | 清晰的实验设置 + 约 3 个研究问题 |
| **Page 5** | 主要结果大表（加粗最优数字、多数据集、误差棒） |
| **Results** | 逐一回答研究问题 + 额外结果 |
| **Page 6/7** | 消融实验小表（重点验证核心贡献） |
| **Page 7/8** | 多个定性对比图与可视化 |

**注意事项：**
- 所有图表必须有**独立说明（standalone captions）**
- 严格控制在 **8 页**，不多不少

---

## 7. 计算资源

- 优先使用**所在研究组的资源**，或与有资源的同学合作
- 自行寻找 GPU 资源
- 课程将提供：
  - **AWS（Amazon Web Services）** 计算点数
  - **Google Cloud Platform** 计算点数

---

## 8. 参考资源

| 资源 | 说明 |
|------|------|
| `github.com/pliang279/awesome-phd-advice` | Paul Liang 整理的 PhD 建议合集 |
| `github.com/jbhuang0604/awesome-tips` | 科研技巧合集 |
| `cs197.seas.harvard.edu` | Harvard CS197：AI 研究体验课程 |
| Medium: The Hexagon of Ideas | 研究想法的六边形框架（neXt / X↑ / X+Y / X^d / X↓ / X++） |

---

## 9. 本周任务

- **项目偏好表**（Due 2/11 9pm ET）：确定队友与项目方向
- 下周二讲座主题：**数据、结构与信息**
  - 数据类型、结构直觉、建模方式

---

## 附录：研究项目方向速查

| 方向 | 核心挑战 | 参考起点 |
|------|---------|---------|
| 新模态 AI | 非深度学习模态、专用 vs 通用模型对比 | Brain EEG / Speech / Tactile |
| 传感器数据 AI | Tokenization、混合信号处理+深度学习、长程感知 | 时序基础模型、变点检测 |
| AI 推理 | 细粒度推理、神经符号推理、涌现推理 | DeepSeek-R1 系列复现工作 |
| 交互式智能体 | 网页视觉理解、语言接地、规划 | WebArena / AgentBench / SeeAct |
| 具身与有形 AI | 感知-推理-执行闭环、世界模型 | VirtualHome / Habitat 3.0 |
| 社会智能 AI | 心智理论、多方社交、常识推理 | Ego4D / MMToM-QA |
| Human-AI 交互 | 不确定性建模、人在环路、新交互媒介 | MMHal-Bench / HACL |
| 伦理与安全 | 偏见分类与溯源、RLHF 对齐改进 | LLM Fairness 工作 → 扩展至多模态 |

---

## 附录 B：新模态 AI 方向深度解析（Slide 11）

> 这些项目方向是**刻意选择的**，以广泛覆盖在座听众的兴趣领域。——Paul Liang（视频 14:05）

### 核心动机

> 许多具有真实世界影响力的任务，**远不止图像和文本**。

当前主流 AI 模型大多只在图文数据上训练，而现实世界的数据模态远比这复杂。

### 四大挑战详解

| 挑战 | 深入理解 |
|------|---------|
| AI with non-deep-learning effective modalities | 表格、时序等模态对深度学习不友好，传统 ML（XGBoost 等）往往更强；不能无脑套 Transformer |
| Multimodal fusion: DL + time-series + tabular | 三种异构数据如何对齐与融合，目前仍是开放问题 |
| Comparing specialized vs general-purpose models | 专用模型（如时序专用架构）vs 通用大模型，性能差距本身就是值得研究的问题 |
| What domain knowledge to include | 如何将物理信号先验、医学知识等领域知识注入模型 |

**关键洞察**：第 1 条最值得注意——对脑电、触觉、传感器等模态，直接套 Transformer 未必最优，信号处理先验不可忽视。

### 推荐起点数据集

| 模态 | 论文链接 |
|------|---------|
| 脑电 EEG | arxiv.org/abs/2306.16934 |
| 语音 Speech | arxiv.org/pdf/2310.02050.pdf |
| 面部运动 Facial Motion | arxiv.org/abs/2308.10897 |
| 触觉 Tactile | arxiv.org/pdf/2204.00117.pdf |

### 选择此方向的项目建议

1. 用 Transformer 跑通 baseline，记录初始结果
2. 分析模型在哪类样本上失败（error analysis）
3. 引入领域先验（信号处理 / 专用架构）进行改进
4. 对比专用 vs 通用模型的性能差异 → 这本身就是一个好的研究问题
5. 在 Midterm report 中报告对比结果，Final report 中提出改进方案

---

## 附录 C：传感器数据 AI 方向深度解析（Slide 12）

> "我认为你们很多人会研究的主题。" —— Paul Liang（视频 16:20）

### 核心动机

> **高频、长程传感器数据**（High-frequency, long-range sensing data）

物联网、可穿戴设备、气候监测等场景产生的传感器数据具有两个关键特征：采样频率极高（毫秒级）、时间跨度极长（数天至数月）。这使得直接套用图文 AI 范式行不通。

### 四大挑战详解

| 挑战 | 深入理解 |
|------|---------|
| 传感器数据的语义切分（Tokenization） | 连续信号流没有天然边界，如何将其切分为"语义上有意义的片段"是核心难题——类比 NLP 分词，但传感器信号缺少空格和标点 |
| 混合信号处理 + 深度学习（Hybrid methods） | 纯 DL 可能丢失物理意义；FFT、滤波等传统信号处理与深度学习如何协同是开放问题 |
| 配对传感器-语言数据稀缺（Paired data） | 要实现传感器信号的描述/问答/推理，需要大量"信号↔文字"配对标注，而此类数据集极度稀缺 |
| 超长序列建模与自适应感知（Long-range models） | 时间跨度可达数月的信号对 Transformer 的二次方复杂度是巨大挑战，需高效序列模型 + 自适应采样策略 |

**关键洞察**：与新模态 AI 方向不同，传感器数据的挑战更多在于**时序建模与数据对齐**，而非简单的模态替换。Tokenization 问题尤其值得深入研究，它直接决定下游任务能否成立。

### 推荐起点

| 类型 | 建议 |
|------|------|
| 时序基础模型 | 搜索 "time-series foundation models"（如 Moirai、TimesFM、Chronos） |
| 变点检测 | 搜索 "changepoint detection"，用于将连续信号自动切分为语义片段 |

### 选择此方向的项目建议

1. 选定一个传感器模态（如 IMU / 心率 / 温度序列）并找到公开数据集
2. 先用变点检测完成 Tokenization，建立可跑通的基础 pipeline
3. 对比纯 DL vs 混合（信号处理 + DL）方法的性能差距
4. 尝试构建小规模配对传感器-语言数据，测试语言接地能力
5. Midterm 聚焦 Tokenization + baseline 对比；Final 提出针对长程建模的改进方案

---

## 附录 D：AI 推理方向深度解析（Slide 13）

### 核心动机

> **Robust, reliable, interpretable reasoning in (multimodal) LLMs**
> 在（多模态）大语言模型中实现鲁棒、可靠、可解释的推理

当前 LLM 推理能力不稳定——细粒度组合推理频繁出错，且推理过程不透明。讲师将此列为最值得攻克的核心问题之一。

### 三大挑战详解

| 挑战 | 深入理解 |
|------|---------|
| 细粒度与组合推理（Fine-grained & compositional） | 模型在多步骤、需要拆解子问题的推理链上容易出错；将已知概念重新组合是人类智能核心，但模型仍欠缺 |
| 神经符号推理（Neuro-symbolic，显式推理） | 神经网络负责感知，符号系统负责逻辑推理链，二者结合使推理过程可解释、可验证；是让 AI "说清楚为什么"的关键路径 |
| 基础模型中的涌现推理（Emergent implicit reasoning） | 大模型规模扩展后自发涌现的推理能力，来源不明、边界模糊——理解其机制是理解大模型的核心科学问题 |

**右侧示意图解读**：组合推理的树形结构——叶节点（基本概念：△ 、●）→ 中间节点（局部组合）→ 根节点（最终输出），体现自底向上的组合推理过程。

**关键洞察**：三大挑战对应三条研究路线——"做不到"（细粒度）、"说不清"（符号显式化）、"说不明白为什么能做到"（涌现），选题时需明确自己攻的是哪一条。

### 推荐起点

| 资源 | 说明 |
|------|------|
| `arxiv.org/pdf/2501.19393` | DeepSeek-R1 技术报告复现相关工作 |
| `arxiv.org/abs/2501.17161` | 涌现推理机制分析论文 |
| [billyuchenlin @ X](https://x.com/billyuchenlin/status/1886930173083443233?s=46&t=l93IBUwJM3-kxu9PpUGLpQ) | DeepSeek-R1 复现线程 |
| [jiayi_pirate @ X](https://x.com/jiayi_pirate/status/1882839370505621655) | DeepSeek-R1 复现线程 |
| [junxian_he @ X](https://x.com/junxian_he/status/1883183099787571519) | DeepSeek-R1 复现线程，含 GRPO 训练细节 |

**热点信号**：讲师集中列出 DeepSeek-R1 相关复现工作，说明当前最热切入点是复现并改进 R1 的推理训练范式（GRPO / 过程奖励模型 PRM）。

### 选择此方向的项目建议

1. 从复现一个 DeepSeek-R1 的小规模推理实验开始，理解 GRPO 训练流程
2. 选定一个细粒度推理基准（如 NLVR2 / VisProg / Cola），用现有模型测出 baseline
3. 针对失败案例做错误分析：是组合性问题还是感知问题？
4. 若走神经符号路线：设计显式推理步骤，对比隐式端到端的可解释性差距
5. Midterm 报告复现结果 + 错误分析；Final 提出一个改进推理链的方法

---

## 附录 E：交互式智能体方向深度解析（Slide 14）

> "所以在推理方面，呃，出现了交互式代理。" —— Paul Liang

### 核心动机

> Grounding AI models in the web, computer, or other virtual worlds to help humans with digital tasks.
> 将 AI 模型接地到网页、电脑或其他虚拟世界，帮助人类完成数字任务。

"接地（Grounding）"是关键词——不是让模型在脑内推理，而是让它真正操作真实的网页、工具、API。本方向是 AI Reasoning 的自然延伸：从"想清楚"到"做出来"。

### 四大挑战详解

| 挑战 | 深入理解 |
|------|---------|
| Web 视觉理解 ≠ 自然图像理解 | 网页截图中的按钮、文本框、表格、图标是人工设计的 UI 元素，与自然场景图像有本质区别——现有视觉模型在此普遍表现差 |
| 指令接地于网页图像、工具与 API | 任务指令需映射到具体 UI 操作或 API 调用，语言理解必须与视觉/工具执行紧密绑定，这本身就是一个对齐难题 |
| 寻求人类澄清（人在环路） | 任务执行中遇到歧义时，智能体需知道"何时该问人"而非盲目执行——这是当前 Agent 最薄弱的能力之一 |
| 环境搜索与规划 | 多步骤任务需要规划：探索可能的操作路径、回溯失败步骤、权衡不同策略，本质是在动态环境中做序贯决策 |

**关键洞察**：Interactive Agents 与 AI Reasoning 的核心区别——推理是"想清楚"，Agent 是"做出来"。Agent 在真实环境中执行多步操作，失败代价更大，因此规划能力与人在环路缺一不可。

### 推荐起点数据集

| 资源 | 链接 | 说明 |
|------|------|------|
| WebArena | [arxiv.org/pdf/2307.13854.pdf](https://arxiv.org/pdf/2307.13854.pdf) | 真实网页任务 benchmark（购物、操作表格等） |
| AgentBench | [arxiv.org/pdf/2308.03688.pdf](https://arxiv.org/pdf/2308.03688.pdf) | 多环境 Agent 综合评测框架 |
| ToolFormer | [arxiv.org/abs/2302.04761](https://arxiv.org/abs/2302.04761) | 模型自主学习调用外部工具 |
| SeeAct | [osu-nlp-group.github.io/SeeAct/](https://osu-nlp-group.github.io/SeeAct/) | 视觉接地的网页操作 Agent |

### 选择此方向的项目建议

1. 从 WebArena 或 AgentBench 中选一个子任务，用现有 LLM 测出 baseline
2. 分析失败案例：是视觉理解失败、指令解析失败，还是规划步骤出错？
3. 针对最主要的失败类型引入改进（如加入 SeeAct 的视觉接地策略）
4. 设计一个简单的人在环路机制：让模型在不确定时主动提问
5. Midterm 报告 baseline + 错误分析；Final 提出改进 Agent 规划或接地能力的方案

---

## 附录 F：具身与有形 AI 方向深度解析（Slide 15）

### 核心动机

> Building tangible and embodied AI systems that help humans in physical tasks.
> 构建能帮助人类完成**物理任务**的有形、具身 AI 系统。

与 Interactive Agents 操作虚拟世界不同，本方向的 AI 必须在**物理世界**中感知、推理、执行——机器人手臂、家庭服务机器人等都是典型场景。

### 四大挑战详解

| 挑战 | 深入理解 |
|------|---------|
| 感知-推理-交互闭环（Perception, reasoning, and interaction） | 三者必须紧密耦合：感知输入驱动推理，推理结果指导动作，动作结果反馈给感知——任何一环断裂系统即失效 |
| 连接感知与执行（Connecting sensing and actuation） | 传感器数据（视觉、触觉、IMU）到电机指令之间存在巨大的"感知-动作鸿沟"，如何建立可靠映射是核心挑战 |
| 硬件部署效率（Efficient models on hardware） | 机器人硬件算力有限，需在毫秒级完成推理；大模型必须经量化/蒸馏/剪枝才能上机运行 |
| 世界模型（Understanding influence of actions on the world） | AI 需理解"做了这个动作，世界会怎么变"——世界模型是长程规划的基础，也是当前最难攻克的挑战 |

**关键洞察**：本方向最独特的挑战是**世界模型**——Interactive Agents 只需理解界面状态，而具身 AI 需预测物理世界的因果关系（推一个杯子会怎样？抓取力度不够会发生什么？）。这使具身 AI 比纯软件 Agent 难度高一个数量级。

### 推荐起点数据集

| 资源 | 链接 | 说明 |
|------|------|------|
| Virtual Home | [virtual-home.org/paper/virtualhome.pdf](http://virtual-home.org/paper/virtualhome.pdf) | 家庭场景具身任务模拟环境 |
| Habitat 3.0 | [ai.meta.com/static-resource/habitat3](https://ai.meta.com/static-resource/habitat3) | Meta 的具身 AI 仿真平台 |
| RoboThor | [ai2thor.allenai.org/robothor](https://ai2thor.allenai.org/robothor) | AllenAI 的室内导航机器人环境 |
| LangSuite-E | [github.com/bigai-nlco/langsuite](https://github.com/bigai-nlco/langsuite) | 语言引导的具身任务套件 |
| Language models and world models | [arxiv.org/pdf/2305.10626.pdf](https://arxiv.org/pdf/2305.10626.pdf) | LLM 作为世界模型的综述性论文 |

### 选择此方向的项目建议

1. 从 Virtual Home 或 RoboThor 选一个室内导航/操作子任务，跑通基础 pipeline
2. 分析失败案例：是感知失败、规划失败，还是执行精度不足？
3. 引入语言模型辅助任务规划（参考 LangSuite-E），对比纯强化学习 baseline
4. 尝试构建一个轻量世界模型：预测动作执行后的环境状态变化
5. Midterm 报告感知-执行 baseline；Final 提出世界模型或语言接地的改进方案

---

## 附录 G：社会智能 AI 方向深度解析（Slide 16）

### 核心动机

> Building AI that can understand and interact with humans in social situations.
> 构建能在社交场景中理解并与人类交互的 AI。

### 三大挑战详解

| 挑战 | 深入理解 |
|------|---------|
| 社交互动、推理与常识（Social interaction, reasoning, commonsense） | 社交场景依赖大量隐性常识：谁在说谎、谁在讨好、发言时机的拿捏——这些规则从未被明确写下来，但人类天然理解，AI 却难以习得 |
| 长期社交关系建模（Building relationships over months and years） | AI 需要跨会话记忆用户偏好、情绪变化、关系动态——不是一次对话，而是数月乃至数年的持续社交关系 |
| 心智理论与多方社交（Theory-of-Mind & multi-party interactions） | Theory-of-Mind（ToM）：理解"他人相信什么、知道什么、想要什么"；多方社交进一步要求同时追踪多个参与者的心理状态 |

**关键洞察**：ToM 是本方向的核心难题——人类 4 岁就能掌握，但当前最强 LLM 在精细 ToM 任务上仍会系统性失败。Multimodal WereWolf 数据集用多方狼人杀推理来测试 ToM，是本方向切入点中最有创意的一个。

### 推荐起点数据集

| 资源 | 链接 | 说明 |
|------|------|------|
| Multimodal WereWolf | [persuasion-deductiongame.socialai-data.org](https://persuasion-deductiongame.socialai-data.org/) | 多方社交推理游戏数据集（狼人杀场景） |
| Ego4D | [arxiv.org/abs/2110.07058](https://arxiv.org/abs/2110.07058) | 第一人称视角大规模社交场景视频 |
| MMToM-QA | [openreview.net/pdf?id=jbLM1yvxaL](https://openreview.net/pdf?id=jbLM1yvxaL) | 多模态心智理论问答 benchmark |
| 11866 Artificial Social Intelligence | [cmu-multicomp-lab.github.io/asi-course/spring2023/](https://cmu-multicomp-lab.github.io/asi-course/spring2023/) | CMU 社会智能 AI 课程（含完整资料） |

### 选择此方向的项目建议

1. 从 MMToM-QA 或 Multimodal WereWolf 选一个子任务，测出现有 LLM 的 ToM baseline
2. 分析失败案例：模型是缺少常识、无法追踪多方状态，还是跨时序记忆断裂？
3. 引入显式心理状态追踪模块（如 belief state tracking），对比端到端基线
4. 结合 Ego4D 第一人称视频，探索多模态社交信号（表情 + 语音 + 肢体）的融合
5. Midterm 报告 ToM baseline + 失败分析；Final 提出改善多方社交推理的方法

---

## 附录 H：人机交互方向深度解析（Slide 17）

### 核心动机（三个根本问题）

> - What is the right medium for human-AI interaction?（交互媒介是什么？）
> - How can we really trust AI?（如何真正信任 AI？）
> - How do we enable collaboration and synergy?（如何实现协作与协同增效？）

### 三大挑战详解

| 挑战 | 深入理解 |
|------|---------|
| 不确定性建模与传达（Modeling & conveying uncertainty） | AI 对自己的输出有多大把握？如何将这种不确定性以文本、视觉、跨模态等方式准确传达给用户？表达不当会导致过度信任或过度怀疑 |
| 人在环路与多模态反馈学习（Human-in-the-loop & feedback） | 何时该向人类寻求澄清？人类反馈形式多样（语言、手势、纠正操作），AI 需要从所有模态的反馈中持续学习改进 |
| 新交互媒介与超越模仿的任务（New mediums & collaboration） | 不能只把 AI 做成"更快的人"——需要探索 AI 独有的交互形式，发现人机协作能完成而单独任何一方无法完成的新任务 |

**关键洞察**：本方向核心哲学是**协同增效（synergy）**，不是 AI 替代人，而是 1+1>2。"New tasks beyond imitating humans" 点明未来方向：AI 应与人类互补，开拓人机协作独有的可能性空间，而非单纯模仿人类。

### 推荐起点数据集

| 资源 | 链接 | 说明 |
|------|------|------|
| MMHal-Bench | [arxiv.org/pdf/2309.14525.pdf](https://arxiv.org/pdf/2309.14525.pdf) | 多模态 LLM 对齐评测（幻觉检测） |
| HACL | [arxiv.org/pdf/2312.06968.pdf](https://arxiv.org/pdf/2312.06968.pdf) | 幻觉感知对比学习（hallucination + LLM） |

### 选择此方向的项目建议

1. 从 MMHal-Bench 出发，测出现有多模态 LLM 在幻觉任务上的 baseline
2. 分析失败案例：是模型不确定性过高、表达不当，还是根本无法感知自身错误？
3. 设计一个不确定性传达机制（如置信度分数、拒绝回答策略），对比有无该机制的用户信任度
4. 尝试构建一个简单的人在环路 pipeline：模型主动标记低置信输出并请求人类确认
5. Midterm 报告幻觉 baseline + 不确定性分析；Final 提出改善人机信任与协作的方法

---

## 附录 I：AI 伦理与安全方向深度解析（Slide 18）

> "最后，伦理和安全，对吧？" —— Paul Liang

### 核心动机

> Large AI models can emit unsafe text content, generate or retrieve biased images.
> 大型 AI 模型可能输出不安全的文本内容，生成或检索带有偏见的图像。

### 三大挑战详解

| 挑战 | 深入理解 |
|------|---------|
| 偏见分类（Taxonomizing types of biases） | 偏见存在于文本、视觉、音频、生成内容等多种形态，首先需建立系统性分类体系——连"什么算偏见"都没共识，何谈消除 |
| 偏见溯源与训练放大（Tracing biases to pretraining data） | 偏见源自预训练数据，但经训练、微调后会被**放大**——模型不只是复制数据偏见，而是成倍扩大它，溯源难度极高 |
| 偏见缓解与对齐（Mitigating biases & aligning to human preferences） | 如何在保留模型能力的同时去除有害偏见？RLHF 是当前主流方案，但其局限（奖励黑客、对齐税）尚未解决 |

**关键洞察**：本方向研究路径清晰——"文本公平性已有大量积累 → 如何扩展到多模态？"这是一条低风险、可落地的切入线：复用成熟的文本公平性方法，迁移到图像描述（captioning）、图像生成等新场景。

### 推荐起点

| 方向 | 说明 |
|------|------|
| RLHF 改进 | 更好的对齐方法 + 更多样的人类反馈界面设计 |
| LLM 公平性 → 多模态扩展 | 复用已有文本公平性工作，迁移到视觉语言模型 |
| 偏见缓解任务 | 文本生成、图像描述、图像生成三类场景的偏见检测与缓解 |

### 选择此方向的项目建议

1. 选定一个具体偏见场景（如图像生成中的职业-性别刻板印象），构建评测集
2. 用现有模型测出偏见 baseline，量化偏见程度
3. 复用文本公平性方法（如反事实数据增强），尝试迁移到多模态场景
4. 对比 RLHF / 数据层面 / 推理层面三类缓解策略的效果
5. Midterm 报告偏见量化结果；Final 提出一个可迁移的多模态去偏方法

---

> **附录小结**：附录 B～I 共覆盖讲师提出的 **8 大研究方向**——新模态 AI、传感器数据 AI、AI 推理、交互式智能体、具身与有形 AI、社会智能 AI、人机交互、伦理与安全。每个方向均含核心动机、挑战详解、推荐数据集与 5 步项目建议，可作为选题速查手册。

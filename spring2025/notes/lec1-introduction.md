# Lec 1 - Introduction: How to AI (Almost) Anything

> **课程**: MAS.S60 / How to AI (Almost) Anything  
> **讲师**: Paul Liang（MIT Media Lab & MIT EECS）  
> **学期**: Spring 2025

---

## 1. 课程定位与研究愿景

本课程由 MIT **Multisensory Intelligence** 实验室主导，核心愿景是：

> *Creating human-AI symbiosis across scales and sensory mediums to enhance productivity, creativity, and wellbeing.*

研究三大支柱：
- **Foundations of multisensory AI** — 多感官 AI 的基础理论
- **Enhancing the human experience** — 提升人类体验
- **Real-world interaction** — 真实世界中的交互

### 典型应用领域

| 领域 | 代表场景 |
|------|---------|
| AI for Physical Sensing | 机器人触觉（视触融合）、气味识别 SmellNet |
| Multimodal Generative AI | VideoPoet：文本/图像/视频互转、风格化、音频生成 |
| Holistic Health | 临床行为图谱（NEJM AI 2025）、OpenFace 3.0 面部分析 |
| Interactive Agents | WebArena：AI 自动完成网页任务（购物、操作表格等） |

---

## 2. 课程概览

### 两大主题

1. **AI for new modalities** — 针对手势、放射影像、传感器、可穿戴设备、移动端、网络等新模态的数据、建模、评估与部署
2. **Multimodal AI** — 连接多种异构数据源（语言↔手势、传感↔执行）

### 学习目标

1. 学习 AI 研究的最新技术成果
2. 培养批判性与创造性思维
3. 理解 AI 未来研究挑战
4. 探索并实现新的 AI 研究想法

### 先修要求

1. 一定的编程基础（推荐 Python）
2. 对现代 AI 能力与局限有基本了解
3. 具备某一非 AI 领域的领域知识
4. （加分）有某模态 AI 研究经验

---

## 3. 课程结构

### 授课形式

- 每周**周二** 1 小时讲座
- 每周**周四** 1 小时讨论或实践教程
- 课外阅读作业
- 课外重大研究项目（含报告与展示）

### 讲座主题（Subject to change）

#### Module 1: Foundations of AI — AI 基础
| 周次 | 日期 | 主题（英文） | 主题（中文） |
|------|------|------------|------------|
| Week 1 | 2/4 | Introduction to AI and AI research | AI 与 AI 研究导论 |
| Week 2 | 2/11 | Data, structure, and information | 数据、结构与信息 |
| Week 3 | 2/18 | Common model architectures | 常见模型架构 ps架构重要的是微调来适应你的数据|
| Week 4 | 2/25 | Learning and generalization | 学习与泛化 ps训练函数、选择合适的模型、泛化、应用到真实世界|

#### Module 2: Foundations of Multimodal AI — 多模态 AI 基础
| 周次 | 日期 | 主题（英文） | 主题（中文） |
|------|------|------------|------------|
| Week 5 | 3/4 | Multimodal connections and alignment | 多模态连接与对齐 ps |
| Week 6 | 3/11 | Multimodal interactions and fusion | 多模态交互与融合 |
| Week 7 | 3/18 | Cross-modal transfer | 跨模态迁移 |
| Week 8 | — | **No class (Spring Break)** | **无课（春假）** |

#### Module 3: Large Models and Modern AI — 大模型与现代 AI
| 周次 | 日期 | 主题（英文） | 主题（中文） |
|------|------|------------|------------|
| Week 9 | 4/1 | Pre-training, scaling, fine-tuning LLMs | 大语言模型的预训练、规模扩展与微调 ps重点是模型微调到特定领域的最佳实践|
| Week 10 | — | **No class (Member's Week)** | **无课（成员周）** |
| Week 11 | 4/15 | Large multimodal models | 大型多模态模型 |
| Week 12 | 4/22 | Modern generative AI | 现代生成式 AI ps生成传感器数据、视频、音乐、艺术等|

#### Module 4: Interactive AI — 交互式 AI
| 周次 | 日期 | 主题（英文） | 主题（中文） |
|------|------|------------|------------|
| Week 13 | 4/29 | Multi-step reasoning | 多步推理 ps通过多步骤与人类进行交互的AI系统|
| Week 14 | 5/6 | Interactive and embodied AI | 交互式与具身 AI ps能够在真实世界中实际工作的AI，在现实世界中具有物理表现和体现|
| Week 15 | 5/13 | Human-AI interaction and safety | 人机交互与 AI 安全 |

### 讨论课主题（周四）

| 周次 | 日期 | 主题（英文） | 主题（中文） |
|------|------|------------|------------|
| Week 4 | 2/27 | Learning and generalization | 学习与泛化 |
| Week 5 | 3/6 | Specialized vs general architectures | 专用架构 vs 通用架构 |
| Week 6 | 3/13 | Cross-modal transfer | 跨模态迁移 |
| Week 7 | 3/20 | Large language models | 大语言模型 |
| Week 11 | 4/17 | Large multimodal models | 大型多模态模型 |
| Week 12 | 4/24 | Modern generative AI | 现代生成式 AI |
| Week 13 | 5/1 | Human-AI interaction | 人机交互 |

---

## 4. 成绩构成

### 总览

| 部分 | 占比 |
|------|------|
| 阅读作业与讨论 | **40%** |
| 课程研究项目 | **60%** |

### 阅读与讨论（40%）

| 细项 | 占比 |
|------|------|
| Reading assignments | 15% |
| Participation and discussions | 15% |
| Special leads（Reading/Synopsis leads） | 10% |

**阅读作业评分（6 分/次，共 7 次）**
- 1 分：Paper scouting（搜寻相关资源）
- 2 分：Reading notes（总结论文要点）
- 3 分：Discussion points（对开放问题的思考）

**讨论参与评分（4 分/次，共 7 次）**
- 2 分：分享观点的洞察力与质量
- 2 分：互动性（回应他人问题与建议）

**Special Leads（每学期 1-2 次）**
- Reading leads：准备与呈现 slides（4 分）+ 协助记录（1 分）
- Synopsis leads：记录（1 分）+ 整合讨论摘要（4 分）

### 课程项目（60%）

| 细项 | 占比 |
|------|------|
| Proposal report + presentation | 10% |
| Midterm report + presentation | 15% |
| Final report + presentation | 25% |
| Bi-weekly written updates | 10% |

---

## 5. 阅读作业流程

### 一周标准节奏

```
上周三  → 阅读作业发布
周一    → 阅读作业截止提交（含 reading notes + scouting + discussion points）
周三    → Reading leads 准备答疑 slides
周四    → Reading leads 呈现 slides；全班分组讨论；Synopsis leads 记录
下周一  → Synopsis leads 合并整理 synopsis
```

### 讨论角色说明

**Reading leads**（每组 1 人，每周共 2 人）
1. 准备 10-15 分钟 slides（答疑 + 补充 scouted 论文）
2. 协助 synopsis leads 记录

**Synopsis leads**（每组 1 人，每周共 2 人）
1. 讨论中记录
2. 周四到下周一：合并两组笔记，整理成摘要（含图表/表格）

### 其他讨论角色（Optional）

| 角色 | 任务 |
|------|------|
| Scientific Peer Reviewer | 完整 peer review（如 NeurIPS 格式） |
| Archaeologist | 溯源影响本文的旧论文 + 追踪引用本文的新论文 |
| Academic Researcher | 提出假想的 follow-up 研究 |
| Industry Practitioner | 设计基于论文方法的应用 pitch |
| Hacker | 用代码实现论文核心算法 demo |
| Private Investigator | 调查作者背景与动机 |
| Social Impact Assessor | 分析社会正负影响 |

---

## 6. 研究项目

### 基本要求

- 团队：1-3 人
- 最终报告：类研究论文格式
- 每两周与导师会面（周四课后，约 20 分钟）
- 每两周提交书面进度更新（Google Slides 优先，周二 9pm ET 截止）

### 项目时间线

| 节点 | 截止日期 | 内容 |
|------|---------|------|
| Project preferences | 2/11 9pm ET | 确定队友、初步选题 |
| Proposal report | 2/25 9pm ET | 研究思路 + 文献综述 + 初步结果 |
| Midterm report | 4/1 9pm ET | 阶段性研究结果 |
| Final report | 5/20 9pm ET | 完整结果、分析与讨论 |

### 里程碑节点

| 周次 | 任务 |
|------|------|
| Week 3 | Proposal presentations |
| Week 4 | Proposal report |
| Week 6 | Initial implementation |
| Week 9 | Midterm report + presentations |
| Week 11 | Updated results |
| Week 13 | Error analysis, ablations, visualizations |
| Week 14 | Project presentations |
| Week 16 | Final report |

---

## 7. 研究方向参考

### 新模态 AI
- 非深度学习有效的模态（表格、时序）
- 生理信号、IoT 感知、气候/环境感知
- 气味、触觉、音乐等非传统模态
- 参考数据集：Brain EEG、Speech、Facial Motion、Tactile

### AI 推理
- 细粒度/组合推理、神经符号推理
- 大模型中的涌现推理
- 参考：CodeVQA、VisProg、Cola、NLVR2

### 交互智能体
- Web 视觉理解、语言接地、环境规划
- 参考：WebArena、AgentBench、ToolFormer、SeeAct

### 具身与有形 AI
- 感知-推理-交互闭环，连接传感与执行
- 参考：VirtualHome、Habitat 3.0、RoboThor

### 社会智能 AI
- 社交推理、心智理论（Theory-of-Mind）
- 参考：Multimodal WereWolf、Ego4D、MMToM-QA

### Human-AI 交互
- 不确定性建模、人在环路、协作媒介
- 参考：MMHal-Bench、HACL

### AI 伦理与安全
- 偏见分类与溯源（文本/视觉/音频）
- 偏见缓解与对齐

---

## 8. 政策

- **讲座不录播**，期望现场出席；缺课超过 1 次请提前告知
- **Wildcard（延期券）**：
  - 阅读作业：每人 2 张，延期 24h，每周最多用 1 张
  - 项目报告：每队 2 张，延期 24h，可叠加使用
- **课程网站**：`https://mit-mi.github.io/how2ai/spring2025/`（含讨论摘要）
- **提交平台**：Canvas

---

## 9. 本周任务

- 本周**无阅读作业**
- **项目偏好表**（Due 2/11 9pm ET）：填写期望队友与项目方向
- 本周四：**AI 研究方法**专题讲座（读论文 → 产生想法 → 执行 → 写作）

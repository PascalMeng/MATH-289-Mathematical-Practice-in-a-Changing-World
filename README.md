# MATH-289-Mathematical-Practice-in-a-Changing-World
# MATH 289：课程动机与学习路线图分析

> **信息来源**：课程官网三个页面
> - 主页：https://web.stanford.edu/class/math289/
> - 日程：https://web.stanford.edu/class/math289/schedule/
> - 政策：https://web.stanford.edu/class/math289/policies/
>
> **配套文档**：基于本地全部 PDF/论文/Lean 代码的深度课程设计分析，含信任链方法论与批判性评估。
>
> 本文档侧重点不同：**站在学习者视角**，回答两个问题——这门课为什么存在（痛点）、应该按什么主线学（roadmap）。

---

## 课程基本信息

| 项目 | 内容 |
|------|------|
| 课程 | MATH 289: Mathematical Practice in a Changing World（变化世界中的数学实践） |
| 主题 | AI for Mathematical Research（面向数学研究的 AI） |
| 时间 | 周一、周三 10:30–11:50am，2026 秋季，3 学分 |
| 地点 | Sloan Hall 380W |
| 授课 | Otis Chodosh（主讲）；学生负责人 Shurui Liu、Fred Rajasekaran；客座 Henry Bosch |
| 对象 | **仅限现任数学 PhD 学生**（不开放本科/硕士），需教师许可，可重复修读 |
| 前置 | "No prior coding or AI experience is required"（**无需任何编程或 AI 经验**） |
| 考核 | 出勤（强制）+ 期末项目（中期提案 → 最终演示），无考试无作业 |
| 政策 | 鼓励协作；**明确鼓励把生成式 AI 当协作者**（但全部外包给 AI 不实际参与 = 违反荣誉准则） |

一句话定位：这不是一门 AI 课，也不是一门编程课，而是一门关于**数学研究实践本身正在被 AI 如何重塑**的实践课（seminar）。

---

# 第一部分：这门课要解决什么问题

官网关键句 "introduce them to the tools needed to navigate a **rapidly evolving research landscape**"（帮他们在急速演变的研究版图中导航所需的工具）已经给出诊断。拆解成六个痛点：

## 痛点 1：数学博士的技能断层——研究基础设施已经迁移，而数学家没有船票

现代数学研究的底层设施（计算、检索、协作、算力）早已不在纸笔上：

- **证据 A**：第 2 周整整两次课（9/28、9/30）全部用于编码基础——终端/shell/IDE/服务器、Python、pip/uv 虚拟环境、NumPy/PyTorch、Git/GitHub。教材指定 MIT《**The Missing Semester of Your CS Education**》——"你 CS 教育中缺失的那一学期"，**课程名字本身就是痛点声明**。
- **证据 B**：为 Windows 用户专门准备了 12 页 WSL 安装指南（ `wsl_guide.pdf`），细致到"如何开启虚拟化"。这暗示目标受众中相当一部分人连命令行都没打开过。
- **证据 C**：招生页明说"无需任何编程或 AI 经验"。

**深层含义**：不是"数学家应该学点编程"这种锦上添花，而是——不会终端就无法使用编码代理（coding agent），不会 Git 就无法参与现代协作，不会 SSH/Slurm 就够不着算力。**工具链断在手里，整个 AI 时代的研究能力都无从谈起**，所以它是 roadmap 的第一站。

## 痛点 2：研究范式剧变带来的定位焦虑——"我的研究方式还成立吗？"

第 1 周（9/23）的两篇指定读物是全课程的思想定调，搭配极有深意：

| 读物 | 年份 | 回答的问题 |
|------|------|-----------|
| Thurston《On proof and progress in mathematics》 | 1994 | 数学"进步"的本质是什么？（先想清楚我们是 谁/做什么） |
| Etingof《Use of AI in mathematical research》 | 2025–26 | AI 正在实际地如何进入数学研究？（再看清浪潮打到哪了） |

一个 1994、一个 2025，隔三十年对读——先建立"数学实践是什么"的自我认知，再面对"AI 正在改变它"的现实。这针对的是数学 PhD 普遍存在的**时代错位感**：训练完成之日，研究方式可能已与入学时截然不同。

> 本地文件：`materials/readings/Thurston_proof_progress.pdf`、`materials/readings/Etingof_AI_in_math.pdf`

## 痛点 3：只会当黑盒用户，不懂原理就会被工具"坑"而不自知

数学家是最不能接受"知其然不知其所以然"的群体，但 LLM 恰恰是一个黑盒。第 4 周两次课（10/12、10/14）专门打开黑盒讲 LLM 架构（tokenizer → embedding → attention+MLP → MoE → decoder/采样）：

- 为什么模型**数不出 "strawberry" 有几个字母**？（分词：模型看到 3 个片段，不是 9 个字母）
- 为什么**算术差**？（数字被切成 123|45|67 这样的块，数位不可见）
- 为什么贪心解码会**复读循环**、温度调高会语无伦次？（采样与温度）
- 为什么中文更贵、上下文"槽位"更少？（分词器的词表设计）

这些正是 LLM architecture I 讲义（本地 `materials/colab/llm_lecture.ipynb`，中文版 `llm_lecture_cn.py`）的核心演示。**懂原理才知道失败模式在哪，才不会把工具的缺陷当成自己的错误、或把模型的胡说当成定理。**

## 痛点 4：数学特有的两条 AI 赛道，数学家反而不熟悉

通用 CS 课程不会教这两个方向，但它们是"AI × 数学"的主战场：

**① Lean 形式化（第 5–6 周）**——不止教 Lean 语法，还讲到 **kernel（内核）**：
- 为什么机器检查过的证明可以信任？（信任的最后防线是什么）
- 读《Theorem Proving in Lean 4》《Type Checking in Lean 4》，看 Lean 的类型检查内核如何工作
- AI + Lean 是当前 AI-for-math 的核心赛道，形式化能力是数学家在新工作流中的关键职责（陈述 + 审查）

**② CoT 推理 + RL for Math（第 7 周）**——读 DeepSeekMath / DeepSeek-R1 / DeepSeekMath v2 三篇：
- "仅用答案对错做奖励，长推理链自发涌现"意味着什么
- AI 数学推理的真实水平与局限在哪，数学家如何校准期望

**深层含义**：数学家在这两条赛道上本有**比较优势**（数学训练 = 判断力），缺的只是技术接口。这是课程为数学 PhD 定制的部分，也是与其他 AI 入门课的分水岭。

## 痛点 5：实操成本与工程现实的盲区

第 8 周（11/9）Practical Aspects（Henry Bosch）+ Agents 课的沙箱/权限/安全：

- GPU 内存/FLOPs、Roofline 模型——判断任务是算力受限还是带宽受限
- **成本估算**：API 花费怎么算、租 GPU 怎么算、"做某件事大约要花多少钱"
- 安全：给 AI 代理开权限的边界在哪

**深层含义**：数学家习惯"纸笔 + 大脑 = 零边际成本"的研究模式，而 AI 辅助研究引入了**工程经济学约束**。不懂这些，轻则在 OOM 上浪费整天、API 账单爆表，重则把未发表的想法泄露给外部服务。

## 痛点 6：人机协作的"姿势"问题——用 AI 但不被 AI 取代思考

Policies 页的政策本身就是教学内容：

> "This is a course about using AI tools for mathematical research, so **we expect you to use generative AI — treat generative AI tools as collaborators**. However, **outsourcing everything to generative AI without actual engagement is a violation of the Honor Code**."

翻译：我们**期望**你用生成式 AI——把它当协作者；但把一切外包给 AI 而不实际参与，违反荣誉准则。这条政策定义了课程的立场：**既不技术恐慌，也不躺平依赖**——协作参与是唯一合法姿势。这本身就是要教（并要求实践）的核心能力。

---
# 第二部分：学习主线与 Roadmap

## 主线（一句话）

> **从"不会用"→"会用"→"懂原理"→"懂数学场景的原理"→"算得过账"→ 自己动手做一个项目。**

技术栈视角是一条自底向上的完整链路：

```
 工具层        原理层              数学场景层                实践层      输出
─────────   ─────────────────   ──────────────────────   ─────────   ─────────
终端/Python  → 深度学习 → LLM架构 → Lean 形式化 / Agents /   → GPU 成本 → 期末项目
Git/代理      神经网络/优化器      RL for Math               Roofline    (提案→演示)
                              (第 4~7 周)
```

三条内在逻辑：

1. **角色递进**：使用者 → 理解者 → 设计者 → 评判者 → 规划者
2. **信任递进**：AI 能做事 → 但不可全信 → 需要独立验证（Lean）→ 验证本身也要人审 → 审查需要懂 AI
3. **闭环收口**：所有理论最后落到"能自己跑起来一个 AI 辅助的数学研究小项目"

## 逐周 Roadmap（官网 Schedule）

| 周 | 日期 | 主讲 | 模块 | 内容 | 指定读物 | 课堂材料 |
|----|------|------|------|------|----------|----------|
| 1 | 9/23 | Otis | 课程总览 | 定调：数学进步与 AI | Thurston《On proof and progress》；Etingof《Use of AI in mathematical research》 | — |
| 2 | 9/28, 9/30 | Shurui | **编码基础** | 终端/IDE/服务器、Python、pip/uv、NumPy/PyTorch、Git/GitHub、编码代理、安全、HF Transformers、W&B | MIT《Missing Semester》 | 议程 PDF、WSL 指南、终端/Overleaf 指南 |
| 3 | 10/5, 10/7 | Otis / Fred | **深度学习** | 神经网络、优化器 | — | ML basics Colab、DL basics Colab |
| 4 | 10/12, 10/14 | Shurui | **LLM 架构** | Tokenizer、Embedding、Attention+MLP、MoE、Decoder/采样 | — | ⭐ LLM architecture I & II Colab |
| 5 | 10/19 | Otis | **Lean 基础** | Lean 速成 | — | Lean 幻灯片 + demo.lean |
| — | 10/21 | — | 停课 | — | — | — |
| 6 | 10/26 | Fred | **Lean 内核** | 定理证明器如何检查证明 | 《Theorem Proving in Lean 4》《Type Checking in Lean 4》 | 内核幻灯片 + kernel demo.lean |
|   | 10/28 | Shurui | **Agents** | 上下文工程、代理工程、编码代理（技能/记忆） | Anthropic《Effective context engineering for AI agents》 | Agents 幻灯片 |
| 7 | 11/2 | Fred | **CoT + RL for Math** | 推理链、RL 训练数学推理 | DeepSeekMath、DeepSeek-R1、DeepSeekMath v2 | RL 幻灯片 |
|   | 11/4 | Otis | 讨论 | — | — | — |
| 8 | 11/9 | Henry Bosch | **实用层面** | GPU（内存/FLOPs）、成本估算、Roofline | — | Practical 幻灯片 |
|   | 11/11 | — | TBD | — | — | — |
| 9–10 | 11/16, 11/18, 11/30, 12/2 | 全体 | **期末项目展示** | 中期提案 → 最终演示 | — | — |

> 注：Schedule 标注 tentative（会随学期更新）。模块顺序上 Lean（第 5 周）在 Agents/RL（第 6–7 周）之前——形式化是"验证层"，先建立信任基础，再讲推理前沿。

## 各模块知识主线（Syllabus 细目）

1. **编码基础**（第 2 周）：终端/shell/IDE/服务器 → Python、pip/uv 虚拟环境 → NumPy/PyTorch → Git/GitHub → 用编码代理写代码 → 安全 → Hugging Face Transformers → Weights & Biases（Modal）→ 沙箱/权限/配置
2. **深度学习**：神经网络 → 优化器
3. **LLM 架构**：Tokenizer → Embedding → Attention + MLP → MoE → Decoder/采样
4. **CoT 推理 + o1/R1 论文精神**：RL
5. **Agents**：提示/上下文工程 → 代理工程 → 编码代理（技能、代理记忆）
6. **形式化/Lean 基础**：Lean 速成 + 内核
7. **实用层面**：GPU（内存、FLOPs）→ 成本估算（API 花费、GPU 成本、任务级估算）→ Roofline 模型

---
# 第三部分：自学路线（结合本地已下载资料）

本地已有全部可离线获取的课程材料 + 中文翻译。按下表把官方 roadmap 落到本地文件上，即可离线自学：

| 官方周次 | 本地材料（中文版优先） | 状态 |
|----------|------------------------|------|
| 第 1 周 | https://github.com/PascalMeng/MATH-289-Mathematical-Practice-in-a-Changing-World/tree/main/one-week  | ✅ 已下载 |
| 第 2 周 | | ✅ 有中文翻译 |
| 第 3 周 | ML/DL basics 两个 Colab | ✅ 已下载  |
| 第 4 周 | | ✅ 已下载  |
| 第 5 周 | | ✅ 有中文翻译 |
| 第 6 周 |  | ✅ 有中文翻译 |
| 第 7 周 | | ✅ 齐全 |
| 第 8 周 || ✅ 有中文翻译 |
| 第 9–10 周 | （自拟期末项目） | — 自定 |

## 建议学习顺序

```
第 1 步  定位（半天）      读 Thurston + Etingof，想清楚"我为什么要学这套东西"
第 2 步  地基（1–2 周）    Missing Semester 中文版 → 终端/Git/Python 环境实操
                          （已熟终端/Git/PyTorch 则快速跳过）
第 3 步  原理（当前）      llm_lecture_cn.py 跑通啃透（Lecture 1）
                          → llm_lecture2.ipynb（Lecture 2：训练损失/设计选择）→ 建议同样做成中文 .py
第 4 步  数学赛道（2–3 周） 03_lean_intro → 04_lean_kernel（动手跑 Lean demo）
                          + 06_rl_math（DeepSeekMath/R1 三部曲，数学背景者的比较优势区）
第 5 步  工程补全（1 周）  05_agents + 07_practical（会用代理 + 会算成本）
第 6 步  闭环（自定）      给自己立一个"期末项目"：
                          例如用 Lean 形式化自己领域的一个小命题，或用编码代理
                          复现一个小计算实验——照课程考核方式收尾
```

## 学法三条（照搬课程哲学）

1. **把 AI 当协作者**：边学边用（就像本套中文文档的翻译过程本身）。但守住底线——外包 ≠ 学习，每个关键概念要自己过手。
2. **动手跑 Colab**：课程的实操材料就是那几个 notebook（先跑 Setup，再逐格玩 demo，改参数观察变化）。LLM 讲义的 83 个 cell 全是 1–5 行的小实验，改动成本极低。
3. **以项目收尾**：seminar 式学习没有作业和考试，唯一检验是"能不能做出一个东西"。自学同样适用——不设项目，学完即忘。

---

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
- **证据 B**：为 Windows 用户专门准备了 12 页 WSL 安装指南（本地 `materials/pdfs/wsl_guide.pdf`），细致到"如何开启虚拟化"。这暗示目标受众中相当一部分人连命令行都没打开过。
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

> 六个痛点的完整技术论证（信任链、misformalization 案例群、Agent 四层架构等）见 `analysis_course_design_zh.md`。

---

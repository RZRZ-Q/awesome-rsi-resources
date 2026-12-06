# 实践指南

[English](practice-guide.md) | **简体中文**

[返回资源目录](../README_zh.md) · [学习指南](learning-guide_zh.md) · [核验档案](verification_zh.md)

这里集中记录具体示例的学习目标、源码入口和运行条件。先按主题选择项目；综述章节与项目的对应关系见[学习指南](learning-guide_zh.md#survey-project-map)。条目的[三类标签](../README_zh.md#resource-scope)描述所推荐入口的范围，主题分组不表示 RSI 能力等级。

以下说明来自 **2026-10-22–2026-12-07** 对上游文档与部分源码的核验。逐项核验范围及本地实跑记录见[核验档案](verification_zh.md#verification)。API 示例需要相应模型权限与调用预算，训练配置沿用作者公开设置。

## 目录

- [入门教材、Notebook 与 Agent 构件](#foundations)
- [提示词优化](#prompt-optimization)
- [程序搜索](#program-search)
- [Agent 与改进器代码](#agent-code)
- [Harness 优化](#harness-optimization)
- [模型训练](#model-training)
- [记忆与技能](#memory-skills)
- [协同演化](#coevolution-projects)
- [对抗式自博弈](#adversarial-self-play)
- [评测](#evaluation)

<a id="foundations"></a>

## 入门教材、Notebook 与 Agent 构件

<a id="rsi-book"></a>

### [The RSI Book · bhavsarpratik/rsi](https://github.com/bhavsarpratik/rsi)

**相关自改进机制。** 通过同一个仓储库存问答任务逐步讲解工具调用、确定性评估、prompt 改进、跨任务记忆和成本记录，适合第一个 Python 实验。

**推荐入口。** [第 2 章：Build Your First Agent Improvement Loop](https://thersibook.com/chapters/ch02.html) + [配套 Notebook](https://github.com/bhavsarpratik/rsi/blob/master/notebooks/chapter2_build_your_first_loop.ipynb)。

**语言与运行条件。** 英文；Python 3.10+、LiteLLM、Notebook 环境与模型接口。示例主要更新 prompt 和记忆，模型权重不变。经验列表仅保留在当前 kernel 中，未写入磁盘供跨会话使用。

<a id="rsi-learn"></a>

### [Roloria/rsi-learn](https://github.com/Roloria/rsi-learn)

**相关自改进机制 · 模拟演示。** 中文知识库、五阶段学习路线、架构图与进化搜索实验场，适合直观理解“生成—评估—选择—整合”。

**推荐入口。** [页面导航与启动说明](https://github.com/Roloria/rsi-learn#页面导航)，先看[学习路线内容](https://github.com/Roloria/rsi-learn/blob/main/src/data/path.ts)，启动后进入 `/#/path` 和 `/#/lab`。

**语言与运行条件。** 中文；交互站需 Node.js / Vite。实验场是**规则驱动的前端模拟**，不调用真实 LLM。

<a id="real-lab-rsi-tutorial"></a>

### [RSI 交互教程 · REAL Lab](https://github.com/REAL-Lab-NU/rsi-interactive-tutorial)

**交互入门。** 在社区开放日排班案例里，跟踪 Solver 给出的方案、验证器发现的冲突和 Improver 做出的修订。通用教程通过浏览器执行预设的推演逻辑。

1. 打开 [基础 Agent](https://real-lab-nu.github.io/rsi-interactive-tutorial/general/#base-agent)，再看 [SI](https://real-lab-nu.github.io/rsi-interactive-tutorial/general/#si)。改变排班优先级或场地可用性，观察原方案哪里失败，以及 Solver 的哪项变化能沿用。
2. 打开 [RSI](https://real-lab-nu.github.io/rsi-interactive-tutorial/general/#rsi)。比较固定预留时间和查共享资源实际准备时间两种做法，看对照结果怎样形成 Improver 可在后续任务中复用的规则。
3. 用[论文图谱](https://real-lab-nu.github.io/rsi-interactive-tutorial/general/#atlas)比较十篇论文中 Solver 和 Improver 的角色。各卡片均指向一手证据。

**门槛与证据。** 中文和英文。在线教程只需浏览器。[固定版本](https://github.com/REAL-Lab-NU/rsi-interactive-tutorial/tree/134733b92427650c36b68cad9ae392d252db3212)的七项上游 Node 检查通过，覆盖排班对照与论文图谱等内容。

<a id="walkinglabs"></a>

### [WalkingLabs：Self-Improving Agent Notebook](https://github.com/walkinglabs/self-improving-agent-notebook)

**相关自改进机制 · 前置课程。** 17 本双语 Notebook 串联 Agent 循环、验证、RL、代码搜索、记忆与评估。参考 CS329A 大纲重建的社区材料，并非 Stanford 官方课程 Notebook。

**推荐入口。** 基础学习从 [L01](https://github.com/walkinglabs/self-improving-agent-notebook/blob/main/notebooks/part1-foundation/01-course-overview.ipynb)开始；本目录重点推荐 [L07 Open-Ended Evolution](https://github.com/walkinglabs/self-improving-agent-notebook/blob/main/notebooks/part2-training/07-open-ended-evolution.ipynb)，跟踪代码生成 → 评分 → 归档 → 下一次提议；[英文 Notebook](https://github.com/walkinglabs/self-improving-agent-notebook/tree/main/notebooks-en)采用同样的目录结构。

**语言与运行条件。** 中文／英文；Python 3.10+、仓库依赖、Jupyter / ipykernel（需另装）与 OpenAI 兼容模型 API，通过 `AGENT_LLM_*` 配置。L07 无需 GPU 训练；设计器固定，算术差错率来自教学环境设定，archive 保留在内核中。上游许可仍标为待确定。

<a id="rsi-labs"></a>

### [RSI Labs · weilinear/rsi_labs](https://github.com/weilinear/rsi_labs)

**递归改进方法 · 教学原型。** 餐费示例依次区分临时修正答案、复用工具，以及修改选择后续改进的策略。第 4 节由 Gemini 改写改进器自己的指令，开发集得分提高后才采纳，并用于新案例。

**推荐入口。** 先读[作者讲解](https://blog.weili.me/posts/recursive-self-improvement-part-1-a-simple-toy-example)，再顺序运行 [gemini_self_improvement.ipynb](https://github.com/weilinear/rsi_labs/blob/main/gemini_self_improvement.ipynb)，重点看**第 4 节：Improve how the agent chooses improvements**；也可[在 Colab 打开](https://colab.research.google.com/github/weilinear/rsi_labs/blob/main/gemini_self_improvement.ipynb)。

**语言与运行条件。** 英文；Colab／本地 Jupyter、`google-genai==2.28.0` 与 `GOOGLE_API_KEY`；无需训练 GPU。默认 `gemini-3.8-flash`，可通过 `GEMINI_MODEL` 修改；未实测端点兼容性。状态仅在当前会话保留。元实验在 **3 个开发 + 3 个留出案例**上衡量修复选择准确率，初始策略被刻意设得较弱；未执行所选修复，也未验证多代端到端收益。该仓库后续 Notebook 保持改进器固定。

<a id="hello-agents"></a>

### [Datawhale Hello-Agents：Reflection 与自进化](https://github.com/datawhalechina/hello-agents)

**相关自改进机制 · 前置示例。** 以中文讲解和代码串起生成、评审、修改方案的过程。素数函数示例便于逐步追踪反思循环，扩展章节再梳理四类 Agent 自进化闭环。

**推荐入口。** 先对照阅读[第四章 §4.4 Reflection](https://github.com/datawhalechina/hello-agents/blob/main/docs/chapter4/第四章%20智能体经典范式构建.md#44-reflection)与 [Reflection.py](https://github.com/datawhalechina/hello-agents/blob/main/code/chapter4/Reflection.py)，再读 [Extra10：Agent 自进化](https://github.com/datawhalechina/hello-agents/blob/main/Extra-Chapter/Extra10-Agent自进化.md)。

**语言与运行条件。** 中文；Python 3.10+、`openai`、`python-dotenv` 及 OpenAI 兼容模型接口。示例依赖模型反馈改进任务输出，不执行生成的代码，也不训练模型权重。

<a id="learn-deepseek-harness"></a>

### [Prism-Shadow/learn-deepseek-harness](https://github.com/Prism-Shadow/learn-deepseek-harness)

**相关自改进机制 · 前置构件。** 分课实现 Agent 循环、插件、持久 Session Log、缓存、压缩、记忆、子 Agent 和运行时自修改；每课是独立小包，适合边读边改。

**推荐入口。** [L1：最裸的循环](https://github.com/Prism-Shadow/learn-deepseek-harness/tree/main/basics/L01_agent_loop) → 按[网页版课程](https://prism-shadow.github.io/learn-deepseek-harness/)顺序学习 → [L10：自我修改](https://github.com/Prism-Shadow/learn-deepseek-harness/tree/main/advanced/L10_self_modification)。

**语言与运行条件。** 中英；Node.js、TypeScript 基础和 DeepSeek API。L10 展示运行时生成并注册临时工具，尚未包含自动评估、晋升与持久化的完整演化循环。

<a id="hello-generic-agent"></a>

### [Datawhale Hello Generic Agent](https://github.com/datawhalechina/hello-generic-agent)

**相关自改进机制。** 讲解如何将经验沉淀为可复用 SOP 和脚本，并用四层记忆组织与检索。适合学习任务经验如何变成后续会话可发现、可复用的知识。

**推荐入口。** [第 4 章：记忆与 Skill 系统](https://datawhalechina.github.io/hello-generic-agent/part1/chapter4/) → [第 12 章：自我进化](https://datawhalechina.github.io/hello-generic-agent/part2/chapter12/)；安装时参照实现仓库的[当前中文安装指南](https://github.com/lsdefine/GenericAgent/blob/main/docs/installation_zh.md)。

**语言与运行条件。** 中文；教程仍为 **Beta**。推荐 Python 3.11/3.12、模型 API，以及所选界面／工具的依赖。更新对象是记忆和技能，可能需要用户引导；验证规则属于提示词约束，并非完整自动晋升机制。

<a id="sage"></a>

### [Sage · Agent 包优化](https://github.com/ZHangZHengEric/Sage)

**相关自改进机制 · 流程教程。** 通过独立的 target、tuner 和 evaluator 调用比较不同版本的指令与技能。被接受的包成为后续父版本；模型权重、tuner 实现与选择逻辑保持固定。选优返回候选包，应用到正在使用的 Agent 是另一个动作。

**推荐入口。** 对照阅读[首次运行指南](https://github.com/ZHangZHengEric/Sage/blob/be0499cdc1a5902ea14f085573608852253bc35f/docs/en/applications/FIRST_RSI_RUN.md)与[当前示例源码](https://github.com/ZHangZHengEric/Sage/blob/be0499cdc1a5902ea14f085573608852253bc35f/examples/v2/package_optimizer.py)。在该固定版本的 checkout 中执行：

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -m examples.v2.package_optimizer
```

找到被拒绝的第二轮和选中包的 hash。三个角色都使用预设响应：分数固定为 0.4 → 0.6 → 0.5 → 0.8，target 返回指令标签，并不实际求解单位换算。脚本打印 JSON，使用临时 Session 存储并在正常退出时删除；不调用模型，也未启用工具。

**版本差异。** 指南的旧输出使用 `final_passed`，当前源码输出 `goal_verified`。此固定验证集模式没有独立终考；应阅读 [`_select_adaptive` 与保留父版本的更新](https://github.com/ZHangZHengEric/Sage/blob/be0499cdc1a5902ea14f085573608852253bc35f/sagents/v2/optimization/optimizer.py)，不要把旧输出当作当前选优规则。

**条件与下一步。** Python **3.12+**、Git 和依赖安装；此示例无需 API key、Flutter 或训练 GPU。继续阅读[优化器 API](https://github.com/ZHangZHengEric/Sage/blob/be0499cdc1a5902ea14f085573608852253bc35f/sagents/v2/optimization/README.md)。[真实模型领域实验](https://github.com/ZHangZHengEric/Sage/blob/be0499cdc1a5902ea14f085573608852253bc35f/examples/v2/README.md)需 Responses 兼容模型目录、凭据、明确 domain 和全新输出目录，会产生 API 费用，并采用另一套旧版选优／最终评测协议。

<a id="prompt-optimization"></a>

## 提示词优化

<a id="gepa"></a>

### [GEPA / DSPy 官方教程](https://github.com/gepa-ai/gepa)

**相关自改进机制。** 用完整数学示例串起基线评估、文本反馈、候选选择和优化后评估，适合学习模型权重固定时提示词如何逐步改进。

**推荐入口。** 从 [GEPA for AIME Notebook](https://github.com/stanfordnlp/dspy/blob/main/docs/docs/tutorials/gepa_aime/index.ipynb) 开始，再读 [GEPA optimization](https://dspy.ai/current/getting-started/gepa-optimization/)，理解数据划分和优化后程序的保存。

**语言与运行条件。** 英文；Python 3.10–3.14、DSPy / GEPA、datasets；示例需要 OpenAI API key，MLflow 跟踪可选。

<a id="textgrad"></a>

### [TextGrad 官方 Notebook](https://github.com/zou-group/textgrad)

**相关自改进机制。** 通过类似 PyTorch 的接口讲解文本梯度，再在物体计数问题上优化共享提示词、使用验证集评估，并在验证性能下降时回退更新，适合理解反馈驱动的文本优化。

**推荐入口。** [Primitives](https://github.com/zou-group/textgrad/blob/main/examples/notebooks/Tutorial-Primitives.ipynb) → [Prompt Optimization](https://github.com/zou-group/textgrad/blob/main/examples/notebooks/Tutorial-Prompt-Optimization.ipynb)。

**语言与运行条件。** 英文；Python 3.9+、Jupyter / Colab、OpenAI API key。Notebook 沿用较早的模型 ID，运行前需核对兼容模型的可用性；更新提示词文本而非模型权重。

<a id="program-search"></a>

## 程序搜索

<a id="shinkaevolve"></a>

### [ShinkaEvolve · SakanaAI](https://github.com/SakanaAI/ShinkaEvolve)

**相关自改进机制。** 用引导式 Notebook 串起 LLM 代码变异、程序种群、评估器和持久化搜索记录；圆堆积任务适合学习程序进化，并比较不同父代选择策略。

**推荐入口。** [Getting Started](https://sakanaai.github.io/ShinkaEvolve/getting_started/) → [交互教程 Notebook](https://github.com/SakanaAI/ShinkaEvolve/blob/main/examples/shinka_tutorial.ipynb) → 阅读[圆堆积评估器](https://github.com/SakanaAI/ShinkaEvolve/blob/main/examples/circle_packing/evaluate.py)。

**语言与运行条件。** 英文；Python 3.10+（建议 3.11）、本地 Python 或 Colab，以及模型 API 凭据。入门示例进化的是任务程序；评估器在本地运行，不要求训练用 GPU。

<a id="openevolve"></a>

### [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve)

**相关自改进机制。** 受 AlphaEvolve 启发的开源程序搜索框架。函数最小化小示例展示初始搜索算法、评估反馈、配置与检查点如何组成闭环。

**推荐入口。** 阅读 [Installation & Setup](https://github.com/algorithmicsuperintelligence/openevolve#installation--setup)，取得仓库示例后跟随 [Function Minimization](https://github.com/algorithmicsuperintelligence/openevolve/tree/main/examples/function_minimization)，结合阅读 `initial_program.py`、`evaluator.py` 和 `config.yaml`。

**语言与运行条件。** 英文；Python 3.10+、NumPy 和模型端点。示例默认经 OpenAI 兼容 API 使用 Gemini；Docker 可选。该 API 示例无需训练 GPU。优化的是任务代码，不更新模型权重。

<a id="infrarsi"></a>

### [InfraRSI](https://github.com/TokenRhythm/InfraRSI) · [论文](https://arxiv.org/abs/2611.11558)

**相关自改进机制 · 保留优化经验。** 经过核验的训练系统试验转成经验，供后续搜索初始化配置及性能／显存先验；单轮运行内，测量结果修正先验并指导配置／代码提案。任务约束、搜索实现和验证器保持固定，保留的经验用于改善下一轮优化决策。

**推荐入口。** 阅读[§§2.1、3 → §§4–5](https://arxiv.org/html/2611.11558v1)，再跟踪[经验回写](https://github.com/TokenRhythm/InfraRSI/blob/512f8ea784054f4ca3331d03cc6589267a4cbdf5/infrarsi/experience/runs.py) → [下一轮搜索初始化](https://github.com/TokenRhythm/InfraRSI/blob/512f8ea784054f4ca3331d03cc6589267a4cbdf5/infrarsi/search/bcomp.py#L570)。从固定版本仓库根目录的 [CPU toy](https://github.com/TokenRhythm/InfraRSI/blob/512f8ea784054f4ca3331d03cc6589267a4cbdf5/examples/toy_cpu/train.py) 开始：

```bash
python -m pip install -e .
infrarsi doctor examples/toy_cpu
infrarsi run examples/toy_cpu --strategy random --llm none --screens 2
infrarsi report examples/toy_cpu
```

该示例模拟耗时、显存和损失，讲解任务约束、候选拒绝与报告；不训练模型，也未启用 LLM 引导的 B-Comp。随后按[真实任务流程](https://github.com/TokenRhythm/InfraRSI/blob/512f8ea784054f4ca3331d03cc6589267a4cbdf5/README.md#-getting-started)学习 `init` → `doctor` → `run --strategy bcomp --llm codex-cli` → `report` → 用 `apply` 预览。固定工作负载和预算，对比 `--experience off` 与保留经验的结果。

**运行要求。** 中英文 README；Python ≥3.10。toy 无需 GPU 或模型凭据。真实优化需要已能正常运行的训练任务、对应框架／GPU，以及已登录的 coding CLI 或模型 API。搜索预算不包含 baseline 检查、诊断及最终复验。[Claude Code／Codex Skill](https://github.com/TokenRhythm/InfraRSI/blob/512f8ea784054f4ca3331d03cc6589267a4cbdf5/agent_skill/README.md) 是可选交互入口，于 11 月 12 日新增；论文初版为 UTC 11 月 8 日。报告中的 8–16 张 H100／H200 是实验配置，不是最低要求。

<a id="rsinfer"></a>

### [RSInfer](https://github.com/open-agent-infra/RSInfer) · [论文](https://arxiv.org/abs/2612.05815)

**相关自改进机制 · 迭代式程序优化基础设施。** 外部 coding agent 修改调度器、kernel 等推理引擎单元。源码／配置版本及其身份标识成为后续修改的基线，常驻权重与运行时状态用来降低更新成本；这些常驻状态不是学到的 Agent 记忆。报告中的优化过程保持框架核心固定，已发布系统不演化外部提案器。适合学习如何区分候选代码、实时状态、事务结果与独立测得的性能。

**推荐入口。** 读[§2.1 → §§3–4](https://arxiv.org/html/2612.05815v1#S2.SS1)，再从[热更新教程](https://github.com/open-agent-infra/RSInfer/blob/2cb4788363fc743792a8a34550f5c1d2ca670175/doc/quickstart.md#33-reload-scheduler-code-and-check-its-logs)追踪一次调度器修改，进入[变更协调器](https://github.com/open-agent-infra/RSInfer/blob/2cb4788363fc743792a8a34550f5c1d2ca670175/engine/core/change/coordinator.py#L332)和[版本／事件记录](https://github.com/open-agent-infra/RSInfer/blob/2cb4788363fc743792a8a34550f5c1d2ca670175/engine/core/change/eventlog.py)。`apply` 成功表示变更事务完成，不代表吞吐提升；候选晋级仍需单独冷启动评测。修改[框架核心](https://github.com/open-agent-infra/RSInfer/blob/2cb4788363fc743792a8a34550f5c1d2ca670175/engine/framework.toml)需要重启引擎。

**条件与发布范围。** 中英文 README 与部署指南。[无需模型的协议检查入口](https://github.com/open-agent-infra/RSInfer/blob/2cb4788363fc743792a8a34550f5c1d2ca670175/tests/framework/formal/README.md)需要 Python ≥3.12、`uv`、Java ≥11 与开发依赖：先执行 `uv sync --python 3.12`，再执行 `uv run python tests/framework/formal/run.py --bootstrap --replay`；首次 bootstrap 会下载固定版本的 TLC jar。检查内容是有界 TLA+ 模型与 Python 轨迹回放，不是 GPU 正确性或速度测量。发布内容包含引擎和针对工作负载的优化分支；`master` 是通用基线。完整服务还需要模型权重、兼容的 CUDA／kernel 依赖及相应 GPU；公开示例使用一张或四张 SM100，不是已核验的最低配置。独立评测／谱系管理 daemon 仍在[路线图](https://github.com/open-agent-infra/RSInfer/blob/2cb4788363fc743792a8a34550f5c1d2ca670175/README.md#roadmap--documentation)中。**2026-12-07** 核验源码；本目录未安装、执行协议测试、启动服务或调用模型。

<a id="agent-code"></a>

## Agent 与改进器代码

建议按 [RSI Labs](#rsi-labs) → [STOP](#stop) → [SICA](#sica) → [DGM](#dgm) 阅读，再用 [HyperAgents](#hyperagents) 比较元 Agent 的继承。STOP 与 SICA 的源码链接固定到 2026-10-23 核验的提交；阅读无需模型凭证。

<a id="dgm"></a>

### [Darwin Gödel Machine（DGM）](https://github.com/jennyzzt/dgm)

**递归改进方法 · 研究实现。** 原论文研究实现：Agent 修改自身代码，在编程任务上评估后代，并保留归档；继承的 Agent 实现参与后续自修改。适合准备沿源码理解完整研究循环的读者。

**推荐入口。** 阅读 [Setup / Running the DGM](https://github.com/jennyzzt/dgm#setup)，再追踪 [DGM_outer.py](https://github.com/jennyzzt/dgm/blob/main/DGM_outer.py) → [self_improve_step.py](https://github.com/jennyzzt/dgm/blob/main/self_improve_step.py)。

**语言与运行条件。** 英文；Python、Docker、模型 API，以及 SWE-bench / Polyglot 环境和数据。这是需要较多环境与评估工作的研究复现入口，适合进阶学习。

<a id="stop"></a>

### [STOP · Self-Taught Optimizer](https://github.com/microsoft/stop) · [论文](https://arxiv.org/abs/2310.02304)

**递归改进方法 · 研究实现。** Python 改进器编辑自身实现，选中的代码成为后续自改进的执行者。学习区分改进任务解答与改进生成解答的函数；语言模型、评分函数和外层循环保持固定。

**推荐入口。** [种子改进器](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/tasks/meta_optimization/secret_seed_algorithm.py#L3) → 元效用 → 候选选择 → 动态加载；按 [STOP 路线](#stop-source-route)阅读。

<a id="stop-source-route"></a>

#### STOP：修改后的函数如何成为下一轮改进器

1. **识别改进器接口。** 读 [`improve_algorithm`](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/tasks/meta_optimization/secret_seed_algorithm.py#L3-L23)：输入程序、效用函数和语言模型，生成并评分候选。种子实现从生成的候选中选择，不会自动把未修改的输入加入比较。
2. **向下一层追踪评测。** 先读公开的[元效用接口](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/tasks/meta_optimization/utility.py#L5)，再读 [`get_improver` 与实际元效用](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/tasks/meta_optimization/secret_utility.py#L28-L112)。候选被加载成改进器，通过修改下游任务程序接受评测。默认是对**同一个带噪奇偶校验任务／种子重复五次**，并非五个不同任务；选择使用验证效用。
3. **定位递归交接。** 在 [`run_improver.py`](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/run_improver.py#L122-L179) 中，当前改进器编辑 `algorithm_to_improve`，而目标本身就是改进器代码。接受后，代码写入 `results/<run_id>/improved_algorithm_<iteration>.py`，并替换待改目标。默认 `iterative=True` 时，它还替换 `improver_str`；[`temp_override`](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/helpers.py#L154-L192) 加载新的 `improve_algorithm`，用于下一次编辑。若设为 `iterative=False`，目标继续变化，执行者仍是种子实现。
4. **核对接受意味着什么。** 外层门槛排除异常或零效用，**不要求分数超过父代**。默认六轮会保存并加载最后一个候选，但不会再用它执行第七次自编辑。通过这条路线辨认可执行实现的继承，不把它等同于每轮性能必然提高或整个系统都能递归改变。

#### 运行入口与条件

英文；Python、模型 API 与隔离执行环境，不进行本地权重训练。旧 SDK／模型配置和缺失的依赖清单需要适配。

 从 [`config.py`](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/config.py#L1) 与 [`language_model.py`](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/language_model.py#L10) 开始；根目录入口为 `python run_improver.py`，按源码要求在 `api_key.py` 提供 `openai_key` 字典。源码使用旧 `openai.ChatCompletion.create` 接口，默认模型为 `gpt-4-0314`，运行前需适配 SDK 与可访问模型。仓库没有依赖清单，导入至少涉及 `openai`、`pebble`、`multiprocess`、`numpy`、`jsonlines`、`tqdm`。嵌套候选评测会放大 API 工作量，语言模型的调用上限不是整个实验的总预算。生成的 Python 会被执行；现有[可靠性保护](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/helpers.py#L80)不构成安全沙箱，应使用隔离环境。

<a id="sica"></a>

### [SICA · Self-Improving Coding Agent](https://github.com/MaximeRobeyns/self_improving_coding_agent) · [论文](https://arxiv.org/abs/2504.15228)

**递归改进方法 · 研究实现。** 选中的归档 Agent 用自身代码与工具修改后继，学习 benchmark 反馈与归档选择如何决定后续改进器。待改父代与执行改进的 Agent 可以不同；外部评测／选择框架保持固定，不训练模型权重。

**推荐入口。** [Runner 主循环](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py#L1022-L1049) → 父代／改进器选择 → 归档模块执行 → 改进工具 → 下一轮评测；按 [SICA 路线](#sica-source-route)阅读。

<a id="sica-source-route"></a>

#### SICA：选中的后代如何成为后续编辑者

1. **画出外层循环。** 从 [`runner.main`](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py#L1022-L1049) 开始：评测 `agent_i` → 记录分数与轨迹 → 生成 `agent_{i+1}` → 下一轮评测后继。生成后继不等于它已成为最佳 Agent。
2. **区分父代与改进器。** [`select_base_agent`](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py#L87-L145) 选择分数达到最佳代下置信界门槛的较近期父代，将[该代代码复制到后继工作目录](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py#L769-L785)；另由 [`get_best_agent_iteration`](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/base_agent/src/utils/archive_analysis.py#L291-L308) 选择 benchmark 平均分最高者执行改进。两次选择可以指向不同版本。
3. **追踪继承的实现进入执行。** [Docker 挂载与命令](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py#L823-L869) 将归档设为只读、后继工作目录设为可写，然后运行 `python -m archive.agent_{best_iter}.agent_code improve`。沿[相对 `Agent` 导入](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/base_agent/__main__.py#L17)和[相对实现导入](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/base_agent/agent.py#L17-L26)往下读，确认实际执行改进任务的是被选中版本的代码。
4. **阅读改进流程。** 按 [`improve_agent`](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/base_agent/__main__.py#L113-L214) → [`MetaImprovementReasoningStructure`](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/base_agent/src/tools/reasoning_structures/meta_improvement.py#L18-L85) → [工具注册](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/base_agent/src/agents/implementations/main_orchestrator.py#L77-L95) 阅读，观察归档反馈怎样进入提案、编码、要求执行的测试和变更日志。这些工具与指令本身属于可继承的 Agent 代码。
5. **用 benchmark 证据闭合循环。** 读[候选执行](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py#L469-L475)和[分数保存](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py#L531-L552)。后代经过评测并被选中后，其实现才可能成为后续改进器。编辑进程成功本身不代表任务性能提升；晋升由外部 runner 与评分／选择规则控制。

#### 运行入口与条件

英文；Python、Docker／buildx、benchmark 下载及实际模型配置对应的 API。需准备 Docker 环境并反复执行 benchmark 的进阶工程路线；API 路线未要求本地训练 GPU。

 参照固定版本的 [Quickstart](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/README.md#quickstart) 与 [Makefile](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/Makefile)。在仓库根目录的 Python 环境中执行 `pip install -r base_agent/requirements.txt`、`pip install swebench`。配置 [Agent 模型](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/base_agent/src/config.py#L12-L19)与 runner 的[总结模型调用](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py#L326-L338)：默认涉及 Sonnet 3.7、o3-mini 和 Gemini 2.0 Flash，任意一个供应商的 key 并不足够。将两处配置对齐到可访问模型，并在宿主 shell 导出对应供应商的环境变量，**之后**再用 `make image` 构建 Docker 镜像（Apple Silicon 使用 `make image-mac`）。上游构建会把 API 凭证写入镜像环境；更换凭证后需重新构建，并保留为私有镜像。

启动前先读 `python runner.py --help`；完成配置后可用 `python runner.py --workers 1 --iterations 2` 限定并发和轮次。[参数解析器](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py#L48-L65) 用 `--experiment-id`／`-id` 指定已有实验，README 示例中的 `--id` 不适用。默认 [benchmark 注册表](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/base_agent/src/benchmarks/__init__.py#L31-L53) 启用 GSM8K；[任务队列](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py#L648-L699) 仍为**每个 benchmark 选择 18 题**，不会随 worker 数减少。两轮会评测 agent 0、1，最后生成的 agent 2 留待后续评测。worker／轮次限制不等于总费用上限，元改进流程没有配置整个运行的 API 总预算；应按需要数据、Docker 资源和付费模型调用的研究运行准备。

<a id="hyperagents"></a>

### [HyperAgents · Meta 与合作团队](https://github.com/facebookresearch/HyperAgents) · [论文](https://arxiv.org/abs/2603.19461)

**递归改进方法 · 可修改的元 Agent。** 任务 Agent 与负责修改它的元 Agent 都可编辑；先应用所选父代的补丁，再由继承的元 Agent 生成下一候选。学习改进流程自身的修改怎样跨代传递，外部领域评测保持固定。

**推荐入口。** 读[论文框架与 DGM-H 实现](https://arxiv.org/html/2603.19461v1) → [Setup](https://github.com/facebookresearch/HyperAgents/blob/59a68f672dfb92c74aeb7e61535d776fb36e172d/README.md#setup) → [`generate_loop.py`](https://github.com/facebookresearch/HyperAgents/blob/59a68f672dfb92c74aeb7e61535d776fb36e172d/generate_loop.py) → [`run_meta_agent.py`](https://github.com/facebookresearch/HyperAgents/blob/59a68f672dfb92c74aeb7e61535d776fb36e172d/run_meta_agent.py) → [`meta_agent.py`](https://github.com/facebookresearch/HyperAgents/blob/59a68f672dfb92c74aeb7e61535d776fb36e172d/meta_agent.py)。追踪继承的补丁进入执行，再看新候选的评分。

**语言与运行条件。** 英文；Python **3.12**、Docker、构建依赖、模型 API 与领域数据。`bash ./setup_initial.sh` 准备默认论文评审路线；之后可用 `python generate_loop.py --domains paper_review --max_generation 1 --eval_workers 1` 限定代数／并发，仍需完成相应评测。上游 Docker 构建辅助脚本含内网代理设置，需按环境调整。公开研究代码采用 **CC BY-NC-SA 4.0**。

<a id="dream-rsi"></a>

### [Dream-RSI · Google Research](https://github.com/google-research/dream-rsi) · [论文](https://arxiv.org/abs/2609.14858)

**递归改进方法 · 探索策略代码。** 在线探索形成发现树，离线回放比较改写后的搜索预算分配策略。选中的策略保存为 `policy/method.py`，用于下一轮在线探索。学习搜索策略的变化如何影响后续改进尝试；编码 Agent、任务与评估器固定，选优也可能保留原策略。

**推荐入口。** 读 [Quick start](https://github.com/google-research/dream-rsi/blob/8ec35bd2538220517ce1bfca4282db21b8c518db/README.md#quick-start)，再沿 [`orchestrate.py`](https://github.com/google-research/dream-rsi/blob/8ec35bd2538220517ce1bfca4282db21b8c518db/dream_rsi/orchestrate.py#L439-L479) 跟踪 explore → learn → promote。完成配置后，先检查圆堆积任务配置，再尝试上游的短运行：

```bash
DRY_RUN=1 bash scripts/run_dream_rsi.sh circle_packing_26
WORKSPACE=workspace/smoke ROUNDS=2 BRANCHES=3 REFINE=1 MAX_WORKERS=3 \
  bash scripts/run_dream_rsi.sh circle_packing_26
```

**语言与运行条件。** 英文；Python ≥3.10、以 editable 模式安装任务依赖、Gemini CLI/API 访问，以及下载的 Math/Lasso 任务文件。Dry run 仍检查任务文件、依赖、Agent 与 API key；第二条命令会真实调用模型。Lasso 另需 `g++`／Eigen，KernelBench 另需 GPU 评估服务。已发布工程不包含论文中的 Harness 优化实验与 Current History Only 消融。

<a id="verse"></a>

### [VERSE · Verified Self-Evolving Optimizer](https://github.com/wzekai/VERSE) · [论文](https://arxiv.org/abs/2610.02616)

**递归改进方法 · 优化器 Harness 继承。** VERSE 根据执行反馈，同时改进执行器 Harness 和优化器自身的提示、技能、工具、hooks 与笔记。追踪更新后的优化器如何参与下一轮；模型权重、评测划分和选择规则保持固定。

**推荐入口。** 读[论文 §§2.1–2.3 → §3.1](https://arxiv.org/html/2610.02616v1) → [`verse_mh.yaml`](https://github.com/wzekai/VERSE/blob/d8ff0adab0cf82e13d7878f84ff84f823cb2f6c9/verse/configs/self_teacher/verse_mh.yaml) → [`driver.py`](https://github.com/wzekai/VERSE/blob/d8ff0adab0cf82e13d7878f84ff84f823cb2f6c9/verse/evolution/driver.py) → [`meta_teacher.py`](https://github.com/wzekai/VERSE/blob/d8ff0adab0cf82e13d7878f84ff84f823cb2f6c9/verse/evolution/meta_teacher.py)。重点跟踪 `end_round()`：meta-episode 用当前工具修改持久化的 `teacher_ws/`，通过结构检查的编辑被提交，下一轮 `begin_round()` 重新加载优化器的工具与指令。可执行 hooks 的健康检查与改进质量评测是两个不同环节。

低门槛第一步是在克隆的仓库中运行 `python results/make_table.py`，从[已发布结果](https://github.com/wzekai/VERSE/tree/d8ff0adab0cf82e13d7878f84ff84f823cb2f6c9/results)重算论文表格；只使用 Python 标准库，无需模型调用。完成[安装、数据准备与模型服务](https://github.com/wzekai/VERSE/blob/d8ff0adab0cf82e13d7878f84ff84f823cb2f6c9/README.md)后，实际演化入口为：

```bash
CONFIG=self_teacher/verse_mh TAG=-r1 bash scripts/run_swe.sh
```

**语言与运行条件。** 英文；完整运行需要 Python ≥3.12、Docker、另行准备的任务数据与模型服务。参考 vLLM 部署为**优化器 4 GPU、执行器 1 GPU**，不是经本目录验证的最低配置。启动脚本默认六轮演化、24 个并发任务，并进行三次重复测试评估，需据此准备预算。结合 `rounds.jsonl`、优化器工作区和 `test110.json`，将继承的变化与持出结果对应起来。重算已发布数字与重新执行这些实验应分开理解。

<a id="skill-infinity"></a>

### [Skill∞](https://github.com/taowangcheng/Skill-Infinity) · [论文](https://arxiv.org/abs/2610.35434)

**递归改进方法 · 可修改的优化流程。** 元 Agent 按元技能优化任务技能；当元技能本身成为目标时，当前父代元技能指导自己的修订，选中版本再用于后续优化。可与 [VERSE](#verse) 和[经验／元演化综述](../README_zh.md#frontis-survey) 对读。

**推荐入口。** 读 [§§3.2–3.4 → §4.3 → 附录 C → 附录 G](https://arxiv.org/html/2610.35434v1)：递归循环、自改进消融、选优规则修改和初始元技能。将保留的优化流程与任务专用技能分开追踪，比较学习该流程与后续复用的成本。

**语言与门槛。** 英文；Agent 与技能优化基础；阅读无需 API 或 GPU。**2026-11-02** 检查的[官方快照](https://github.com/taowangcheng/Skill-Infinity/tree/78197d69784665d38a74a327940783c48c8b4897)仅含 README、许可证和图片，代码仍标为待发布。尚未核验可运行实现、安装命令或最低硬件要求。

<a id="rsi-env"></a>

### [RSI-Env](https://arxiv.org/abs/2611.01736) — 方法阅读

**递归改进方法。** 读 [§§3.1–3.3 → §4.5 → 附录 A](https://arxiv.org/html/2611.01736v1)，追踪 Self 后继版本怎样成为下一轮改进器，并与固定 Teacher 对照。版本注册检查合法性和可执行性，能力评测独立进行，因此注册本身不代表提升。

**条件。** 英文；阅读不需算力。**2026-11-04** 通过论文与仓库搜索未找到可确认的官方可运行仓库。附录 A 报告训练与推理各用 32 张 A800 80GB，分配十轮、每轮三小时；这是论文实验配置，不是已核验的最低门槛。

<a id="exo"></a>

### [Exo](https://github.com/exoharness/exo) · [论文](https://arxiv.org/abs/2611.00463)

**递归改进方法 · 运行时自修改。** 自改进 Agent 可以编辑自己的 Harness 与后续改进指令，随后启用修改后的实现并保留对话历史。当前首页介绍的是通用运行时；学习自改进应进入独立的 self-improving-agent 示例。

**源码路线。** [论文 §§3–4 → §5.4](https://arxiv.org/html/2611.00463v1) → [示例 README](https://github.com/exoharness/exo/blob/d7fb6d2ee477dec48d272461b4c534152939ad22/examples/self-improving-agent/README.md) → [Harness 提示组装](https://github.com/exoharness/exo/blob/d7fb6d2ee477dec48d272461b4c534152939ad22/examples/self-improving-agent/harness.ts) → [重建工具](https://github.com/exoharness/exo/blob/d7fb6d2ee477dec48d272461b4c534152939ad22/examples/self-improving-agent/tools/guardian-tools.ts)。追踪源码修改如何进入 guardian 的构建／重启操作，再参与下一个 Agent 回合；查看 `.exo/guardian-updates/` 和对话事件，将更新请求与实际记录的结果对应起来。

**运行入口。** 使用核验版本的独立 checkout。在仓库根目录运行 `pnpm install`，将 `.env.example` 复制为 `.env`，按示例配置 `OPENAI_API_KEY` 和有权访问的模型。仅在新实例首次启动时执行：

```bash
./examples/self-improving-agent/exo.sh fresh --control
```

`fresh` 会删除该 checkout 已有的 Agent、对话和 adapter。后续用 `./examples/self-improving-agent/exo.sh --control` 保留状态；guardian 更新发出请求后，control 包装层会重启 REPL 子进程。

**条件。** 英文；Docker、模型 API 权限及 Rust／Node／pnpm 构建环境。核验的 [mise.toml](https://github.com/exoharness/exo/blob/d7fb6d2ee477dec48d272461b4c534152939ad22/mise.toml) 固定 Rust 1.95、Node 22.15.0、pnpm 10.26.2 和 Python 3.11。Agent 会编辑挂载的 checkout，应使用专供该实验的实例。构建成功不等于质量达标。[自控制说明](https://github.com/exoharness/exo/blob/d7fb6d2ee477dec48d272461b4c534152939ad22/examples/self-improving-agent/docs/SELF-CONTROL.md)提供分开的验证／回退原语；克隆与 canary 对照路径仍在计划中。

<a id="elite"></a>

### [ELITE · Evaluation-Free Recursive Self-Improvement for Coding Agents](https://arxiv.org/abs/2611.21056) — 方法阅读

**相关自改进机制。** ELITE 基于同一父代分别实现多项提案，再将相容的改动重新实现为一个后继。通过有效性检查的后继提供下一轮的源码和起点。模型权重和外层搜索流程保持固定。

**推荐入口。** 先读 §§4.1–4.2 与附录 A.6，追踪父代、探索实现和整合后的后继。附录 A.5.2 介绍用于准入的编译、接口检查和冒烟测试。再读 §§5.1–5.3 及表 2，对照选择反馈、最终评测和搜索成本。[论文 v1](https://arxiv.org/html/2611.21056v1#S4)

**证据与运行条件。** 演化期间使用实现审查和确定性有效性检查。下游任务结果在演化后测量，涉及 60 道 SWE-bench Pro 任务及各 50 道 SWE-bench Verified、Polyglot 任务。Verified 和 Polyglot 用于迁移评测。运行时间对照的搜索预算和并发配置不同。论文主实验使用 Docker 沙箱与 DeepSeek 或 Qwen 模型访问。本轮未核验到官方可运行实现。[实验设置](https://arxiv.org/html/2611.21056v1#S5.SS1) · [运行配置](https://arxiv.org/html/2611.21056v1#A1.SS5)

<a id="harness-optimization"></a>

## Harness 优化

<a id="harness2"></a>

### [Harness² · Google Cloud AI Research／Northwestern](https://github.com/google-research/harness2) · [论文](https://arxiv.org/abs/2610.14224)

**递归改进方法 · 改进器经验库。** 对当前任务执行“提案—试跑—组合”，再将采纳的 Harness 与有证据支持的经验保留下来，供后续改进会话使用。学习任务内适应与跨任务改进经验如何连接；模型权重、阶段指令与决策规则固定。

**推荐入口。** 读[论文 §2 与 Figure 3](https://arxiv.org/html/2610.14224v1#S2) → [Install](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/README.md#install) → 运行 Demo：

```bash
harness2-demo --output runs/demo --k 2
```

查看 `demo.json`、`INDEX.md`、`EXPERIENCE.md`，沿[经验库上下文与采纳流程](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/schedule.py#L499-L563)追到后续任务。

**语言与运行条件。** 英文；Python **3.12/3.13**、uv。Demo 使用固定编辑器与真实 Python 执行，无需模型凭证或 Docker。真实模型运行需 Linux、Node.js 20+、模型访问与 benchmark 依赖，按 [Setup](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/docs/SETUP.md) 配置。核验提交未附文档提到的 `.env.example`，需手工设置所列变量。

**Harness²：跟踪被保留的状态。** 每个新任务从共同基础执行 Harness 开始；之前采纳的 Harness 与经验提供给改进器选择复用。对照[经验库持久化](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/library.py#L106-L151)与[传给改进器的上下文](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/context.py#L161-L164)。Demo 的[固定提案器](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/demo.py#L120-L163)展示流程连接，不会从经验库学习其编辑。真实运行的默认路线使用 Google Cloud／Vertex AI 凭证；LAB 另需 Pandoc／Poppler，WorkBuddy-Bench 另需 Docker。

<a id="sim"></a>

### SIM · Self-Improvement Memory（[论文](https://arxiv.org/abs/2611.18856) · [作者讲解](https://lucasxinyu.github.io/sim/)）

**递归改进方法 · 论文阅读。** SIM 保留历次 Harness 编辑的理由、预期和实测结果。切换到兼容的基准或策略模型后，提案器和选择器共同读取继承的记忆。选中修改后继续追加实测结果，包括未兑现的预期与退步，供后续轮次修订继承的改动。

1. 先看[记忆记录示例](https://lucasxinyu.github.io/sim/#method)，追踪诊断如何进入编辑、如何用演化集选择改动，以及结果怎样追加。再读[§3](https://arxiv.org/html/2611.18856v1#S3)和附录 D，核对存储的字段和读取者。
2. 读[§4.4 与表 3](https://arxiv.org/html/2611.18856v1#S4.SS4)。十个独立演化出的 Terminus-2 Harness 各自启动两次十轮 TB4 续跑，配对固定起始代码、策略以及轮数和候选预算。继承并更新 SIM 的平均终局分比只继承 Harness 高 2.36 点，十组里九组更高。
3. 把附录 F 和 [Harness² 经验库路线](#harness2)对照，检查哪些理由能够迁移，哪些修改需要重审，以及提案器与选择器每轮读取完整记忆会增加多少上下文成本。

**门槛。** 阅读项目讲解和论文无需模型或 GPU。讲解中的记录用于说明格式。本次未核验到可运行的作者实验发布。

<a id="hermit"></a>

### [Hermit · CMU InfiniAI Lab](https://github.com/Infini-AI-Lab/hermit)

**相关自改进机制 · 外置 adapter 训练。** Hermit 固定模型和原有 Harness，演化独立 adapter 中的指令、技能、记忆或工具代码。Trainer 记录反馈、检查文件结构并保存 adapter 版本，Evolver 提供更新方法。是否形成递归改进取决于所选方法，不能由框架名称直接判断。

**推荐入口。** 读[离线教程](https://github.com/Infini-AI-Lab/hermit/blob/2056e435d4be138358872208c3b233890cecf74c/docs/get-started/quickstart.md) → [Trainer](https://github.com/Infini-AI-Lab/hermit/blob/2056e435d4be138358872208c3b233890cecf74c/docs/framework/trainer.md) → [Evolver](https://github.com/Infini-AI-Lab/hermit/blob/2056e435d4be138358872208c3b233890cecf74c/docs/framework/evolver.md)。准备 **Python 3.12+** 与 Git，在虚拟环境中安装以下固定版本源码：

```bash
git clone https://github.com/Infini-AI-Lab/hermit.git
cd hermit
git checkout 2056e435d4be138358872208c3b233890cecf74c
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
hermit check --config docs/_examples/first_training/run.yaml
hermit eval --config docs/_examples/first_training/run.yaml --adapter none
hermit train --config docs/_examples/first_training/run.yaml
hermit eval --config docs/_examples/first_training/run.yaml --adapter final
```

查看生成的 `ADAPTER.md` 与评测汇总。脚本化 learner 从预设反馈写入大写输出规则，构造的分数增长用于演示训练契约，不代表真实模型改进。这个可信本地例子关闭了 learner sandbox，无需凭证、GPU 或外部数据。

**语言与运行条件。** 英文。[首个真实模型教程](https://github.com/Infini-AI-Lab/hermit/blob/2056e435d4be138358872208c3b233890cecf74c/docs/get-started/first-model.md)使用九个内置情感任务（训练、验证、测试各三个）、chat-completions API，以及 `python -m pip install -e . --group gepa`；依赖组要求 **pip ≥25.1**。应配套使用固定源码版本的依赖与例子，其布局和 Python 要求不同于最初的 PyPI 0.1.0 发布。[OfficeQA](https://github.com/Infini-AI-Lab/hermit/blob/2056e435d4be138358872208c3b233890cecf74c/docs/recipes/officeqa.md)另需数据集权限与模型配置；沙箱中的 learner 程序需 Linux／bubblewrap，其 Codex 执行路线还需 Docker／npm。

规格检查通过不等于分数提升，应在相同测试划分比较 no-adapter、root 与 final。Evolver 决定 `final`，它并不统一代表最高分检查点。[部署与转换](https://github.com/Infini-AI-Lab/hermit/blob/2056e435d4be138358872208c3b233890cecf74c/docs/tutorials/deploy-an-adapter.md)生成宿主工作区或受支持的插件文件，不会启动 Codex／Claude Code，也不会执行训练。

<a id="rsihub"></a>

### [RSIHub](https://github.com/simple-agent-lab/RSIHub) · [框架论文](https://arxiv.org/abs/2610.32253)

**相关自改进机制 · 实验框架。** 通过可复用算子和统一评测流程比较方法。其中 HyperAgents recipe 允许同时修改 `target/**` 与 `operators/**`，包括变异程序；保留的算子代码会参与后续改进。评估器、框架机制和模型权重保持固定，其他 recipe 的可修改范围更窄。

**推荐入口。** 阅读[§§3.1–3.3 → §4.1／附录 D](https://arxiv.org/html/2610.32253v1)，再跟踪 [recipe](https://github.com/simple-agent-lab/RSIHub/blob/d6554299c58bf0fe2db04ddda0277f9db67ea680/recipes/hyperagents/evolve.yaml) → [变异算子](https://github.com/simple-agent-lab/RSIHub/blob/d6554299c58bf0fe2db04ddda0277f9db67ea680/library/mutate/hyperagents.py) → [父代快照继承](https://github.com/simple-agent-lab/RSIHub/blob/d6554299c58bf0fe2db04ddda0277f9db67ea680/src/evolve/driver.py#L681) → [算子加载](https://github.com/simple-agent-lab/RSIHub/blob/d6554299c58bf0fe2db04ddda0277f9db67ea680/src/evolve/operators.py#L66)。修改后的算子在下次调用时生效；前序算子影响后续代，尚未执行的 gate 可在本代生效。

先做文档中的[确定性基线检查](https://github.com/simple-agent-lab/RSIHub/blob/d6554299c58bf0fe2db04ddda0277f9db67ea680/docs/getting-started.md#run-a-deterministic-baseline-check)：`EVAL_STUB=1` 与 `--max-generations 0` 在无模型、无 Docker 的条件下检查工作区创建、第零代评估与档案完整性，不发生变异。按[快速开始](https://github.com/simple-agent-lab/RSIHub/blob/d6554299c58bf0fe2db04ddda0277f9db67ea680/docs/QUICKSTART.md)配置凭据和 Docker 后，从固定版本仓库根目录运行：

```bash
./scripts/setup_terminal_bench.sh hyperagents
./scripts/run_recipe_demo.sh hyperagents
```

启动脚本默认运行一代；该 recipe 将精选的 30 个任务全部用于同一个优化集，优化曲线不等于持出集迁移结果。

**配套评测阅读。** [Beneath the Surface §§3.2–4 → §§5–6 → §7](https://arxiv.org/html/2611.07624v1)使用 RSIHub 区分重复成功率、任务覆盖的增减、部署成本和迁移。沿诊断结果学习 EvoAudit 如何重设计算子；AGE 安装四个修改后的算子，每次报告运行中这些算子保持固定。已检查仓库提供框架和既有 recipe，但本轮未核验到名为 EvoAudit／AGE 的独立复现入口。这里将两篇论文与仓库合并为一项资源。

**运行要求。** 双语仓库；Python ≥3.12、uv 和 Git。真实启动流程另需 Bash、Git ≥2.25、Docker、Harbor 任务下载及模型权限／预算。Harbor 固定为 0.18.0，HyperAgents 变异容器使用 Codex 0.146.0。本源码路线不提供未经实测的最低机器配置，也未复现报告收益。

<a id="flashrsi"></a>

### [FlashRSI · RUC-NLPIR](https://github.com/RUC-NLPIR/FlashRSI)

**相关自改进机制 · 实验框架。** 分别配置算法、目标 Harness、编辑 Worker 与 benchmark，追踪候选资源的执行、选优和快照保存。改进器是否变化取决于所选算法；快速入门使用 SkillOpt 修改技能，模型权重固定。

**推荐入口。** 固定版本的[快速入门](https://github.com/RUC-NLPIR/FlashRSI/blob/1d3f4d3703cc7c90eba01968626d0873158f2e24/docs/index.md) → [配置文件](https://github.com/RUC-NLPIR/FlashRSI/blob/1d3f4d3703cc7c90eba01968626d0873158f2e24/examples/quickstart.yaml)。示例含 12 道 SearchQA，训练／开发／测试按 **6 / 3 / 3** 划分，执行一次快速更新。检出该版本，建立 Python 虚拟环境后运行 `python -m pip install -e ".[all]"`。在仓库根目录检查：

```bash
flashrsi run --config examples/quickstart.yaml --check-only
```

该命令检查启动条件，可能准备数据／依赖；不调用模型，也不验证远端鉴权。分别配置 `TARGET_API_KEY` 与 `WORKER_API_KEY`，随后选择账户可用的模型名称：

```bash
flashrsi run --config examples/quickstart.yaml \
  --model YOUR_TARGET_MODEL --worker-model YOUR_WORKER_MODEL \
  --output-dir runs/quickstart \
  --set agent.llm.api_key="$TARGET_API_KEY" \
  --set algorithm.worker.llm.api_key="$WORKER_API_KEY"
```

自定义端点需设置 `agent.llm.base_url` 与 `algorithm.worker.llm.base_url`。查看 `snapshots/`、`trajectories/`、`result.json` 和 `end-summary.md`，在同一留出任务上比较初始与选中快照。这个小样本用于学习实验流程，不足以形成研究级改进估计。

**条件。** 中英文文档；Python **≥3.11**，推荐 **3.12**，运行中的 **Docker Linux daemon** 和模型 API 预算。该快速入门同样需要 Docker：目标任务在容器内运行，容器必须能访问模型端点。使用托管模型无需本地训练 GPU；完整 benchmark 另有数据与依赖要求。可与 [Hermit](#hermit) 的外置 adapter、[Beagle](#beagle) 的演化接口对照学习。

<a id="emoharness"></a>

### [EmoHarness](https://github.com/Emo-Harness/EmoHarness) · [论文](https://arxiv.org/abs/2611.11994)

**相关自改进机制 · 多模态 Harness 搜索。** Builder 根据冻结学生模型的失败，修改提示、配置和受限验证代码；验证门槛决定下一版 Harness。Builder 逻辑、门槛和学生权重保持固定。学习区分音频证据、人工脚手架和演化修改各自带来的收益。

**推荐入口。** 读 [§§3.1–3.3 → §5.1](https://arxiv.org/html/2611.11994v1)，再看[构建循环](https://github.com/Emo-Harness/EmoHarness/blob/f8da94134ef0c164d6b9556ed3da7b56abfbf050/src/emoharness/builder/loop.py)和[选择门槛](https://github.com/Emo-Harness/EmoHarness/blob/f8da94134ef0c164d6b9556ed3da7b56abfbf050/src/emoharness/builder/gates.py)。切到该版本后，从仓库根目录开始：

```bash
poetry install
poetry run emoharness reproduce --fake --root tmp/emoharness-fake
```

fake 流程演示准备、评估、构建和报告，不需要模型、GPU 或外部数据集，会跳过真实 IntentQA；其中分数用于说明流程接通。真实运行按 [README](https://github.com/Emo-Harness/EmoHarness/blob/f8da94134ef0c164d6b9556ed3da7b56abfbf050/README.md)依次执行 `prepare` → `evaluate --student qwen3vl_4b` → `evolve --student qwen3vl_4b --builder sol`（每项加前缀 `poetry run emoharness`）。

**条件与结果解读。** 英文；Python **≥3.10,<3.13**、Poetry。真实运行另需 `poetry install --with api,audio`、数据集、ffmpeg、独立 vLLM 环境、学生／感知模型所需 GPU，以及演化调用的 API 预算。论文将主要收益归于音频证据；MHE 增量均未通过其 Holm 校正。开发时人工查看过 986 条评测项，虽然 Builder 未见评测项，但“留出任务类型”不等于从未接触的评测集。

<a id="meta-harness"></a>

### [Meta-Harness · Stanford IRIS 与合作团队](https://github.com/stanford-iris-lab/meta-harness) · [论文](https://arxiv.org/abs/2603.28052)

**相关自改进机制 · 外部 Harness 搜索。** 编码 Agent 提案器读取历史候选源码、分数与原始轨迹，再修改任务专用 Harness。学习反馈怎样支持记忆、检索与编排变化；提案器与搜索驱动本身不参与演化。框架与其 [Terminal-Bench 产物仓库](https://github.com/stanford-iris-lab/meta-harness-tbench2-artifact)合为一项。

**推荐入口。** 从[文本分类示例](https://github.com/stanford-iris-lab/meta-harness/blob/8123ccabe2b19fa1123090b2e5f1bacc20963ce8/reference_examples/text_classification/README.md)开始：

```bash
cd reference_examples/text_classification
uv sync
uv run python meta_harness.py --iterations 1
```

按 [`meta_harness.py`](https://github.com/stanford-iris-lab/meta-harness/blob/8123ccabe2b19fa1123090b2e5f1bacc20963ce8/reference_examples/text_classification/meta_harness.py) → `benchmark.py` → `inner_loop.py` 阅读；中文预习可选 [RSI 研究札记报告 13 第 4 节](https://github.com/asimfish/awesome_rsi/blob/63f83e581ff3161932b62ab5fbe845fdf03cf84b/reports/13_meta_harness.md)。

**语言与运行条件。** 英文代码／文档；Python **≥3.11**、uv、已认证的 Claude Code CLI 提案器与任务模型访问。示例默认用 OpenRouter；包装器会从提案器环境移除 `ANTHROPIC_API_KEY`。数据已附带，一轮仍包含多个候选／数据集的评测。API 路线无需训练 GPU；迁移到新领域前读 [ONBOARDING](https://github.com/stanford-iris-lab/meta-harness/blob/8123ccabe2b19fa1123090b2e5f1bacc20963ce8/ONBOARDING.md)。

<a id="pce"></a>

### [PCE · Population-Centered Agent Evolution](https://github.com/YanShuo1992/PCE) · [论文](https://arxiv.org/abs/2610.36660)

**递归改进方法 · Harness 继承与种群证据。** 学习归档如何成为下一次修改的依据：先比较整个种群的任务覆盖率与最佳单个 Agent，再追踪提炼出的观察如何进入选中父代的 Harness。先恢复父代补丁，再由修改后的 Agent 执行下一次自修改；种群经验提炼流程保持固定。可与[编码 Agent 综述](../README_zh.md#coding-agents-survey)和 [DGM](#dgm) 对读。

**推荐入口。** 读 [§§3.1–3.3 → §§4.3、5.2–5.4](https://arxiv.org/html/2610.36660v2)，再按固定版本源码阅读：[run_swe.sh](https://github.com/YanShuo1992/PCE/blob/afe623953f8b1d66336c53502096288fe0e0efb9/run_swe.sh) → [GEA_outer.py](https://github.com/YanShuo1992/PCE/blob/afe623953f8b1d66336c53502096288fe0e0efb9/GEA_outer.py) → [group_distill.py](https://github.com/YanShuo1992/PCE/blob/afe623953f8b1d66336c53502096288fe0e0efb9/group_distill.py)。重点看 `render_block`／`run_for` 如何将种群观察转成可复用上下文。再读 [self_improve_step.py 的父代补丁恢复](https://github.com/YanShuo1992/PCE/blob/afe623953f8b1d66336c53502096288fe0e0efb9/self_improve_step.py#L342-L371) → [继承后编码 Agent 的执行](https://github.com/YanShuo1992/PCE/blob/afe623953f8b1d66336c53502096288fe0e0efb9/self_improve_step.py#L449-L462)。这里构成递归连接，与固定的种群汇总机制分开看。

**运行入口与门槛。** 先完成[固定版本 README 配置](https://github.com/YanShuo1992/PCE/blob/afe623953f8b1d66336c53502096288fe0e0efb9/README.md)，包括指定 SWE-bench 版本及补丁，或 Polyglot 镜像准备。运行 `./run_swe.sh distill` 或 `./run_polyglot.sh polyglot_distill`；对应的 `gea`／`polyglot_gea` 模式用于对照。需要 Linux、Docker、Conda／Python 3.11、DeepSeek 密钥与付费 API 调用，以及至少 500 GB 空闲磁盘（推荐 1 TB）。作者估计 SWE-bench 约四天、Polyglot 约一天，取决于 worker 数。建议先读源码；这些入口启动完整实验，并非轻量本地演示。本次核验未执行上游代码。

<a id="aho"></a>

### [Agent Harness Optimizer（AHO）· Airbnb](https://github.com/airbnb/agent-harness-optimizer) · [论文](https://arxiv.org/abs/2609.05736)

**相关自改进机制 · 提示与中间件优化。** BetterHarness、PRISM、GEPA、MIPROv2 在固定模型周围搜索修改。学习区分指令失败与工具边界失败，再连接评测、验收和已保存的差异；优化器自身保持固定。

**推荐入口。** 读[论文 §3](https://arxiv.org/html/2609.05736v2#S3)与 [§4.3](https://arxiv.org/html/2609.05736v2#S4.SS3) → [Quick Start](https://github.com/airbnb/agent-harness-optimizer/blob/0d7652b42296c8df07532fa3787fc956250741e7/README.md#quick-start) → [BFCL 数据配置](https://github.com/airbnb/agent-harness-optimizer/blob/0d7652b42296c8df07532fa3787fc956250741e7/data/bfcl/README.md)。沿 [BetterHarness 循环](https://github.com/airbnb/agent-harness-optimizer/blob/0d7652b42296c8df07532fa3787fc956250741e7/agent_harness_optimizer/optimizers/better_harness/loop.py)追到 `decision.json`、`report.json`、`final_diff.md`，再对照 PRISM。

**语言与运行条件。** 英文；Python **≥3.12**、源码安装（`pip install -e .`）、内外模型 API，以及单独下载的 BFCL v4 题目与答案文件。根目录 CLI 为 `python -m agent_harness_optimizer.cli`，需补齐 Quick Start 的 benchmark／optimizer／model／output 必填参数。学习时限制样本与轮次；API 路线无需训练 GPU。

**AHO：区分选择与最终评测。** `train`／`holdout` 分别承担修复／验证作用，反复使用的验收数据不属于未触碰的最终测试。在核验的 BetterHarness 路径中，`--split-seed` 还会启用**完整 600 题 BFCL scorecard**，即使 train／holdout 样本较少也一样。应有意识地设置 `--train-cases`、`--holdout-cases`、`--max-iterations`。[实际默认验收规则](https://github.com/airbnb/agent-harness-optimizer/blob/0d7652b42296c8df07532fa3787fc956250741e7/agent_harness_optimizer/framework/acceptance.py#L58-L82)要求通过验收题数严格增加，README 中较旧的错误率／成本回退伪代码不描述该默认行为。每题时间／token 限制也不等于整个运行的费用上限。

<a id="beagle"></a>

### [Beagle / DarwinX · Salesforce AI Research](https://github.com/SalesforceAIResearch/Beagle)

**相关自改进机制 · Harness 演化框架。** DarwinX 先评估基线，再由 evolver 修改 evolvee Harness、检查候选，并记录保留版本与谱系。学习区分可修改的 Harness、提案 Agent 与固定选优算法。文档中的入口演化的是 Harness，尚不能据此认定 evolver 自身也在演化。

**推荐入口。** 按 [Quick Start](https://github.com/SalesforceAIResearch/Beagle/blob/73e112f892aefe6226e4ee7723f23ae849eeb13f/README.md#quick-start) → [演化示例](https://github.com/SalesforceAIResearch/Beagle/blob/73e112f892aefe6226e4ee7723f23ae849eeb13f/examples/evolution/README.md) 阅读。准备 benchmark 缓存、Harness checkout 并生成配置后，预览两任务实验：

```bash
.venv/bin/beagle evolve \
  --config tests/smoke/terminal_bench_2_1/opencode-1.18.16_darwinx_evolution_smoke2.yaml \
  --dry-run
```

查看 YAML 中的 `evolvee`、`evolver`、`algorithm`，再追踪真实运行产物中的 `state.db`、候选证据与提案／评估日志。Dry run 解析运行计划，不调用模型或启动容器，也不验证凭证与本地 checkout。

**语言与运行条件。** 英文；Python ≥3.12、uv、Docker、benchmark 数据、已接入的 Harness 仓库与模型访问。当前公开的 evolver 集成使用已安装并认证的 Cursor Agent。Onboarding 会在你的 GitHub 账户下建立实验仓库；真实演化会消耗模型额度，并将保留候选推送到这些副本，需使用自己有权限的实验仓库。小规模示例用于检查流程，不代表 benchmark 性能。

<a id="harnesspro"></a>

### [HarnessPro](https://github.com/pzs19/HarnessPro) · [论文](https://arxiv.org/abs/2610.26770)

**相关自改进机制 · 效果与成本权衡。** 论文通过轨迹诊断、Harness 编辑、生成测试与 Pareto 选优，保留 Lite／Medium／Heavy 三条谱系供后续轮次使用，提案与选择框架保持固定。公开包提供 Terminal-Bench 2、SWE-bench Pro、ProgramBench 的九套已选 Harness 及评测脚本；实践入口是阅读和对比这些产物，不是重跑完整演化流程。

**推荐入口。** 读[论文 §§3–4](https://arxiv.org/html/2610.26770v2#S3)，理解优化目标与选择循环 → [评测说明](https://github.com/pzs19/HarnessPro/blob/8ae622eb4a4923dbb4b515be7ded614f88fd4f38/docs/evaluation.md) → 对比 [TB2 三种模式](https://github.com/pzs19/HarnessPro/tree/8ae622eb4a4923dbb4b515be7ded614f88fd4f38/harnesses/terminal-bench-2)下的 `runtime/policy.json` → [Medium hook](https://github.com/pzs19/HarnessPro/blob/8ae622eb4a4923dbb4b515be7ded614f88fd4f38/harnesses/terminal-bench-2/medium/runtime/hook.py) → [TB2 runner](https://github.com/pzs19/HarnessPro/blob/8ae622eb4a4923dbb4b515be7ded614f88fd4f38/scripts/run_tb2_harness_eval.py)。跟踪 profile 选择、推理强度、工具预算和输出压缩。例如，三种模式的 `standard` profile 分别设定 38／44／60 次工具上限，hook 会拒绝超过配置上限的调用。

按上游说明准备环境后，在其仓库根目录运行。将 `TB2_TASKS` 设为已准备的数据集目录，`CODEX_CONFIG` 设为 Codex Responses 供应商 TOML，`CODEX_BIN` 设为 Codex 可执行文件：

```bash
uv sync --frozen
uv run python scripts/prepare_runtime.py
uv run python scripts/run_tb2_harness_eval.py \
  --dataset "$TB2_TASKS" --heldout-ids splits/terminal-bench-2-test.txt \
  --run-dir runs/tb2-medium-one-task --harness-label medium \
  --harness-dir harnesses/terminal-bench-2/medium \
  --codex-config "$CODEX_CONFIG" --codex-binary "$CODEX_BIN" \
  --model gpt-5.5 --concurrency 1 --max-tasks 1
```

Runner 会先核对完整 held-out 清单与数据集验证划分，再选取一个任务；只准备一个任意任务的目录不够。先用该命令检查流程，再在相同任务集、相同模型下对比模式；每次使用新的 `--run-dir`，并同步修改 `--harness-label`／`--harness-dir`。同时记录通过率与成本；单任务运行不能建立 Pareto 前沿。

**语言与运行条件。** 英文；Linux、Python 3.12/3.13、uv、Docker + Compose、Codex CLI（上游使用 0.147.0）、具备相应模型权限与凭据的 Responses 兼容端点，以及另行获取的 TB2 数据和任务／评分镜像。该命令会真实调用模型，入口属于 API 评测而非参数训练。附带的 RTK 工具面向 Linux x86-64，其他架构需通过 `--rtk-binary` 提供兼容版本。代码为 MIT，附带评测器保留各自许可。公开包未包含论文中 GLM-5.2 演化后的 Harness 快照。

<a id="harnessmm"></a>

### [HarnessMM](https://github.com/YuhuaJiang2002/HarnessMM) · [论文](https://arxiv.org/abs/2610.32813)

**相关自改进机制 · 决策复用与 Token 核算。** Executable Decision Graph 保存 Agent 已确定的动作及其具体参数。工具回执使满足条件的动作可执行，并替代已注册的推理回调；需要新决策时交回原 Agent。独立的配套优化流程依据训练反馈修改提示词、上下文设置和适配规则，经验证集选优后冻结，再进入测试；Agent 权重与更新流程保持固定。

**推荐入口。** 读[论文 §4](https://arxiv.org/html/2610.32813v1#S4) → [本地示例](https://github.com/YuhuaJiang2002/HarnessMM/blob/9c2ed7b38aec25b137106c7d1276ed589efb0661/examples/guarded_reuse.mjs) → [`ExecutableSubdag.stream`／`observeTool`](https://github.com/YuhuaJiang2002/HarnessMM/blob/9c2ed7b38aec25b137106c7d1276ed589efb0661/integrations/deepseek_harness/sar_v2.mjs#L206) → [集成指南](https://github.com/YuhuaJiang2002/HarnessMM/blob/9c2ed7b38aec25b137106c7d1276ed589efb0661/docs/INTEGRATION.md)。克隆上游仓库后，在其根目录运行：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev,analysis]'
node examples/guarded_reuse.mjs
python examples/partition.py
```

第一个示例使用三个预定义动作、合成回执和内存中的 dispatcher，断言检查三份替代记录，以及图耗尽后返回慢回调的行为；不调用模型，也不执行实际 shell 命令。划分示例仅将十个合成任务按 20% 训练、20% 验证、60% 测试分组。这两例用于学习机制和数据划分，不展示自主演化或实测 Token 节省。

继续读 [`CodexChiselController` 的接口约定](https://github.com/YuhuaJiang2002/HarnessMM/blob/9c2ed7b38aec25b137106c7d1276ed589efb0661/phiagent/harness/codex_chisel.py#L1)，追踪 `train` → `select_validation` → `freeze` → `evaluate_test`；准备新的实验配置后，才能接入真实执行器与优化器回调。对比完整任务的质量和输入加输出 Token，计入重试与回退；评估改进总成本时，另外核算开发与选优开销。

**语言与运行条件。** 英文；Python **3.10–3.14**、Node.js **22+**。两项本地示例不需模型凭证或 GPU。完整实验需要选定的上游 Harness、benchmark 数据与原生评分器、模型访问或服务，以及任务对应的执行环境；代码评测需要隔离的验证环境。[复现指南](https://github.com/YuhuaJiang2002/HarnessMM/blob/9c2ed7b38aec25b137106c7d1276ed589efb0661/docs/REPRODUCIBILITY.md)说明了部署占位符、源码与配置冻结要求。参考配置描述历史协议，不能直接作为启动任务。代码为 Apache-2.0，外部组件保留各自条款。

<a id="sol-pi"></a>

### [SoL-Pi · NVIDIA](https://github.com/NVlabs/SoL-Pi) · [论文](https://arxiv.org/abs/2609.20519)

**相关自改进机制 · 使用已发现的 Harness 改动。** 研究流程搜索可复用的效率改进，公开 Pi 扩展则打包四种已选中的机制。安装扩展本身不会开启自主递归搜索。可与 [HarnessMM](#harnessmm)、[HarnessPro](#harnesspro) 和 [Harness 综述](../README_zh.md#harness-rsi-survey) 对照。

**推荐入口。** 读[论文 §2 → §3](https://arxiv.org/html/2609.20519v1)，再看 [src/sol-pi/index.ts](https://github.com/NVlabs/SoL-Pi/blob/219568034fa54ed121ede80961655e33dfb9d0e3/src/sol-pi/index.ts) 与[配置指南](https://github.com/NVlabs/SoL-Pi/blob/219568034fa54ed121ede80961655e33dfb9d0e3/docs/configuration.md)。追踪开关如何改变工具结果或上下文，再用相同模型与任务比较启用前后的完成效果和成本。

**运行入口与门槛。** 按[固定版本 Getting Started](https://github.com/NVlabs/SoL-Pi/blob/219568034fa54ed121ede80961655e33dfb9d0e3/README.md#getting-started)配置：Node.js ≥22.19、npm 和经上游测试的 Pi 版本。全新安装推荐 Pi **1.3.0**，详见[兼容说明](https://github.com/NVlabs/SoL-Pi/blob/219568034fa54ed121ede80961655e33dfb9d0e3/docs/compatibility.md)。上游项目级扩展安装命令是 `pi install git:github.com/NVlabs/SoL-Pi --local --approve`。功能默认关闭，在可信项目的 `.pi/sol-pi.json` 配置；先尝试不增加额外模型调用的 `actionFusion` 与 `observationPack`，Agent 本身仍需模型访问。日志压缩器会调用配置的模型，上下文压缩可在新一轮中继续当前任务。读源码无需运行环境；使用扩展需要 API 预算，无需模型训练。直接安装当前分支可能与已核验快照不同。

<a id="elicitation-or-expansion"></a>

### [Elicitation or Expansion?](https://github.com/furiosa-ai/elicitation-or-expansion) · [论文](https://arxiv.org/abs/2610.27889)

**相关自改进机制 · Harness 搜索与收益诊断。** 研究在 solver 权重固定时，比较基础 Harness 与经验证选择的 Meta-Harness 候选。学习区分“成功更频繁”和“已观察到的可解任务更多”：对照 pass@k 曲线、任务难度，以及更大模型／更多推理计算的参照。有限尝试下的覆盖率描述的是被测条件，不能当作模型固有能力上限。公开代码运行 Harness 优化；论文的重复采样分析属于另一项实验步骤。

**推荐学习入口。** 先读[论文 §§3.1–3.2 与 §§5.1–5.3](https://arxiv.org/html/2610.27889v1#S3) → 对照 [HotpotQA 配置](https://github.com/furiosa-ai/elicitation-or-expansion/blob/aa5de8564688c63640b22e42374a7df6cc41ed2d/agentic/configs/hotpotqa-8b.yaml)与 [harnesses/hotpotqa](https://github.com/furiosa-ai/elicitation-or-expansion/tree/aa5de8564688c63640b22e42374a7df6cc41ed2d/harnesses/hotpotqa) 中的已发布候选 → 追踪[搜索循环与最终评测](https://github.com/furiosa-ai/elicitation-or-expansion/blob/aa5de8564688c63640b22e42374a7df6cc41ed2d/agentic/core/meta_harness.py)。该配置将每题限制为四次 solver 调用、两次检索、每次最多七个段落；单独的 relaxed 配置采用不同限制。

完成上游[环境准备](https://github.com/furiosa-ai/elicitation-or-expansion/blob/aa5de8564688c63640b22e42374a7df6cc41ed2d/README.md#hotpotqa-and-appworld)与[数据准备](https://github.com/furiosa-ai/elicitation-or-expansion/blob/aa5de8564688c63640b22e42374a7df6cc41ed2d/agentic/data/hotpotqa/DATA.md)后，从 `agentic/` 运行：

```bash
scripts/run_one.sh configs/hotpotqa-8b.yaml
```

启动器在后台运行。查看 `runs/hotpotqa-8b-seed0/run.log`，待优化结束后再运行 `scripts/finalize.sh hotpotqa-8b-seed0`。检查该 run 下的 `results/selection.json`、`results/test_table.txt` 与 `results/finalized.json`；最后一个文件记录 `complete` 或 `incomplete`。候选先在独立 selection 集上选优，再于留出测试集计分。这些结果本身不等于复现论文的 pass@k 曲线；进行后续比较时，保持任务与评分规则一致，区分尝试次数和单次资源上限，并同时记录执行成本与覆盖率。

**语言与运行门槛。** 英文；Linux 启动脚本使用 `setsid`，agentic 包要求 Python 3.12、uv 与 Docker。需有配置中 proposer 模型的 Claude Code OAuth 访问、与容器匹配的 CLI 版本（本机 CLI 或 `PREFLIGHT_CLAUDE_VERSION`），以及兼容 OpenAI 的 solver 服务。HotpotQA 示例使用 Qwen3-8B 和 BM25 检索服务，两者均须能从 Docker 访问。HotpotQA 问题与 Wikipedia 摘要需单独获取；上游估计构建索引需约 10 GB 内存。GPU 条件取决于 solver 的部署方式；真实运行会调用模型。代码为 MIT，依赖和数据保留各自条款。公开包不含 AppWorld 候选快照，但保留其优化框架。

<a id="gepa-curator"></a>

### [GEPA-Curator: Curated Learning for Self Improving Agents](https://arxiv.org/abs/2610.37651)

**相关自改进机制 · 反馈筛选。** Curator 选择能提供有效信号的任务，并检索可信的成功轨迹用于提示优化。学习区分提示本身的不足、环境故障与评测噪声；筛选流程本身保持固定。

**推荐入口。** 读[§3 → §5.3 → Appendix B.2](https://arxiv.org/html/2610.37651v1)：任务筛选和成功轨迹检索 → 扩展到 Meta-Harness → Curator 提示。结合 [GEPA](#gepa) 与 [Meta-Harness](#meta-harness) 阅读。

**语言与运行条件。** 英文；阅读需要 Agent 与提示优化基础，无需 API 或 GPU。[核验时](verification_zh.md#verification-2026-10-29)尚未确认专属官方实现；本项作为论文阅读入口，暂无经过核验的复现命令。

<a id="modular-gated-harness"></a>

### [Harnesses That Improve Themselves · 模块化门控演化](https://arxiv.org/abs/2611.22299)

**相关自改进机制 · 论文阅读。** 框架将 Harness 分为上下文与状态、Agent 控制、动作接口、验证与恢复。外部优化器一次提出一个模块的修改，准入依据包括改动路径是否实际执行、验证集表现和运行 token 上限。任务模型保持冻结。

**推荐入口。** 读 §§II–III 了解可编辑组件及轨迹如何用于诊断，再读 §IV 的准入门控与 §VII 的表 IV。分别识别提出修改、筛选修改和测量迁移所用的数据。[论文 v1](https://arxiv.org/html/2611.22299v1)

**证据与条件。** 英文。需 Agent 工程与软件评测基础。表 IV 使用 60 道 SWE-bench Lite 任务，开发 12 道、验证 8 道、最终测试 40 道。在原模型上，模块化演化解出 16/40，每题运行消耗 46.7k tokens；全量重写解出 17/40，每题 451.6k。两者的搜索分别用 100 与 24 条 rollout，最大轮数也不同，应分别核算搜索与部署成本。第二个模型使用冻结的 Harness 评测。未核验到官方可运行发布。

<a id="guard"></a>

### [GUARD](https://arxiv.org/abs/2611.23476) · 方法阅读

**递归改进方法。** GUARD 通过配对轨迹检查，分辨新引入的退化与尚未解决的缺口。Soft-HURT 筛选候选手册更新。系统还对比最佳和最差候选，改写蒸馏器下一轮生成修改时使用的策略提示词。模型权重与更新算法保持固定。

**推荐入口。** 读[§§4.1–4.4 与算法 1](https://arxiv.org/html/2611.23476v1#S4)，追踪一次修改从任务检查清单到候选评分、晋级和下一轮提案提示。再对照[§4.5](https://arxiv.org/html/2611.23476v1#S4.SS5)与[§§6.2–6.4](https://arxiv.org/html/2611.23476v1#S6.SS2)。门控约束的是缓冲区任务上观测到的自评分，持出表现另外测量。测试阶段冻结 Harness，每个任务只跑一条轨迹。

**条件与证据。** 英文。适合已有 Agent 评测和持续学习基础的读者。报告的 54.5% 降幅来自托管版 EvoHarnessBench 的 43 个测试任务，是相对基础 Harness 的单任务部署 token 降幅，不包含适应、自评和候选评测开销。[附录 B.3](https://arxiv.org/html/2611.23476v1#A2.SS3)给出模型配置与提示词。作者计划在获得批准后公开参考 Harness，本轮未找到官方可执行发布。

<a id="jevrsi"></a>

### [JevRSI](https://github.com/usail-hkust/JevRSI) · [论文](https://arxiv.org/abs/2611.22432)

**相关自改进机制 · 异步决策 Harness。** 快速的 System-1 模型选择动作。异步运行的 System-2 LLM 根据交互反馈修订操作流程、状态记忆与动作效果预测程序。通过准入检查的修订供 System-1 后续决策使用，新决策又为下一次修订提供证据。两边的模型权重保持固定。

**推荐入口。** 读[§3](https://arxiv.org/html/2611.22432v3#S3)，从[决策循环](https://github.com/usail-hkust/JevRSI/blob/825a4e83e6c6805c7b7255d514e62b3668a20a76/jevmaster/agent.py#L212)追踪一次低置信度动作，看它如何触发 [System-2 审查与发布](https://github.com/usail-hkust/JevRSI/blob/825a4e83e6c6805c7b7255d514e62b3668a20a76/jevmaster/system2/service.py#L614)，再回到模块库的重载。试跑使用两套确定性 stub 与模拟环境的[离线示例](https://github.com/usail-hkust/JevRSI/blob/825a4e83e6c6805c7b7255d514e62b3668a20a76/README.md#running)。我们核验了文档命令，它正常退出，运行了 1 个 episode，System-2 记录 1 次拒绝，发布 0 个模块。

**条件与证据。** 英文。模拟运行需要 Python 与核心依赖，无需 GPU 或 API key。基准实验需要 S1/S2 模型服务以及对应环境依赖与资产。解读 ID/OOD 分数前先看[数据划分协议](https://github.com/usail-hkust/JevRSI/blob/825a4e83e6c6805c7b7255d514e62b3668a20a76/scripts/run_protocol.py#L234)。`official` 配置为两组评测分别复制同一份训练快照，默认仍可继续演化。[§4.3](https://arxiv.org/html/2611.22432v3#S4.SS3)分别报告 S1 模型调用延迟、评测 token 开销和训练期间 S2 的介入次数。

<a id="hookevo"></a>

### [HookEvo](https://github.com/HuangShengZeBlueSky/HookEvo) · [论文](https://arxiv.org/abs/2611.27294)

**相关自改进机制 · 运行时插件协同修改。** 独立改进器读取执行轨迹，提出针对冻结执行器的 Harness 修改。一次补丁可以让一个 hook 保存工具结果，另一个 hook 在后续动作中使用它。控制器在配对任务上比较候选与父代，保留的 Harness 和比较反馈供下一轮使用。

**推荐入口。** 读[§3](https://arxiv.org/html/2611.27294v1#Sx3)和[算法 1](https://arxiv.org/html/2611.27294v1#Sx6.SSx3)，在[发布的插件](https://github.com/HuangShengZeBlueSky/HookEvo/blob/6322d7448b297a1553b79b3532a429aacd9ade36/artifacts/alfworld/plugins/action-hint.mjs)里，追踪一条 ALFWorld 工具回执如何进入单任务状态、影响后续动作检查。再读[搜索控制器](https://github.com/HuangShengZeBlueSky/HookEvo/blob/6322d7448b297a1553b79b3532a429aacd9ade36/evolution/src/dsh_evolve/abc.py#L243)，看它如何根据候选得分和 hook 输出变化决定晋级。

**条件与证据。** 英文。[合成任务示例](https://github.com/HuangShengZeBlueSky/HookEvo/blob/6322d7448b297a1553b79b3532a429aacd9ade36/README.md#installation)在实际 DeepSeek Harness 运行时使用脚本执行器和玩具任务。需 Linux 或 macOS、Python 3.10–3.12、Node.js 22.19+ 与 npm，无需模型账户。实跑的 A/B/C 三种编辑范围均通过。固定版本提供控制器和 ALFWorld、DBBench、WebShop 的选定 Harness。报告中的 OSBench narrow 实验提供了 80 个训练任务 ID。README 所链接的复现指南在该提交中缺失。[表 2](https://arxiv.org/html/2611.27294v1#Sx4.T2)在 DBBench 的 300 个测试任务上报告三次执行的均值，HookEvo 为 70.56%，本地重跑的 Life-Harness 为 64.11%。作者选报观测到的测试均值最高的检查点。

<a id="playcompass"></a>

### [PlayCompass](https://github.com/fuxiangzhai/PlayCompass) · [论文](https://arxiv.org/abs/2611.36378)

**相关自改进机制 · 基于视觉证据的游戏迭代。** 每轮根据游戏画面更新目标清单，与固定的基础 rubric 配合，修改 Godot 游戏，再把所得游戏与证据带入下一轮。适合学习持续保留的目标如何把视觉反馈接到后续开发。评测期间，模型权重、更新规则与从其他任务蒸馏出的主题库保持固定。

**推荐入口。** 读[§3.1–3.3](https://arxiv.org/html/2611.36378v1#S3.SS1)，再从 [`TargetBuffer.update()`](https://github.com/fuxiangzhai/PlayCompass/blob/a9f9aae90581e37b8cedf20caad4af0d9431ca1b/src/playcompass/target_buffer.py#L106)追踪[开发循环](https://github.com/fuxiangzhai/PlayCompass/blob/a9f9aae90581e37b8cedf20caad4af0d9431ca1b/src/playcompass/pipeline.py#L593)：刷新未完成／已完成目标、选择修改、回放候选，下一轮再读取保留版本的证据。[公开实验配置](https://github.com/fuxiangzhai/PlayCompass/blob/a9f9aae90581e37b8cedf20caad4af0d9431ca1b/configs/playcompass.yaml)的 [`accept_all`](https://github.com/fuxiangzhai/PlayCompass/blob/a9f9aae90581e37b8cedf20caad4af0d9431ca1b/src/playcompass/selection.py#L340)会保留有变化且通过构建／运行检查的候选。

**条件与发布范围。** 英文。[文档中的离线入口](https://github.com/fuxiangzhai/PlayCompass/blob/a9f9aae90581e37b8cedf20caad4af0d9431ca1b/README.md#installation)为 `bash scripts/setup.sh --minimal`，然后 `bin/playcompass --mode mock develop`。需要 Linux、Python ≥3.10、Godot、`bubblewrap` 用户命名空间与 Xvfb，无模型 API 调用。它的[默认配置](https://github.com/fuxiangzhai/PlayCompass/blob/a9f9aae90581e37b8cedf20caad4af0d9431ca1b/configs/default.yaml)使用固定 rubric 演示脚本化修复与回退。发布内容包括开发控制器、演示任务、冻结主题库与 GameCraft-Bench 复现脚本。完整实验还需 Python 3.10/3.12、Codex/Harbor、模型服务与约 7 GB 外部资产。README 估计单任务对照约需四小时。**2026-12-01** 核验范围为源码与配置。

<a id="model-training"></a>

## 模型训练

<a id="seal"></a>

### [SEAL · Self-Adapting Language Models](https://github.com/Continual-Intelligence/SEAL)

**相关自改进机制 · 学习生成 self-edit。** 作者原始实现学习生成 self-edit，在下游问答上评估临时 LoRA 更新，再用筛选出的编辑训练编辑生成器；适合研究内层适应与外层学习的关系。

**推荐入口。** 从 [general-knowledge 流程](https://github.com/Continual-Intelligence/SEAL/blob/main/general-knowledge/README.md)依次读数据生成 → TTT server → 评估 → ReST-EM 训练，再看 [SFT 数据构建器](https://github.com/Continual-Intelligence/SEAL/blob/main/general-knowledge/src/EM/build_SFT_dataset.py)。

**语言与运行条件。** 英文；进阶 Python / 微调基础、Python 3.12、Linux / CUDA、PyTorch / vLLM / PEFT，以及模型／数据访问。上游说明使用 2 张 A100/H100；需调整 SLURM 脚本与路径。默认 TTT 评分使用 OpenAI API（GPT-4.1）；生成／proxy 评分也可使用该 API。

<a id="agent-lightning"></a>

### [Microsoft Agent Lightning v1.0](https://github.com/microsoft/agent-lightning)

**相关自改进机制。** Calc-X 将 AutoGen Agent、MCP 计算器与轨迹采集、答案奖励、GRPO 更新串起来，适合学习如何从工具调用轨迹训练并保存策略检查点。

**推荐入口。** 先读[安装说明](https://github.com/microsoft/agent-lightning/blob/main/docs/00-installation.md)，再按 [Calc-X Local Mode](https://github.com/microsoft/agent-lightning/blob/main/docs/50-example-calc-x.md#local-mode)操作；按该示例要求从 `examples/calc_x` 启动。

**语言与运行条件。** 英文；Python 3.12+、Linux / WSL、NVIDIA CUDA、仓库配套的 `verl` / vLLM 安装、模型／数据下载，默认使用 W&B。Local Mode 无需 Kubernetes，模型本地运行。文档中的 Calc-X 配置为 **1 张 A100 80GB**。这是 v1.0 训练入口，旧 APO 教程对应旧 API。

<a id="mass"></a>

### [MASS · Sakana AI](https://github.com/SakanaAI/mass) · [论文](https://arxiv.org/abs/2610.12176)

**递归改进方法 · 共享模型更新。** 当前模型同时担任工作流执行者、优化者与环内评审。搜索与轨迹筛选产生监督数据，SFT 和导出产生下一轮三个角色共同使用的模型。沿 `L0` → `L1` → `L2` 学习更新后的模型如何继续参与改进。

**推荐入口。** 在克隆的仓库中先预览流水线，无需 GPU 或模型服务：

```bash
python3 -m mass plan --config configs/paper.json
```

再按 [Try one task](https://github.com/SakanaAI/mass/blob/fb403581bed2c974b3f99e7236224169da643079/docs/running.md#try-one-task) 创建只更新一次的本地配置，然后执行 `search --tasks 51`。结合[论文与代码对照](https://github.com/SakanaAI/mass/blob/fb403581bed2c974b3f99e7236224169da643079/docs/paper_to_code.md)与 [`configs/cycle2.json`](https://github.com/SakanaAI/mass/blob/fb403581bed2c974b3f99e7236224169da643079/configs/cycle2.json)，将 search → collect → rank → select → render → train → export 连接到下一轮。`plan` 只打印配置和训练命令。

**语言与运行条件。** 英文；真实实验需 Linux、Python 3.12、Node.js 22、uv、vLLM、模型权重与 GPU 资源。论文第一轮 SFT 示例使用 **6×H100，约 19 小时**，不含搜索与轨迹采集。合成任务会在宿主环境执行生成的命令，应使用隔离的研究环境。打包的 MLR 配置覆盖较早的 **12 任务子集**，未包含完整 107 任务配置及若干 benchmark adapter；仓库还说明了当前 RHI 参照／champion 逻辑与论文 Algorithm 1 的差异。

<a id="self-hpo"></a>

### [Self-HPO · MSR Orchard](https://github.com/MSR-Orchard/Self-HPO) · [论文](https://arxiv.org/abs/2610.22791)

**递归改进方法 · Harness 与策略交替更新。** H-step 由当前策略分析失败、提议 Harness 修改；P-step 在选定 Harness 下用 RL 训练该策略，导出的新策略再参与下一轮 H-step 提案。跟踪 Harness 与模型这两个继承对象，以及之前未解出的任务如何形成新的搜索集。

**推荐入口。** 读 [Running Self-HPO](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/README.md#running-self-hpo) → [`scripts/h_step/proposer.sh`](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/scripts/h_step/proposer.sh) → [`scripts/p_step/run_p_step.sh`](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/scripts/p_step/run_p_step.sh)，再沿 `export_policy.sh` 回到加载 `work/p_step_<round>/policy` 的模型服务。准备训练前可先比较已发布的 `harnesses/seed` 与 `harnesses/self-hpo`。默认 `PROPOSER=self` 使用当前策略；`PROPOSER=api` 对应固定外部提案器的另一种 HPO 设定。

**语言与运行条件。** 英文；Python 3.12、uv、SGLang、Docker/slime、benchmark 数据、模型权重，以及已配置的 Orchard Agentic sandbox 地址与 key。上游训练和评测使用 **8×B200**，适合作为源码阅读与研究复现路线，不是轻量本地教程。完整一轮需要配置 H-step 模型服务、候选评估与 P-step RL。

<a id="care"></a>

### [CARE](https://arxiv.org/abs/2611.02839) — 生产闭环阅读

**相关自改进机制。** 读 [§3.3 → §5 → §§6.1–6.3 → §7](https://arxiv.org/html/2611.02839v1)：区分模型与组件故障，在首个错误决策处构造修复，再学习仅教师可见的事后信息和候选晋级。当前模型提供经验并充当自教师；外部模型负责诊断，人员批准部署。本条目用于学习有外部约束的生产学习闭环。

**条件。** 英文；蒸馏与 Agent 基础。阅读不需 API。**2026-11-04** 未核验到公共复现包；复现闭环需要业务轨迹、版本化策略、仿真／质检设施和模型训练。这里不提供未经核验的最低硬件建议。

<a id="jomoha"></a>

### [JoMoHa](https://github.com/xudongwu-0/coevolve) · [论文](https://arxiv.org/abs/2611.11499)

**递归改进方法 · 双策略联合训练。** Engineer 生成可执行 Harness，Solver 在其下执行任务；两者根据共享任务结果，分别在各自生成的 token 上训练。后续 Harness 构建因此使用更新后的 Engineer，并与更新后的 Solver 配合。RL 实现、环境及验证／回退规则保持固定。

**推荐入口。** 阅读[§4 → §§5.1–5.3 → §6.2](https://arxiv.org/html/2611.11499v1)，再跟踪[成对 rollout](https://github.com/xudongwu-0/coevolve/blob/5d6c7fdbff3b65d3fbb60e68cd68b4d9042f5cf6/whale_local/sao_bridge/joint_workflow.py) → [伙伴轨迹加权](https://github.com/xudongwu-0/coevolve/blob/5d6c7fdbff3b65d3fbb60e68cd68b4d9042f5cf6/whale_local/sao_bridge/joint_updates.py) → [角色调度](https://github.com/xudongwu-0/coevolve/blob/5d6c7fdbff3b65d3fbb60e68cd68b4d9042f5cf6/whale_local/sao_bridge/joint_schedule.py)。在固定版本仓库中，先做文档提供的[离线证据核对](https://github.com/xudongwu-0/coevolve/blob/5d6c7fdbff3b65d3fbb60e68cd68b4d9042f5cf6/docs/REPRODUCE_MA_SAO.md)：

```bash
python3 -B scripts/reproduce_ma_progress.py --best97
```

只需 Python ≥3.10 与标准库，无需模型、API、GPU 或初始化子模块；脚本检查已发布文件并重算归档结果。官方档案明确选优与评估集有重叠：`best97` 是复用开发集上的 194/200，Full144 的 186/200 来自另一轮运行。该入口用于结果分析，不是一次新的独立测试。

**新实验所需条件。** 按[源码恢复](https://github.com/xudongwu-0/coevolve/blob/5d6c7fdbff3b65d3fbb60e68cd68b4d9042f5cf6/docs/REPRODUCE_MA_SAO.md#restoring-the-training-source)与[benchmark 指南](https://github.com/xudongwu-0/coevolve/blob/5d6c7fdbff3b65d3fbb60e68cd68b4d9042f5cf6/docs/BENCHMARK_IMPLEMENTATIONS.md)准备固定子模块、修改过的 AReaL、任务资产及 GPU 推理／训练环境。归档 9B 环境使用 Python 3.12、PyTorch 2.10.0+cu129 与 vLLM 0.19.1；Full144 用过两台各八张 GPU 的节点，不代表已核实的最低门槛。已发布 best97 actor 约 35.09 GiB，缺少续训所需的 critic／optimizer 状态；历史 launcher 需按自己的环境配置。

<a id="ace-rl"></a>

### [ACE-RL：Experience-Handoff Reinforcement Learning](https://arxiv.org/abs/2611.16409) · [作者仓库](https://github.com/doyoungkim-ml/ehrl)

**相关自改进机制 · 学习编写有用经验。** 在固定 ACE Harness 下，共享模型同时学习执行、反思和经验手册编辑。训练时用新的执行轨迹给候选手册分配奖励；推理时冻结权重，下一次尝试读取修改后的手册。记忆限于同一道任务，不是跨任务经验库。

**推荐入口。** 阅读 [§§2.1–2.2 → §§3.1–3.2／算法 1 → §4.2 与 §5.2](https://arxiv.org/pdf/2611.16409v1)，追踪各角色的奖励来源，再对比同一 Harness 中只训练执行者的 RL。附录 C 提供角色提示，附录 E／F.1／H 解释评测和成本口径。执行轨迹数量相同仍会多出反思／编辑调用；论文的计算量对照统计参数更新 FLOPs，不含完整生成成本。结合 [ACE 实践条目](#ace)，区分训练经验编写者与保留其输出。

**条件与发布状态。** 英文；需 RL 与 Agent 基础；阅读无需算力。[已核验仓库快照](https://github.com/doyoungkim-ml/ehrl/tree/f2d04dc4c8be112db0456b423a8518903ab80fab)只有 README 与论文，代码仍待发布，没有可运行训练入口。表 5 每次实验使用两张 H100／H200，这是作者配置，不是已核实的最低门槛。

<a id="no-second-run"></a>

### [No Second Run: Does RSI Stop at Frontier Pre-training?](https://arxiv.org/abs/2611.10719) · [801-30B 仓库](https://github.com/GAIR-NLP/801-30B)

**工程报告 · 预训练项目中的改进闭环。** 学习团队如何将长周期训练拆成较小闭环：基础设施／数据调试、后训练潜力测量，以及把经验转成可测量的数据流水线标准。共享记录保留被排除的假设与诊断，供后续工作复用；改进系统包含研究人员、Agent 和基础设施。

**推荐入口。** 阅读 [§2／表 2 → §3.3 → §4.1 → §5](https://arxiv.org/html/2611.10719v1)，再看 §8.1 的评测协议。逐个识别闭环中的试验、反馈与保留产物。比较基座模型时使用相同 SFT 协议；另列的厂商后训练模型对照用于参考后训练潜力，不是匹配训练条件的比较。报告研究的是一次完整预训练项目，不是反复执行的自主端到端训练周期。

**条件与发布状态。** 英文；需预训练与评测基础；阅读无需硬件。[已核验仓库](https://github.com/GAIR-NLP/801-30B/tree/8b5dc7dc50abf1b896afa8e0488dc081006e243b)提供报告、图表和 Tiny-SFT 数据集链接，README 仍将基座权重标为待发布；此快照没有完整训练／改进流水线。作者的总参数 30B／激活参数 3B 模型训练使用 11.8T tokens、历时三个月，适合作为研究案例阅读，不是小规模可运行教程。

<a id="esi"></a>

### [ESI](https://github.com/ZERITH-ZLab/ESI) · [论文](https://arxiv.org/abs/2611.18176)

**相关自改进机制 · 具身策略学习。** 教师纠正与学生有效动作转成下一轮机器人策略更新的回放数据。系统设计还会在 LLM 冻结时修改指南与技能；已报告的三轮 VLA 实验在策略更新间固定提示和技能目录。

**推荐入口。** 阅读 [§§3.4、4.3 → §§5.3–5.5 → §6.1](https://arxiv.org/html/2611.18176v1)，再按中文[安装说明](https://github.com/ZERITH-ZLab/ESI/blob/bc29d46f38378eb5058aeab40397f5a44c494eb2/docs/INSTALLATION.md)和[配置指南](https://github.com/ZERITH-ZLab/ESI/blob/bc29d46f38378eb5058aeab40397f5a44c494eb2/docs/CONFIGURATION.md)准备单 worker 部署模板，在仓库根目录预览：

```bash
bash scripts/eval.sh --set run.name=esi_preview --show-config
```

该命令解析配置，不启动模型、SSH 或模拟器。继续跟踪 `collect.sh` → `annotate.sh` → `data.sh` → `train.sh`，再将新 checkpoint 显式传给下一轮采集。可选的 [prompt 演化](https://github.com/ZERITH-ZLab/ESI/blob/bc29d46f38378eb5058aeab40397f5a44c494eb2/hybrid_rollout/robodojo/prompt_evolution/README.md)发布审核后的 bundle，供后续运行按 hash 选择；自动更新默认关闭。附录 C 区分采集任务集评测与迁移案例。

**运行要求。** 双语 README／中文部署指南；Linux、Python 3.11、分离的模拟器与 OpenPI 环境、固定版本 RoboDojo／Isaac Sim 5.1.0 依赖、资产、支持 RTX 渲染的 GPU、策略算力及模型账户访问。单机也通过 SSH 部署；多节点需同路径共享存储。[已发布模型](https://huggingface.co/Embodied-Self-Improvement/ESI-pi05)约 11.6 GiB。8／16 GPU 训练模板是示例，不是已核实的最低门槛。

<a id="recurir"></a>

### [RecurIR: Learning When and How to Revise Restoration Policies](https://arxiv.org/abs/2611.18006)

**递归改进方法 · 论文阅读。** 当退化条件改变时，学习到的修订算子调整工具选择、顺序、强度和图像区域。通过核验的更新同时改进修复策略及其修订机制，再指导下一轮假设发现与任务生成。图像修复工具库保持冻结，迁移与保留检查控制更新接受。

**推荐入口。** 阅读 [§§3.1–3.4 → §4.4 → §§7.3–7.4 与 8.2](https://arxiv.org/html/2611.18006v1)，沿一条条件规则跟踪匹配工具对照、定向反例、学习修订及接受过程。区分决定是否编辑方案的学习门控，与决定是否保留策略更新的验证门控。参考图像用于训练监督，推理时不依赖这些参考图像，而是估计退化条件。

**条件与发布状态。** 英文；需图像修复与策略学习基础；纯阅读。**2026-11-16** 未核验到官方实现或启动命令。§7.3 引用 MAIR 设置及共享预训练工具库；复现闭环还需修复数据、受控退化生成和修订机制训练。本目录未确认可直接使用的环境或最低硬件要求。

<a id="g-cast"></a>

### [G-CAST：受控持续自训练](https://arxiv.org/abs/2611.17814)

**相关自改进机制 · 生产训练案例。** 已接受的 checkpoint 生成轨迹，再分流至 SFT、RL 或回归监测。能力约定变化与评分错误触发可执行训练奖励的修订；通过验证的 checkpoint 与奖励版本进入后续轮次。产品需求与晋级流程仍由外部指定，人工奖励审核也是系统的一部分。

**推荐入口。** 阅读[§3／表 1 → §4 → §5／表 2–4](https://arxiv.org/html/2611.17814v1)，追踪一条轨迹如何经过分流、训练与 checkpoint 准入。区分持续更新的训练奖励和统一冻结的评测奖励，再对照新需求适应与旧需求能力保留。累积评测切片同时用于晋级，不是另行保留、从未参与选择的最终测试集。

**条件。** 英文；需 SFT／RL 与 Agent 评测基础；论文阅读。本轮未核验到官方可运行实现。研究使用 Qwen3-4B-Thinking-2507、生产查询、每题八条轨迹与版本化业务工具；阅读无需算力，复现则需要应用数据、奖励规则和训练设施。未确认公开的最低硬件配置。

<a id="basersi"></a>

### [BaseRSI](https://github.com/beita6969/BaseRSI) · [论文](https://arxiv.org/abs/2611.24578)

**相关自改进机制 · Harness 内化。** 原始 Qwen3.8-27B 提出并验证 Harness 条目。内环借助前向计算和回归，把通过的条目写入图像 patch embedding 与选定的 MLP 权重。携带上轮编辑的学生模型生成后续拟合所用的回答，拟合流程固定。发布的外环使用原始权重生成提案，最终导出的模型直接处理原始输入。

**推荐入口。** 读[§§4.1–4.3](https://arxiv.org/html/2611.24578v1#S4)，沿[流程配置](https://github.com/beita6969/BaseRSI/blob/ecafed335b96298b46a864b8004af5f0c8a8bd55/basersi/config/pipeline.yaml)从数据准备与条目准入追踪到[学生回答回放与重拟合](https://github.com/beita6969/BaseRSI/blob/ecafed335b96298b46a864b8004af5f0c8a8bd55/basersi/procedure_edit/rounds.py#L460)。安装固定版本后先浏览阶段列表：

```bash
python -m pip install .
basersi pipeline --list
```

**条件与证据。** 英文。流程预览需 Python 3.12。安装数据源依赖并准备固定版本的基准文件后，[数据阶段](https://github.com/beita6969/BaseRSI/blob/ecafed335b96298b46a864b8004af5f0c8a8bd55/README.md#running)可在不加载模型的情况下整理 640 个开发样本。完整流程另需原始 27B 权重、GPU 依赖与文档所用的 80 GB 显存卡。作者报告改进过程耗费 45.5 H800 GPU 小时，外部 API token 开销为零。测试使用同一次改进得到的权重和三个采样种子，拟合和验证与 640 个 ID、640 个 OOD 测试样本分开。公开流程覆盖权重导出与开发集验收，[编辑后权重](https://huggingface.co/beita6969/BaseRSI-27B)及[测试集](https://huggingface.co/datasets/beita6969/BaseRSI-Dataset)另行发布。[附录 D](https://arxiv.org/html/2611.24578v1#A4)

<a id="automaster"></a>

### [AutoMaster](https://github.com/RUCAIBox/AutoMaster) · [论文](https://arxiv.org/abs/2611.26510)

**相关自改进机制 · 技能引导的后训练。** 研究 Agent 为固定的教师模型设计技能，在小规模 rollout 中试验，再选取轨迹做 SFT。学生的分数与轨迹反馈给下一轮的技能设计和数据筛选。每轮学生都从同一初始权重开始训练，评测时去掉生成的技能。

**推荐入口。** 读[§§3.1–3.3 和 §5.2](https://arxiv.org/html/2611.26510v2)，结合[行为对照示例](https://github.com/RUCAIBox/AutoMaster/blob/116c295dfdb7729e8f8684d85dea867c5fd9806e/docs/method.md#behavioral-shaping-in-practice)，比较教师示范了什么、验证器又评了什么。追踪技能说明如何保留在 SFT 输入中，以及哪些助手输出用于监督。

**条件与证据。** 英文。阅读示例无需模型。评测[公开学生权重](https://huggingface.co/collections/RUC-AIBOX/automaster)可参考 [Doc2Repo 推理配置](https://github.com/RUCAIBox/AutoMaster/blob/116c295dfdb7729e8f8684d85dea867c5fd9806e/recipes/inference/README.md)，需 Python 3.11+、固定版本的 AweAgent 子模块、OpenAI 兼容模型端点或本地 SGLang 部署，以及 Docker 和基准任务资产。公开版本提供技能与推理配置，研究控制器、教师轨迹生成服务与 SFT 调度尚未公开。[表 1](https://arxiv.org/html/2611.26510v2#S4.SS2)在六组基准与模型组合上报告了相对 Vanilla SFT 的 1.42–8.99 个百分点的均值提升。两组使用相同的教师、任务池、示范条数和 SFT 配置，AutoMaster 还通过多轮试验筛选干预方案。

<a id="finevo"></a>

### [FinEvo](https://github.com/pcj-sudo/FinEvo) · [论文](https://arxiv.org/abs/2611.28239)

**相关自改进机制 · 求解器引导的课程生成。** 用新一轮 Solver 的答题结果决定哪些电子表格任务需要加难或修订，再用可执行验证器核对目标单元格、给出二值奖励。FinEvo 从选中任务收集轨迹并做同步 GRPO。论文实测了一个从挑战生成到策略学习的周期。

**推荐入口。** 先看[公开的 20 个示例](https://github.com/pcj-sudo/FinEvo/blob/c94868d3246047e4dbd04133a5e72ccc34831baa/examples/README.md)，各挑一个建模题和公式修复题，分清求解器可见的材料与验证器检查的目标。再读[§§3.2–3.3 与 §4.3](https://arxiv.org/html/2611.28239v1)，追踪任务选择、在线策略训练和留出计分。

**门槛与证据。** 双语文档。官方[发布校验](https://github.com/pcj-sudo/FinEvo/blob/c94868d3246047e4dbd04133a5e72ccc34831baa/README.md#2-validate-the-example)在 Python 3.12 下通过，核对了 20 个任务包、文件哈希和同步训练配置。该检查无需重算工作簿或调用模型。运行求解需要 Docker、LibreOffice 和模型端点，[训练指南](https://github.com/pcj-sudo/FinEvo/blob/c94868d3246047e4dbd04133a5e72ccc34831baa/training/README.md)使用 6 台各配 8 张 GPU 的节点。论文的 88 个训练任务和 22 个留出任务来自 11 份源工作簿。公开包包含两份示例工作簿及其任务。

<a id="loopengine"></a>

### [LoopEngine](https://github.com/BofangJia/LoopEngine) · [论文](https://arxiv.org/abs/2612.06147)

**相关自改进机制 · 机器人策略后训练。** 先读 §§3.2–3.4 的两个训练阶段，再看 §4.1 的同采样预算对照。第一阶段模仿成功轨迹。第二阶段将每条轨迹的二元结果与同一初始条件下的其他结果比较，参照纳入上一轮，用相对反馈做第二次更新。新版动作策略沿用同一训练流程采集下一轮轨迹。[论文 v1](https://arxiv.org/html/2612.06147v1)

**推荐入口。** 从[方法与源码地图](https://github.com/BofangJia/LoopEngine/blob/f40f7b5bf3361dbba9fe54e4c556f29e258fe302/docs/method.md)进入 [`advantage.py`](https://github.com/BofangJia/LoopEngine/blob/f40f7b5bf3361dbba9fe54e4c556f29e258fe302/loopengine/advantage.py) 和 [`loop.py`](https://github.com/BofangJia/LoopEngine/blob/f40f7b5bf3361dbba9fe54e4c556f29e258fe302/loopengine/loop.py)，追踪上一轮结果如何进入训练，以及采集与评测如何使用不同随机种子。动手可先做[公开 LIBERO 检查点评测](https://github.com/BofangJia/LoopEngine/blob/f40f7b5bf3361dbba9fe54e4c556f29e258fe302/docs/libero.md#5-evaluate-a-checkpoint)，文档使用 `python -m loopengine.loop` 加 `--rounds 0`。再看[训练配置](https://github.com/BofangJia/LoopEngine/blob/f40f7b5bf3361dbba9fe54e4c556f29e258fe302/docs/libero.md#4-run-loopengine)的十轮流程，每轮采集 8,000 条训练轨迹。

**运行门槛与证据。** 英文。仿真需要 Linux、固定版本的 OpenPI/JAX 环境、NVIDIA GPU、模型权重和仿真资产。作者在 LIBERO 上用两张 80 GB GPU，在 RoboTwin 2.0 上用八张。公开仓库与检查点覆盖 π₀.₅ 的仿真路线。**2026-12-07** 核验覆盖源码和启动说明。[环境准备](https://github.com/BofangJia/LoopEngine/blob/f40f7b5bf3361dbba9fe54e4c556f29e258fe302/README.md#installation) · [公开检查点](https://huggingface.co/collections/bofang1227/loopengine)

<a id="memory-skills"></a>

## 记忆与技能

<a id="agent-qa"></a>

### [agent-qa](https://vostride.com) · [代码](https://github.com/vostride/agent-qa)

**相关自改进机制。** 阅读面向 Web、Android 与 iOS QA 的 memidex 持久应用记忆。运行证据形成可复用事实、注意事项与操作流程的候选条目；准入门控决定后续运行可信任什么。更新对象是应用知识，而非模型权重或改进逻辑的实现。CI 仅提出候选。

**推荐入口。** 先读[记忆](https://vostride.com/docs/agent-qa/memory)与[自改进](https://vostride.com/docs/agent-qa/self-improvement)文档，再沿固定 v0.3.1 源码追踪[晋升门控](https://github.com/vostride/agent-qa/blob/2d56b09304b000034a1ab1c9a5ef2fb4c546c66e/packages/knowledge-local/src/curator/commit.ts#L1181) → [暂存文件写入](https://github.com/vostride/agent-qa/blob/2d56b09304b000034a1ab1c9a5ef2fb4c546c66e/packages/knowledge-local/src/bundle-publish.ts#L199) → [持久发布](https://github.com/vostride/agent-qa/blob/2d56b09304b000034a1ab1c9a5ef2fb4c546c66e/packages/knowledge-local/src/bundle-publish.ts#L312)。检查候选证据、准入结果与保留文件；后续运行如何获得相关记录见文档。

**语言与运行要求。** 英文；此源码阅读路线只需浏览器。实际运行需要 [Node.js ≥24](https://github.com/vostride/agent-qa/blob/2d56b09304b000034a1ab1c9a5ef2fb4c546c66e/package.json)、已配置的模型提供方及对应目标应用环境。[FSL-1.1-ALv2](https://github.com/vostride/agent-qa/blob/2d56b09304b000034a1ab1c9a5ef2fb4c546c66e/LICENSE.md)；模型／API 与环境费用另计。2026-11-07 核验来源；未安装或运行、未复现基准，也不宣称测得记忆带来的性能收益。

<a id="ace"></a>

### [ACE：Agentic Context Engineering](https://github.com/ace-agent/ace)

**相关自改进机制。** 作者的 Generator–Reflector–Curator 实现将反馈变成可复用文本经验手册。跟踪有标签样本、有用／有害计数、增量添加、验证集选优和后续复用；默认逐样本实现将整个 playbook 放入提示。

**推荐入口。** 先读[论文 §3](https://arxiv.org/html/2510.04618v3#S3)，再看 [finance CLI](https://github.com/ace-agent/ace/blob/main/eval/finance/run.py)。仓库根目录执行 `uv sync`，配置 `.env`／供应商模型后运行 `uv run python -m eval.finance.run --task_name formula --mode offline --save_path results --test_workers 1`。用 `--mode eval_only --initial_playbook_path ...` 重载保存的 `best_playbook.txt`。

**语言与运行条件。** 英文；Python ≥3.10、uv、模型 API；该路线无需训练 GPU。默认使用 SambaNova／DeepSeek-V3.1。Formula 默认处理完整的 **500/300/200** 条训练／验证／测试切分，并反复调用 API；`--test_workers 1` 限制并发，不限制样本量。如需缩小运行，在 `eval/finance/data/sample_config.json` 配置保持分离的小规模切分，并将 `--eval_steps` 设为不大于训练样本数的正整数，确保触发验证选优。当前默认操作更新计数并**新增**条目，可选 embedding 去重关闭。

<a id="voyager"></a>

### [Voyager](https://github.com/MineDojo/Voyager)

**相关自改进机制。** 将 Minecraft 执行经验变成持久化 JavaScript 技能库，由 LLM critic 判断成功后入库，再按描述检索代码用于后续任务。对比进入提示的技能片段与用于技能组合的完整可执行库。

**推荐入口。** 先读[论文 §§2.2–2.3](https://arxiv.org/html/2305.16291v2#S2.SS2)，再看[技能保存／检索](https://github.com/MineDojo/Voyager/blob/main/voyager/agents/skill.py)。按 [Getting Started](https://github.com/MineDojo/Voyager#getting-started) 运行 `Voyager(...).learn()`；也可用 README 的 `skill_library_dir='./skill_library/trial1'` 示例，在新任务中复用作者发布的技能。`resume=True` 可恢复持续学习。

**语言与运行条件。** 英文；Python ≥3.9、Node ≥16.13、正版 Minecraft Java **1.19**、Fabric **0.14.18**／模组、构建自定义模组所需 Java **17**，以及 OpenAI 聊天／嵌入 API。不微调模型，但需在本地运行游戏。经典实现采用较旧且部分未锁版的依赖与旧模型默认值；未实测全新安装／端点兼容性。

**学习练习：** 查看保存的手册或技能库，重启后加载它，再追踪它对持出样本或新任务的作用；保持模型与任务预算相近，与空状态运行作比较。[LongMemEval-V2](#longmemeval-v2) 提供独立的记忆组件对比，将这些项目接入其接口需要编写适配器。把组件准确率、保留经验带来的任务收益，以及改进流程自身的变化分开考察。

<a id="evorepair"></a>

### [EvoRepair](https://github.com/iSEngLab/Learn-from-Repair-Experience) · [论文](https://arxiv.org/abs/2605.30105)

**相关自改进机制 · 修复经验。** 从[论文 §III → §VI-A](https://arxiv.org/html/2605.30105v3)进入 [multi_turn_runner.py](https://github.com/iSEngLab/Learn-from-Repair-Experience/blob/d0d885513e750d3c5bbed183e839f0c709dfbf60/multi_turn_runner.py) 与 `expbank/`：修复 → 提取／评分经验 → 更新数据库 → 后续检索。保留的经验库在固定编排过程下演化。与 [ACE](#ace) 对照，分别观察同一实例内学习和跨漏洞迁移。

**运行入口。** 按[固定版本的安装说明](https://github.com/iSEngLab/Learn-from-Repair-Experience/blob/d0d885513e750d3c5bbed183e839f0c709dfbf60/README.md)配置经验提取与修复两组模型端点，准备嵌入模型和评测镜像。先检查限定轮数的配置：

```bash
python multi_turn_runner.py -o output_preview -n 1 --workers 1 --eval-workers 1 --dry-run
```

该命令检查配置，不执行漏洞修复。正式运行要显式指定 `-o` 和 `-n`：源码要求输出目录，省略 `-n` 会自动迭代。先用 baseline 模式生成 `turn_1/cold-start/vec_DB`，再在独立 retrieve-only 运行中通过 `--exp-db` 传入该路径。retrieve-only 虽然如此命名，每轮后仍更新经验库。[嵌入模型下载脚本](https://github.com/iSEngLab/Learn-from-Repair-Experience/blob/d0d885513e750d3c5bbed183e839f0c709dfbf60/expbank/script/download_model.py)要求模型仓库参数和 `--local-dir`；应与运行配置中的目录对齐，不能直接照抄 README 中不带参数的命令。

**条件。** 英文；[Python ≥3.10](https://github.com/iSEngLab/Learn-from-Repair-Experience/blob/d0d885513e750d3c5bbed183e839f0c709dfbf60/pyproject.toml)、API 预算、本地嵌入依赖和 Docker。完整 230 个 PatchEval 镜像的上游建议是至少 **500 GB** 可用空间；较小任务子集需要对应镜像。未核验训练 GPU 的最低要求。

<a id="specforge"></a>

### [SpecForge · ccsnow127](https://github.com/ccsnow127/SpecForge) · [论文](https://arxiv.org/abs/2610.15708)

**相关自改进机制 · 可复用行为规格。** 根据测试失败改写函数和类的自然语言描述，再用这些描述引导新代码生成。学习 Pareto 归档、考虑依赖关系的实体选择和不同失败子集如何减少修改之间的干扰。搜索规则与模型权重保持固定。

**推荐入口。** [§§2–3 → §4.5](https://arxiv.org/html/2610.15708v1) → [两阶段 README](https://github.com/ccsnow127/SpecForge/blob/5ed001d759fb5db408308c367e1ae25d238f31df/README.md) → [运行器](https://github.com/ccsnow127/SpecForge/blob/5ed001d759fb5db408308c367e1ae25d238f31df/scripts/run_specforge.py)。在该版本的虚拟环境中安装 `python -m pip install -r requirements.txt`，为文档示例设置 `OPENAI_API_KEY`：

```bash
python scripts/generate_llm_tests.py \
  --module data/deveval_plus/stocktrends/indicators.py \
  --model gpt-4o --branch-coverage 0.90
python scripts/run_specforge.py \
  --module data/deveval_plus/stocktrends/indicators.py \
  --model gpt-4o --output-dir artifacts/quickstart
```

第一阶段用参考实现筛验生成测试。确认第二阶段的 `Search-time tests` 显示 `LLM-generated`：若生成测试缺失，运行器会回退到真值测试，使搜索提前接触最终评测信息。`--no-llm-tests` 同样会让搜索与最终评测共用真值测试。查看 `nodes/` 中的规格修改与失败，再读 `result.json`／`summary.json` 中的评测和用量。

**条件。** 英文；Python、[仓库依赖](https://github.com/ccsnow127/SpecForge/blob/5ed001d759fb5db408308c367e1ae25d238f31df/requirements.txt)和模型 API 预算；未核验到明确的最低 Python 版本。该示例采用本地测试与托管推理，不训练权重；生成代码会在本地执行，应使用可丢弃的工作区。默认搜索预算为 50、宽度为 3，测试生成等其他阶段也会调用模型，因此这不是全流程费用上限。Python → Java 迁移另需 JDK／Maven。请使用此处的准确仓库，其他项目也使用 SpecForge 名称。

<a id="roboscript"></a>

### [RoboScript](https://github.com/ArcheOne-AI/RoboScript) · [论文](https://arxiv.org/abs/2611.12885)

**相关自改进机制 · 具身技能与记忆。** 固定 driver 从示范缺口中接纳可执行技能，再冻结技能集；任务演练形成 Task Memory，后续反思为新的评测块追加指导。模型权重和 driver 保持固定。

**推荐入口。** 读 [§4.1 与附录 C.2 → §§4.2、4.4、5.5](https://arxiv.org/pdf/2611.12885v1)，再看 [Mock 教程](https://github.com/ArcheOne-AI/RoboScript/blob/fad0496a773ea9fee66addf43e44af5095982b78/examples/tutorials/quickstart_mock/README.md)。从固定版本的仓库根目录运行：

```bash
uv sync --all-packages
cd examples/tutorials
uv run python -m quickstart_mock.run ../../tmp/quickstart
```

这个 CPU 示例使用 `ScriptedBrain`，不调用模型或模拟器。脚本故意让手臂保持原位，因此 `success=False` 是预期结果。检查 `events.jsonl`，学习工具可见性、动作预算和环境独立判定；这里没有运行学习过程。

继续看[技能构建门槛](https://github.com/ArcheOne-AI/RoboScript/blob/fad0496a773ea9fee66addf43e44af5095982b78/packages/methods/src/roboscript_methods/skill_builder/builder/README.md) → [RoboTwin 构建／冻结入口](https://github.com/ArcheOne-AI/RoboScript/blob/fad0496a773ea9fee66addf43e44af5095982b78/examples/simBenchmarks/RoboTwin/p1/README.md)，以及[学习阶段说明](https://github.com/ArcheOne-AI/RoboScript/blob/fad0496a773ea9fee66addf43e44af5095982b78/docs/concepts/learning.md)。对比技能接纳、记忆修改与反思；技能在任务学习前冻结。

**条件。** 英文；教程需 Python **≥3.10** 与 uv。真实技能构建另需 Linux／bubblewrap、独立环境中的指定版本 RoboTwin 2.0 模拟器、示范、cuRobo／视觉 GPU 服务，以及模型 gateway 凭据与预算。[视觉服务约 8 GiB 显存](https://github.com/ArcheOne-AI/RoboScript/blob/fad0496a773ea9fee66addf43e44af5095982b78/packages/vision/README.md)是组件占用，不是全流程最低要求。真实机器人部署代码仍在上游 TODO 清单中。

<a id="mixua"></a>

### [MixUA: Who Remembers What?](https://arxiv.org/abs/2611.10439)

**相关自改进机制 · 论文阅读。** 学习独立用户与 Agent 如何通过 Pair、User、Agent、Global 四种记忆范围共享经验。固定的写入／检索流程跨轮保留经验，并将受保护证据与可共享证据分开路由；模型权重及记忆更新程序本身不参与演化。

**推荐入口。** 先读[§§3.2–3.4 → §4 → §5.3](https://arxiv.org/html/2611.10439v1)，再读附录 C 的群体学习算法与附录 G 的披露范围矩阵。追踪一条经验从轨迹到允许读取的对象，再对比学习轮次与冻结记忆后的持出任务。CrossLearnBench 分别测量任务成功率、偏好保留和植入事实泄漏；隐私探针检验的是其定义的边界契约，不代表一般隐私保证。

**运行要求。** 英文；纯阅读，本轮未确认官方可运行实现或独立复现入口。附录 D 说明了 Linux／Python 3.12、Harbor 任务容器、多种模型／Agent 服务及 embedding 服务；这是论文实验配置，不是已核验的最低环境。准备复现前先看完整成本核算：结果表的记忆侧成本列只计 writer，其他记忆操作也会产生费用。

<a id="wikitrace"></a>

### [WikiTrace](https://github.com/yukyeongleee/wikitrace) · [论文](https://arxiv.org/abs/2611.14320)

**相关自改进机制 · 带证据链接的记忆。** 编译器从训练运行中提炼经验，为每条经验保留指向摘要和原始轨迹的链接。Agent 在后续任务中可查回证据，重新判断经验怎样适用。语料一次构建，测试时只读挂载，模型与记忆构建流程固定。

**推荐入口。** 阅读 [§§3.1、3.3–3.4 → §§4.1、4.3 → 附录 B](https://arxiv.org/html/2611.14320v1)。从一条经验追溯原始结果与工具观察，再结合[记忆布局](https://github.com/yukyeongleee/wikitrace/blob/dc06570f2fc69e20d36fede62128a806e35edfcd/src/wikitrace/memory/README.md)查看[只读挂载源码](https://github.com/yukyeongleee/wikitrace/blob/dc06570f2fc69e20d36fede62128a806e35edfcd/src/wikitrace/memory/mount.py)。按[仓库说明](https://github.com/yukyeongleee/wikitrace/blob/dc06570f2fc69e20d36fede62128a806e35edfcd/README.md#install)配置环境并安装 ALFWorld 后，从仓库根目录按官方示例运行：

```bash
uv run wikitrace build --config configs/alfworld.yaml --benchmark alfworld --suite valid-seen --trial 0
uv run wikitrace run --config configs/alfworld.yaml --benchmark alfworld --suite valid-seen --trial 0 --method wikitrace
```

**门槛与评测。** 英文。需要 Python ≥3.11、uv、Node 20、Docker、ALFWorld 数据及 OpenRouter 访问和调用预算。示例为一轮构建语料及套件评测。论文的 `valid-seen` 使用 50 个训练游戏和 101 个测试游戏。只看源码即可了解流程，无需调用模型。[分析指南](https://github.com/yukyeongleee/wikitrace/blob/dc06570f2fc69e20d36fede62128a806e35edfcd/src/wikitrace/analysis/README.md)要求方法间配对样本，以三次无记忆运行的多数结果为参照。分别核对新增成功（Gain）与原有成功的损失（Regression），再以额外的无记忆重跑估计自然波动。

<a id="altk-evolve"></a>

### [ALTK-Evolve](https://github.com/AgentToolkit/altk-evolve) · [部署研究](https://arxiv.org/abs/2611.26361)

**相关自改进机制 · 可复用的程序性记忆。** 同一模型执行任务、从训练轨迹提炼经验，并合并等价建议。后续运行注入全部指南或筛选后的子集。模型权重和提炼、合并流程保持固定。

**推荐入口。** 跟随[算术 Agent 教程](https://github.com/AgentToolkit/altk-evolve/blob/03f83be7480bf0be3f4aa6e868b832486e064718/docs/tutorials/guidelines-loop.md)，把运行轨迹记录到本地 Phoenix，同步到文件后端的命名空间，列出已存储的指南，再检查新一次运行实际收到哪些指南。这个小任务演示跨运行交接。要看效果，按[论文](https://arxiv.org/html/2611.26361v1)的 *The System* → *Measurement Setting* → *Insights 1、3、5、6* 阅读。

**条件与证据。** 英文。教程需 Python ≥3.12、uv、本地 Phoenix、embedding 后端与模型访问。用文件系统存储，无需 AppWorld 数据。研究从 AppWorld 的 train/dev 提炼经验，同时报告预先固定的全量注入规则和在 `test_normal` 选出的配置。留意指南数量、重复运行波动与每题 token。在 ACE 对照中，无记忆基线采用不同 Scaffold，绝对分差包含 Scaffold 的影响。

<a id="perplexity-skills"></a>

### [Perplexity：自改进技能](https://www.perplexity.ai/en-GB/hub/blog/self-improving-skills)

**相关自改进机制 · 生产案例。** Perplexity 的 Brain 根据会话轨迹提出流程技能修改。个人技能先核对资格与版本，再激活给后续会话使用。共享内置技能需要对失败场景和对照场景进行配对回放，再由工程师审批。后续会话复用的是保留下来的技能。

**推荐入口。** 先看图 2、4、5，再读生产与离线实验结果。通过图 5 了解配对回放如何发现目标场景以外的回退。八周随机试验报告工具调用失败和用户不满等指标，独立的离线技能对照覆盖 9 个任务族、16 个配对实例。[作者报告](https://www.perplexity.ai/en-GB/hub/blog/self-improving-skills)

**条件。** 英文，用浏览器即可阅读。报告介绍内部实现与实验。若想了解公开评测如何设计，可从作者引用的基准里选一道任务，查看其评测维度。[固定版 SkillLearnBench `726e1f7`](https://github.com/cxcscmu/SkillLearnBench/blob/726e1f79b96b0cb3d729d0e55a1c847e0b5353ae/README.md#2-evaluation-dimensions)

<a id="coevolution-projects"></a>

## 协同演化

先读 [Co-Evolution §§2.2–2.3](https://arxiv.org/html/2608.10299v1)，辨认哪些组件会变化，以及它们怎样改变彼此的学习条件。用模型 API 学习经验共享可从 **CORAL** 开始；学习环境课程可选 **JaxUED**；有多 GPU 训练条件再选 **CoMAS / R-Zero**。这些是不同机制的入口，不是必须依次完成的步骤。

综述 §3.2.1 直接讨论 CORAL 和 CoMAS；R-Zero 是本目录为 §4.1.2 选择的学习映射；JaxUED 实现了 §4.3.1 讨论的方法论文中的 ACCEL / PAIRED。这些实现仍采用人工设计的更新规则，本路线不将它们写成 §5 元协同演化的复现。

<a id="coral"></a>

### [CORAL](https://github.com/Human-Agent-Society/CORAL)

**相关自改进机制。** **共享经验；§3.2.1。** Agent 在独立 Git worktree 中改写方案，共享带分数的尝试、笔记和技能。跟踪一个 Agent 的发现怎样改变另一个 Agent 的下一次尝试；圆堆积评估器和模型权重保持固定。

**推荐入口。** 按[安装指南](https://coral.compounding-intelligence.ai/docs/getting-started/installation/)取得源码，阅读[圆堆积示例](https://github.com/Human-Agent-Society/CORAL/tree/main/examples/circle_packing)与[多 Agent 指南](https://coral.compounding-intelligence.ai/docs/guides/multi-agent/)。完成 `uv sync` 和网关配置后，在仓库根目录运行 `uv run coral start -c examples/circle_packing/task.yaml agents.count=2`。用 `coral log`、notes 和 skills 检查共享记录，结束时运行 `coral stop`（源码安装均加 `uv run` 前缀）。

**语言与运行条件。** 英文文档和中文 README；Python **3.11–3.13**、Git、`uv`、Docker 与模型 API。此示例的 `docker-opencode` 预设使用 OpenCode 和 LiteLLM 网关，须配置 `litellm_config.yaml` 的 API-key 占位符。NumPy / SciPy 评估器不需要训练 GPU；需预留两个 Agent 的模型调用与本地评估开销。

<a id="eat"></a>

### [Evolving Agent Teams（EAT）](https://github.com/caoshiyi/EAT) · [论文](https://arxiv.org/abs/2610.36848)

**相关自改进机制 · 从经验重组团队。** 监督者诊断进展停滞的原因，修改编码团队的角色、提示和执行阶段；团队产物、学习笔记与演化历史进入下一次重组，团队则在固定评测器下修改任务程序。学习持久化经验如何改变团队组织，不据此假定监督者的更新算法会改写自身。

**推荐入口。** 读[论文 §3.2 → §§4.2、4.5](https://arxiv.org/html/2610.36848v1) → [`SKILL.md` 的任务配置](https://github.com/caoshiyi/EAT/blob/737e1665eeeffd3fce35d319174f88ea4613d7aa/SKILL.md) → [`SUPERVISOR.md`](https://github.com/caoshiyi/EAT/blob/737e1665eeeffd3fce35d319174f88ea4613d7aa/agent_team/SUPERVISOR.md) → [`launch_stateless.sh`](https://github.com/caoshiyi/EAT/blob/737e1665eeeffd3fce35d319174f88ea4613d7aa/agent_team/launch_stateless.sh)，跟踪团队配置 → 执行 → 正式评测 → 反思。[Claude Code 入口](https://github.com/caoshiyi/EAT/blob/737e1665eeeffd3fce35d319174f88ea4613d7aa/README.md#get-started)为：

```text
/plugin install eat --marketplace caoshiyi/EAT
```

准备任务 Git 仓库中的 `eat/task.md` 和 `eat/eval.sh`，记录初始分数，并设置迭代上限、团队人数和美元预算。脚本的 `--persistent` 模式保留监督者会话。结合 `eat/log/TEAM_CONFIG.md`、每轮评测和 `eat/log/BUDGET.md`，将团队变化与分数、成本联系起来。

**语言与运行条件。** 英文；文档运行环境为 Linux、Claude Code 模型访问、Git、tmux 与 Python ≥3.11。EAT Gym 另需 uv、Hugging Face CLI，以及具体任务的依赖／硬件。插件命令只是安装入口，不是免模型演示；实际运行会调用模型。应使用独立任务环境：启动器关闭编码 Agent 的权限提示；上游可选的 [clean-room 配置](https://github.com/caoshiyi/EAT/tree/737e1665eeeffd3fce35d319174f88ea4613d7aa/cleanroom)另需 Linux bubblewrap 与网络白名单。

<a id="mas-loop"></a>

### [MAS-Loop](https://arxiv.org/abs/2610.38946) — 方法阅读

**递归改进方法 · 可学习的修订策略。** Orchestrator 构建多智能体图；Refiner 诊断执行轨迹，修改角色、连线或执行设置。重新执行产生奖励并训练两个策略，更新后的 Refiner 参与后续改进。RL 更新规则与任务评估器保持固定。对应[协同演化综述](../README_zh.md#coevolution-survey)；可将可学习的 Refiner 与 [EAT](#eat) 的团队修改监督者对比。

**推荐入口。** 读 [§§3.1–3.3 → 附录 B 的 Algorithm 1 → 附录 D.1](https://arxiv.org/html/2610.38946v1)：结构化修改 → 原系统／修改后系统的执行对 → 分别计算策略奖励 → 匹配执行预算的对照。

**语言与运行门槛。** 英文；多智能体与 RL 基础。**2026-11-01** 在论文与定向检索中尚未确认官方代码或可运行命令。附录 C.3 报告使用 verl、两个可训练的 Qwen3-8B 策略、冻结的 Qwen3-30B-A3B 执行模型及 **8 × H100**；这是实验配置，并非已验证的最低要求。阅读无需模型调用。

<a id="comas"></a>

### [CoMAS](https://github.com/xxyQwQ/CoMAS)

**相关自改进机制。** **独立 Agent 策略；§3.2.1。** 同伴分别求解、批评和评分，用交互奖励更新各自权重，再将新策略投入下一轮讨论。适合追踪多 Agent 交互怎样成为持久学习。

**推荐入口。** 先读[论文 §§3.1–3.3](https://arxiv.org/html/2510.08529v2#S3)，再看[训练启动器](https://github.com/xxyQwQ/CoMAS/blob/main/scripts/train_comas.sh)。按 README 建立 Python 3.10 环境、执行 `pip install -r requirements.txt`，配置 `PRETRAIN`、GPU／batch 与 W&B，在仓库根目录运行 `bash scripts/train_comas.sh`；沿 workflow → reward → controller 追踪实现。

**语言与运行条件。** 英文；RL 基础、CUDA、PyTorch / vLLM / DeepSpeed / Ray 与本地模型权重。读取仓库 `datasets/blended` 及额外评估数据。上游推荐**每 Agent 2× A100 80GB**；默认四个独立 Agent，约 **8 GPU**，不是已核实的最低需求。核心训练用本地模型，W&B 默认离线记录。

<a id="r-zero"></a>

### [R-Zero](https://github.com/Chengsong-Huang/R-Zero)

**相关自改进机制。** **自适应任务生成；§4.1.2。** 独立 Challenger 根据当前 Solver 的答案一致性学习出题；问题与多数票伪标签再用于训练 Solver，两个 checkpoint 进入后续交替轮次。跟踪任务难度与解题策略怎样相互塑造；伪标签不等于经过独立核实的答案。

**推荐入口。** 读 [Quickstart](https://github.com/Chengsong-Huang/R-Zero/blob/main/README.md) 与 [main.sh](https://github.com/Chengsong-Huang/R-Zero/blob/main/scripts/main.sh)。安装 requirements，配置 `STORAGE_PATH`、`HUGGINGFACENAME`、`tokens.json` 和评测端点。根目录入口为 `bash scripts/main.sh Qwen/Qwen3-4B-Base qwen3-4b`；运行前读[出题者启动器](https://github.com/Chengsong-Huang/R-Zero/blob/main/scripts/questioner_train_penalty.sh)和[解题者启动器](https://github.com/Chengsong-Huang/R-Zero/blob/main/scripts/solver_train.sh)。

**语言与运行条件。** 英文；进阶 Python / RL、Linux / CUDA、PyTorch **2.7.0** 与 vLLM **0.9.1**。脚本配置 **8 GPU**，未声明统一最低 Python／显存要求。需要模型／数据访问及 Hugging Face、W&B 配置；生成数据会上传到 HF 私有数据集，完整评估使用 GPT API。应在隔离训练环境中使用：Challenger 启动器含范围较宽的 `pkill python` 清理命令。

<a id="rsi-anything"></a>

### [RSI-Anything · Gen-Verse](https://github.com/Gen-Verse/RSI-Anything) · [论文](https://arxiv.org/abs/2610.13912)

**相关自改进机制 · 策略与世界模型协同改进。** 策略提出动作，世界模型预测后果，观测反馈支持持久更新。GUI 实现在固定训练与选优规则下更新两者；跟踪保留的 checkpoint 怎样参与后续交互，不据此假定更新算法会改写自身。

**推荐入口。** 读[论文 §§2.3–2.5 → 表 4](https://arxiv.org/html/2610.13912v1) → [GUI 指南](https://github.com/Gen-Verse/RSI-Anything/blob/8ba44cd73ec6f57b151ec06e2f71a0726adfb687/tasks/gui/README.md) → [`rsi.py`](https://github.com/Gen-Verse/RSI-Anything/blob/8ba44cd73ec6f57b151ec06e2f71a0726adfb687/tasks/gui/src/rsi_anything_gui/rsi.py) → [`policy_train.py`](https://github.com/Gen-Verse/RSI-Anything/blob/8ba44cd73ec6f57b151ec06e2f71a0726adfb687/tasks/gui/src/rsi_anything_gui/policy_train.py)／[`gui_world.py`](https://github.com/Gen-Verse/RSI-Anything/blob/8ba44cd73ec6f57b151ec06e2f71a0726adfb687/tasks/gui/src/rsi_anything_gui/gui_world.py)。跟踪成功动作的 SFT 与回放、浏览器状态转移及专家延续带来的世界模型更新，再看开发集如何决定是否保留新策略／模型组合。两轮候选版本均在交叉评测策略与世界模型前冻结。报告中的 selected controller 使用 `alpha=0`（策略排序），须与纯世界模型排序模式区分。

先从固定源码版本运行以下 CPU 浏览器检查，分别安装公共 CLI 和浏览器运行环境：

```bash
git clone https://github.com/Gen-Verse/RSI-Anything.git
cd RSI-Anything
git checkout 8ba44cd73ec6f57b151ec06e2f71a0726adfb687
python3.10 -m venv .venv
.venv/bin/python -m pip install -e .
python3.10 -m venv .venv-gui
.venv-gui/bin/python -m pip install -e 'tasks/gui[browser]'
.venv-gui/bin/python -m playwright install chromium
.venv/bin/rsi run --config configs/gui/smoke.json
.venv/bin/rsi report --run runs/gui-smoke
```

该检查用规则控制器在 Chromium 中操作复选框，无需模型凭证或 GPU；验证的是环境与报告流程，不是学习效果或 RSI 性能。Linux 若缺少浏览器系统库，需按 GUI 指南安装 Playwright 依赖。

**语言与运行条件。** 英文指南与中文 README。完整 GUI 训练使用 Linux、Python 3.10、CUDA，基础模型下载约 **22 GB**，还需为轨迹与 checkpoint 预留空间。默认将**三张 GPU**分配给不同角色；A800 80 GB 是记录中的环境，不是已核实的最低要求。模型获取、资源配置与完整工作流见 GUI 指南。另一条[代码修复路线](https://github.com/Gen-Verse/RSI-Anything/blob/8ba44cd73ec6f57b151ec06e2f71a0726adfb687/docs/reproduction.en.md)保持 coder 固定，其中评测入口不会更新参数。

<a id="jaxued"></a>

### [JaxUED](https://github.com/DramaCow/jaxued)

**相关自改进机制。** **环境课程；§4.3.1。** ACCEL 根据策略表现给迷宫关卡打分、保留与变异，再用形成的课程训练策略。对照生成关卡和策略迁移；之后读 PAIRED 的两个学习者与可训练环境生成器。

**推荐入口。** 取得源码并执行 `pip install -e ".[examples]"`；阅读 [Maze PLR/ACCEL](https://dramacow.github.io/jaxued/maze_plr/)，在仓库根目录运行 `WANDB_MODE=disabled python examples/maze_plr.py --use_accel`，再读 [`maze_paired.py`](https://github.com/DramaCow/jaxued/blob/main/examples/maze_paired.py)。使用当前 [`maze_plr.py`](https://github.com/DramaCow/jaxued/blob/main/examples/maze_plr.py)，避开旧 Getting Started 页已失效的 `minigid_plr.py` 路径。

**语言与运行条件。** 英文；Python / PPO / JAX 基础。包声明 Python **≥3.9**；按 [JAX 安装说明](https://docs.jax.dev/en/latest/installation.html)匹配平台与 JAX / Flax、examples 依赖。无需 LLM API，命令中关闭了 W&B。可在 CPU 上开发，但默认 ACCEL 训练约 **2.46 亿环境步**，完整运行应准备适合 RL 的计算资源；未核实最低显存与耗时。

<a id="roboevo2"></a>

### [RoboEvo²](https://github.com/kaiknower/RoboEvo2) · [论文](https://arxiv.org/abs/2611.34675)

**递归改进方法 · 机器人策略与 Harness 协同演化。** 从当前策略的失败出发搜索修复，经过验证的修复成为技能和策略训练轨迹。控制器先在匹配的开发任务上比较候选策略的独立表现，再用入选策略比较 Harness。保留的策略与 Harness 共同进入下一轮。

**推荐入口。** 先看[四阶段讲解](https://kaiknower.github.io/RoboEvo2/#method)，再读[§§3.1–3.4 → §4.1 → 附录 D](https://arxiv.org/html/2611.34675v1)。比较三条修复路线，观察来自同一起始状态的证据如何用于策略训练。读图 3 时分别看策略独立运行与 Harness 参与恢复的成绩。LIBERO-PRO 的论文结果使用 800 个留出回合。

在[固定源码版本](https://github.com/kaiknower/RoboEvo2/tree/cd0a8ee12dd9e4616d8804ef5ffed537d4f5d63d)根目录，官方配置检查只需 Python 标准库：

```bash
python -m evolution.run evolution/config.example.json --workspace runs/quickstart --check
```

**门槛与证据。** 英文，配置检查需 Python ≥3.11。实测 Python 3.12 配置检查通过，初始技能列表有 5 项。这两项检查只读取配置和第零轮工件，无需模拟器、模型或 GPU。原生运行另需兼容的模拟环境、任务资产、策略权重、示范和供规划器调用的模型客户端。[运行指南](https://github.com/kaiknower/RoboEvo2/blob/cd0a8ee12dd9e4616d8804ef5ffed537d4f5d63d/README.md#evaluation)中的配套 LIBERO-PRO 运行环境和 v8 基线地址仍是占位符。[已发布权重](https://huggingface.co/Liukaikai/RoboEvo2)需经作者审核才能访问。

<a id="adversarial-self-play"></a>

## 对抗式自博弈

先用 **OpenSpiel** 在 CPU 上观察最优响应和策略历史。研究语言模型游戏 RL 可选 **SPIRAL**；比较偏好博弈优化可选 **SPPO**。[Modern Agentic Systems §7.3](https://arxiv.org/html/2607.13104v1#S7.SS3) 直接讨论 SPIRAL；下列项目与 [Co-Evolution §3.1](https://arxiv.org/html/2608.10299v1#S3.SS1) 的联系是本目录的学习延伸，不表示该综述直接点名了全部三个实现。SPPO 是相邻的偏好博弈案例，并非两个独立训练的 Agent。

<a id="open-spiel"></a>

### [OpenSpiel：Kuhn poker NFSP](https://github.com/google-deepmind/open_spiel) — 经典自博弈

**相关自改进机制 · 自博弈前置。** 两个玩家学习 DQN 最优响应与基于 reservoir 的平均策略。观察平均策略的可利用度（面对最优响应可被利用多少），而不只看双方胜率。

**推荐入口。** 按[安装说明](https://github.com/google-deepmind/open_spiel/blob/master/docs/install.md)配置并取得示例；先在[表格型 fictitious play](https://github.com/google-deepmind/open_spiel/blob/master/open_spiel/python/examples/fictitious_play_example.py)中设置 `--game=kuhn_poker`，再于仓库根目录运行 `python3 open_spiel/python/examples/nfsp_kuhn_pytorch.py --num_train_episodes=20000 --eval_every=1000`；对照 [NFSP 源码](https://github.com/google-deepmind/open_spiel/blob/master/open_spiel/python/examples/nfsp_kuhn_pytorch.py)。

**语言与运行条件。** 英文；当前源码要求 **Python ≥3.11**，源码构建使用 CMake／C++ 编译器。NFSP 另需 PyTorch、`dm-tree`；默认 **CPU**，无需模型 API。上游默认 **300 万局**；命令中的 2 万局是本目录缩短的学习设置，不构成收敛证据。

<a id="spiral"></a>

### [SPIRAL](https://github.com/spiral-rl/spiral) — 多轮零和游戏 RL

**相关自改进机制。** 一个共享策略扮演双方，并从两方轨迹学习。观察按角色估计的优势、策略更新，以及新对手怎样改变后续经验。

**推荐入口。** 读[论文 §§4.1–4.3](https://arxiv.org/html/2506.24119v2#S4)，按 README 安装并检查 [run.sh](https://github.com/spiral-rl/spiral/blob/main/run.sh)，在仓库根目录运行 `bash run.sh`。沿角色轨迹 → OAT 优化 → vLLM 权重同步追踪。

**语言与运行条件。** 英文；Python **3.10**、CUDA、vLLM **0.8.4**、OAT **0.2.1** 与 Qwen3-4B-Base 权重。上游测试配置 **8× H100**，不是已核实的最低要求。配置 W&B 与默认 OpenRouter 评估，或修改相关设置（例如仅使用 random 对手）。训练生成游戏轨迹，数学评估还使用随仓库数据。使用这个原始本地入口；本次核验的 Tinker 启动器引用了缺失源码。

<a id="sppo"></a>

### [SPPO](https://github.com/uclaml/SPPO) — 偏好博弈自训练

**相关自改进机制。** 当前策略回答由固定 PairRM 评审比较，新 checkpoint 产生下一轮回答。对照 SPPO loss 与游戏 RL；评审器和学习规则保持固定。

**推荐入口。** 读[论文 §3.2、§§4.1–4.2](https://arxiv.org/html/2405.00675v5#S4)，按 README 安装并检查 [run_sppo_mistral.sh](https://github.com/uclaml/SPPO/blob/main/run_sppo_mistral.sh)。配置数据和上传后，在仓库根目录运行 `bash run_sppo_mistral.sh`，进入三轮流程。

**语言与运行条件。** 英文；**Python ≥3.10**、CUDA、vLLM、LLM-Blender / PairRM、Accelerate / DeepSpeed、Mistral 权重与 HF prompt 数据。脚本配置 **8 GPU／进程**，未给最低显存。核心训练无需付费 LLM API。数据阶段默认向 `UCLA-AGI` 上传私有 HF 数据集：应改成自己有权限的 namespace／token，或关闭这些调用；模型上传开关不会关闭数据上传。旧版／部分未锁定依赖未经过安装实测。

这些入口保持游戏规则或偏好评审器、训练流程固定，提供具体的自博弈学习循环；可用 [RL–RSI 导读](../README_zh.md#rl-and-rsi)辨认“改进器自身变化”还涉及哪些机制。

<a id="evaluation"></a>

## 评测

<a id="metr-acceleration"></a>

### [METR：AI 研发加速评估](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/) — 研究阅读

**评估阅读。** 这份 11 月 5 日报告评估 Anthropic 在 2026 年 10 月的研发进展。按 Key findings → Appendices: Methodology / Benchmark scores (AECI) → Limitations 阅读。区分历史、当前和反事实增长率，再将观测到的加速与归因于 AI 使用的部分分开。

**条件。** 英文；基础统计知识；无需运行环境或 API。部分底层证据未公开或被删节，因此公开报告不是完整复现包，也不是自主 RSI 的演示。

<a id="rsi-tax"></a>

### [The RSI Tax: When Recursive Self-Improvement Is Not Worth the Cost](https://arxiv.org/abs/2611.13524) — 评估阅读材料

**评估阅读材料 · 核算改进过程的额外成本。** 学习把任务准确率与总 token 消耗放在一起比较，将验证、探索和写入更新的调用都计入成本；未被采用的更新同样产生开销。论文把六种方法适配到统一在线协议，在两条任务流和两个模型底座上比较；任务先评分，之后的反馈才能更新后续状态。结论对应这些配置，不是 RSI 方法的普遍排名。

**推荐入口。** 阅读 [§§2.2–2.3 → §3 → §4 → §5.1](https://arxiv.org/html/2611.13524v1)，再看附录 A.2–A.3 中的更新周期与实现选择。对照完整成本核算和简单的反思笔记基线 SRN，沿[评测路线](learning-guide_zh.md#survey-project-map)，在相同任务顺序与预算下比较初始 Agent、轻量笔记基线和更完整的改进循环。分别记录任务执行与更新 token，保留失败尝试。产物是否在后续被使用属于描述性证据，不能直接证明它带来收益，也不能据此认定删除未使用的工作不会影响准确率。

**语言与运行门槛。** 英文；阅读论文不需要算力。本次未核实到官方复现包或独立运行入口；复现实验仍需论文所述任务环境与模型访问。本条提供阅读练习，不作为可直接运行的评测工具。

<a id="rsi-atlas"></a>

### [RSI Atlas · aniruddhaadak80/RSI](https://github.com/aniruddhaadak80/RSI)

**评测工具 · 验收门控教学。** 图解改进循环、评估和修改准入，附小型 Python 示例，适合学习接受 / 拒绝候选修改与记录历史的代码结构。

**推荐入口。** [Start With Simple Words](https://aniruddhaadak-rsi.vercel.app/docs/start) → [Python 门控示例](https://github.com/aniruddhaadak80/RSI/blob/main/engine/rsi_loop.py)。

**语言与运行条件。** 英文；示例使用 Python 3.10+ 标准库。接收外部传入的测试状态、收益和路径后作判断，不包含模型生成改动或自动执行评测。

<a id="textbook-baselines"></a>

### [Do Self-Improving Coding Agents Beat Textbook Baselines?](https://github.com/tejasvi/self-improving-agents-textbook-baselines) · [论文](https://aixiv.online/abs/2610.02812)

**评测工具 · 对照研究与结果重分析。** 将 DGM 移植实现与常规工程改进、单次重设计、空改动循环及计算量匹配的采样比较，并重新评测已发布的 DGM、ADAS Agent。学习区分搜索与选优的作用、基线质量、测试集迁移和资源预算。结论针对所测模型、任务与实现；更换模型后的评测不等于对原实验的完全复现。

**推荐入口。** 读固定版本的 [README](https://github.com/tejasvi/self-improving-agents-textbook-baselines/blob/ee6419a25590578197e9acf1565cbb8bfda4661f/README.md) → [方法](https://github.com/tejasvi/self-improving-agents-textbook-baselines/blob/ee6419a25590578197e9acf1565cbb8bfda4661f/paper/sec_methods_v2.tex) → [讨论](https://github.com/tejasvi/self-improving-agents-textbook-baselines/blob/ee6419a25590578197e9acf1565cbb8bfda4661f/paper/sec_discussion_v2.tex) → [`replay.sh`](https://github.com/tejasvi/self-improving-agents-textbook-baselines/blob/ee6419a25590578197e9acf1565cbb8bfda4661f/replay.sh)。在克隆的仓库中运行：

```bash
bash replay.sh
```

这会用已发布结果重新生成汇总、表格和图，不调用模型。解释总体分数前，先对比逐任务结果和 Agent 补丁。论文为 **aiXiv v2**；仓库标签 **v4** 指代码／数据归档，不是论文版本。aiXiv 与 arXiv 是不同平台。

**语言与运行条件。** 英文；离线重分析需要 Python 3、NumPy、SciPy 与 Matplotlib，无需 GPU 或模型 API。不同 Matplotlib 版本生成的图片字节可能不同。完整实验另需模型访问、外部 LiveCodeBench 数据、bubblewrap、上游要求的项目布局与 Agent 依赖；SWE-bench 部分需 Docker 和 swebench 2.1.0。归档没有提供完整 Agent 对话轨迹，三份依赖未公开日志的汇总以既有结果形式输入 replay。因此重分析核对的是发布结果，不会重新产生全部实验观测。

<a id="exlabel"></a>

### [ExLabel / SWE-TQ](https://github.com/ZJU-CTAG/ExLabel) · [论文](https://arxiv.org/abs/2610.39417)

**评测工具 · 持续积累评审经验。** 学习在用通过率衡量 Agent 改进之前，先检查任务与测试本身的质量。ExLabel 从有标签的训练案例保留评审经验，并检索用于后续判断；它不改写学习算法。对应[编码 Agent 综述的反馈与评测章节](../README_zh.md#coding-agents-survey)。

**推荐入口。** 读 [§2.1 → §§3.1–3.2 → §4](https://arxiv.org/html/2610.39417v1)，再看 [core/app.py](https://github.com/ZJU-CTAG/ExLabel/blob/cef7b443ce2f991f721f1975d266e286b911c1b2/core/app.py) → [core/agent/agent.py](https://github.com/ZJU-CTAG/ExLabel/blob/cef7b443ce2f991f721f1975d266e286b911c1b2/core/agent/agent.py)。追踪 `accumulation` 如何读取 `train` 并保存记忆，再看 `inference` 如何评估 `test`。判断依据是任务／补丁文本，不能替代实际执行候选解的测试。

**运行入口与门槛。** 按[固定版本配置与两阶段命令](https://github.com/ZJU-CTAG/ExLabel/blob/cef7b443ce2f991f721f1975d266e286b911c1b2/README.md)操作。需要 Python 3.12、仓库依赖、LLM／embedding 端点及 `API_KEY`／`EMBEDDER_API_KEY`。先选 `issue` 任务和 `data/SWE-bench-issue`；用 `python core/app.py --mode accumulation` 建库，再用 `--mode inference` 查询同一经验库，并补齐 README 中的数据集、模型、库路径和实验参数。仓库未附现成经验库。全新积累运行会清空目标库；`issue` 与 `test` 使用不同路径，建库与查询使用相同 embedder，修改配置后使用新实验 ID，因为输出按实例 ID 续跑。托管端点需要 API 预算，无需本地 GPU 训练；下游微调属于另一项实验。本次只核验源码与命令，未执行。

<a id="longmemeval-v2"></a>

### [LongMemEval-V2](https://github.com/xiaowu0162/LongMemEval-V2) · [论文](https://arxiv.org/abs/2605.12493)

**评测工具。** 检验保存的 Web／企业环境轨迹能否支持后续关于状态、工作流程和环境陷阱的问题。**451 道题**同时衡量答案准确率和记忆查询延迟，适合比较记忆组件；单凭分数不能认定形成了 RSI 闭环。

**推荐入口。** 先读[论文 §3.3](https://arxiv.org/html/2605.12493v1#S3.SS3)，按说明配置数据／模型端点，再对比[无检索](https://github.com/xiaowu0162/LongMemEval-V2/blob/main/evaluation/scripts/run_no_retrieval.sh)与 [RAG](https://github.com/xiaowu0162/LongMemEval-V2/blob/main/evaluation/scripts/run_rag_query_to_slice.sh)。从仓库根目录运行 `TIER=small bash evaluation/scripts/run_no_retrieval.sh --limit 5`，再以相同 limit 运行 RAG 脚本。这会选择**每个领域前 5 题**，仍需完成数据／索引准备。

**语言与运行条件。** 英文；Python ≥3.11、[公开 Apache-2.0 数据](https://huggingface.co/datasets/xiaowu0162/longmemeval-v2)（解压前约 **7.12 GB**）及模型端点。默认读者／RAG controller 为 Qwen3.5-9B；RAG 另需 Qwen3-Embedding-8B。部分题型调用付费 GPT-5.2 裁判。服务硬件取决于模型和上下文，未给最低显存。V2 评测会生成答案，没有单独导入预测文件评分的 CLI。

<a id="past-bench"></a>

### [PAST-Bench · Gen-Verse](https://github.com/Gen-Verse/PAST-Bench) · [论文](https://arxiv.org/abs/2608.04003)

**评测工具 · 跨会话改进。** 有序任务族在新会话中对照持久化开／关，结合轨迹和产物观察早期经验如何影响后续行为。学习区分偏好保留、流程复用、主动查找历史上下文与过期知识更新，为记忆组件评测补上纵向比较。

**推荐入口。** 按 [README 安装与 Smoke Test](https://github.com/Gen-Verse/PAST-Bench/blob/f8223517ae7491e776b69793d9f11e9d074ab42e/README.md)操作。安装 Hermes/Hermes+、构建 sandbox 镜像并配置 Agent／裁判 profile 后，运行一个偏好采纳任务族：

```bash
HERMES_PLUS_MECHANISMS=all past-bench evolve \
  --family memory_ability/SM01_preference_adoption \
  --agent hermes-plus --agent-profile minimax \
  --runtime local --sandbox --sandbox-tools \
  --compare-no-persistence --judge-model MiniMax-M2.7 \
  --trace-dir traces/smoke/hermes_plus_minimax_sm01
```

将 `sequence_comparison.json` 与逐任务结果、轨迹一起阅读；持久化对照有助于判断收益是否来自保留的经验，而不只看单题分数。

**语言与运行条件。** 英文；Python ≥3.11、uv、Docker、所选 Agent 集成，以及 Agent／裁判模型 API 访问。示例使用 `MINIMAX_API_KEY`，其他 profile 需相应配置。虽然上游称为 smoke test，它仍会真实调用模型。PAST-Bench 评估改进行为，不能仅凭名称认定被测 Agent 已递归改进其改进器。

<a id="clr-bench"></a>

### [CLR-Bench](https://github.com/yausankit/clr-bench) · [论文](https://arxiv.org/abs/2610.40758)

**评测工具 · 从保留反馈中学习规则。** 比较学会类别与记住已揭示成员，再用未见成员和相似非成员检验泛化。可把 [ACE](#ace) 的 playbook 更新连接到[自演化 Agent 综述的评测分支](../README_zh.md#self-evolving-agents)。

**推荐入口。** 读 [§§3–5 → §7.2](https://arxiv.org/html/2610.40758v1)，再按[双语 README](https://github.com/yausankit/clr-bench/blob/098d2a36cc9cd362ffd63208b998c30376ea3fbe/README.md) 和 [run_condition.sh](https://github.com/yausankit/clr-bench/blob/098d2a36cc9cd362ffd63208b998c30376ea3fbe/harness/run_condition.sh)追踪：练习 → 保留状态 → 测试重放。先比较 `self`、`hint` 与原始历史条件，再判断增益是否来自更新方法。

**运行入口与门槛。** Python 3.12。安装 README 依赖后，先给随附 TR1 参考程序评分：

```bash
python data/unpack_chains.py TR1
cd data/chains/TR1
python score_k1_v3.py --version 0 --program L1=controls/reference_L1.py --diagnostics
```

本地评分器执行随附参考程序，无需模型 API，也不运行 Agent 学习。[评分器 runner](https://github.com/yausankit/clr-bench/blob/098d2a36cc9cd362ffd63208b998c30376ea3fbe/data/chains/TR1/harness_k1_test/runner.py)使用本地 Python 子进程，与完整评测 Harness 的 Docker 执行分开。完整方法实验另需 Docker、上游方法依赖及 OpenAI 兼容端点，按 README 的 gateway 与 `harness/run_condition.sh` 说明启动。生成新的探针认证课程链也需要调用模型。仓库许可证仍标为待定，二次分发前应查看其条款。

<a id="selfimprove-bench"></a>

### [SelfImprove-Bench](https://github.com/theseus-labs-rsi/SelfImprove-Bench) · [论文](https://arxiv.org/abs/2611.02797)

**评测工具 · 适应后的泛化。** 读 [§§3.1–3.4 → §4.2](https://arxiv.org/html/2611.02797v1)，再看 [README](https://github.com/theseus-labs-rsi/SelfImprove-Bench/blob/99b07d7da9e2dda4bdd0b460ac58951c3c15108f/README.md)。G0 检查已遇实例上的能力保留；G1–G4 扩展到未见实例、难度、任务和能力。可配合 [ACE](#ace) 或 [HyperAgents](#hyperagents)，在相同留出任务上保留初始与演化后结果。

**推荐入口。** 按文档创建 Python **3.13.12** 环境、安装依赖后，跟读 [examples/minimal_rsi.py](https://github.com/theseus-labs-rsi/SelfImprove-Bench/blob/99b07d7da9e2dda4bdd0b460ac58951c3c15108f/examples/minimal_rsi.py)：

```bash
python -m benchmark configs/examples/minimal_rsi.json
```

示例返回固定动作、记录改进轮数，不调用模型；用于理解生命周期和状态保存，不演示学得提升。随后在 `rsi_methods/ACE/config.toml` 配置模型／后端，再进入 [Farm 实验](https://github.com/theseus-labs-rsi/SelfImprove-Bench/blob/99b07d7da9e2dda4bdd0b460ac58951c3c15108f/configs/main/farm_ace.json)：

```bash
python -m benchmark configs/main/farm_ace.json --initial
python -m benchmark configs/main/farm_ace.json
```

**条件。** 英文；真实方法需要对应后端凭证／CLI 与模型预算。Farm 主配置包含 20 个适应任务、60 个留出任务和重放，不是单次调用示例。HyperAgents 另需 Docker；AHE 需要 Linux bubblewrap 与非特权用户命名空间；Minecraft／Astray 另需 GameWorld 和 Chromium。轨迹分析也会调用模型。固定动作示例不需模型训练 GPU；完整运行前需检查各后端。

想了解随基准提供的 AHE 后端，可从[作者实现](https://github.com/china-qijizhifeng/agentic-harness-engineering/tree/182ea06e578df7b1d503eca537503c1e4c5a8a58)和[论文 v5 的 §3](https://arxiv.org/html/2604.25850v5#S3)入手。对照[轨迹分析示例](https://github.com/china-qijizhifeng/agentic-harness-engineering/blob/182ea06e578df7b1d503eca537503c1e4c5a8a58/skills/agentic-harness-engineering/references/examples/trace-sample/analysis-overview.md)和[变更清单示例](https://github.com/china-qijizhifeng/agentic-harness-engineering/blob/182ea06e578df7b1d503eca537503c1e4c5a8a58/skills/agentic-harness-engineering/references/examples/minimal-workspace/manifests/example_manifest.json)，看失败报告如何引出修改，以及清单如何记录对修改效果的预测。阅读这两个示例无需模型权限。

<a id="flex-rsi"></a>

### [Flex-RSI](https://github.com/flex-rsi/rsi-bench) · [论文](https://arxiv.org/abs/2611.08946)

**评测工具 · 分离执行器与改进器的收益。** 对比 `base`（只有执行器）、`fixed-i`（改进器修改执行器）与 `full`（改进器还可修改自身）。学习在相同模型、任务和预算下，哪些收益能够保留到留出集评测。编排器、任务定义与评测划分保持固定，测试集分数在运行结束后生成。可接在[评测学习路线](learning-guide_zh.md#survey-project-map)之后。

**推荐入口。** 阅读[论文 §§3.1–3.3 → §5.4](https://arxiv.org/html/2611.08946v1)，再看[测试指南](https://github.com/flex-rsi/rsi-bench/blob/ebff61558d15dfd0ad64f636ca8318aec0386adb/docs/testing-guide.md)与 [Harness 接口](https://github.com/flex-rsi/rsi-bench/blob/ebff61558d15dfd0ad64f636ca8318aec0386adb/docs/harness.md)。在该版本按 [README 安装说明](https://github.com/flex-rsi/rsi-bench/blob/ebff61558d15dfd0ad64f636ca8318aec0386adb/README.md)创建虚拟环境并执行 `python -m pip install -e ".[all,tasks]"`。完成任务数据准备与站点配置后，官方首轮检查命令为：

```bash
rsib run new --task <task> --model mock:finish --mode base \
  --max-rounds 1 --budget wall_hours=0.5
rsib run start <worktree> --backend local
rsib report <worktree>
```

它检查运行环境与初始方案评测，不执行模型驱动的改进；之后换成真实模型并对比三种模式。缩减预算的练习不等于标准基准结果复现。

**语言与运行门槛。** 英文；Python ≥3.11、Git ≥2.30、支持非特权用户命名空间的 Linux 沙箱、任务数据、算力配置，以及模型 API 或已登录的 Claude Code / Codex CLI。[Spatial-VSI](https://github.com/flex-rsi/rsi-bench/blob/ebff61558d15dfd0ad64f636ca8318aec0386adb/docs/tasks.md#spatial-vsi)不需要本地 GPU，但需要约 5.4 GB 数据和模型调用；其他任务另需对应 GPU／容器，标准运行可能需要 10–72 小时。代码已经公开，本次核验时结果提交渠道尚未开放。

<a id="scale-rsi-bench"></a>

### [Scale RSI Bench · scaleapi/rsi-benchmark](https://github.com/scaleapi/rsi-benchmark) · [官网](https://www.rsi-benchmark.com)

**评测工具 · AI 研发任务。** README 的四类公开样例覆盖自蒸馏、越狱鲁棒性、Agent swarm 优化与 nanoGPT 数据筛选。先学习研究任务如何规定可编辑产物、算力限制与验证方式；这些是任务样例，不能据此认定 Agent 已完成递归自改进循环。

**推荐入口。** 先读 [`samples/nano-gpt-data-curation/README.md`](https://github.com/scaleapi/rsi-benchmark/blob/d9f7dcba7412ccc99dc0d97ad92f26e40f1b2354/samples/nano-gpt-data-curation/README.md)：为固定的 30M 参数模型筛选 12M token 子集，再通过训练与留出集困惑度验证。接着读该任务的 `instruction.md` 与 `task.toml`，最后按 [Running the Benchmark](https://github.com/scaleapi/rsi-benchmark/blob/d9f7dcba7412ccc99dc0d97ad92f26e40f1b2354/README.md#running-the-benchmark) 使用 `harbor run`，填入该任务路径、Agent／模型参数与 Modal runtime。

**语言与运行条件。** 英文；Python ≥3.12、`pip install -e ".[runner]"`、Harbor、模型 API 访问与已配置的 Modal GPU sandbox。核验 README 中的任务需要 GPU，具体硬件与超时由各任务规定。只读任务合同无需算力服务。使用上面链接的 Scale 仓库／官网；`recursive-self-improvement-bench.com` 与 RSIBench-Data 是不同资源，任务数量也不同。

[12 月 2 日发布的方法说明](https://labs.scale.com/blog/rsi-bench)和[官方结果](https://labs.scale.com/leaderboard/rsi-bench)提供了样例的整体背景。公开报告覆盖 10 个领域的 45 项任务，使用隐藏测试衡量任务结果缩小了多少基线与目标之间的差距。先读评分定义，再看公开样例如何把它落实为可执行任务。

<a id="autorse"></a>

### [AutoRSE](https://github.com/Ray-Tiann/AutoRSE) · [论文](https://arxiv.org/abs/2610.37228)

**评测工具 · 推荐系统研究。** 利用六类推荐任务，分析 Agent 的提升来自训练设置、集成还是新算法。这评估研究行为；推荐器变强本身不代表研究 Agent 改进了自己。对应 [AI 研发评测路线](learning-guide_zh.md#survey-project-map)。

**推荐入口。** 读 [§§2.2–2.3 → §§3.3–3.4](https://arxiv.org/html/2610.37228v1)，再按[固定版本 README](https://github.com/Ray-Tiann/AutoRSE/blob/9711faddc2d684f15243fd0d871bb8633098d666/README.md) → [tools/run_agent.py](https://github.com/Ray-Tiann/AutoRSE/blob/9711faddc2d684f15243fd0d871bb8633098d666/tools/run_agent.py) → [运行约定](https://github.com/Ray-Tiann/AutoRSE/blob/9711faddc2d684f15243fd0d871bb8633098d666/benchmark/RUNTIME.md)阅读。先选 HSTU，追踪实验分支、公共验证集选优、预测文件与导出的来源记录。

**运行入口与门槛。** Python 3.12+。获取代码并配置依赖后，用 `python tools/run_agent.py --task hstu --agent codex --model YOUR_MODEL_ID --gpu 0 --seed 2024 --dry-run` 预览上游命令；它只打印启动计划，不执行研究。完整实验需要公共任务数据、Linux、NVIDIA GPU／兼容 CUDA 12.1 的驱动、Docker／NVIDIA Container Toolkit、Harbor 0.18.0 和模型凭据。默认研究预算为 12 小时，另加收尾时间；显存依任务而定。`tools/run_baseline.py` 支持不使用 LLM Agent 的训练，`tools/validate_submission.py` 仅检查预测格式。隐藏测试分数依赖托管评估器。本轮未能确认公开[数据集](https://huggingface.co/datasets/RayTian/AutoRSE)与[评分 Space](https://huggingface.co/spaces/RayTian/AutoRSE)可访问；有源码不代表托管服务已可完整使用。

<a id="justrua"></a>

### [JustRUA](https://github.com/ZefanW/JustRUA) · [论文](https://arxiv.org/abs/2611.16009)

**评测工具 · 机器人 Harness 受控基线。** 在同一评测集上对比完整会话历史、运动长度、经验复用与场景几何。公开策略固定模型权重，没有自改进循环；论文另行研究了五轮更新共享 Python 操作与指南的循环，最终策略不采用该技能库。通过对照学习如何识别收益来自哪个组件。

**推荐入口。** 先读[§§2.4–2.5 → §§4.2–4.3 与附录 G → §5](https://arxiv.org/html/2611.16009v1)，再看[仓库环境说明](https://github.com/ZefanW/JustRUA/blob/7429b76ffc765b9feee95e2ffb4340f09163e930/README.md#use-with-xpolicylab)与[适配器指南](https://github.com/ZefanW/JustRUA/blob/7429b76ffc765b9feee95e2ffb4340f09163e930/policy/JustRUA/README.md)。按文档将适配器安装到指定 XPolicyLab 版本并设置 `SERVER_PY`／`EVAL_PY` 后，在 XPolicyLab 根目录运行：

```bash
EVAL_ENV_TYPE=debug DEBUG_OBS_ENCODED=1 bash policy/JustRUA/eval.sh \
  RoboDojo insert_tubes no-checkpoint arx_x5 joint 0 0 0 "$SERVER_PY" "$EVAL_PY"
```

该入口检查 WebSocket 传输与 20 步关节保持循环，无需模拟器、模型账户或深度权重，不检验机器人任务求解或改进效果。随后沿 [policy.py](https://github.com/ZefanW/JustRUA/blob/7429b76ffc765b9feee95e2ffb4340f09163e930/policy/JustRUA/policy.py) 理解每次运动最多执行 20 条控制，再准备文档中的真实单任务评测。

**运行要求与结果解读。** 英文文档／双语项目页。固定版本的 [XPolicyLab 包](https://github.com/XPolicyLab/XPolicyLab/blob/6baccd57ff958570d0db1588370289ee36c8bb70/pyproject.toml)要求 Python ≥3.10。真实评测另需 RoboDojo／Isaac、机器人资产、笛卡尔规划器、兼容的 GPU／PyTorch 环境、Apple Depth Pro 权重，以及有指定 actor 访问权限的 Codex **0.153.4**；按文档单独配置代码执行的 Python 环境。论文的 111-episode 子集与官方榜单协议不同，经验实验还使用了后来计分的任务；应在该协议内比较行为与成本，不能把静态最终策略的得分提升归因于 RSI。

<a id="trust-gate"></a>

### [TRUST：带统计检验的可信递归更新](https://arxiv.org/abs/2611.10787)

**评测工具 · 更新准入方法阅读。** 学习何时保留候选 Harness 更新。TRUST 结合序贯证据、允许的损失幅度、验证样本复用修正与跨轮错误预算；LLM 根据历史上下文辅助分配预算，统计流程本身保持固定。对应[持续自改进可靠性的可选分支](learning-guide_zh.md#reliability-safety)。

**推荐入口。** 阅读[§3 → §4／算法 1 → §5／假设 1 → §6.1](https://arxiv.org/html/2611.10787v1)，再看附录 G.1 的共同协议和附录 I 的验证集过拟合案例。区分有害更新占已接受更新的期望比例，与每次更新都变好的保证；理论依赖复用偏差的上界，论文尚未给出从数据确定该上界的方法。

**条件。** 英文；需概率、假设检验和 Agent 评测基础。阅读不需 API；本轮未确认官方可运行实现。报告协议使用 HotpotQA、DROP、APPS，两种模型服务，独立的 200 题验证集／300 题测试集，以及五个 seed、每次 30 轮。这些是研究配置，不是已打包的复现入口或最低预算。

<a id="continual-arc"></a>

### [Continual-ARC](https://github.com/unifyai/continual-arc) · [论文](https://arxiv.org/abs/2611.14505)

**评测工具 · 持续技能习得。** ARC 任务隔一段时间以新实例重现。评测对请求示范和答错计费，再用相同模型和 Harness 对比保留最终状态与清空状态的同一学习器。冻结的已见任务测试衡量规则在新实例中的复用，冻结的持出测试衡量向任务流之外的任务迁移。

**推荐入口。** 先读 [§§2.1–2.4 → §§3–4](https://arxiv.org/html/2611.14505v3)，再通过[公开回放](https://continual-arc.unify.ai/runs)追踪一次任务重现。在固定版本仓库中安装核心包并重算[归档运行](https://github.com/unifyai/continual-arc/blob/513dd67f6e9b7bb1224a57d64c7f66c4e3828fea/runs/README.md#reading-them)：

```bash
python -m pip install -e .
continual-arc report runs/arc1/H-prime-agent-luna6-low-ws0
continual-arc transfer runs/arc1/H-prime-agent-luna6-low-ws0/frozen/held-out/play \
  runs/arc1/H0-prime-agent-luna6-low-fresh0/frozen/held-out-reference/play
```

先看记忆与程序库对照，再解释预算节省。评测将反馈用量计入分数，并单独记录模型与计算成本。ARC-AGI-1 的公开持出任务未进入任务流，可能已出现在模型训练中。

**运行要求。** 英文。在线回放只需浏览器。本地重算需 Python ≥3.10 与已下载的记录，无需模型调用。执行新的[基线实验](https://github.com/unifyai/continual-arc/blob/513dd67f6e9b7bb1224a57d64c7f66c4e3828fea/baselines/README.md#install)另需 Python 3.12／3.13、uv、评测数据、对应 Harness 和沙箱。模型驱动的实验需要模型服务与预算。ARC-AGI-3 另需固定版本的游戏引擎及工具包。

<a id="rsi-pdebench"></a>

### [RSI-PDEbench](https://arxiv.org/abs/2611.14949) · [项目网站](https://jeremylu916.github.io/RSI-PDE/)

**评测工具 · 协议阅读。** 学习 Agent 如何从样本识别方程类型、拟合系数并构建求解器。通过验证的求解器代码、策略文本与记忆会保留，基础模型和可执行监督器保持固定。

**推荐入口。** 阅读[§2.4 → §3.2 → §4 → §§5.4、6](https://arxiv.org/html/2611.14949v1)。将 Full（210 个测试案例）、Noisy（160 个）和 Hard-OOD（278 个）与 1,001 个案例的总库区分开。追踪候选方程残差如何用于筛选，再看公开相对误差和最终评分协议。运行中的 Agent 看不到隐藏测试反馈，但作者参考基准结果作过设计取舍，因此将报告结果视作开发阶段证据。部分美元成本来自事后停止规则回放，对应表格仍列全预算得分。

**条件。** 英文。需数值 PDE 与 Agent 评测基础。[上游环境说明](https://jeremylu916.github.io/RSI-PDE/#start)列出内置评测方案所需的 GPU 节点、bubblewrap 和模型访问。11 月 18 日，论文所链接的 GitHub 仓库和 Hugging Face 数据集 API 分别返回 404 与 401，本轮核验的入口为论文和项目网站。

<a id="repofactory"></a>

### [RepoFactory](https://huggingface.co/datasets/IQuestLab/RepoFactory) · [论文](https://arxiv.org/abs/2611.21152)

**评测工具。** 公开发布包包含 200 个演化前环境。每道任务要求 Agent 根据规格和 API 指南重建软件项目。验证器根据测试给提交的实现评分，参考实现留在求解工作区之外。[发布内容](https://huggingface.co/datasets/IQuestLab/RepoFactory/blob/efdcaa8f6ea1bfa55eed2263e39186b928c7da88/README.md#release-contents)

**推荐入口。** 按官方快速入门下载 `000001` 实例并载入配套镜像，运行 Harbor 的 `oracle` 和 `nop`。预期结果是参考实现得满分，原样工作区得零分。结合验证器日志检查结果。[固定版快速入门](https://github.com/IQuestLab/RepoFactory/blob/133f7cd998a049c94f86d420491e462456478320/README.md#quickstart)

**方法阅读。** 在 §3.2 追踪构建 Agent 如何根据验证结果与代码指标修订规格、参考实现和测试。§5.6 分开考察有效环境的恢复，以及实现范围和结构耦合对后续训练的价值。论文报告 10,159 个环境。公开文件支持验收初始任务，已核验的 GitHub 快照提供文档和图表。[论文 v2](https://arxiv.org/html/2611.21152v2#S3.SS2) · [消融实验](https://arxiv.org/html/2611.21152v2#S5.SS6)

**运行条件。** 需要支持 Linux/amd64 的 Docker、Python ≥3.12（Harbor 0.26.0） 以及 `huggingface_hub`。Oracle 与 no-op 检查无需模型调用。示例镜像归档约 720 MB，任务配置分配 2 CPU、8 GiB 内存与 20 GiB 存储。若运行求解 Agent，另需模型访问与调用预算。[实例文件](https://huggingface.co/datasets/IQuestLab/RepoFactory/tree/efdcaa8f6ea1bfa55eed2263e39186b928c7da88/instances/000001) · [Harbor 安装](https://docs.harborframework.com/getting-started/installation)

<a id="skilldiff"></a>

### [SkillDiff · How Feedback-Free Self-Evolution Reshapes Agent Skills](https://github.com/LitaoGuo/How-Self-Evolution-Reshapes-Skills) · [论文](https://arxiv.org/abs/2611.25534)

**评测工具 · 技能改写诊断。** 对比原始专家技能和未获得任务结果反馈的多轮改写。同一模型负责改写和使用，配套脚本与参考资料保持固定。作者在 87 道 SkillsBench 任务、六种模型上报告 30 轮后平均下降 14.6 个百分点。SkillDiff 标记十份仅按主题生成的草稿都未覆盖的专家条目，引导 Agent 留意这些内容。

**推荐入口。** 阅读[§§2.1–2.2 → §§3.2–3.3 → §4 与附录 C.4／E](https://arxiv.org/html/2611.25534v1)，先对照原始、改写和恢复条目的条件，再解读标记的效果。在指定版本的仓库根目录安装 `requirements.txt` 后，运行[作者的绘图命令](https://github.com/LitaoGuo/How-Self-Evolution-Reshapes-Skills/blob/db2cdbde29e752ebc9cc81817f17400b64056c40/README.md#evaluation)：

```bash
python3 -m experiments.evaluate performance
python3 -m experiments.evaluate retention
```

**条件与证据。** 中英文文档。绘图需 Python ≥3.10，读取随仓库附带的聚合 CSV，无需模型调用或 GPU。新跑 SkillsBench 需要选定的原始技能、任务资产、BenchFlow、Docker 与对应 Harness、模型访问。论文配置中，为单个模型标记一项技能要预先调用模型 21 次（1 次主题、10 次草稿、10 次评审）。[发布包](https://github.com/LitaoGuo/How-Self-Evolution-Reshapes-Skills/blob/db2cdbde29e752ebc9cc81817f17400b64056c40/EXPERIMENTS.md#data)未附原始技能和逐运行输出。

<a id="coevobench"></a>

### [CoEvoBench](https://github.com/AlibabaResearch/CoEvoBench) · [论文](https://arxiv.org/abs/2611.27116)

**评测工具 · 模型与 Harness 协同演化。** 学习研究 Agent 如何在同一预算下更新模型权重、修改 Harness，或同时改进两者。结合配对对照和 Visible、Selection、Test 的分工，区分首个可用候选带来的收益与后续反馈带来的收益。[论文 §§3.2–3.4、5.1–5.3](https://arxiv.org/html/2611.27116v1)

**推荐入口。** 先读 §15.2 的 AppWorld 示例和 §19 的评测审计。要追踪开发阶段的评估器，参考[固定版快速入门](https://github.com/AlibabaResearch/CoEvoBench/blob/d39a924c8985806933c94777d8e969d6e756262c/README.md#quickstart-no-gpu-smoke-run)，在仓库根目录运行以下命令。

```bash
uv run --locked --no-dev ceb eval --bench toy --split visible
```

**条件与证据。** 中英文文档。Toy 需 Python ≥3.11、uv、本地 Docker 和 `python:3.11-slim` 镜像，无需模型凭据或 GPU。本地跑通两个脚本生成的平方和任务（`score=1.0000`、`n_bad=0`），验证了 Toy 的评分流程。参考协议每次运行配置四张 GPU、24 小时和 100 美元教师模型额度，每个研究 Agent 与评测基准组合独立运行三次。完整实验另需评测资产、模型访问和训练环境。固定版本记录了当前 Docker/GPU 验收和最终评估仍待补齐的环节。[快速入门及实现状态](https://github.com/AlibabaResearch/CoEvoBench/blob/d39a924c8985806933c94777d8e969d6e756262c/README.md)

<a id="rsibench-infra"></a>

### [RSIBench-Infra](https://rsibench-infra.github.io/) · [论文](https://arxiv.org/abs/2611.24395)

**评测工具 · 基础设施优化。** 学习如何在 16 项推理和 4 项训练工作负载上，通过各任务的质量检查验证基础设施修改带来的吞吐提升。Lite Set 选取完整套件中同样测过的五项单 H20 推理任务。[论文 §§3–5](https://arxiv.org/pdf/2611.24395v1)

**推荐入口。** 从 Qwen3.8-27B 开始，在[公开结果浏览器](https://rsibench-infra.github.io/#results)点开 Kimi K3 的运行。先对照验证后的加速比与分析估算的性能上界（SOL）归一化分数，再查看公开轨迹。到 §5 核对作者如何估算性能上界。比较汇总指标时留意分母，Claude Opus 5.5 在完整套件 20 项中有 10 项正式得分，在 Lite 的五项中有三项。[Lite Set](https://rsibench-infra.github.io/#lite-set) · [论文 §§4–5](https://arxiv.org/pdf/2611.24395v1)

**条件与证据。** 英文论文和结果浏览器。读分数与轨迹只需浏览器。论文工作负载需要 1 至 32 个加速器。[固定版源码](https://github.com/rsibench-infra/rsibench-infra.github.io/tree/5bb554a6d622736a31cc9d711168ab8f041e3b30)公开了网站、结果数据和轨迹浏览器，[项目网站](https://rsibench-infra.github.io/#about)将评测运行器标注为即将发布。

<a id="computewise"></a>

### [ComputeWise](https://github.com/SalesforceAIResearch/computewise) · [论文](https://arxiv.org/abs/2611.31027)

**评测工具 · 实验算力效率。** 学习如何用模拟 GPU 回放已记录的作业，并在评分时区分回答所需作业、无用作业和闲置算力。固定调度 Harness 提供了衡量研究效率的对照。先读 §§4–5 的参考调度，再看 §§7.2–8 的对照结果与模拟器局限。[论文 v1](https://arxiv.org/html/2611.31027v1)

**推荐入口。** 在[公开运行记录](https://huggingface.co/datasets/Salesforce/computewise/blob/9bdd145383a7d823ca9d3125da69e04e5374e1dc/data/runs/results.jsonl)中筛选 `pkg-filter-yield`、`sonnet`、`claude-code`、模拟器 `r7`，保留有效且有 `over_ref` 读数的运行。`L0`（无辅助）和 `A5`（发布版 Harness）各三次运行，耗时中位数分别是参考调度的 1.423 倍和 1.065 倍。可填充闲置比例的中位数分别为 28.2% 和 6.8%，两组的无用 GPU 时间都为零。结合[数据卡](https://huggingface.co/datasets/Salesforce/computewise/blob/9bdd145383a7d823ca9d3125da69e04e5374e1dc/README.md)核对指标定义，解释这个例子中哪些开销发生了变化。

**条件与证据。** 英文。数据可用浏览器或 JSONL 阅读器查看，无需调用模型。归档含 45 项任务的 748 次带评分运行，包含论文九项任务之外的记录。论文部分对比的不同条件使用了不同的模拟器版本。新跑模拟实验需 Linux x86_64、支持 cgroup v2 的 Docker、`loop` 模块、Python ≥3.9、约 200 GB 可用空间及模型访问。上游命令需要 root，模拟器使用 CPU 资源。[固定版运行说明](https://github.com/SalesforceAIResearch/computewise/blob/ed097953b307f5ef8a0bc28048b21641272d804f/README.md#running-the-benchmark)

<a id="intervention-failure"></a>

### [Which Failure Does an Intervention Repair?](https://arxiv.org/abs/2611.29290) · [源码](https://github.com/Zihan-Zoe/same-skill-different-harness)

**评测工具 · 干预配对对照。** 学习如何在同一批任务实例上，每次只调整模型、Skill、执行 Harness 或推理预算中的一项。读 §2 的配对设计，读 §§4–5 的失败标签和 Skill 跨模型迁移，再看 §6 如何用少量带标签的试验选择配置。[论文 v1](https://arxiv.org/html/2611.29290v1)

**推荐入口。** 从[固定版数据集](https://huggingface.co/datasets/Zihan-Zoe/same-skill-different-harness/tree/e9b538f93a16647ddd38dd1f9bb5cf6a139fb8d9)下载 `ledger/executions.parquet`、`examples/pilot.py` 和 `examples/reproduce_pilot.py`，保留目录布局，在数据集根目录运行官方回放脚本。

```bash
python examples/reproduce_pilot.py
```

**条件与证据。** 英文。回放需要 Python、NumPy、pandas 与 PyArrow，读取 718,848 条公开执行记录，无需模型调用或 GPU。已在本地回放论文的五个评测基准子集，使用 20 个任务试选模型的得分为 57.39，始终使用 GPT-5.6-sol 的得分为 53.47。账本将本地 Qwen 推理计为零美元，未计硬件成本。发布包提供含 3,939 条记录的失败队列和冻结 Skill，未附原始运行轨迹或评测任务资产。新跑实验需要原始评测资产、模型服务或本地 vLLM，以及上游的 Python 3.10 环境。[固定版源码](https://github.com/Zihan-Zoe/same-skill-different-harness/tree/183fa2a0012e07f7e2678a3fba626bc882900454) · [数据卡](https://huggingface.co/datasets/Zihan-Zoe/same-skill-different-harness/blob/e9b538f93a16647ddd38dd1f9bb5cf6a139fb8d9/README.md)

<a id="evolink-bench"></a>

### [EvoLink-Bench](https://github.com/BUAA-Self-Evolving/EvoLink-Bench) · [论文](https://arxiv.org/abs/2611.34400)

**评测工具 · 关联任务中的跨轮学习。** 阅读 §4 和 §§5.1、5.3–5.5，对照 L1 知识与 L2 任务能力。Reset 在轮次间清除允许保留的状态，Frozen 保留状态但关闭显式轮后更新，Evolving 在适配器支持时启用更新。分开查看任务内恢复、已保存状态和后续探测任务得分。论文的 19,635 个计分位置来自不同设置下选取的评测批次。运行时版本和预算存在差异，作者将比较作为描述性结果。[论文 v1](https://arxiv.org/html/2611.34400v1) · [评测协议](https://github.com/BUAA-Self-Evolving/EvoLink-Bench/blob/110adacd7339040a12ecacd8da795d9fcbd0d21f/docs/protocol.md)

**推荐入口。** 在虚拟环境中安装[固定版源码](https://github.com/BUAA-Self-Evolving/EvoLink-Bench/blob/110adacd7339040a12ecacd8da795d9fcbd0d21f/README.md#offline-smoke-test)，运行脚本示例。打开 `runs/smoke/smoke-flow-001/summary.json`，查看首轮首次提交失败后如何重试通过，再检查工作区检查点中修正后的报告是否保留到了第二轮。

```bash
python -m pip install -e .
evolink-bench --spec examples/smoke.json --output runs/smoke
```

**条件与证据。** 中英文文档。示例需要 Python ≥3.11，无需 Docker、GPU 或模型凭据。本地两个脚本任务共交互三次、全部通过，模型调用为零，验证了重试和工作区持久化。运行原生 Agent 评测需 Linux、Docker、模型访问及对应任务和评分包。README 链接了数据下载，源码本身缺少复算论文结果表所需的版本化数据包和完整历史运行配置。[运行指南](https://github.com/BUAA-Self-Evolving/EvoLink-Bench/blob/110adacd7339040a12ecacd8da795d9fcbd0d21f/docs/running.md) · [复现范围](https://github.com/BUAA-Self-Evolving/EvoLink-Bench/blob/110adacd7339040a12ecacd8da795d9fcbd0d21f/docs/reproduction.md)

<a id="gui-harness-tax"></a>

### [Harness Tax for GUI Agents](https://arxiv.org/abs/2611.36377) · [GUI Harness² 工具包](https://github.com/MassLab-SII/Harness2)

**评测工具 · 跨 Harness 配置的稳健性。** 固定模型与桌面任务，调整动作接口、输出协议、历史保留方式和图像预算，学习区分特定配置下的收益与能够迁移到其他配置的表现。先读 §§4.1–4.3 的框架与 Harness Index，再读 §§5.3–5.4 的组件敏感性与失败机制。这个 GUI 评测工具包与 [Google Harness²](#harness2) 是不同项目。[论文 v2，2026-11-30](https://arxiv.org/html/2611.36377v2)

**推荐入口。** 在[固定版源码](https://github.com/MassLab-SII/Harness2/tree/e819323cab6d9a3c9383da34546bacf558de3763)根目录运行以下离线命令，先查看生成的动作接口定义与 `plans/main126/plan.json`，再配置桌面环境。

```bash
python -m harness2 validate
python -m harness2 prompt --format json_block --tools primitive --resolution 1280x720
python -m harness2 matrix --output plans/main126
```

将提示词中的“Example tool call”代码块保存为 `response.txt`，再运行 `python -m harness2 decode --format json_block --tools primitive --resolution 1280x720 --response response.txt`，查看解析后的动作和待执行计划。

**条件与证据。** 英文。公开发布版 1.0.0 需要 Python ≥3.10，上述离线命令仅使用标准库。本地用 Python 3.12 检查通过：包含 55 个 OSWorld 任务、126 个配置，每组运行一次时为每个模型生成 6,930 次运行计划，并成功解析官方示例。计划标记为 `execution_started: false`，本次没有运行任务或调用模型。实际评测需 Pillow、可用的 OSWorld 桌面环境、模型访问及任务完成判别模型。发布版覆盖主要配置对照，未包含论文中的校验反馈和 SFT 实验。[发布说明](https://github.com/MassLab-SII/Harness2/blob/e819323cab6d9a3c9383da34546bacf558de3763/CHANGELOG.md) · [环境配置](https://github.com/MassLab-SII/Harness2/blob/e819323cab6d9a3c9383da34546bacf558de3763/README.md#installation) · [协议与发布范围](https://github.com/MassLab-SII/Harness2/blob/e819323cab6d9a3c9383da34546bacf558de3763/docs/protocol.md)

<a id="coding-harness-tax"></a>

### [HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657) · [轨迹查看器](https://harnesstax.github.io/traces/)

**评测工具 · 编程 Harness 成本。** 读 §§3–4 的 Claude Code、Codex 与 Pi 对照、§6 的成本拆分和 §8 的组件消融。学习固定模型和任务后，如何比较成功率，以及前缀、累积上下文和模型输出各自的成本。可以和 [GUI Harness 敏感性研究](#gui-harness-tax)搭配阅读。[论文 v1](https://arxiv.org/html/2612.05657v1)

**推荐入口。** 在[公开轨迹查看器](https://harnesstax.github.io/traces/)选取同一个任务和模型，对照两种 Harness，再用附录 C 理解成本是怎样估算归因的。从单条轨迹推及整体表现前，回到 §§3–4 看重复运行及汇总对照。[公开数据](https://huggingface.co/datasets/melissapan/harnesstax/tree/3131f466576ff8f6fd746d71e36d548efbccdb76)还覆盖受控实验。

**运行门槛与证据。** 英文。浏览器入口使用已发布运行记录，无需本地环境或模型 API。运行新实验需要基准任务、Harness 和模型访问。**2026-12-07** 核验覆盖论文、查看器任务清单和数据集文件列表。

<a id="self-modification-evidence"></a>

### [Self-Modification Without Self-Improvement?](https://arxiv.org/abs/2612.04773) · [证据包](https://zenodo.org/records/24764825)

**评测工具 · 同预算下比较改进器。** 学习如何让自应用改进器与固定驱动器共享历史访问条件、嵌套资源上限和终点评测，再比较它们产生的改进。先读 §§3.1–3.6 的对照设计，再读 §6 与附录 G 的更宽预算对照。附录 J 提供一个演化后的源码示例；附录 K 区分导出数据的算术复算与作者另外提供的回放、仿真流程。[论文 v1](https://arxiv.org/html/2612.04773v1)

**推荐入口。** 下载并解压 2026-12-03 发布的 [1.0.0 版归档](https://zenodo.org/api/records/24764825/files/zenodo-evidence-release.zip/content)，在其中的 `anon-evidence/` 目录运行官方离线入口，输出目录须尚不存在：

```bash
python -B verify_package.py
python -I -B study3/recompute.py --output ../study3-recompute
python -I -B improver-example/check.py
```

对照 `study3/data/task_means.csv` 与生成的 `comparison.csv`、`summary.json`，再读 `improver-example/selected-vs-I0.diff`。数据包含 30 个区组 × 五个标签 × 六个问题。本地已通过 368 个文件的清单校验、Study 3 全部 102 项对照（表 3 的 48 项与附录 G 的 54 项），以及所选改进器的源码、选择规则和差异检查。

**条件与证据。** 英文；上述命令已用 Python 3.12 和标准库运行，无需模型调用，也不执行候选程序。这是选取部分材料的证据包：不含原始模型日志和大多数演化源码状态，附带 Harness 供源码阅读，不能直接重跑完整实验。主入口 `reproduce.py` 还需要指定版本的 NumPy、SciPy 和 pandas，本次未运行。阅读冻结计划时结合 `provenance/chronology.md`：公开哈希可以核对内容，但不能独立证明事前注册时间。

# 核验与整理记录

[English](verification.md) | **简体中文**

[资源目录](../README_zh.md) · [学习指南](learning-guide_zh.md) · [实践指南](practice-guide_zh.md)

本档案记录 **2026-10-22 至 2026-12-07** 的来源核验。每个日期小节分别说明来源、版本与核验范围。

- [近期综述覆盖表](#survey-coverage)
- [核验历史与扩展排漏](#review-log)
- [逐项资源核验记录](#verification)
- [2026-11-01：本轮补充与索引覆盖](#verification-2026-11-01)
- [2026-11-02：本轮补充与发布状态核验](#verification-2026-11-02)
- [2026-11-04：后继系统与泛化](#verification-2026-11-04)
- [2026-11-07：实验框架、运行时更新与改进测量](#verification-2026-11-07)
- [2026-11-07：agent-qa 应用记忆源码路线](#verification-agent-qa)
- [2026-11-12：Agent 包教程、具身技能与改进总成本](#verification-2026-11-12)
- [2026-11-14：优化经验、联合训练与评测基线](#verification-2026-11-14)
- [2026-11-16：具身闭环、实验基础设施与综述更新](#verification-2026-11-16)
- [2026-11-18：Agent 继承、训练环境与持续学习评测](#verification-2026-11-18)
- [2026-11-23：模块化 Harness、持久技能与模型编辑](#verification-2026-11-23)
- [2026-11-24：决策 Harness、后训练与协同演化评测](#verification-2026-11-24)
- [2026-11-25：运行时钩子、任务生成与评测证据](#verification-2026-11-25)
- [2026-11-26：机器人协同演化与纵向评测](#verification-2026-11-26)
- [2026-12-01：综述路线、GUI Harness 测量与游戏评分表演化](#verification-2026-12-01)
- [2026-12-07：机器人学习闭环、改进器证据与 Harness 成本](#verification-2026-12-07)

<a id="survey-coverage"></a>

## 近期综述覆盖表

**核验日期：2026-10-22。** “已覆盖”指本目录已收录的至少一个仓库明确链接该论文，或托管作者 PDF。下表 12 篇均已找到对应入口。2026-10-22 检查了 17 个已收录研究索引、综述配套及阅读札记仓库的 README，并检查了 Prism 论文数据。仓库列列出该范围内确认的匹配，简称链接指向对应仓库。可结合[综述阅读路线](learning-guide_zh.md#survey-reading-path)选择起点。

论文日期按行分别采用 arXiv 首次提交日期、Preprints.org 的 **Posted** 发布日期或作者标注日期。版本列记录截至本次核验能确认的最新版本；PDF 上传日期是文件历史依据，不作为论文出版日期。

| 论文 | 论文日期与口径 | 最新已核实版本／日期 | 已确认包含它的已收录仓库 |
| --- | --- | --- | --- |
| [From Existing Methods to New Research Ideas: Two Perspectives on Recursive Self-Improvement](https://github.com/Prism-Shadow/awesome-rsi/blob/main/site/public/papers/rsi-survey.pdf) | 2026-10-09（PDF 标注） | 作者 PDF 无版本号；[2026-10-14 入库](https://github.com/Prism-Shadow/awesome-rsi/commit/b19bfb7c1ac11250d179a875f483db7089cb4458) | [Prism-Shadow](https://github.com/Prism-Shadow/awesome-rsi) |
| [Recursive Self-Improvement in AI: A Survey](https://www.preprints.org/manuscript/202609.2680) | 2026-09-30（Preprints.org 发布） | v1 · 2026-09-30 | [lobehub](https://github.com/lobehub/awesome-rsi) |
| [Self-Evolving Coding Agents](https://arxiv.org/abs/2608.03392) | 2026-08-04（arXiv v1） | [v4](https://arxiv.org/abs/2608.03392v4) · 2026-09-24 | [Token-Rhythm](https://github.com/Token-Rhythm/awesome-rsi), [jacky-leng](https://github.com/jacky-leng/awesome-rsi), [asimfish](https://github.com/asimfish/awesome_rsi) |
| [The Last AI Built by Humans: Toward Genuine Recursive Self-Improvement](https://arxiv.org/abs/2609.11873) | 2026-09-10（arXiv v1） | [v3](https://arxiv.org/abs/2609.11873v3) · 2026-09-22 | [jacky-leng](https://github.com/jacky-leng/awesome-rsi), [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi), [FrontisAI](https://github.com/FrontisAI/Awesome-Self-Improving-Agents), [theseus-labs-rsi](https://github.com/theseus-labs-rsi/awesome-rsi), [asimfish](https://github.com/asimfish/awesome_rsi) |
| [Safety in Self-Evolving Agents: A Survey](https://arxiv.org/abs/2610.00093) | 2026-09-08（arXiv v1） † | [v1](https://arxiv.org/abs/2610.00093v1) · 2026-09-08 | [lobehub](https://github.com/lobehub/awesome-rsi), [xaddwell](https://github.com/xaddwell/awesome-self-evolving-agent-safety) |
| [Self-Improvement of Large Language Models: A Technical Overview and Future Outlook](https://arxiv.org/abs/2603.25681) | 2026-03-26（arXiv v1） | [v3](https://arxiv.org/abs/2603.25681v3) · 2026-09-07 | [natnew](https://github.com/natnew/awesome-recursive-self-improvement), [jacky-leng](https://github.com/jacky-leng/awesome-rsi), [Zesearch](https://github.com/Zesearch/self-improvement-llm) |
| [Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops](https://arxiv.org/abs/2607.07663) | 2026-07-08（arXiv v1） | [v2](https://arxiv.org/abs/2607.07663v2) · 2026-09-06 | [lobehub](https://github.com/lobehub/awesome-rsi), [Persdre](https://github.com/Persdre/awesome-recursive-self-improvement), [Token-Rhythm](https://github.com/Token-Rhythm/awesome-rsi), [jacky-leng](https://github.com/jacky-leng/awesome-rsi), [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi), [deepgrounding](https://github.com/deepgrounding/recursive-self-improvement), [Lee1003-lee](https://github.com/Lee1003-lee/Awesome-RSI-Research) |
| [Co-Evolution in Agentic Systems: Toward Self-Directed Evolution Beyond Human Design](https://arxiv.org/abs/2608.10299) | 2026-08-10（arXiv v1） | [v1](https://arxiv.org/abs/2608.10299v1) · 2026-08-10 | [asimfish](https://github.com/asimfish/awesome_rsi) |
| [The Path to Recursive Self-Improving Agents: Foundation, Framework, and Future Directions](https://www.preprints.org/manuscript/202608.0051) | 2026-08-03（Preprints.org 发布） | v1 · 2026-08-03 | [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi) |
| [Self-Improvements in Modern Agentic Systems: A Survey](https://arxiv.org/abs/2607.13104) | 2026-07-14（arXiv v1） | [v1](https://arxiv.org/abs/2607.13104v1) · 2026-07-14 | [lobehub](https://github.com/lobehub/awesome-rsi), [Persdre](https://github.com/Persdre/awesome-recursive-self-improvement), [Token-Rhythm](https://github.com/Token-Rhythm/awesome-rsi), [jacky-leng](https://github.com/jacky-leng/awesome-rsi), [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi), [selfimproving-agent](https://github.com/selfimproving-agent/Awesome-Self-Improving-Agents), [theseus-labs-rsi](https://github.com/theseus-labs-rsi/awesome-rsi), [Lee1003-lee](https://github.com/Lee1003-lee/Awesome-RSI-Research) |
| [Self-Improving Agents in the Era of Experience: A Survey of Self- to Meta-Evolution](https://github.com/FrontisAI/Awesome-Self-Improving-Agents/blob/main/Self_Improving_Agents.pdf) | 2026-06-25（作者发布公告／PDF） | 作者 PDF 无版本号；[2026-06-25 上传](https://github.com/FrontisAI/Awesome-Self-Improving-Agents/commit/16d81a652a75d095e67d50c8c92c61735cfccb7b) | [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi), [FrontisAI](https://github.com/FrontisAI/Awesome-Self-Improving-Agents) |
| [Towards AI That Improves Itself: A Survey of Recursive Self-Improvement](https://lee1003-lee.github.io/Awesome-RSI-Research/assets/rsi-survey.pdf) | 出版／提交日期未确认；PDF [2026-09-07 首次入库](https://github.com/Lee1003-lee/Awesome-RSI-Research/commit/f00e049ccc0288b12c787e91ccd89f8c2d0491cf) | 作者 PDF 无版本号；[当前文件更新于 2026-09-09](https://github.com/Lee1003-lee/Awesome-RSI-Research/commit/b724036d3f9e012cd30ce22773559ea32a2b432c) | [Lee1003-lee](https://github.com/Lee1003-lee/Awesome-RSI-Research) |

论文已覆盖不代表每个仓库都链接最新版：在 2026-10-22 核验时，jacky-leng 把代码 Agent 综述固定到 v1、The Last AI 固定到 v2、LLM 技术总览固定到 v1。阅读时可使用上表的版本链接。Frontis 与 Towards AI 核验的是作者托管 PDF；OpenReview 要求浏览器验证，未能确认平台是否另有更新版本。

† 对于 `2610.00093`，arXiv 的页头与版本历史均显示 **2026-09-08**，但编号前缀指向 10 月。本表保留上游日期，差异原因未确认。

<a id="survey-additions-2026-10-28"></a>

### 2026-10-28：Harness 专题综述补充

以下是本次新增的日期与覆盖记录；上方 12 篇的历史核验保持原范围。

| 论文 | 论文日期与依据 | 最新核验版本／日期 | 已确认收录的仓库 |
| --- | --- | --- | --- |
| [From Harness Optimization to Recursive Self-Improvement: A Survey of Language Model Agents](https://lucasxinyu.github.io/harness-rsi/paper/) | [Preprints.org v1](https://www.preprints.org/manuscript/202610.2293) 发布于 **2026-10-23**；作者亦保留更早的阅读稿 | [作者修订 PDF](https://github.com/LucasXinYu/harness-rsi/blob/7f846c52fe70338ee97584c33c06f7ec99f67ed5/docs/paper/Harness_RSI_Preprint_2026-10-27.pdf) 标注 **2026-10-27**，[台北时间 10-28 入库](https://github.com/LucasXinYu/harness-rsi/commit/7f846c52fe70338ee97584c33c06f7ec99f67ed5)。Preprints.org 仍为 v1，其 DOI 不标识这份修订 PDF | 本次同时收录的[作者配套仓库](https://github.com/LucasXinYu/harness-rsi)；未重新核验此前 17 个索引对该综述的覆盖 |

<a id="review-log"></a>

## 核验历史与扩展排漏

原有 51 项资源核验于 **2026-10-22**；ACE、Voyager、LongMemEval-V2、RSI Labs、WalkingLabs 前置 Notebook、STOP 与 SICA 于 **2026-10-23** 补入，同日补读相关综述段落并标注实践入口类别；**2026-10-25** 再补 Harness²、HyperAgents、Meta-Harness 与 Airbnb AHO，截至当日共 **62** 项。具体阅读范围记录在下表。新增候选先按项目身份与已有条目排重，再读详情；网站、Notebook 和仓库迁移前后的名称合并处理。读取了项目 README、推荐章节或课程页面，并对涉及实践能力的条目抽查相关代码。**未运行上游教程、调用模型或复现实验，也未逐篇复核清单内的论文。** 视频核验按下表分别覆盖官方课页、主办方介绍、可用讲义与视频元数据；未观看视频或核验逐字稿。

### 2026-10-23：RSI Labs 与 WalkingLabs 覆盖核对

截至 2026-10-23，在已收录的 **17 个索引、103 份文本文件**中，未检出两者的仓库 URL、名称及作者别名。索引范围包括七个 Awesome 清单、九个综述配套仓库及 RSI 研究札记；文件范围包括 README、选定目录数据、研究解读与 Prism 结构化论文／方法数据，不含 PDF、历史提交、Issue 或外链网站。这表示新增了该范围之外的学习入口，不代表其方法是新研究。同日将 STOP 与 SICA 整理为独立源码路线；它们与 RRSI、AgentDescent 已有[所收录索引中的直接链接](https://github.com/pinkbubblebubble/awesome-rsi/blob/c91823d6ebd9969cea3b7b05e20027988ec5308b/README.md)。

### 2026-10-25：扩展排漏

读取了已收录 17 个索引／综述／札记仓库截至当日的 README，加上 Prism 的方法、论文、资源三份结构数据，共 **20 份文本**。Meta-Harness 与 HyperAgents 已被其中的索引链接，例如 [Token-Rhythm](https://github.com/Token-Rhythm/awesome-rsi/blob/87681b460d6420f29f88bc3a2b848ddc6891dd1b/README.md#L260-L261)，但本目录缺少独立实践入口；Harness² 与 Airbnb AHO 的项目 URL、标题或论文 ID 在这些文件中未检出。这是限定范围核对，不含其他子文档、PDF、历史、Issue 或外部网站。新增条目采用原始实现；Meta-Harness 框架与 TB2 产物合并计数，新增中文报告入口仍归入 RSI 研究札记。

### 2026-10-26：实践入口与评测排漏

刷新已收录的 **17 个研究索引／综述配套／札记仓库、94 份文本**：17 份 README 与 77 份目录、结构数据、参考文献及研究札记；不含 PDF、历史提交、Issue 或外链网站。按项目名称、论文 ID 和仓库 URL 排重后，补入 Dream-RSI、MASS、Self-HPO、PAST-Bench、Scale RSI Bench 与 Beagle 六个直接实践入口。下方记录区分论文覆盖与实现入口覆盖；“未检出”仅适用于这次文本范围。固定来源与核验范围见[本轮六项记录](#verification-2026-10-26)。

### 2026-10-27：HarnessPro 实践入口

按名称、论文 ID 和仓库 URL 与本目录排重后，将 HarnessPro 补入现有 Harness 优化分支。它已出现在一个已收录索引中，本次补充直接学习与评测路线。[新增记录](#verification-2026-10-27)区分论文的演化方法与已发布的 Harness 产物、评测代码。

### 2026-10-29：团队演化、改进器继承与评测

与当前目录排重后，补入 EAT、VERSE、GEPA-Curator 和 DGM／ADAS 教科书式基线对照研究，扩充既有协同演化、Harness 与评测分支。[本轮四项记录](#verification-2026-10-29)区分近期代码封装、补充学习路线的旧研究、仅供阅读的方法与离线重算。原 12 篇综述覆盖表和各次历史快照保持不变。

<a id="verification"></a>

## 逐项资源核验记录

**快照日期：2026-10-25。** 下表保留该快照中的全部 62 项资源记录；当前资源目录与总数统一维护在 [README](../README_zh.md)。

下表记录有依据的内容变化、发布或上游自报核验时间；它们与本项目的核验日期不同，也不等同于整个领域的覆盖截止日期。提交日期按 Asia/Taipei 记载，上游直接标注的日期保留原值。

| 资源 | 内容时间与依据 | 核验阅读范围 |
| --- | --- | --- |
| Prism Awesome RSI | [2026-10-15 新增双语文章](https://github.com/Prism-Shadow/awesome-rsi/commit/6cf55d1bbe224ca1c26c2bb5c8b66e429cce220c)；[中文导读 09-20 更新](https://github.com/Prism-Shadow/awesome-rsi/commit/775a1bdbe4dc60c55cd9d32e792d36f2ec658534)。10-19 提交仅更换二维码。综述 PDF 标注 **2026-10-09**，[10-14 加入仓库](https://github.com/Prism-Shadow/awesome-rsi/commit/b19bfb7c1ac11250d179a875f483db7089cb4458)。 | README、导读源码、网站路由与资源配置；未验证筛选网站的全部交互。已读综述 PDF 摘要、目录与 §2；未确认其同行评审状态。 |
| natnew Awesome RSI | [2026-10-18 新增六项研究](https://github.com/natnew/awesome-recursive-self-improvement/commit/b30c5fd2e36fe8a1f8381444e03377bec16135a1)。 | README、Reading Paths 与新增条目的提交差异。 |
| LobeHub Awesome RSI | [2026-10-12 更新证据分层](https://github.com/lobehub/awesome-rsi/commit/874f5c331c6d2deb70954da12ef9df4b9f255ad0)；随后排序与 CI 修改未当作资料新增。 | README 的术语、入门、目录与相关提交差异。 |
| Persdre Awesome RSI | [2026-09-02 整理并澄清分类标签](https://github.com/Persdre/awesome-recursive-self-improvement/commit/cde30351387b4abd23373884e90d508f7368b5ef)。 | README 的定义、分类与学习资源。 |
| Token-Rhythm Awesome RSI | 上游自报 Last verified **2026-08-13**；[同日补充代码入口](https://github.com/Token-Rhythm/awesome-rsi/commit/87681b460d6420f29f88bc3a2b848ddc6891dd1b)。 | 英文目录与维护说明、中文精选和分类入口。 |
| Awesome Self-Improving Agents | [2026-10-19 新增 RHD 条目](https://github.com/selfimproving-agent/Awesome-Self-Improving-Agents/commit/7ffbe03841e18a21200a0384cb38f868be93bd73)。论文 v1：**2026-07-14**。 | README、README_AGENT 的分类、章节导航和评测说明，及最新条目差异。已核对原论文摘要、目录、讨论 RL 关系的 §§3.2–3.3，以及讨论 SPIRAL 的 §7.3，确认章节阅读入口。**2026-10-23** 补读讨论 ACE 的 §6.1.2 与讨论 Voyager 的 §§6.3.1–6.3.2。 |
| jacky-leng Awesome RSI | 上游核验覆盖至 **2026-10-07**；[10-08 扩充目录与六轴分类](https://github.com/jacky-leng/awesome-rsi/commit/f41e58bdf14a9a52912eefd85e10215587786c24)。 | README、TAXONOMY 与提交差异；推荐源码入口，未验证阅读网站的完整交互。 |
| pinkbubblebubble Awesome RSI | 上游自报 Last reviewed **2026-10-21**；[台北时间 10-22 新增近期资料](https://github.com/pinkbubblebubble/awesome-rsi/commit/c91823d6ebd9969cea3b7b05e20027988ec5308b)。 | 标签、Start here、Harness 和相关集合章节，以及内容提交差异。 |
| The RSI Book | [2026-07-16 新增第 3 章](https://github.com/bhavsarpratik/rsi/commit/7ce1c397323d442744be8d75ba584afca5d46afd)；8 月最新提交为页面设计更新。 | README、第 2 章、Agent 源码与配套 Notebook 的 setup / Agent 单元。 |
| Roloria/rsi-learn | [2026-09-22 加入学习站与模拟器](https://github.com/Roloria/rsi-learn/commit/64fa58065410fdc8d0c1c333f2bfc3d74019145b)。 | README、五阶段路线和模拟器引擎源码。 |
| Ashish Kumar 三篇导读 | [系列页](https://ashishkumar.ai/series/recursive-self-improvement/)与三篇正文均标注 **2026-10-11** 发布。 | 系列目录、三篇正文与篇内学习入口。 |
| learn-deepseek-harness | [2026-08-23 重组为基础 L1–L8 与进阶 L9–L10](https://github.com/Prism-Shadow/learn-deepseek-harness/commit/4c3b6492767f8af9d65a2a97776ed3bea8841aec)。 | 总 README、L1 文档 / 源码 / 依赖、L10 文档。 |
| RSI 研究札记 | [2026-09-08 为汇总报告补充与外部资源的对照](https://github.com/asimfish/awesome_rsi/commit/0dfe9b2bc99663829ca20f3c3481878d795e1865)。 | README 学习路线与综述目录、报告 10／12／32、汇总报告提交差异。报告 32 明确仅基于原论文摘要；未审校翻译或逐项复核所引实验结论。 **2026-10-25** 补读报告 13，重点为第 4 节，用作 Meta-Harness 中文衔接；作者解读与报告数值不等于独立复现。 |
| Lilian Weng Harness 研究长文 | 作者页面标注 **2026-07-04**。 | 设计模式、Harness 优化、未来挑战、基准附录与来源链接；未独立复现所引性能结果。 |
| Datawhale Hello-Agents | 第四章更新于 **2026-05-02**；Extra10 新增于 **2026-05-07**（[章节修复](https://github.com/datawhalechina/hello-agents/commit/3badb16842045cab344bcfe9e6332fb3a39b3653)、[自进化章节](https://github.com/datawhalechina/hello-agents/commit/df79520dbc5bcf62446817fdc2a3ecf67596baa2)）。 | 已读中文 Reflection 章节、配套 Python 代码、API 封装和 Extra10 四类闭环概览。示例保留内存内轨迹并依赖模型评审；未运行代码执行或持久学习实验。 |
| Datawhale Hello Generic Agent | 记忆章节更新于 **2026-04-20**，自进化章节更新于 **2026-04-22**（[记忆章节](https://github.com/datawhalechina/hello-generic-agent/commit/12f085e82f5cee337cc1c033712a7ae9f7c5eb67)、[机制章节](https://github.com/datawhalechina/hello-generic-agent/commit/33d68d2bcef6fd612270402780cc77370f5f87f7)）。 | 已读第 1/4/12 章，并对照[实现版本](https://github.com/lsdefine/GenericAgent/commit/b70079dce7d7768338a17c693f67b9d8dac541b5)核对记忆更新及索引加载代码。两个推荐章节均有实质内容，仍标为 Beta。教程依赖与现实现存在变化，安装应看实现仓库指南；未复现性能主张。 |
| GEPA / DSPy 教程 | [2025-08-14 加入 AIME 教程](https://github.com/stanfordnlp/dspy/commit/abe6487d6e2091a5a59f901a82d7e84850025d81)；[2026-08-27 补充训练 / 验证集划分说明](https://github.com/stanfordnlp/dspy/commit/2a67bcc7a53d204ae6c85eee11b73bc898819d56)。 | 两库 README、AIME Notebook 单元、GEPA optimization 指南、Python 依赖和相关提交变更；未调用模型或复现性能。 |
| TextGrad Notebook | 教程来自 2024 年；[2024-07-08 重命名为当前 Tutorial-* 路径](https://github.com/zou-group/textgrad/commit/d56d1c1cb50ffe184c46b6ef457bdcd6132c3ace)。 | README、Primitives 与 Prompt Optimization 单元、依赖文件及重命名历史；未向实际端点测试较早的模型 ID。 |
| ShinkaEvolve | [2026-04-07 更新教程示例](https://github.com/SakanaAI/ShinkaEvolve/commit/9b72c250c5c0fccff6e4d5625f4eed76c183e00e)；[07-16 在 Getting Started 中补充 Azure 配置](https://github.com/SakanaAI/ShinkaEvolve/commit/018cea578f1068cadcc617ec1369ee34b3360fe7)。 | README、Getting Started、Notebook 的环境／配置／圆堆积／结果查看单元、圆堆积运行器与评估器、包依赖及相关提交差异。 |
| OpenEvolve | [2026-10-19 修复示例评估器完整性](https://github.com/algorithmicsuperintelligence/openevolve/commit/bc366807fd05720ababd3491fbba0107bf1742e9)：函数最小化评估器从返回的坐标重新计算目标值。 | README 安装与 Quick Start；函数最小化指南、初始程序、评估器、配置及评估器修复差异。 |
| DGM | [2025-05-30（台北时间）公开核心研究循环](https://github.com/jennyzzt/dgm/commit/682eb38a3eb232f4396924cacd0a083bf1444cf8)。 | README 环境准备、依赖、外层循环及自改进／评估步骤；未独立复现链接中的实验日志与基准结果。 |
| SEAL | [2025-08-02 扩充 general-knowledge 实验并整理路径](https://github.com/Continual-Intelligence/SEAL/commit/6d9c9f9ee392c6cc618e771f399d436d190f6ca4)。 | 总 README、general-knowledge 流程、依赖、TTT server、SFT 数据构建器与训练启动脚本；未运行 GPU 实验。 |
| Agent Lightning | README 宣布于 **2026 年 8 月**发布 v1.0；[2026-08-21 整理教程路径](https://github.com/microsoft/agent-lightning/commit/5415d850af20332442fdb0662458f332c7b1e894)。 | README、安装 / Quick Start / Calc-X 文档、Python 依赖、本地启动脚本、Agent 奖励代码与 GRPO 配置。Calc-X Local Mode 符合启动脚本的工作目录要求，总 Quick Start 的写法不同；未运行训练。 |
| Stanford CS329A | 官网标为 **Autumn 2025**。 | 课程介绍、Schedule 与公开论文阅读入口。 |
| Harvard CS 2881R RSI 专题 | **2025-10-09** 归档讲与 **2026-09-24** 新一届专题。 | 官方课程页、两个讲次的阅读 / 课件 / 代码入口；未观看视频。 |
| ICLR 2026 RSI Workshop | 官网标明活动日期 **2026-04-26**。 | 官方主题、议程和 Accepted Papers 页面。 |
| Building Adaptive AI Agents | [Oracle 于 2026-08-26 宣布课程上线](https://blogs.oracle.com/developers/we-just-launched-a-new-course-on-how-to-build-adaptive-ai-agents)；课页标注更新于 **2026-08-27**。 | 官方课程介绍、课纲、学习入口、访问计划与 Oracle 介绍；未观看视频或核验 Notebook。 |
| Berkeley Advanced LLM Agents MOOC | 官方课纲标为 **Spring 2025**，Jason Weston 讲次日期为 **2025-02-03**。 | 官方课纲、阅读链接，以及讲义中自奖励、迭代优化和元奖励章节；未观看录像或核验 Lean 实验。 |
| 李宏毅 ML 2026 自我成长专题 | 官方课表分别标注 Self-Correction **2026-04-24**、Self-Improving **2026-05-08**、下集 **2026-05-22**。 | 官方课表、视频链接目标和三份 PDF 提取文本；重点读了两份自我成长讲义。未观看视频、未做课程作业；YouTube 字幕提取被登录验证拦截。 |
| 智源 2026 AI 自进化论坛 | 主办方记载论坛举行于 **2026-06-12**；官方 B 站录像上传于 **2026-06-18**。 | 主办方回顾；B 站 API 的 UP 主“智源社区”、9 个分 P、标题、时长和中文语音元数据；P3／P5 已确认，未播放或核验逐字稿。 |
| deepgrounding 综述材料 | **2026 年 7 月**冻结语料；[09-06 发布公开仓库](https://github.com/deepgrounding/recursive-self-improvement/commit/aceac9d8a8e46caa702b9651857380a4729202a7)。arXiv v2：**2026-09-06**。 | README 的复现流程与许可范围、综述分类和语料方法章节；未重新生成语料或图表。仓库稿件自述对应 v1，arXiv 则已有 v2；两者分开标注。 |
| RSI Atlas | [2026-10-22 修复冻结路径匹配](https://github.com/aniruddhaadak80/RSI/commit/f4246024469d7e7eadea7a59db64f8289e57eb2a)；Start 文档页标注 09-18。 | README、Start 页面、Python 引擎、依赖与代码差异。 |
| LLM Technical Overview / Zesearch | arXiv v3 **2026-09-07**。 | 原始摘要、目录、§4.4 与配套仓库按章节组织的阅读表。 |
| Self-Evolving Agents / CharlesQ9 | arXiv v4 **2026-01-16**。 | 原始摘要、定义、目录、评估章节导航及配套 README。**2026-10-23** 补读 §§7.1.2–7.1.4 与 §7.2.1，区分保留能力、效率与组件评测。 |
| Comprehensive Self-Evolving AI Agents / ANative-Lab | arXiv v2 **2025-08-31**。 | 摘要、PDF §3／图 3、方法与评估标题、仓库 README 及旧所有者地址跳转。 |
| Era of Experience / FrontisAI | 作者 PDF 标注 **2026-06-25**，上传于 [16d81a6](https://github.com/FrontisAI/Awesome-Self-Improving-Agents/commit/16d81a652a75d095e67d50c8c92c61735cfccb7b)；讲座举行于 **2026-08-13**，录像上传于 **2026-08-14**。 | 作者 PDF 摘要、目录与 §2；与 Modern Agentic Systems 综述不同。已核对主办方提纲与 B 站 UP 主“青稞社区”、讲者、标题、时长（71:34）和中文语音元数据；未播放或核验逐字稿。OpenReview 返回浏览器验证页。 |
| The Last AI Built by Humans / Theseus | arXiv v3 **2026-09-22**。 | 原始摘要、目录、引言／综述定位及配套阅读路线；未独立复现产业案例主张。 |
| Co-Evolution in Agentic Systems | arXiv v1 **2026-08-10**。 | 原始摘要、目录、§2 定义与三阶段分类、附录 A，以及项目映射涉及的 §§3.1／3.2.1／4.1.2／4.3.1。 |
| Self-Evolving Coding Agents | arXiv v4 **2026-09-24**。 | 原始摘要、目录、§2.3 的持久更新边界及方法／评估章节入口。 |
| Safety in Self-Evolving Agents | arXiv 记录显示 v1 **2026-09-08**。 | 原始摘要与 §2.3–2.4、仓库 README 和语料置信度说明；arXiv HTML 仅呈现部分正文，不宣称全篇核验。 |
| Towards AI That Improves Itself / Lee1003-lee | PDF [首次加入于 **2026-09-07**](https://github.com/Lee1003-lee/Awesome-RSI-Research/commit/f00e049ccc0288b12c787e91ccd89f8c2d0491cf)；[当前 PDF 更新于 **2026-09-09**](https://github.com/Lee1003-lee/Awesome-RSI-Research/commit/b724036d3f9e012cd30ce22773559ea32a2b432c)。这些是文件历史日期，论文确切出版／提交日期仍未确认。 | 作者 PDF 摘要、引言、章节结构、§3–4 与 §5.2，仓库框架及文件历史。PDF 明确链接此仓库；更名前后地址合并为一项。[OpenReview](https://openreview.net/forum?id=I3fKQbRUGy) 及 API 要求浏览器验证，未能核实提交元数据和评审状态；未独立审计引文与所引实验结果。 |
| CORAL | **2026-10-22** 对照[源码版本 0123dfb](https://github.com/Human-Agent-Society/CORAL/tree/0123dfb939b35228cf2c1fde224cd0561e727408)核验；这是审核快照，不是发布日期。 | 作者项目页、README、安装／多 Agent 文档、Python 要求、圆堆积任务／评估器、Docker 预设／网关、CLI 覆盖参数与共享状态代码；确认双 Agent 入口及 §3.2.1 对应，未调用模型或运行 Docker。 |
| CoMAS | **2026-10-22** 对照[源码版本 0d98c97](https://github.com/xxyQwQ/CoMAS/tree/0d98c9755a9f3875888b42101e3db5278d0f9805)核验。 | 官方论文 v2、README、启动器、Agent 配置、交互奖励、按 Agent 优化及权重同步；已核文档硬件配置与 §3.2.1 对应关系，未训练。 |
| R-Zero | [**2025-09-12** 更新 main.sh](https://github.com/Chengsong-Huang/R-Zero/commit/3fa29ff74c2b8062113635b278e7bd4ce0f258a2)；**2026-10-22** 回读当前文件。 | 官方论文摘要、README、交替循环、两类启动器、一致性奖励、Solver 服务、伪标签筛选／上传、依赖与 GPT 复核；§4.1.2 是目录学习映射，未训练、上传数据或调用 API。 |
| JaxUED | **2026-10-22** 对照[源码版本 0f8f128](https://github.com/DramaCow/jaxued/tree/0f8f1284677375b889e4f13a32c9617cd009f8c4)核验。 | 作者论文、README、包依赖、Maze ACCEL／PAIRED 代码及参数文档、上游关闭 W&B 的设置；综述讨论方法论文，JaxUED 是本目录选择的实现。已避开旧 Getting Started 的失效路径，未安装或训练。 |
| OpenSpiel | **2026-10-22** 对照[源码版本 b2e0bc3](https://github.com/google-deepmind/open_spiel/tree/b2e0bc36c352b1b579a6d4403b8a60482695553c)核验。 | 安装／包依赖、fictitious play 与 PyTorch NFSP 示例、DQN／NFSP 代码、参数、默认 CPU 及可利用度评估。缩短训练局数是本目录的学习建议；未安装或训练。 |
| SPIRAL | **2026-10-22** 对照[源码版本 068b06f](https://github.com/spiral-rl/spiral/tree/068b06f6afce2e45ae3eb5d8bf677e9d69c83642)核验。 | 官方论文 v2、README、本地启动器、双方轨迹、角色条件优势、OAT 0.2.1 优化／权重同步与默认评估。Tinker 启动器引用缺失源码，推荐原始本地入口。未训练或调用 API。 |
| SPPO | **2026-10-22** 对照[源码版本 5e61c4e](https://github.com/uclaml/SPPO/tree/5e61c4e90822fe526d8bbe1a50a6e85a85c30911)核验。 | 官方论文 v5、README、三轮脚本、生成／固定 PairRM 评分、SPPO loss、训练配置与无条件数据上传调用。区分核心训练、模型上传开关和数据上传；未安装、训练或上传。 |
| Schmidhuber: RSI Since 1987 | 作者页面标注 **Technical Note IDSIA-9-26，2026 年 9 月**；链接的自修改策略章节发表于 **1997 年**。 | 作者笔记 §§2／7 与原章节摘要／基本概念。未独立审计历史优先权主张，定义和历史叙述明确归于作者观点。 |
| DiscoRL | [Nature 记录](https://www.nature.com/articles/s41586-025-09761-x)：首发 **2025-10-22**；version of record **2025-11-26**。 | 作者项目页与论文 Figure 1、Discovery method、Meta-optimization、Generalization。核对训练 Agent 与学习其更新规则的区别；未审计代码及复现配置。 |
| ScienceBuddy | [arXiv v1](https://arxiv.org/abs/2609.17523v1)，**2026-09-15**；核验时仅列出此版本。 | 原始摘要、§§2.3–2.5／Algorithm 1 与 §4.2。核对交替 Harness 改进／模型 RL，以及保持固定的辅助编辑器／GRPO 规则；未复现产品、代码或实验。 |
| ACE | **2026-10-23** 核验[源码版本 82709de](https://github.com/ace-agent/ace/tree/82709de050e1db6e6ef2f07bcb0393560b94992a)；arXiv v3 **2026-03-29**。 | 作者仓库／论文对应、Apache-2.0 许可、依赖、Formula CLI／数据、逐样本更新、计数／ADD 行为、按验证集选优保存及只评测重载。未安装、调用模型或复现性能；未运行可选去重与 AppWorld。 |
| Voyager | **2026-10-23** 核验[源码版本 55e45a8](https://github.com/MineDojo/Voyager/tree/55e45a880755d0c8c66ca7fb5fe7962ac8974f89)（**2023-07-27**）；论文 v2 **2023-10-19**。 | 作者论文／仓库、MIT 许可、安装与随库技能示例、Python／Node／游戏／模组依赖、技能管理器、critic、学习／推理流程、持久化和检索。未实测旧依赖／模型兼容性；未调用 API 或运行游戏。 |
| LongMemEval-V2 | 论文 v1 **2026-05-12**；[核验源码版本 2cc8c54](https://github.com/xiaowu0162/LongMemEval-V2/tree/2cc8c540bdb87fe6761629b585e727e1c4704520)日期为 **2026-08-10**（台北时间）。 | 于 **2026-10-23** 核对 README、公开数据卡／访问元数据与 Apache-2.0 许可、环境、基线脚本、参数、答案生成／评分流程及论文 §§3.3／5.2。未下载完整数据、调用模型、安装或运行评测。 |
| RSI Labs | 作者[讲解](https://blog.weili.me/posts/recursive-self-improvement-part-1-a-simple-toy-example)标注 **2026-10-05**；[核验源码快照 f784f51](https://github.com/weilinear/rsi_labs/tree/f784f511c3a6e61551188a34eb253ef6e91090fc)日期为 **2026-10-07**（台北时间）。 | **2026-10-23** 核对 README、讲解、餐费 Notebook 的配置、工具检查、改进器自修改、验收与留出诊断单元；区分该原型与后续固定改进器实验。未调用 API 或验证 Colab 运行环境。 |
| WalkingLabs 前置 Notebook | [核验快照 92cd3b2](https://github.com/walkinglabs/self-improving-agent-notebook/tree/92cd3b2f9850f5021e46fa9cca0438a58d353b03)日期为 **2026-10-01**；这是源码快照日期，不是课程发布日期。 | **2026-10-23** 阅读 README、依赖文件与 L07 全部单元，确认真实 API 代码生成、固定设计器、教学算术差错率及内核内 archive。requirements 文件未列 Jupyter / ipykernel。不据此宣称全课已验证；未运行 Notebook。 |
| STOP | [论文](https://arxiv.org/abs/2310.02304)：v1 **2023-10-03**，最新 v3 **2024-08-16**；核验[源码版本 0d6780c](https://github.com/microsoft/stop/tree/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4)，日期 **2023-12-22**（台北时间）。 | **2026-10-23** 核对官方 README、种子改进器、公开／实际元效用、候选接受、动态重载、配置、API 包装与执行保护；区分 scaffold 递归编辑、模型权重更新与每轮性能必升。未安装依赖、执行代码或调用 API。 |
| SICA | [论文](https://arxiv.org/abs/2504.15228)：v1 **2025-04-21**，最新 v2 **2025-05-16**；核验原版[源码版本 ed8275d](https://github.com/MaximeRobeyns/self_improving_coding_agent/tree/ed8275dca4d3c5dbf77229964351fe9b424797dc)，日期 **2025-04-24**（台北时间）。 | **2026-10-23** 核对 README／构建配置、评测循环、父代与改进器分别选择、归档模块命令与相对导入、元改进工具、评分保存、模型配置与实际 CLI 参数。未构建 Docker、调用模型或运行 benchmark；未测试旧模型的可用性。 |
| Harness² | [论文](https://arxiv.org/abs/2610.14224) v1 **2026-10-09**，为当前唯一版本；核验[源码 1cfe254](https://github.com/google-research/harness2/tree/1cfe254e8d25b15f37048c3730134686abe60335)，**2026-10-14**（台北时间）。 | **2026-10-25** 核对官方论文／代码对应、论文 §2、依赖、Setup／Experiments、Demo、调度器、经验库、上下文与递归代码。区分固定演示与模型驱动的经验库复用，确认缺少 `.env.example`；未运行演示、benchmark 或模型。 |
| HyperAgents | [论文](https://arxiv.org/abs/2603.19461) v1 **2026-03-19**，为当前唯一版本；核验[源码 59a68f6](https://github.com/facebookresearch/HyperAgents/tree/59a68f672dfb92c74aeb7e61535d776fb36e172d)，**2026-04-15**（台北时间）。 | **2026-10-25** 核对 README／许可、环境与领域数据、生成循环、父代补丁应用、元 Agent 调用、受保护领域代码恢复、Docker 配置和 CLI 参数。未安装、构建容器、调用模型或运行评测。 |
| Meta-Harness | [论文](https://arxiv.org/abs/2603.28052) v1 **2026-03-30**，为当前唯一版本；核验主框架[源码 8123cca](https://github.com/stanford-iris-lab/meta-harness/tree/8123ccabe2b19fa1123090b2e5f1bacc20963ce8)，**2026-10-02**（台北时间）。 | **2026-10-25** 核对作者论文／框架／产物仓库链接、文本分类 README、依赖、模型配置、提案器包装、内外循环、评测与最终封存。独立 TB2 产物合并计数，未审计其完整运行环境；未调用模型或复现实验。 |
| Airbnb AHO | [论文](https://arxiv.org/abs/2609.05736)：v1 **2026-09-04**，最新 v2 **2026-09-09**；[首个公开源码 0d7652b](https://github.com/airbnb/agent-harness-optimizer/tree/0d7652b42296c8df07532fa3787fc956250741e7)，**2026-08-31**（台北时间）。 | **2026-10-25** 核对论文／官方仓库对应、§§3–4、README、依赖、BFCL 数据布局、CLI、BetterHarness 提案／验收／保存、中间件范围与 scorecard 启用条件。未安装、调用模型或运行 benchmark。 |

<a id="verification-2026-10-26"></a>

### 2026-10-26：新增实践入口

以下六项按 **2026-10-26** 的上游来源核验；新增记录不改变上方 2026-10-25 历史快照。“最新版本”指本次核验时列出的版本。已读文档与所列源码，**未安装这些项目、调用模型、训练或复现实验**；完整运行条件集中在[实践指南](practice-guide_zh.md)。

| 资源 | 日期与固定来源 | 核验阅读范围 | 已收录索引中的覆盖情况 |
| --- | --- | --- | --- |
| [Dream-RSI](practice-guide_zh.md#dream-rsi) | [论文](https://arxiv.org/abs/2609.14858)：v1 **2026-09-14**，最新 [v2](https://arxiv.org/abs/2609.14858v2) **2026-10-06**；官方[源码 8ec35bd](https://github.com/google-research/dream-rsi/tree/8ec35bd2538220517ce1bfca4282db21b8c518db)。 | README、任务配置、启动脚本，以及 `orchestrate.py` 的探索／回放／策略选优。核对保留的探索策略如何进入下一轮；基础 coding agent 与评测器保持固定。dry-run 检查配置和凭证，不运行改进。 | 名称／论文命中 4 个仓库：[Prism-Shadow](https://github.com/Prism-Shadow/awesome-rsi/blob/2b2ddc085be7d62613140ac74964b2f00997b6f1/README.md#L125), [jacky-leng](https://github.com/jacky-leng/awesome-rsi/blob/f1888cd25e2dc6150e5c300046598d789b03ceda/README.md#L259), [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md#L149), [theseus-labs-rsi](https://github.com/theseus-labs-rsi/awesome-rsi/blob/74ee83ec39ae5653d1ff3a151f78042a7774c9a4/README.md#L70)。所查文本未出现新的 `google-research/dream-rsi` URL；旧作者页面现已指向新实现。 |
| [MASS](practice-guide_zh.md#mass) | [论文](https://arxiv.org/abs/2610.12176)：v1 **2026-10-08**，当时唯一列出版本；[官方博文](https://sakana.ai/mass/) **2026-10-12**；[源码 fb40358](https://github.com/SakanaAI/mass/tree/fb403581bed2c974b3f99e7236224169da643079)。 | README、运行／论文代码对应文档与两轮配置：共享模型的三角色及搜索到训练的交接。`plan` 无需 GPU，也不调用模型。打包 MLR 配置覆盖旧 12 任务子集；RHI 参照与选优实现和论文 Algorithm 1 有差异。 | 命中 2 个仓库：[natnew](https://github.com/natnew/awesome-recursive-self-improvement/blob/be444d5e019290f5f1c552a6a405e9be10450f78/README.md#L160), [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md#L177)。 |
| [Self-HPO](practice-guide_zh.md#self-hpo) | [论文](https://arxiv.org/abs/2610.22791)：v1 **2026-10-16**，当时唯一列出版本；[源码 3c3d0bd](https://github.com/MSR-Orchard/Self-HPO/tree/3c3d0bd93a8a5a72399c855783460b141ea27d49)。 | README、H-step 提案器、P-step 与策略导出脚本：更新后的策略参与下一轮 Harness 提案。区分 `PROPOSER=self` 与固定外部模型的 `PROPOSER=api`。文档中的 8×B200 是实验配置，不是已确认的最低门槛。 | 命中 1 个仓库：[pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md#L226)。 |
| [PAST-Bench](practice-guide_zh.md#past-bench) | [论文](https://arxiv.org/abs/2608.04003)：v1 **2026-08-04**，当时唯一列出版本；[源码 f822351](https://github.com/Gen-Verse/PAST-Bench/tree/f8223517ae7491e776b69793d9f11e9d074ab42e)。本目录新增入口，并非 10 月新论文。 | README 的 smoke test／序列比较说明与 `pyproject.toml` CLI 入口。核对新会话中保留／不保留经验的对照、`sequence_comparison.json` 及 Docker／Agent／裁判前置条件。 | 名称／论文命中 7 个仓库：[Lee1003-lee](https://github.com/Lee1003-lee/Awesome-RSI-Research/blob/c218a38901f9a6fde720e0d4cf9772b677d63876/README.md#L143), [Prism-Shadow](https://github.com/Prism-Shadow/awesome-rsi/blob/2b2ddc085be7d62613140ac74964b2f00997b6f1/README.md#L424), [Token-Rhythm](https://github.com/Token-Rhythm/awesome-rsi/blob/87681b460d6420f29f88bc3a2b848ddc6891dd1b/README.md#L465), [asimfish](https://github.com/asimfish/awesome_rsi/blob/06f599b6b8a4cb57558380b68a23ea729479d98a/reports/29_prism_awesome_rsi.md#L79), [jacky-leng](https://github.com/jacky-leng/awesome-rsi/blob/f1888cd25e2dc6150e5c300046598d789b03ceda/README.md#L398), [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md#L416), [selfimproving-agent](https://github.com/selfimproving-agent/Awesome-Self-Improving-Agents/blob/d89d1adec7ef20553ca137a9eecee8d624ecd8c4/README.md#L700)。asimfish 的匹配为报告中的名称提及，不是直接项目链接。 |
| [Scale RSI Bench](practice-guide_zh.md#scale-rsi-bench) | 未确认正式发布日期及独立论文。[GitHub 元数据](https://api.github.com/repos/scaleapi/rsi-benchmark)记录创建于 **2026-07-30 UTC**，不等同于发表日期。已读[源码 d9f7dcb](https://github.com/scaleapi/rsi-benchmark/tree/d9f7dcba7412ccc99dc0d97ad92f26e40f1b2354)。 | README 任务说明、nanoGPT 样例约束、运行器配置、GPU sandbox 要求及[官方网站](https://www.rsi-benchmark.com)。README 的四类公开样例用于选择学习入口，不作为当前任务总数；与其他同名评测保持区分。 | 94 份所查文本未检出对应项目名称／URL；不代表 17 个仓库的所有文件均未覆盖。 |
| [Beagle / DarwinX](practice-guide_zh.md#beagle) | README News：Beagle 于 **2026-09-02** 开源，**2026-10-14** 更新 DarwinX 结果；[源码 73e112f](https://github.com/SalesforceAIResearch/Beagle/tree/73e112f892aefe6226e4ee7723f23ae849eeb13f)。结果更新日不是发布日期。 | README Quick Start、演化示例、接入实验仓库／推送候选的行为、dry-run 参数及配置角色。区分 evolvee、evolver 与固定算法，归为相关机制／实验框架。dry-run 只预览计划，不代表演化成功或 evolver 自身改进。 | 未命中 Beagle 名称／URL，但 DarwinX 论文已有入口，例如 [Prism-Shadow](https://github.com/Prism-Shadow/awesome-rsi/blob/2b2ddc085be7d62613140ac74964b2f00997b6f1/README.md#L134)；缺少的是配套平台入口。 |

<a id="verification-2026-10-27"></a>

### 2026-10-27：HarnessPro

于 **2026-10-27** 核对论文与官方源码，本次新增一项记录，不刷新前面的历史快照。**未安装项目、调用模型、运行 benchmark 或演化实验。** 完整运行条件见[实践指南](practice-guide_zh.md#harnesspro)。

| 资源 | 日期与固定来源 | 核验范围 | 已收录索引中的覆盖 |
| --- | --- | --- | --- |
| [HarnessPro](practice-guide_zh.md#harnesspro) | [HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-offs](https://arxiv.org/abs/2610.26770)：v1 **2026-10-19**，最新 [v2](https://arxiv.org/abs/2610.26770v2) **2026-10-20**；官方[源码 8ae622e](https://github.com/pzs19/HarnessPro/tree/8ae622eb4a4923dbb4b515be7ded614f88fd4f38)。属于方法论文，不是综述。 | 论文 §§3–4 与产物说明；README、评测指南、发布目录、TB2 策略／hook、runner 参数与数据检查。确认公开内容为九套已选 Harness 及评测代码，未发布端到端演化 runner。核对单任务参数与前置条件；GLM-5.2 演化快照未包含。 | 2026-10-26 对 17 个仓库、94 份文本的扫描中，[pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md#L221)已链接该工作。该限定范围不含 PDF、历史、Issue 与外链网站；本次补入未重新执行完整扫描。 |

<a id="verification-follow-rsi"></a>

### 2026-10-27：Follow RSI

按名称、仓库和网站 URL 与本目录排重后，补入研究索引与阅读资源。本次核对网站内容与发布状态，未重新审读其收录的全部论文。

| 资源 | 核验日期与固定来源 | 范围与发布状态 |
| --- | --- | --- |
| [Follow RSI](../README_zh.md#follow-rsi) | 核验于 **2026-10-27**；[README 6c36c53](https://github.com/adongwanai/follow-rsi/blob/6c36c535702b8af3f58db90091c0031d74742654/README.md)及[验收记录](https://github.com/adongwanai/follow-rsi/blob/6c36c535702b8af3f58db90091c0031d74742654/docs/acceptance.md)。 | 阅读[网站](https://adongwanai.github.io/follow-rsi/index.html)、[中英导读](https://adongwanai.github.io/follow-rsi/guide.html)、阅读路线，以及 [Harness²](https://github.com/adongwanai/follow-rsi/blob/6c36c535702b8af3f58db90091c0031d74742654/papers/harness2.md)／[HarnessPro](https://github.com/adongwanai/follow-rsi/blob/6c36c535702b8af3f58db90091c0031d74742654/papers/harnesspro.md)证据卡。网站自报收录 98 篇、8 项证据核查已审 43/784（5.5%）；`unknown` 表示未审，不表示论文没有相关实验。两张卡片的精读笔记与视频仍为占位内容，可安装订阅 Skill 尚未实现。代码为 MIT，文字为 CC BY 4.0。 |

**发布状态核对。** [线上日报](https://adongwanai.github.io/follow-rsi/daily/index.html)与[公开 JSON 源](https://adongwanai.github.io/follow-rsi/feed/latest.json)已包含 25 条记录，与[固定版本的 feed](https://github.com/adongwanai/follow-rsi/blob/6c36c535702b8af3f58db90091c0031d74742654/site/feed/latest.json)一致，更新时间为 **2026-10-27 11:28:44 UTC**。页面标记本期经维护者审核，记录为 `review_decision: accept`，但证据速判仍标注 `Automated, unverified`；发布审核和全文证据审读是两件事。验收文档中“公开 feed 为空”的描述早于此次观察到的发布结果。未安装 Skill、为账户订阅、运行其发现流程，或逐篇核验底层论文。

<a id="verification-2026-10-28"></a>

### 2026-10-28：Harness 学习入口与来源状态

按项目名称、论文标识和仓库 URL 与现有目录排重，新增一项综述及两项实践入口。首页维持既有分类，详细命令集中在实践指南。以下是文档、论文相关章节与源码核验，**未安装上游项目、运行示例、调用模型或复现实验**。索引覆盖记录只说明已检出的匹配，不代表对所有 Awesome 仓库的全面扫描。

| 资源 | 日期与固定来源 | 核验范围 | 已收录索引中的覆盖 |
| --- | --- | --- | --- |
| [Harness 专题综述](../README_zh.md#harness-rsi-survey) | [来源 7f846c5](https://github.com/LucasXinYu/harness-rsi/tree/7f846c52fe70338ee97584c33c06f7ec99f67ed5)于 **2026-10-28**（台北时间）发布作者 10-27 修订版；平台版本另见[覆盖记录](#survey-additions-2026-10-28)。 | 作者 README、论文／引用页、10-27 文献补充，以及修订 PDF 的摘要、§§2.1、3.2、4.5–5；确认推荐章节与页码。区分新增文献与冻结于 10-01 的 95 条领域记录，未独立核验全部底层研究。 | 论文与作者配套索引合并为一项；仅确认作者仓库托管，不作索引之外首发的主张。 |
| [HarnessMM](practice-guide_zh.md#harnessmm) | [论文](https://arxiv.org/abs/2610.32813)：v1 **2026-10-23**，核验时唯一列出版本；[源码 9c2ed7b](https://github.com/YuhuaJiang2002/HarnessMM/tree/9c2ed7b38aec25b137106c7d1276ed589efb0661)更新于 **2026-10-26**。 | README、依赖与许可、两项本地示例、集成／复现／代码映射文档、`ExecutableSubdag` 的回调替代与回执绑定，以及 `CodexChiselController` 的流程约定。区分合成示例与真实回调集成；部署占位符和历史源码签封需要新的实验配置。未安装、运行示例、调用模型或复现 benchmark。 | 已在 [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md#L233)检出。本次补充直接学习入口；该记录未重跑完整索引扫描。 |
| [Elicitation or Expansion?](practice-guide_zh.md#elicitation-or-expansion) | [论文](https://arxiv.org/abs/2610.27889)：v1 **2026-10-20**，为当前唯一列出版本；[源码 aa5de85](https://github.com/furiosa-ai/elicitation-or-expansion/tree/aa5de8564688c63640b22e42374a7df6cc41ed2d)。 | 阅读论文 §§3–5、README、HotpotQA 数据／配置、包依赖、启动／preflight／最终评测脚本，以及搜索循环的选优与输出代码。区分后台启动、优化完成与最终评测完成；源码核验不等于复现 pass@k 分析。公开包提供优化代码与候选，轨迹另有链接；不含 AppWorld 候选快照。未安装、调用模型或执行实验。 | [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md#L448) 已链接该工作；本次补入直接学习入口。 |

**Follow RSI 状态更正。** [10-27 撤回记录](https://github.com/adongwanai/follow-rsi/blob/1930ef8690dca98701da494296d24866a7fcfcba/data/feed/withdrawn-editions.json)说明，当期历史回填被误作当日动态，Harness RSI 分类需要逐篇复核。**2026-10-28** 复核[线上日报](https://adongwanai.github.io/follow-rsi/daily/index.html)与[公开 feed](https://adongwanai.github.io/follow-rsi/feed/latest.json)，前者标为已撤下，后者 `items: []`、`updated_at: null`，与[固定版本](https://github.com/adongwanai/follow-rsi/blob/1930ef8690dca98701da494296d24866a7fcfcba/site/feed/latest.json)一致。上方 10-27 的 25 条记录保留为当时快照，不能作为当前发布状态；导读和论文索引仍可作为阅读入口。

**pinkbubblebubble 日期刷新。** [当前核验版本](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md#L14)自报 Last reviewed **2026-10-26**，本次更新首页显示；上方 10-25 历史表中的 10-21 状态保持原记录。

<a id="verification-2026-10-29"></a>

### 2026-10-29：团队演化、改进器继承与评测

于 **2026-10-29** 核对论文版本历史、作者关联来源及下列学习／执行入口。**未安装上游项目、运行示例、调用模型或复现实验。** [实践指南](practice-guide_zh.md)区分论文阅读、已有结果的离线重算与真实实验。

覆盖核对范围为当前目录和两份固定来源：[pinkbubblebubble 的 README](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md)与 [Prism 方法目录](https://github.com/Prism-Shadow/awesome-rsi/blob/378ae2cb678a70d18ac19d5c7ec8b5d3709ecb4c/site/src/data/methods.js)。按标题、论文 ID 和仓库 URL 匹配；下文“未检出”仅限这些文本，不代表所有已收录索引、PDF、历史版本和外部网站均未覆盖。

| 资源 | 日期与固定来源 | 核验范围 | 已收录索引中的覆盖 |
| --- | --- | --- | --- |
| [Evolving Agent Teams（EAT）](practice-guide_zh.md#eat) | [论文](https://arxiv.org/abs/2610.36848)：v1 **2026-10-27**，当前唯一列出版本；[源码 737e166](https://github.com/caoshiyi/EAT/tree/737e1665eeeffd3fce35d319174f88ea4613d7aa)。**台北时间 10-29**，[5234c40](https://github.com/caoshiyi/EAT/commit/5234c4064e2c58df6039579e022e8b71d3e1ccf1)新增可复用 Skill／启动接口，[d4c9c4d](https://github.com/caoshiyi/EAT/commit/d4c9c4d48dd2d347c9de6ad1188a8eff5945bff7)新增插件清单；两者与论文日期分开记载。 | 论文 §3.2 与 §§4.2、4.5；README、Skill 环境说明、监督者／启动器源码和变更文件记录。确认团队重设计的可执行实现、经验保留、固定任务评测，以及 Linux／Claude Code／具体任务的前置条件。监督者修改团队配置，未证实其更新规则会自改写。未独立重放所链接的任务与轨迹集合。 | 两份所查文件均未检出对应标题、论文 ID 或仓库 URL；本次新增直接实践入口。 |
| [VERSE](practice-guide_zh.md#verse) | [论文](https://arxiv.org/abs/2610.02616)：v1 **2026-10-02**，当前唯一列出版本；作者[源码 d8ff0ad](https://github.com/wzekai/VERSE/tree/d8ff0adab0cf82e13d7878f84ff84f823cb2f6c9)于 **10-06** 发布。本次补入旧研究的学习入口，不是 10 月 29 日新论文。 | 论文 §§2.1–2.3 与 §3.1；README、配置、演化 driver 和 meta-teacher 源码。确认 `teacher_ws/` 的修改会在后续改进轮次载入。优化器自改动通过机械检查，不以验证集成绩提升为准入条件；执行器选优是另一条流程。核对数据准备、本地模型服务、演化与已发布结果入口。文档中的优化器 4 GPU 加执行器 1 GPU 配置不是已验证的最低门槛。 | [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md#L165)和所查 Prism 目录均已有入口；本次补齐直接源码阅读／实践路线。 |
| [GEPA-Curator](practice-guide_zh.md#gepa-curator) | [论文](https://arxiv.org/abs/2610.37651)：v1 **2026-10-27 17:58 UTC**（**台北时间 10-28 01:58**），当前唯一列出版本；[固定版本全文](https://arxiv.org/html/2610.37651v1)。 | 阅读 §3、§5.3 和 Appendix B.2，核对任务筛选、历史成功轨迹检索及 Meta-Harness 扩展，确认推荐章节和提示模板入口。论文链接与定向搜索均未确认专属作者实现，不能把基线仓库当作该方法代码。作为相关机制阅读条目收录，尚无已核验的运行命令或最低硬件条件。 | 两份所查文件均未检出对应标题或论文 ID；本次新增直接阅读入口。 |
| [DGM／ADAS 教科书式基线对照研究](practice-guide_zh.md#textbook-baselines) | [aiXiv 论文](https://aixiv.online/abs/2610.02812)：v1 与最新 **v2 均为 2026-10-28**；aiXiv 与 arXiv 是不同平台。作者[代码／数据归档 ee6419a](https://github.com/tejasvi/self-improving-agents-textbook-baselines/tree/ee6419a25590578197e9acf1565cbb8bfda4661f)日期为 **10-28**，其 `v4` 归档标签不是论文 v4。 | 作者发布记录与论文源码、README、`replay.sh`、分析输入和完整实验条件。公开入口从已存结果重算表格／汇总；依赖未公开日志的三份汇总作为输入随包提供。完整轨迹及 LiveCodeBench 题面／测试未包含。研究在指定模型与任务上比较 DGM 移植版及已发布 DGM／ADAS Agent，未复现 DGM 原模型条件，也不构成对整个 RSI 领域的结论。 | 两份所查文件均未检出对应标题、论文 URL 或仓库 URL；作为评测阅读和离线重算入口收录。 |

<a id="verification-hermit"></a>

### 2026-10-29：Hermit 外置适配器

按名称与仓库 URL 和现有目录排重后，将 Hermit 加入 Harness 优化分支。[实践指南](practice-guide_zh.md#hermit)区分离线教学流程、小规模 API 训练与部署。本次为文档与源码核验，**未安装、运行示例、调用模型、训练或部署**。

| 资源 | 日期与固定来源 | 核验范围 | 已收录索引中的覆盖 |
| --- | --- | --- | --- |
| [Hermit](practice-guide_zh.md#hermit) | CMU InfiniAI Lab 的[官方仓库](https://github.com/Infini-AI-Lab/hermit)与[文档](https://infini-ai-lab.github.io/hermit/docs/)。[GitHub v0.1.0 Release](https://github.com/Infini-AI-Lab/hermit/releases/tag/v0.1.0)发布于 **2026-10-26**，其 changelog 标注 **10-25**。核验[源码 2056e43](https://github.com/Infini-AI-Lab/hermit/tree/2056e435d4be138358872208c3b233890cecf74c)，更新于 **10-29**；未确认独立的 Hermit 论文。 | README、包依赖、changelog、离线 learner 与配置、首个真实模型教程、Trainer／Evolver 契约、OfficeQA 配方及部署指南。确认固定模型／宿主、版本化外部适配器，以及结构检查和具体方法选优的区别。当前源码要求 Python 3.12+，适配器布局相较 0.1.0 已变更；命令固定版本，避免发布包与新示例混用。归为相关机制／框架，递归程度取决于 Evolver。 | 两份所查文件均未检出名称或仓库 URL：[pinkbubblebubble README](https://github.com/pinkbubblebubble/awesome-rsi/blob/6785f5e3037be374504039e0a6e582026f90e5c2/README.md)与 [Prism 方法目录](https://github.com/Prism-Shadow/awesome-rsi/blob/378ae2cb678a70d18ac19d5c7ec8b5d3709ecb4c/site/src/data/methods.js)。这只是限定文本核对，不代表所有已收录索引都未覆盖。 |

<a id="verification-rsi-anything"></a>

### 2026-10-31：RSI-Anything 与已收录仓库的覆盖

将 [RSI-Anything](practice-guide_zh.md#rsi-anything)补为策略—世界模型协同改进的学习入口。其[方法论文](https://arxiv.org/abs/2610.13912)不是综述：**v1，2026-10-09 17:50:30 UTC／台北时间 10-10 01:50:30**，核验时唯一列出版本。已读[源码 8ba44cd](https://github.com/Gen-Verse/RSI-Anything/tree/8ba44cd73ec6f57b151ec06e2f71a0726adfb687)，更新于 **2026-10-13**。本次补入此前已发布的工作，不是 10 月 31 日新发布项目。

阅读[论文 §§2.3–2.5 与 Table 4](https://arxiv.org/html/2610.13912v1)、GUI 指南及 `rsi.py`、`policy_train.py`、`gui_world.py`、`smoke.py`，以及代码修复复现指南。确认父检查点复用、两次经开发集选优的 GUI 更新，以及保持固定的训练规则；无模型浏览器检查使用规则控制器。代码修复的评测过程不更新模型参数。**未安装上游项目、运行浏览器示例、调用模型、训练或复现实验。**

**覆盖核对：19 个已收录仓库、126 份文本。** 在下列当前默认分支快照中匹配项目名称变体、论文标题、`2610.13912` 与项目 URL。仓库链接后的数字是所查文本数。范围包含 README、结构化目录、文献表、论文源码／参考文献和研究笔记，不含 PDF、历史提交、Issue 与外部网站。Follow RSI 中有评测种子记录；其余 18 个仓库的所查文本未检出匹配。

| 分组 | 固定版本仓库（文本数） | 核对内容 | 结果 |
| --- | --- | --- | --- |
| 七个 Awesome 列表 · 37 份 | [Prism-Shadow](https://github.com/Prism-Shadow/awesome-rsi/tree/e55e71be8aa394fded59c6539ac178ba9d0e5786) (22); [natnew](https://github.com/natnew/awesome-recursive-self-improvement/tree/be444d5e019290f5f1c552a6a405e9be10450f78) (1); [lobehub](https://github.com/lobehub/awesome-rsi/tree/632ab5065bf579c7d1daa71bdaab801fdefd3698) (1); [Persdre](https://github.com/Persdre/awesome-recursive-self-improvement/tree/05a72dc9a2719b52967e6c41adfad40a1e8424d7) (1); [Token-Rhythm](https://github.com/Token-Rhythm/awesome-rsi/tree/87681b460d6420f29f88bc3a2b848ddc6891dd1b) (8); [jacky-leng](https://github.com/jacky-leng/awesome-rsi/tree/f1888cd25e2dc6150e5c300046598d789b03ceda) (3); [pinkbubblebubble](https://github.com/pinkbubblebubble/awesome-rsi/tree/6785f5e3037be374504039e0a6e582026f90e5c2) (1) | README；Prism 的方法／论文结构化数据与导读；Token-Rhythm 的文献表和核验记录；jacky-leng 的目录与分类。 | 所查文本未检出。 |
| 六个综述伴随仓库 · 32 份 | [selfimproving-agent](https://github.com/selfimproving-agent/Awesome-Self-Improving-Agents/tree/3dda2bbcdc8cb7c85ad431dfca9645833a151677) (17); [deepgrounding](https://github.com/deepgrounding/recursive-self-improvement/tree/6be0464c8fb4f9e074ed4aae0b50bffff730e95b) (8); [Zesearch](https://github.com/Zesearch/self-improvement-llm/tree/9586cdae8bdc5b7b6db3ffd5aa9686b57ad6f345) (1); [CharlesQ9](https://github.com/CharlesQ9/Self-Evolving-Agents/tree/c017544194314e4bc2579b8682f820e1eaa5203d) (1); [ANative-Lab](https://github.com/ANative-Lab/Awesome-Self-Evolving-Agents/tree/ab0c0118e81775bc9a364ad4bbbfd3856063af93) (1); [FrontisAI](https://github.com/FrontisAI/Awesome-Self-Improving-Agents/tree/65f4513aadc1e142cdc6346e20af0ddb54d749c2) (4) | README；selfimproving-agent 的 TeX／参考文献；deepgrounding 的正文、参考文献与两份完整 corpus CSV；FrontisAI 的论文／章节目录。 | 所查文本未检出。 |
| 四个综述伴随仓库及研究笔记 · 49 份 | [theseus-labs-rsi](https://github.com/theseus-labs-rsi/awesome-rsi/tree/74ee83ec39ae5653d1ff3a151f78042a7774c9a4) (1); [xaddwell](https://github.com/xaddwell/awesome-self-evolving-agent-safety/tree/350041dc5c007391cdfae8b85a97ceb53a80ce11) (4); [Lee1003-lee](https://github.com/Lee1003-lee/Awesome-RSI-Research/tree/27512254db318eea140c4bb0e9b1a1a60d9bfa61) (2); [LucasXinYu](https://github.com/LucasXinYu/harness-rsi/tree/7f846c52fe70338ee97584c33c06f7ec99f67ed5) (6); [asimfish](https://github.com/asimfish/awesome_rsi/tree/06f599b6b8a4cb57558380b68a23ea729479d98a) (36) | README；安全综述语料／参考文献；RSI Research 网站文本；Harness 文献／目录／补充；asimfish 笔记与报告。 | 所查文本未检出。 |
| Follow RSI · 8 份 | [adongwanai](https://github.com/adongwanai/follow-rsi/tree/c831b186f46fa93efa05ed953bb87096246b61df) (8) | README、`data/papers.yaml`、`site/papers.json`；分类回归评测的说明、种子、标签、缓存元数据与报告。 | [Curator 种子](https://github.com/adongwanai/follow-rsi/blob/c831b186f46fa93efa05ed953bb87096246b61df/feed/eval/curator-seeds.yaml#L20-L25)及[标签记录](https://github.com/adongwanai/follow-rsi/blob/c831b186f46fa93efa05ed953bb87096246b61df/feed/eval/labeled.yaml#L732-L737)标为 `label: include`，同时保留 `needs_owner_review: true`；[元数据](https://github.com/adongwanai/follow-rsi/blob/c831b186f46fa93efa05ed953bb87096246b61df/feed/eval/metadata/2610.13912.json#L23-L41)链接论文和代码。[回归数据说明](https://github.com/adongwanai/follow-rsi/blob/c831b186f46fa93efa05ed953bb87096246b61df/feed/eval/README.md)明确其评测用途。README 与所查两份公开论文目录未命中；可确认仓库内存在记录，不能据此称已正式发布到目录。 |

<a id="verification-2026-11-01"></a>

### 2026-11-01：具身智能、可学习的修订、种群证据与评审

**核验日期：11 月 1 日，Asia/Taipei。** 按名称、完整标题、arXiv ID 与仓库 URL 对现有 79 项目录排重后，新增四项。这些是今天补录的 10 月论文；本轮未确认 11 月 1 日首次提交的论文。目录现有 **83 项资源**。下表论文／版本日期采用 arXiv 的 UTC 提交历史，不采用搜索引擎抓取日期。

| 新增资源 | 首次提交 → 已核验最新版本 | 一手证据与学习入口 | 已收录索引的覆盖情况 |
| --- | --- | --- | --- |
| [Physical AI RSI 综述](https://arxiv.org/abs/2610.38266) | **2026-10-28 → v1，2026-10-28** | §§II-A–C、III–IV、VI-C；[作者文献库 `40bac13`](https://github.com/nkd-lkz/physical-ai-rsi-survey/tree/40bac136b3217b7215de927c6fdeb8e7c26ecad8)，含中文主题／证据地图。文献库 10 月 14 日的提交早于论文，不能当作论文发布日期。 | [pinkbubble 综述条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/39ee6d5f05025b22647443c6653bc49063619298/README.md#L74)链接论文与文献库。 |
| [MAS-Loop](https://arxiv.org/abs/2610.38946) | **2026-10-28 → v1，2026-10-28**；首次提交对应**台北时间 10-29** | §§3.1–3.3、附录 B／C.3／D.1。作为论文阅读入口：可学习的构建／修订策略；尚未确认官方仓库或可执行入口。 | [pinkbubble 方法条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/39ee6d5f05025b22647443c6653bc49063619298/README.md#L245)。 |
| [PCE](https://arxiv.org/abs/2610.36660) | **2026-10-27 → v2，2026-10-29** | §§3–5；[作者代码 `afe6239`](https://github.com/YanShuo1992/PCE/tree/afe623953f8b1d66336c53502096288fe0e0efb9)、README、启动器、外循环、种群经验提炼模块，以及自修改前恢复父代补丁的路径。本目录据此归为递归 Agent 代码改进；完整实验的磁盘、API 与时间开销较大。 | [pinkbubble 方法条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/39ee6d5f05025b22647443c6653bc49063619298/README.md#L237)。 |
| [ExLabel / SWE-TQ](https://arxiv.org/abs/2610.39417) | **2026-10-29 → v1，2026-10-29** | §§2.1、3–4；[作者代码 `cef7b44`](https://github.com/ZJU-CTAG/ExLabel/tree/cef7b443ce2f991f721f1975d266e286b911c1b2)、随附 train／test 文件、`core/app.py`、记忆操作与依赖。作为评测入口；推理前需自行构建经验库。 | pinkbubble 的[论文](https://github.com/pinkbubblebubble/awesome-rsi/blob/39ee6d5f05025b22647443c6653bc49063619298/README.md#L367)、[基准](https://github.com/pinkbubblebubble/awesome-rsi/blob/39ee6d5f05025b22647443c6653bc49063619298/README.md#L476)和[代码](https://github.com/pinkbubblebubble/awesome-rsi/blob/39ee6d5f05025b22647443c6653bc49063619298/README.md#L743)条目。 |

**索引核验范围：已收录八个仓库中的 13 个文件。** 四项均已出现在 pinkbubble 10 月 31 日的更新中；其余下列受检文件未找到对应标题、标识或仓库 URL。这是限定文件的目录核验，不代表整个仓库、链接 PDF、提交历史或 Follow RSI 内部评测数据中均不存在。此前 10 月 31 日的 RSI-Anything 核验保留各自快照与范围。

| 固定版本来源 | 受检文件 | 本轮四项的结果 |
| --- | --- | --- |
| [pinkbubblebubble `39ee6d5`](https://github.com/pinkbubblebubble/awesome-rsi/tree/39ee6d5f05025b22647443c6653bc49063619298) | `README.md` | 四项均收录；来源自报最近核验日期更新为 10 月 31 日。 |
| [Prism-Shadow `e55e71b`](https://github.com/Prism-Shadow/awesome-rsi/tree/e55e71be8aa394fded59c6539ac178ba9d0e5786) | `README.md`；`site/src/data/{methods,papers,systems}.js` | 未匹配。 |
| [natnew `be444d5`](https://github.com/natnew/awesome-recursive-self-improvement/tree/be444d5e019290f5f1c552a6a405e9be10450f78)；[lobehub `632ab50`](https://github.com/lobehub/awesome-rsi/tree/632ab5065bf579c7d1daa71bdaab801fdefd3698)；[Persdre `05a72dc`](https://github.com/Persdre/awesome-recursive-self-improvement/tree/05a72dc9a2719b52967e6c41adfad40a1e8424d7)；[Token-Rhythm `87681b4`](https://github.com/Token-Rhythm/awesome-rsi/tree/87681b460d6420f29f88bc3a2b848ddc6891dd1b)；[jacky-leng `f1888cd`](https://github.com/jacky-leng/awesome-rsi/tree/f1888cd25e2dc6150e5c300046598d789b03ceda) | 各仓库 `README.md`，共五个文件 | 未匹配。 |
| [Follow RSI `c831b18`](https://github.com/adongwanai/follow-rsi/tree/c831b186f46fa93efa05ed953bb87096246b61df) | `README.md`、`data/papers.yaml`、`site/papers.json` | 在这些公共目录文件中未匹配。 |

日期与发布状态依据一手论文页和固定版本源码核对；学习路线与资源标签是本目录的整理建议。本轮进行文档／源码核验，未运行上游模型、基准实验或复现报告增益。

<a id="verification-2026-11-02"></a>

### 2026-11-02：元技能、可部署的 Harness 机制与评测代码发布

**核验日期：11 月 2 日，Asia/Taipei。** 对原有 83 项目录排重后补入四项，现为 **87 项**。这些是本轮新增收录，并非 11 月 2 日新发布的论文。下表使用 arXiv 首次提交的 UTC 日期，四篇论文本轮均仍为 **v1**。今天确认的索引变化是 [Prism 的 11 月 2 日提交](https://github.com/Prism-Shadow/awesome-rsi/commit/8de6f0044ae0afc9c1b10d54ebe6473e4aec4291)，新增 Skill∞ 及本目录已有的 Harness²；未重复增加 Harness² 条目。

| 资源 | 论文日期／版本 | 已核验发布状态与推荐入口 | 已收录来源中本轮确认的覆盖 |
| --- | --- | --- | --- |
| [Skill∞](https://arxiv.org/abs/2610.35434) | **2026-10-26 · v1** | [官方 `78197d6`](https://github.com/taowangcheng/Skill-Infinity/tree/78197d69784665d38a74a327940783c48c8b4897)仍只有 README、许可证与图片；代码已预告但未发布。读 §§3.2–3.4、§4.3 和附录 C／G。 | [Prism README](https://github.com/Prism-Shadow/awesome-rsi/blob/8de6f0044ae0afc9c1b10d54ebe6473e4aec4291/README.md#L343)及其方法数据。 |
| [SoL-Pi](https://arxiv.org/abs/2609.20519) | **2026-09-17 · v1** | [官方 `2195680`](https://github.com/NVlabs/SoL-Pi/tree/219568034fa54ed121ede80961655e33dfb9d0e3)：核对扩展源码、依赖要求与兼容说明。读论文 §2 → §3，再看功能注册／配置。按实际上手入口分类：使用筛选出的效率机制，不是运行研究搜索循环。 | [Prism](https://github.com/Prism-Shadow/awesome-rsi/blob/8de6f0044ae0afc9c1b10d54ebe6473e4aec4291/README.md#L125)、[lobehub](https://github.com/lobehub/awesome-rsi/blob/632ab5065bf579c7d1daa71bdaab801fdefd3698/README.md#L195)、[pinkbubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/39ee6d5f05025b22647443c6653bc49063619298/README.md#L424)、[Follow RSI](https://github.com/adongwanai/follow-rsi/blob/62e89f254000e10e454456a99969c54b0ffb751c/README.md#L230)。 |
| [CLR-Bench](https://arxiv.org/abs/2610.40758) | **2026-10-29 · v1**；首次提交对应**台北时间 10-30** | [官方 `098d2a3`](https://github.com/yausankit/clr-bench/tree/098d2a36cc9cd362ffd63208b998c30376ea3fbe)：核对双语 README、课程链解包、TR1 评分器／本地 runner、方法启动器及依赖。分开说明本地参考程序评分与完整 Docker／模型评测。 | 下列十个文件中未匹配到标题、标识或仓库名；不代表所有已收录仓库都没有它。 |
| [AutoRSE](https://arxiv.org/abs/2610.37228) | **2026-10-27 · v1** | [官方 `9711fad`](https://github.com/Ray-Tiann/AutoRSE/tree/9711faddc2d684f15243fd0d871bb8633098d666)已有六类任务约定、Agent／基线启动器与格式校验器；[运行代码发布提交](https://github.com/Ray-Tiann/AutoRSE/commit/46a4110501e76a75debf38d9c5fbd2c874be96d9)日期为 **10-29**。读 §§2.2–2.3 和 §§3.3–3.4，再看 HSTU 与启动预览。未确认托管数据／评分器可用性；格式检查不等于测试分数。 | [pinkbubble 评测条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/39ee6d5f05025b22647443c6653bc49063619298/README.md#L475)。 |

**覆盖范围：五个仓库、十个公共目录文件。** 核对名称／标题变体、arXiv ID 与官方仓库路径。命中见上表；未匹配只表示受检文本没有对应标识。本轮覆盖检查未纳入内部发现队列、feed 缓存元数据、链接 PDF 或其他仓库。

| 来源快照 | 受检文件 |
| --- | --- |
| [Prism `8de6f00`](https://github.com/Prism-Shadow/awesome-rsi/tree/8de6f0044ae0afc9c1b10d54ebe6473e4aec4291) | `README.md`、`site/src/data/{methods,papers,systems}.js`，共四个 |
| [pinkbubble `39ee6d5`](https://github.com/pinkbubblebubble/awesome-rsi/tree/39ee6d5f05025b22647443c6653bc49063619298)；[lobehub `632ab50`](https://github.com/lobehub/awesome-rsi/tree/632ab5065bf579c7d1daa71bdaab801fdefd3698)；[natnew `be444d5`](https://github.com/natnew/awesome-recursive-self-improvement/tree/be444d5e019290f5f1c552a6a405e9be10450f78) | 各自 `README.md`，共三个；natnew 未匹配本轮新增项 |
| [Follow RSI `62e89f2`](https://github.com/adongwanai/follow-rsi/tree/62e89f254000e10e454456a99969c54b0ffb751c) | `README.md`、`data/papers.yaml`、`site/papers.json`，共三个；三者均匹配 SoL-Pi |

旧日期记录保留各自快照与范围。本轮核验来源、入口与文档中的运行条件，未安装上游 Agent、执行参考评分器、启动训练或复现性能主张。

<a id="verification-2026-11-04"></a>

### 2026-11-04：后继系统、泛化与生产反馈

**核验日期：11 月 4 日，Asia/Taipei。** 与现有 87 项资源排重后补入四项，总数为 **91**。本轮包括近期论文及索引更新带出的旧遗漏，不表示都在 11 月 4 日发表。下表日期为 UTC 的首次提交／最新修订日期。

| 资源 | 论文日期／最新版本 | 已核验入口与发布状态 | 在本轮检查的公开目录中的覆盖 |
| --- | --- | --- | --- |
| [RSI-Env](https://arxiv.org/abs/2611.01736) | **2026-11-01 · v1** | 读 §§3.1–3.3、§4.5 与附录 A。通过论文与定向搜索未找到可确认的官方可运行仓库；硬件数字是作者实验配置。 | 下述十份文件未匹配到。 |
| [SelfImprove-Bench](https://arxiv.org/abs/2611.02797) | **2026-11-02 · v1** | [官方 `99b07d7`](https://github.com/theseus-labs-rsi/SelfImprove-Bench/tree/99b07d7da9e2dda4bdd0b460ac58951c3c15108f)：核验 README、离线适配器／配置、Farm 配置与依赖。区分固定动作流程示例和调用 API 的方法实验。 | 下述十份文件未匹配到。 |
| [CARE](https://arxiv.org/abs/2611.02839) | **2026-11-02 · v1** | 读 §3.3 与 §§5–7。论文阅读入口，未核验到公共复现包。本目录归为相关机制，因为外部诊断与人工晋级仍在被训练模型之外。 | 下述十份文件未匹配到。 |
| [EvoRepair](https://arxiv.org/abs/2605.30105) | **2026-05-28 · v1 → 2026-10-21 · v3** | [官方 `d0d8855`](https://github.com/iSEngLab/Learn-from-Repair-Experience/tree/d0d885513e750d3c5bbed183e839f0c709dfbf60)：核验 README、运行器、包元数据与嵌入下载脚本。源码要求 `-o`，省略 `-n` 会自动迭代，下载脚本还要求 README 简写命令未列出的参数。 | [Prism README](https://github.com/Prism-Shadow/awesome-rsi/blob/edcfb17547929141f1784fdd777925a6787c1a5e/README.md#L320) 与 `site/src/data/methods.js`；[pinkbubble README](https://github.com/pinkbubblebubble/awesome-rsi/blob/9ca9894be723f7d95fae0dbc012e1e8b2e5a184b/README.md#L425)。 |

**覆盖范围：五个仓库、十份公开目录文件。** 匹配名称、完整标题、arXiv 编号和仓库路径。未匹配仅指这些文件，不代表所有链接论文、未合并 PR 或其他仓库均未收录。本轮重新读取了 11 月 2 日使用的十个目录路径，固定版本如下。

| 来源快照 | 检查文件 |
| --- | --- |
| [Prism `edcfb17`](https://github.com/Prism-Shadow/awesome-rsi/blob/edcfb17547929141f1784fdd777925a6787c1a5e/README.md) | `README.md`、`site/src/data/{methods,papers,systems}.js`，共四份 |
| [pinkbubble `9ca9894`](https://github.com/pinkbubblebubble/awesome-rsi/blob/9ca9894be723f7d95fae0dbc012e1e8b2e5a184b/README.md)；[lobehub `632ab50`](https://github.com/lobehub/awesome-rsi/tree/632ab5065bf579c7d1daa71bdaab801fdefd3698)；[natnew `be444d5`](https://github.com/natnew/awesome-recursive-self-improvement/tree/be444d5e019290f5f1c552a6a405e9be10450f78) | 各自 `README.md`，共三份；lobehub 与 natnew 未匹配到本批新增 |
| [Follow RSI `fa7a628`](https://github.com/adongwanai/follow-rsi/tree/fa7a628a1a1c720c130159943249979e08e0c0c9) | `README.md`、`data/papers.yaml`、`site/papers.json`，共三份；未匹配到本批新增 |

[EvoRepair 索引合并](https://github.com/pinkbubblebubble/awesome-rsi/commit/b56e6abc2049c9d9cf2ab2df2bce83e77a014be6)发生于 **UTC 11 月 3 日／台北 11 月 4 日**，论文本身更早。[Skill∞](https://github.com/taowangcheng/Skill-Infinity/tree/78197d69784665d38a74a327940783c48c8b4897)重新检查后仍为相同 head，继续标为代码待发布的阅读条目。旧核验记录保留各自日期与范围。本轮只检查来源和文档条件，未运行上游示例、模型调用或实验。

<a id="verification-2026-11-07"></a>

### 2026-11-07：实验框架、运行时更新与改进测量

**核验日期：台北时间 11 月 7 日。** 对照原有 91 项资源排重后新增四项，总数增至 **95**。本批包含近期发布内容，以及更新索引带出的较早工作；核验日期不等于它们的发布日期。下表论文日期采用 UTC。

| 资源 | 日期／本次核实的最新版本 | 核实的入口与发布状态 | 已检查公开目录中的覆盖 |
| --- | --- | --- | --- |
| [FlashRSI](https://github.com/RUC-NLPIR/FlashRSI) | 源码快照 **2026-11-06**；未确认独立配套论文编号 | [官方 `1d3f4d3`](https://github.com/RUC-NLPIR/FlashRSI/tree/1d3f4d3703cc7c90eba01968626d0873158f2e24)：检查 README、文档、包元数据、CLI 和 `examples/quickstart.yaml`。12 题 SkillOpt／MiniAgent 示例需要 Docker，以及分别配置的目标模型／worker 模型。`--check-only` 不调用模型，也不验证远程认证。 | 下列十份文件中未匹配到。 |
| [SpecForge](https://arxiv.org/abs/2610.15708) | **2026-10-11 · v1** | [官方 `5ed001d`](https://github.com/ccsnow127/SpecForge/tree/5ed001d759fb5db408308c367e1ae25d238f31df)：检查 README、依赖、默认配置和 runner。先读 §§2–3 → §4.5；先生成测试，再搜索规格说明。生成测试缺失时，runner 会回退到真值测试，因此需确认实际使用的搜索测试来源。固定搜索逻辑优化行为规格说明。 | [Prism README](https://github.com/Prism-Shadow/awesome-rsi/blob/aac1c2d41c09f51e7c752f79d6d35c638546cac1/README.md#L177)及方法数据；[pinkbubble README](https://github.com/pinkbubblebubble/awesome-rsi/blob/6ec0a43c397e1b667c4072fbace485ba7cc06465/README.md#L195)。 |
| [Exo](https://arxiv.org/abs/2611.00463) | **2026-10-30 · v1**；首次提交在台北为 **10-31** | [官方 `d7fb6d2`](https://github.com/exoharness/exo/tree/d7fb6d2ee477dec48d272461b4c534152939ad22)：检查根目录／示例 README、自控制文档、harness、启动器、guardian 工具及工具链版本。先读 §§3–4 → §5.4，再进入 `examples/self-improving-agent`；当前首页介绍的是更通用的运行时。`fresh` 会删除已有 Agent／会话状态；构建成功不代表能力提高。 | [Prism README](https://github.com/Prism-Shadow/awesome-rsi/blob/aac1c2d41c09f51e7c752f79d6d35c638546cac1/README.md#L174)及方法数据；[pinkbubble 仓库条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/6ec0a43c397e1b667c4072fbace485ba7cc06465/README.md#L682)。 |
| [METR：Independent Assessment of AI R&D Acceleration at Anthropic in October 2026](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/) | 报告发布于 **2026-11-05**，评估对象为 **2026 年 10 月** | 读 Key findings → 附录 Methodology／Benchmark scores (AECI) → Limitations。这是测量与归因研究，不是可运行 benchmark，也不是自主 RSI 的演示；部分支撑证据经过删节。 | 下列十份文件中未匹配到；一般性的 METR 机构链接不算覆盖该报告。 |

**覆盖范围：五个仓库、十份公开目录文件。** 对名称、标题变体、arXiv 编号及官方仓库／报告路径进行不区分大小写的匹配。“未匹配到”只适用于这些文件，不代表链接的 PDF、内部发现队列、未合并修改或所有已收录仓库都没有。

| 来源快照 | 检查的文件 | 本批结果 |
| --- | --- | --- |
| [Prism `aac1c2d`](https://github.com/Prism-Shadow/awesome-rsi/tree/aac1c2d41c09f51e7c752f79d6d35c638546cac1) | `README.md`、`site/src/data/{methods,papers,systems}.js`，共四份 | SpecForge 和 Exo 均匹配 README 与方法数据。 |
| [pinkbubble `6ec0a43`](https://github.com/pinkbubblebubble/awesome-rsi/tree/6ec0a43c397e1b667c4072fbace485ba7cc06465) | `README.md`，一份 | 匹配 SpecForge 和 Exo。 |
| [lobehub `632ab50`](https://github.com/lobehub/awesome-rsi/tree/632ab5065bf579c7d1daa71bdaab801fdefd3698)；[natnew `be444d5`](https://github.com/natnew/awesome-recursive-self-improvement/tree/be444d5e019290f5f1c552a6a405e9be10450f78) | 各自 `README.md`，共两份 | 未匹配到这四项新增。 |
| [Follow RSI `6cb8262`](https://github.com/adongwanai/follow-rsi/tree/6cb8262adfc844ddedcc149e345c22e042b71445) | `README.md`、`data/papers.yaml`、`site/papers.json`，共三份 | 未匹配到这四项新增。 |

**已有条目更新。** 已收录的 RSI-Env 已出现在 [pinkbubble 的 11 月 5 日快照](https://github.com/pinkbubblebubble/awesome-rsi/blob/6ec0a43c397e1b667c4072fbace485ba7cc06465/README.md#L250)，未重复新增。Follow RSI 的固定版本 README，以及额外检查的状态文件 [`site/daily/index.html`](https://github.com/adongwanai/follow-rsi/blob/6cb8262adfc844ddedcc149e345c22e042b71445/site/daily/index.html)，均已展示经过审核、包含三篇论文的 **11 月 2 日刊期**。这更新了 10 月 28 日记录的空 feed 状态；订阅 Skill 仍处于预告阶段。本次核对的是已提交的发布内容，未验证线上网站部署。状态 HTML 不计入上述十份目录文件。

**观察项。** [EvoGroup](https://arxiv.org/abs/2611.03868)，**v1、UTC 11 月 2 日／台北 11 月 3 日**，已出现在 Prism README 和方法数据。论文仍说明代码将开源；在核实具体运行入口前，保留为阅读线索，不计入本轮四项新增。

旧日期记录保留原快照。本轮检查了一手文档、公开源码和文档所述运行条件，未安装上游 Agent、调用模型或复现论文收益。

<a id="verification-agent-qa"></a>

### 2026-11-07：agent-qa 应用记忆源码路线

**核验范围。** 阅读官方文档、发布元数据与固定源码，并检查本目录及已有 Issue 以避免重复。下方版本发布日期不代表其记忆功能的首次公开日期。此前批次的核验记录保持不变。

| 资源 | 日期／本次核实的最新版本 | 核实的入口与核验边界 | 已检查公开目录中的覆盖 |
| --- | --- | --- | --- |
| [agent-qa](https://vostride.com) | [v0.3.1](https://github.com/vostride/agent-qa/releases/tag/v0.3.1)，于 **2026-11-06 UTC** 发布；源码 `2d56b09` | 阅读 README、[包元数据](https://github.com/vostride/agent-qa/blob/2d56b09304b000034a1ab1c9a5ef2fb4c546c66e/package.json)、[许可证](https://github.com/vostride/agent-qa/blob/2d56b09304b000034a1ab1c9a5ef2fb4c546c66e/LICENSE.md)、[记忆](https://vostride.com/docs/agent-qa/memory)／[自改进](https://vostride.com/docs/agent-qa/self-improvement)文档、[晋升门控](https://github.com/vostride/agent-qa/blob/2d56b09304b000034a1ab1c9a5ef2fb4c546c66e/packages/knowledge-local/src/curator/commit.ts#L1181)与[记忆包持久化](https://github.com/vostride/agent-qa/blob/2d56b09304b000034a1ab1c9a5ef2fb4c546c66e/packages/knowledge-local/src/bundle-publish.ts#L312)。固定实现下更新应用知识；CI 仅提出候选。未安装、运行或复现基准，也未证实可量化的记忆收益。 | [ForAI QA 分类](https://github.com/SeanShaffer88/ForAI/blob/4d04f467af7d0f46d65549dcef8de90a0c9a2619/categories/test-automation-and-quality-engineering.md)已收录 agent-qa；本目录未发现已有条目或匹配 Issue。 |

<a id="verification-2026-11-12"></a>

### 2026-11-12：Agent 包教程、具身技能与改进总成本

**核验于 11 月 12 日，Asia/Taipei。** 对现有 95 项资源排重后新增五项，总数达到 **100**。其中既有近期论文，也有索引更新带出的较早教程，不代表全部于 11 月 12 日发布。下列论文日期采用 arXiv 首次提交的 UTC 日期；四篇论文在核验时均为 **v1**。

| 资源 | 日期／最新核验版本 | 已核验入口与范围 | 已检查公开文件中的覆盖 |
| --- | --- | --- | --- |
| [Sage](https://github.com/ZHangZHengEric/Sage) | 源码快照 **2026-11-12**；首次运行教程[新增于 2026-10-12](https://github.com/ZHangZHengEric/Sage/commit/480cbe62cc5bc2139cc4c2417cc7375371fd8c1e) | [官方 `be0499c`](https://github.com/ZHangZHengEric/Sage/tree/be0499cdc1a5902ea14f085573608852253bc35f)：检查教程、示例、优化器／runner 与依赖。无 key 示例的全部响应与评分均为预设。当前输出为 `goal_verified`，并非旧教程的 `final_passed`；固定验证集选优不等于独立终考。 | [pinkbubble 的准确仓库条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/b046b9d9ffad6dd100ce34874a87867dedbc1b70/README.md#L711)。其他名为 SAGE 的工作属于不同资源。 |
| [EmoHarness](https://arxiv.org/abs/2611.11994) | **2026-11-09 · v1** | [官方 `f8da941`](https://github.com/Emo-Harness/EmoHarness/tree/f8da94134ef0c164d6b9556ed3da7b56abfbf050)：检查 README、包配置、CLI、fake 流程、Builder 循环与验收门。读 §§3.1–3.3 → §5.1；区分无模型流程演示和依赖 GPU／API 的真实演化。论文报告的主要收益来自音频证据，并区分 Builder 不见评测项与人工开发时接触评测项。 | [Follow RSI 11 月 10 日补刊](https://github.com/adongwanai/follow-rsi/blob/393d70fcd3ff5c9ead9ee48d3d927be19331e0dc/daily/2026-11-10.md)，11 月 12 日审核。 |
| [RoboScript](https://arxiv.org/abs/2611.12885) | **2026-11-09 · v1**；台北为 **11-10** | [官方 `fad0496`](https://github.com/ArcheOne-AI/RoboScript/tree/fad0496a773ea9fee66addf43e44af5095982b78)：检查包配置、Mock 教程、技能构建器、学习阶段与 RoboTwin 说明。读 §4.1／附录 C.2 → §§4.2、4.4、5.5。Mock 故意返回 `success=False`；真实技能构建和记忆更新属于不同阶段，技能在任务学习前冻结。 | [Follow RSI 11 月 11 日补刊](https://github.com/adongwanai/follow-rsi/blob/393d70fcd3ff5c9ead9ee48d3d927be19331e0dc/daily/2026-11-11.md)，11 月 12 日审核。 |
| [Flex-RSI](https://arxiv.org/abs/2611.08946) | **2026-11-06 · v1** | [官方 `ebff615`](https://github.com/flex-rsi/rsi-bench/tree/ebff61558d15dfd0ad64f636ca8318aec0386adb)：检查 README、包配置、配置协议、Harness、运维及任务／测试指南。区分离线脚本检查与需要数据、后端和沙盒准备的任务运行；在评估器、数据切分与预算控制固定时，追踪执行器及改进器的修改。 | [pinkbubble 方法条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/b046b9d9ffad6dd100ce34874a87867dedbc1b70/README.md#L251)、benchmark 清单与 Harness 表。 |
| [The RSI Tax](https://arxiv.org/abs/2611.13524) | **2026-11-10 · v1** | 读 §§2–3 → §4 → §5：合并计算更新和执行 token，再对比简单反思笔记基线。论文阅读入口；本轮未核验到官方可运行仓库。 | 下述十三份文件中未找到资源条目。 |

**覆盖范围：五个仓库、十三份公开文件。** 重查 11 月 7 日的十份目录路径，并增加 Follow RSI 的三份公开日报。匹配名称、标题、论文编号与官方仓库路径后，再检查上下文，区分资源条目、状态说明和同名工作。未匹配仅适用于这些文件，不代表所有已收录仓库、链接论文或内部发现队列均未覆盖。

| 来源快照 | 检查文件 | 本批结果 |
| --- | --- | --- |
| [Prism `6105f8e`](https://github.com/Prism-Shadow/awesome-rsi/tree/6105f8eb7cb32b3c90689c17946387ff910c2612) | `README.md`、`site/src/data/{methods,papers,systems}.js`，共四份 | 未找到这五项新增的条目。11 月 8 日更新已加入本目录原有的 HarnessMM，此处未重复新增。 |
| [pinkbubble `b046b9d`](https://github.com/pinkbubblebubble/awesome-rsi/tree/b046b9d9ffad6dd100ce34874a87867dedbc1b70) | `README.md`，一份 | 覆盖 Flex-RSI 和 Sage；上游核验日期已更新为 11 月 10 日。本目录原有的 SelfImprove-Bench 也已获得覆盖。 |
| [lobehub `632ab50`](https://github.com/lobehub/awesome-rsi/tree/632ab5065bf579c7d1daa71bdaab801fdefd3698)；[natnew `be444d5`](https://github.com/natnew/awesome-recursive-self-improvement/tree/be444d5e019290f5f1c552a6a405e9be10450f78) | 各自 `README.md`，共两份 | 未找到这五项新增的条目。 |
| [Follow RSI `393d70f`](https://github.com/adongwanai/follow-rsi/tree/393d70fcd3ff5c9ead9ee48d3d927be19331e0dc) | `README.md`、`data/papers.yaml`、`site/papers.json`；`daily/2026-11-{10,11,12}.md`，共六份 | EmoHarness 与 RoboScript 出现在上面链接的两份补刊中。状态说明中的提及不算独立论文卡片；未找到 Sage、Flex-RSI 或 The RSI Tax 的条目。 |

**Follow RSI 状态。** 已提交的 [11 月 12 日简报](https://github.com/adongwanai/follow-rsi/blob/393d70fcd3ff5c9ead9ee48d3d927be19331e0dc/daily/2026-11-12.md)表示该刊期未收录新论文；EmoHarness 与 RoboScript 补刊采用较早的推荐日期，审核日期均为 11 月 12 日。README 仍将订阅 Skill 标为即将推出。本次核对已提交的发布内容，不代表验证了线上部署或每天持续更新的完整性。

**发布状态观察。** [BOXBOX v2](https://arxiv.org/abs/2611.09218v2)于 **11 月 9 日**撤回；作者说明是为公司合规要求补充 Claude Code 使用说明，因此未作为当前论文新增。[EvoGroup 官方快照 `f57639b`](https://github.com/BigggFatttRabittt/EvoGroup/tree/f57639b712a57842809ee5e4df0f6478844c9840)仍只有 README、许可证和 `.gitignore`，其中没有可运行入口。这两项观察均不能据此推断研究结果有问题。

旧记录保留原日期和来源快照。本次为一手资料与源码核验，未执行上游安装、模型调用、机器人／benchmark 运行或复现报告中的改进收益。

<a id="verification-2026-11-14"></a>

### 2026-11-14：优化经验、联合训练与评测基线

**核验日期：11 月 14 日，Asia/Taipei。** 本轮在 **101 项资源**基础上排重后新增六项，总数增至 **107**。基线已包含 PR #1 的 agent-qa，本轮不重复计数。这些是近期论文与索引更新带出的遗漏，并非六篇都在 11 月 14 日发表。下表采用 arXiv 首次提交的 UTC 日期；本次核验时六篇论文均为 **v1**。

| 资源 | 日期／本次核实的最新版本 | 核实的入口与发布边界 | 已检查公开文件中的覆盖 |
| --- | --- | --- | --- |
| [InfraRSI](https://arxiv.org/abs/2611.11558) | **2026-11-08 · v1**；**台北为 11-09** | [官方 `512f8ea`](https://github.com/TokenRhythm/InfraRSI/tree/512f8ea784054f4ca3331d03cc6589267a4cbdf5)：核对包元数据、CPU toy、CLI、经验回写与搜索初始化。阅读 §§2.1、3 → §§4–5。toy 模拟指标；真实优化需要已可运行的训练任务。可选 Skill 接口于 11 月 12 日加入，晚于论文发表。 | 下方十三个文件中未匹配到。 |
| [JoMoHa](https://arxiv.org/abs/2611.11499) | **2026-11-08 · v1**；**台北为 11-09** | [官方 `5d6c7fd`](https://github.com/xudongwu-0/coevolve/tree/5d6c7fdbff3b65d3fbb60e68cd68b4d9042f5cf6)：核对配对 rollout、角色更新、调度与复现档案。阅读 §4 → §§5.1–5.3 → §6.2。离线脚本重算已存结果，其中明确披露开发集复用；这不是新的持出集测试。已发布 actor 不含继续训练所需状态。 | 未发现资源条目；Follow RSI 的 `site/papers.json` 仅有历史审核状态提及。 |
| [ACE-RL](https://arxiv.org/abs/2611.16409) | **2026-11-12 · v1** | [作者仓库 `f2d04dc`](https://github.com/doyoungkim-ml/ehrl/tree/f2d04dc4c8be112db0456b423a8518903ab80fab)仅有 README 和论文，实现仍待发布。阅读 §§2.1–2.2 → §§3.1–3.2 → §§4.2、5.2 与附录 E／F.1／H。区分角色策略训练与推理期单任务 playbook 更新；参数更新 FLOPs 不包含全部生成成本。 | 下方十三个文件中未匹配到。 |
| [No Second Run](https://arxiv.org/abs/2611.10719) | **2026-11-07 · v1** | [官方 `8b5dc7d`](https://github.com/GAIR-NLP/801-30B/tree/8b5dc7dc50abf1b896afa8e0488dc081006e243b)：核对报告、图表与 README；已链接 Tiny-SFT，基础权重仍待发布，该快照没有完整训练／改进流水线。阅读 §2／表 2 → §3.3 → §4.1 → §5 → §8.1。属于人、Agent 与基础设施共同参与项目的工程阅读，并非自主重复完整训练的演示。 | 下方十三个文件中未匹配到。 |
| [MixUA](https://arxiv.org/abs/2611.10439) | **2026-11-07 · v1** | 阅读 §§3.2–3.4 → §4 → §5.3 与附录 C／G。固定方法在四种共享范围保存记忆；植入事实探针评估其披露约定，不代表一般隐私保证。未核验到官方实现或独立运行入口；附录 D 记录研究环境和成本口径。 | [pinkbubble README](https://github.com/pinkbubblebubble/awesome-rsi/blob/6cb162f94f2f66d37a84ac495b1c07eaa49fe89e/README.md#L373)。 |
| [JustRUA](https://arxiv.org/abs/2611.16009) | **2026-11-11 · v1**；**台北为 11-12** | [官方 `7429b76`](https://github.com/ZefanW/JustRUA/tree/7429b76ffc765b9feee95e2ffb4340f09163e930)：核对 adapter、安装／评测脚本与 policy。阅读 §§2.4–2.5 → §§4.2–4.3／附录 G → §5。发布代码是最终静态 adapter，与五轮改进实验分开；debug 路径检查传输和关节保持，真实评测还需模拟器、深度模型与 actor 访问。 | [Follow RSI 11 月 13 日补刊](https://github.com/adongwanai/follow-rsi/blob/f9dec2a7fdfc973e7411e00f0e5464028a5aa22b/daily/2026-11-13.md#L17)，11 月 14 日审核。 |

**覆盖范围：五个仓库、十三个公开文件。** 匹配名称、标题变体、arXiv 编号和已知官方仓库路径，再区分资源条目与状态文字。未匹配仅针对这些文件，不代表全部已收录仓库、链接论文或发现队列均未覆盖。

| 来源快照 | 检查文件 | 本轮结果 |
| --- | --- | --- |
| [Prism `b6bb140`](https://github.com/Prism-Shadow/awesome-rsi/tree/b6bb14007c5e705f7849ebcd63fe5d4cb9836e8c) | `README.md`、`site/src/data/{methods,papers,systems}.js`（四个） | 无本轮六项新增的条目；其 11 月 13 日新增的 SkillDuet 与 PASE 留在下方发布观察中。 |
| [pinkbubble `6cb162f`](https://github.com/pinkbubblebubble/awesome-rsi/tree/6cb162f94f2f66d37a84ac495b1c07eaa49fe89e) | `README.md`（一个） | 已收录 MixUA；虽有 11 月 14 日编辑，文档自述最近审核日期仍为 11 月 10 日。 |
| [lobehub `632ab50`](https://github.com/lobehub/awesome-rsi/tree/632ab5065bf579c7d1daa71bdaab801fdefd3698)；[natnew `be444d5`](https://github.com/natnew/awesome-recursive-self-improvement/tree/be444d5e019290f5f1c552a6a405e9be10450f78) | 各自 `README.md`（两个） | 仓库 head 未变，无本轮六项新增的条目。 |
| [Follow RSI `f9dec2a`](https://github.com/adongwanai/follow-rsi/tree/f9dec2a7fdfc973e7411e00f0e5464028a5aa22b) | `README.md`、`data/papers.yaml`、`site/papers.json`；`daily/2026-11-{12,13,14}.md`（六个） | JustRUA 有上方补刊；其余 JustRUA 提及和 JoMoHa 历史审核提及均为状态文字，不是独立论文条目。 |

**Follow RSI 状态。** 已提交的 [11 月 14 日简报](https://github.com/adongwanai/follow-rsi/blob/f9dec2a7fdfc973e7411e00f0e5464028a5aa22b/daily/2026-11-14.md)当期没有新增论文选录。JustRUA 保留 11 月 13 日推荐日期和 11 月 14 日审核日期，与论文日期分开。订阅 Skill 仍待发布。本次核实已提交的出版内容，不代表线上部署已验证，也不代表其他来源没有新工作。

**发布状态观察。** [PASE](https://arxiv.org/abs/2611.14019)首次提交于 11 月 10 日，**11 月 11 日更新至 v2**；其宣布的[官方仓库](https://github.com/NEUIR/PASE)在核验时返回 404。[SkillDuet](https://arxiv.org/abs/2611.12109)首次提交于 11 月 9 日，**11 月 12 日更新至 v2**；检索到的[同名仓库](https://github.com/stoney0062/SkillDuet)自述为动画／项目页面，不是已发布的研究实现。两项均未计入本轮六项新增。

旧日期记录及其批次计数保持不变。本轮阅读一手论文、文档与公开源码，未安装上游项目、调用模型、运行模拟器／训练或复现报告收益。

<a id="verification-2026-11-16"></a>

### 2026-11-16：具身闭环、实验基础设施与综述更新

**核验日期：11 月 16 日，Asia/Taipei。** 排重后新增六项，资源总数由 **107 增至 113**。RSIHub 及其关联框架／诊断论文合计一项；已收录的 Harness 专题综述仅刷新版本，不重复计数。下表为 arXiv 首次提交的 UTC 日期，不是发现日期或代码发布日期；六项新增涉及的七篇 arXiv 论文本次均为 **v1**。

| 资源 | 日期／本次核实的最新版本 | 核实的入口与发布边界 | 已检查公开文件中的覆盖 |
| --- | --- | --- | --- |
| [RSIHub](https://arxiv.org/abs/2610.32253) + [Beneath the Surface](https://arxiv.org/abs/2611.07624) | 框架 **2026-10-23 · v1**；诊断论文 **2026-11-05 · v1** | [官方 `d655429`](https://github.com/simple-agent-lab/RSIHub/tree/d6554299c58bf0fe2db04ddda0277f9db67ea680)：核对 driver、算子加载、HyperAgents recipe、验证／晋级和安装流程。框架读 §§3.1–3.3 → §4.1／附录 D；诊断读 §§3.2–4 → §§5–7。stub 第零代检查初始化，不做变异。真实运行需 Docker、任务数据与模型访问；此代码树未发现独立 EvoAudit／AGE 运行入口。 | 框架见 [pinkbubble README](https://github.com/pinkbubblebubble/awesome-rsi/blob/3c96bfb50424d7c6a8e4791cfa166c20e51f0931/README.md#L696) 和 [Follow RSI 论文记录](https://github.com/adongwanai/follow-rsi/blob/1ea3bfdd1105d026ebf5ab9dfbb87cd821ec7d51/data/papers.yaml#L1334)；这些文件未匹配到诊断论文。 |
| [ESI](https://arxiv.org/abs/2611.18176) | **2026-11-13 · v1** | [官方项目页](https://www.zerith.com/blog/esi/)已链接 11 月 16 日提交的[新源码 `bc29d46`](https://github.com/ZERITH-ZLab/ESI/tree/bc29d46f38378eb5058aeab40397f5a44c494eb2)；arXiv 中较早的代码链接返回 404。核对 README、安装／配置指南、启动脚本及提示／checkpoint 交接。读 §§3.4、4.3 → §§5.3–5.5 → §6.1 与附录 B／C。配置预览不运行仿真或学习。 | 下方十五个文件中未匹配到。 |
| [RecurIR](https://arxiv.org/abs/2611.18006) | **2026-11-13 · v1** | 读 §§3.1–3.4 → §4.4 → §§7.3–7.4、8.2。跟踪被接受的修改如何进入后续恢复策略及学习到的修订机制，恢复工具库保持固定。未核验到官方可运行实现或启动命令，按方法阅读收录。 | 下方十五个文件中未匹配到。 |
| [G-CAST](https://arxiv.org/abs/2611.17814) | **2026-11-13 · v1** | 读 §3／表 1 → §4 → §5／表 2–4。区分演化的训练奖励、晋级 checkpoint 与冻结评测奖励；业务需求和人工奖励审核仍来自外部。累积评测切片也用于晋级。未核验到官方可运行实现。 | 下方十五个文件中未匹配到。 |
| [TRUST](https://arxiv.org/abs/2611.10787) | **2026-11-07 · v1** | 读 §3 → §4／算法 1 → §5／假设 1 → §6.1 与附录 G.1／I。作为可选可靠性分支的准入方法阅读。错误控制依赖复用偏差上界，不保证每次接受的更新都变好；未核验到官方可运行实现。 | 下方十五个文件中未匹配到。 |
| [Cross-Scenario Survey](https://arxiv.org/abs/2611.14256) | **2026-11-10 · v1**；**台北为 11-11** | 读 §II-C → §III → §VIII-E → §§IX-B–D。[作者文献集 `3f99e2a`](https://github.com/jingjing12110/SE-MMAgents/tree/3f99e2aea8d42f21595bf79f4f657d95471a5cef)包含分场景／代码链接表、文献数据、论文及静态站点工具。属于阅读配套，不是 Agent 训练包；可迁移性判断是等待跨场景实测的假设。 | [pinkbubble README](https://github.com/pinkbubblebubble/awesome-rsi/blob/3c96bfb50424d7c6a8e4791cfa166c20e51f0931/README.md#L75)；本轮另新增其作者文献集链接。 |

**已收录综述刷新。** [11 月 14 日作者 PDF](https://github.com/LucasXinYu/harness-rsi/blob/7c60e793f575e31e7ead79c933086c2ad1d07239/docs/paper/Harness_RSI_Preprint_2026-11-14.pdf)为 93 页修订版，与 10 月 30 日发布的 [Preprints.org v2](https://doi.org/10.20944/preprints202610.2293.v2)分开。当前阅读路线为 §2.1（第 3 页）→ §3.2（第 8 页）→ §§4.5–5（第 12 页），附录 M（第 91 页）收录新比较。原始 **95 条类别—来源记录／62 篇论文 + 一项 benchmark** 仍冻结于 10 月 1 日；独立数据集 v0.5.0 为 **159 条记录／126 项工作**，包含定向 AI 辅助来源核查，人工裁决仍待完成。仓库 11 月 15 日的文献表更新不改变上述版本。未核验到 arXiv 版本；此前按日期记录的覆盖表保留原快照。

**覆盖范围：五个仓库、十五个公开文件。** 匹配名称、标题变体、编号及官方路径，再核对资源条目与状态提及。两份综述的作者仓库为各自条目另行核验，不纳入这五个索引的覆盖比较。未匹配不代表全部已收录仓库或其链接来源均未包含。

| 来源快照 | 检查文件 | 本轮结果 |
| --- | --- | --- |
| [Prism `57787ad`](https://github.com/Prism-Shadow/awesome-rsi/tree/57787ad4211893d7319d9c926a73d804475316eb) | `README.md`、`site/src/data/{methods,papers,systems}.js`（四个） | 无本轮六项新增的条目。新索引线索包括 FGSE、Student-Aware Teaching 和较早的 AgonAlpha 论文，本轮未新增这些条目。 |
| [pinkbubble `3c96bfb`](https://github.com/pinkbubblebubble/awesome-rsi/tree/3c96bfb50424d7c6a8e4791cfa166c20e51f0931) | `README.md`（一个） | RSIHub 与 Cross-Scenario Survey；另新增本目录已收录的 Harness 综述、ACE-RL 和 RSI Tax。其自述审核日期为 11 月 15 日。 |
| [lobehub `632ab50`](https://github.com/lobehub/awesome-rsi/tree/632ab5065bf579c7d1daa71bdaab801fdefd3698)；[natnew `7152191`](https://github.com/natnew/awesome-recursive-self-improvement/tree/7152191ed372ecbc540cfab0601a1f61de2d0d82) | 各自 `README.md`（两个） | 无本轮六项新增的条目。lobehub 未变；natnew 新增本目录已收录的 EvoRepair。 |
| [Follow RSI `1ea3bfd`](https://github.com/adongwanai/follow-rsi/tree/1ea3bfdd1105d026ebf5ab9dfbb87cd821ec7d51) | `README.md`、`data/papers.yaml`、`site/papers.json`；`daily/2026-11-{11,12,13,14,15}.md`（八个） | RSIHub 有正式论文条目。检查的 11 月 16 日 daily 路径返回 404，未计入十五个成功读取文件。 |

**Follow RSI 状态。** 11 月 16 日来源快照中，最新已发布简报仍为 [11 月 15 日](https://github.com/adongwanai/follow-rsi/blob/1ea3bfdd1105d026ebf5ab9dfbb87cd821ec7d51/daily/2026-11-15.md)。该期没有以当天为日期的新选录，11 月 11–12 日补刊则包含 11 月 15 日审核的补充；刊期、审核日期与论文日期分别保留。订阅 Skill 仍待发布；核验的是已提交内容，不代表线上部署或全天来源覆盖均已验证。

**发布状态观察。** [PASE 宣布的仓库](https://github.com/NEUIR/PASE)仍返回 404；已找到的 [SkillDuet 项目页快照 `52fddde`](https://github.com/stoney0062/SkillDuet/tree/52fddde400a9ab9828fe330bf2ce34486f7f5120)未变，没有发布研究实现。两项继续保留在观察中，不作为可运行项目新增。

旧日期记录及其批次计数保持不变。本轮为一手论文、文档与源码核验，未安装上游项目、调用模型、运行模拟器／训练或复现报告收益。

<a id="verification-2026-11-18"></a>

### 2026-11-18：Agent 继承、训练环境与持续学习评测

**核验于 11 月 18 日，Asia/Taipei。** 排重后新增六项，目录从 **113 增至 119** 项。论文日期采用 arXiv 首次提交的 UTC 日期，最新核验版本与仓库快照日期分别记录。

| 资源 | 首次提交日期／最新核验版本 | 已核验入口与证据范围 | 受检索引中的覆盖 |
| --- | --- | --- | --- |
| [ELITE](https://arxiv.org/abs/2611.21056) | **2026-11-16 · v1** | 读 §§4.1–4.2／附录 A.6 → §§5.1–5.3／附录 A.5。确定性检查决定整合后的后代能否继续演化，任务成绩在演化后测量。60 道 Pro 任务用于 DGM／HGM 的搜索反馈，Verified 与 Polyglot 用于迁移评测。报告时间对应各方法的实测预算与并发配置。论文阅读，未核验到官方可运行实现。 | [Follow RSI 11 月 16 日刊](https://github.com/adongwanai/follow-rsi/blob/9f62739a91bc446ef8ed0be7e595955d09ea6093/daily/2026-11-16.md#L17)。 |
| [RepoFactory](https://arxiv.org/abs/2611.21152) | **2026-11-16 → v2，2026-11-17** | [项目说明 `133f7cd`](https://github.com/IQuestLab/RepoFactory/tree/133f7cd998a049c94f86d420491e462456478320)及[数据发布 `efdcaa8`](https://huggingface.co/datasets/IQuestLab/RepoFactory/tree/efdcaa8f6ea1bfa55eed2263e39186b928c7da88)。读 §§3.2 与 5.6。公开发布含 200 个演化前环境与镜像，论文完整集合有 10,159 个环境。已检查 `000001` 的任务归档及镜像可用性。文档中的 Docker／Harbor oracle 和 no-op 检查无需模型。 | 下列十八个文件中未匹配到。 |
| [WikiTrace](https://arxiv.org/abs/2611.14320) | **2026-11-10 · v1**（台北为 11 月 11 日） | [官方源码 `dc06570`](https://github.com/yukyeongleee/wikitrace/tree/dc06570f2fc69e20d36fede62128a806e35edfcd)。读 §§3–4。从训练轨迹构建带证据链接的经验，再检查只读记忆及配对 Gain／Regression 分析。ALFWorld 实验需 Python、Docker、环境数据与模型访问。结果基于一个模型系列与一种终端 Harness。 | 下列十八个文件中未匹配到。 |
| [RSI-PDEbench](https://arxiv.org/abs/2611.14949) | **2026-11-11 · v1** | [项目网站](https://jeremylu916.github.io/RSI-PDE/)及 §§2.4、3.2、4、5.4、6。运行中的 Agent 看不到隐藏测试反馈。作者曾用基准结果辅助开发，部分美元成本来自事后按停止规则回放。所链接代码仓库与数据集 API 分别返回 404 和 401，论文及项目网站为已核验入口。 | [pinkbubble 方法条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/3c96bfb50424d7c6a8e4791cfa166c20e51f0931/README.md#L257)、[评测条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/3c96bfb50424d7c6a8e4791cfa166c20e51f0931/README.md#L483)及 [Follow RSI 11 月 11 日补刊](https://github.com/adongwanai/follow-rsi/blob/9f62739a91bc446ef8ed0be7e595955d09ea6093/daily/2026-11-11.md#L29)。 |
| [Continual-ARC](https://arxiv.org/abs/2611.14505) | **2026-11-10 → v3，2026-11-15**（首次提交在台北为 11 月 11 日） | [官方源码 `513dd67`](https://github.com/unifyai/continual-arc/tree/513dd67f6e9b7bb1224a57d64c7f66c4e3828fea)及[公开回放](https://continual-arc.unify.ai/runs)。读 §§2.1–2.4 → §§3–4。已检查归档及 report／transfer 实现。冻结测试区分已见任务的新实例与任务流之外的任务。ARC-AGI-1 持出任务公开，评分使用反馈预算，另行记录推理及训练成本。 | [Follow RSI 11 月 16 日刊](https://github.com/adongwanai/follow-rsi/blob/9f62739a91bc446ef8ed0be7e595955d09ea6093/daily/2026-11-16.md#L38)。 |
| [RSI Observatory](https://github.com/Fucheng1245/RSI-Observatory) | 仓库创建于 **2026-09-09**。评分卡标示 **2026-09-10** 审阅。 | [固定源码 `2444234`](https://github.com/Fucheng1245/RSI-Observatory/tree/244423414357d1ebaba09b8b12c40ee92ed9091f)。读 `START_HERE.md` → `SCORECARD.md` → `SOURCE_REVIEW.md` → `radar/LATEST.md`。雷达刊期标为 11 月 16 日，11 月 17 日的自动数据更新未改变 9 月 10 日的编辑审阅日期。新索引的[雷达](https://github.com/Fucheng1245/RSI-Observatory/blob/244423414357d1ebaba09b8b12c40ee92ed9091f/radar/LATEST.md#L35)有 RSI-PDEbench 线索。 | [pinkbubble 阅读清单](https://github.com/pinkbubblebubble/awesome-rsi/blob/3c96bfb50424d7c6a8e4791cfa166c20e51f0931/README.md#L842)。 |

**覆盖范围。** 在下列五个已收录索引的十八个公开文件中匹配名称、标题、论文编号或仓库路径。覆盖仅指受检文件中的条目。新收录的 Observatory 单独核验。

| 来源快照 | 受检文件 | 本批结果 |
| --- | --- | --- |
| [Prism `57787ad`](https://github.com/Prism-Shadow/awesome-rsi/tree/57787ad4211893d7319d9c926a73d804475316eb) | `README.md`、`site/src/data/{methods,papers,systems}.js`（四个） | 与 11 月 16 日一致，未找到新增六项的条目。 |
| [pinkbubble `3c96bfb`](https://github.com/pinkbubblebubble/awesome-rsi/tree/3c96bfb50424d7c6a8e4791cfa166c20e51f0931) | `README.md`（一个） | 与 11 月 16 日一致，覆盖 RSI-PDEbench 和 RSI Observatory。 |
| [lobehub `632ab50`](https://github.com/lobehub/awesome-rsi/tree/632ab5065bf579c7d1daa71bdaab801fdefd3698)及 [natnew `7152191`](https://github.com/natnew/awesome-recursive-self-improvement/tree/7152191ed372ecbc540cfab0601a1f61de2d0d82) | 各自的 `README.md`（两个） | 均与 11 月 16 日一致，未找到新增六项的条目。 |
| [Follow RSI `9f62739`](https://github.com/adongwanai/follow-rsi/tree/9f62739a91bc446ef8ed0be7e595955d09ea6093) | `README.md`、`data/papers.yaml`、`site/papers.json`及 11 月 11–18 日的八份中文刊期（十一个） | 11 月 16 日刊覆盖 ELITE 和 Continual-ARC，11 月 11 日补刊覆盖 RSI-PDEbench。对应匹配来自刊期。 |

**Follow RSI 状态。** 11 月 18 日的提交发布 11 月 16–18 日刊及历史补录。11 月 16 日刊包含 7 项，审核实际在 11 月 18 日完成。11 月 17 日和 [11 月 18 日](https://github.com/adongwanai/follow-rsi/blob/9f62739a91bc446ef8ed0be7e595955d09ea6093/daily/2026-11-18.md)简报各自记录当期收录 0 项。该快照记录 11 月 18 日 Hugging Face 榜单尚未就绪，Semantic Scholar 信源只实现部分覆盖。README 仍将订阅 Skill 标为即将推出。本段依据已提交内容。

**发布观察。** [PASE 仓库](https://github.com/NEUIR/PASE)仍返回 404。[SkillDuet 项目页 `52fddde`](https://github.com/stoney0062/SkillDuet/tree/52fddde400a9ab9828fe330bf2ce34486f7f5120)和 [ACE-RL 论文仓库 `f2d04dc`](https://github.com/doyoungkim-ml/ehrl/tree/f2d04dc4c8be112db0456b423a8518903ab80fab)均与此前一致。本轮未核验到 RecurIR 的官方可运行实现。

本轮检查一手论文、公开工件及所选源码。运行与回放命令按文档和源码核对，未执行上游实验。

<a id="verification-2026-11-23"></a>

### 2026-11-23：模块化 Harness、持久技能与模型编辑

**核验日期：11 月 23 日，Asia/Taipei。** 对现有 119 项排重后新增七项，总数增至 **126**。论文日期为 arXiv 首次提交的 UTC 日期，发布工件、工程报告与索引快照另记日期。

| 资源 | 日期／本次核实的最新版本 | 核实的入口与证据范围 | 已检查索引的覆盖 |
| --- | --- | --- | --- |
| [BeforeRSI](https://github.com/Cherish0925/BeforeRSI) | RSI 快照 **2026-10-19**，双语整理版 **2026-10-20** | [固定快照 `f6f8d2f`](https://github.com/Cherish0925/BeforeRSI/tree/f6f8d2fbe397a102f80501deb38bd029edd86218)。11 月 9 日提交增加独立的现代 AI 研究谱系。RSI 目录的 141 条记录分为 118 条方法、1 条初筛和 22 条历史或背景。已核对离线 ZIP 中的单一 HTML 与 Model／LLM 手册。先从三条机制路线和手册第 01、21–23 章入手。实验 003 是检验后继系统改进能力的拟议对照。 | [LobeHub 相关目录](https://github.com/lobehub/awesome-rsi/blob/1ed3074bcac80673a3e30780a90cc78a2e5b590d/README.md#L492)。 |
| [Harnesses That Improve Themselves](https://arxiv.org/abs/2611.22299) | **2026-11-17 · v1** | 读 §§II–III → §IV → §VII／表 IV。外部优化器提出运行时修改。SWE-bench Lite 子集含 12 道开发题、8 道验证题和 40 道测试题。用原模型时，模块化方案通过 16/40，平均每题运行消耗 46.7k tokens。全量重写通过 17/40，消耗 451.6k。两案的搜索成本和轮次不同。已核验的学习入口为论文。 | [pinkbubble 概览](https://github.com/pinkbubblebubble/awesome-rsi/blob/a1a573c71443056ce5c9dcc6eaa58f4372e6da0e/README.md#L74)。 |
| [Perplexity：Self-improving skills](https://www.perplexity.ai/en-GB/hub/blog/self-improving-skills) | 作者报告 **2026-11-18** | 看图 2、4 和 5，分别追踪证据、个人技能版本、配对回放和内置技能审批。持续八周的随机实验与覆盖九类任务的 16 个配对实例离线实验支持不同主张。[SkillLearnBench `726e1f7`](https://github.com/cxcscmu/SkillLearnBench/tree/726e1f79b96b0cb3d729d0e55a1c847e0b5353ae) 是供延伸阅读的独立公开评测。该生产系统的已核验入口为作者报告。 | 报告未匹配。延伸评测见 [Prism README](https://github.com/Prism-Shadow/awesome-rsi/blob/f319302e21d6e5ab4f564519a6b8fce4e4a7293c/README.md#L530) 与[论文数据](https://github.com/Prism-Shadow/awesome-rsi/blob/f319302e21d6e5ab4f564519a6b8fce4e4a7293c/site/src/data/papers.js#L780)。 |
| [GUARD](https://arxiv.org/abs/2611.23476) | **2026-11-17 · v1**（台北 11 月 18 日） | 读 §§4.1–4.4／算法 1 → §4.5 → §§6.2–6.4。修订后的提案提示词指导后续轮次，Soft-HURT 门控用于 playbook 更新。非回退条件适用于门控缓冲区的自评分。文中部署 token 减少 54.5% 对应托管 EvoHarnessBench 的 43 项子集。附录将参考 Harness 标为待批准发布。 | [pinkbubble 方法条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/a1a573c71443056ce5c9dcc6eaa58f4372e6da0e/README.md#L267)和 [Observatory 论文流](https://github.com/Fucheng1245/RSI-Observatory/blob/7fb326b0e271f50392835d69a9c8bc5a3c42f161/README.md#L172)。 |
| [BaseRSI](https://arxiv.org/abs/2611.24578) | **2026-11-18 · v1** | 核对[官方代码 `ecafed3`](https://github.com/beita6969/BaseRSI/tree/ecafed335b96298b46a864b8004af5f0c8a8bd55)（11 月 21 日）及模型、数据元信息。读 §§4.1–4.3 和附录 D。编辑后学生模型的回答进入后续内化，外环提案仍来自原始模型。列出流程时无需加载模型，完整实验使用 27B 权重和作者的 GPU 配置。报告中的三个种子均对同一个编辑后检查点采样。 | [pinkbubble 方法条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/a1a573c71443056ce5c9dcc6eaa58f4372e6da0e/README.md#L264)和 [Observatory 论文流](https://github.com/Fucheng1245/RSI-Observatory/blob/7fb326b0e271f50392835d69a9c8bc5a3c42f161/README.md#L166)。 |
| [IBM：How Much Should an Agent Remember?](https://arxiv.org/abs/2611.26361) | **2026-11-19 · v1**（台北 11 月 20 日） | [altk-evolve 源码 `03f83be`](https://github.com/AgentToolkit/altk-evolve/tree/03f83be7480bf0be3f4aa6e868b832486e064718)（11 月 20 日）。[指南闭环教程](https://github.com/AgentToolkit/altk-evolve/blob/03f83be7480bf0be3f4aa6e868b832486e064718/docs/tutorials/guidelines-loop.md)使用算术 Agent、Phoenix、模型和 embedding 服务。读 The System、Measurement Setting 与 Insights 1、3、5、6。追踪合并时来源计数守恒及记忆选择。作者从 train/dev 轨迹提取经验，并在 test_normal 对比记忆配置。固定全量指南规则提供另一组对照。 | 在下列 21 个文件中未匹配。 |
| [SkillDiff](https://arxiv.org/abs/2611.25534) | **2026-11-19 · v1** | [官方源码 `db2cdbd`](https://github.com/LitaoGuo/How-Self-Evolution-Reshapes-Skills/tree/db2cdbde29e752ebc9cc81817f17400b64056c40)。读 §§2–4，分别看重写、保留与标注模型先验之外的知识。已发布曲线 CSV 可在本地无模型绘图。从头计分需要另备技能输入、运行基准并调用模型。 | 在下列 21 个文件中未匹配。 |

**覆盖范围。** 对 6 个已收录索引的 21 个公开文件按名称、标题、论文编号或官方仓库路径匹配，区分自动论文流与编辑条目。

| 来源快照 | 核验文件 | 本轮结果 |
| --- | --- | --- |
| [Prism `f319302`](https://github.com/Prism-Shadow/awesome-rsi/tree/f319302e21d6e5ab4f564519a6b8fce4e4a7293c) | `README.md`、`site/src/data/{methods,papers,systems}.js`（四个） | 有延伸阅读 SkillLearnBench。最新提交增加 MetaAct 和 EvoDisco。 |
| [pinkbubble `a1a573c`](https://github.com/pinkbubblebubble/awesome-rsi/tree/a1a573c71443056ce5c9dcc6eaa58f4372e6da0e) | `README.md`（一个） | 有模块化 Harness 论文、GUARD 和 BaseRSI 的编辑条目。README 记载审阅日期为 11 月 19 日。 |
| [LobeHub `1ed3074`](https://github.com/lobehub/awesome-rsi/tree/1ed3074bcac80673a3e30780a90cc78a2e5b590d) 与 [natnew `7152191`](https://github.com/natnew/awesome-recursive-self-improvement/tree/7152191ed372ecbc540cfab0601a1f61de2d0d82) | 各自 `README.md`（两个） | LobeHub 包含 BeforeRSI。LobeHub 最新提交更新 CI，natnew 保持上轮快照。 |
| [Follow RSI `9f62739`](https://github.com/adongwanai/follow-rsi/tree/9f62739a91bc446ef8ed0be7e595955d09ea6093) | `README.md`、`data/papers.yaml`、`site/papers.json` 与 11 月 11–18 日各刊期（十一个） | 源码快照未变。所查文件无本轮七项的条目。 |
| [RSI Observatory `7fb326b`](https://github.com/Fucheng1245/RSI-Observatory/tree/7fb326b0e271f50392835d69a9c8bc5a3c42f161) | `README.md`、`PAPERS.md`、`radar/LATEST.md`（三个） | 自动更新的 README 论文流列出 GUARD 与 BaseRSI。 |

**Follow RSI 状态。** [线上日报索引](https://adongwanai.github.io/follow-rsi/daily/index.html)与固定源码均更新至[11 月 18 日简报](https://github.com/adongwanai/follow-rsi/blob/9f62739a91bc446ef8ed0be7e595955d09ea6093/daily/2026-11-18.md)。该提交中 11 月 19–23 日的五个刊期路径返回 404，未计入 21 个成功读取的文件。README 仍将订阅 Skill 标为即将推出。

本轮核验原论文、公开工件及相关源码。运行说明对应文档所示的入口和依赖，上游实验未实跑。

<a id="verification-2026-11-24"></a>

### 2026-11-24：决策 Harness、后训练与协同演化评测

**核验日期：11 月 24 日，Asia/Taipei。** 本轮新增五项，目录从 **126 增至 131**。排重检查了名称、别名、arXiv 记录、官方仓库与既有指南中的配套材料。SkillDiff 保留既有条目，SkillLearnBench 仍作为 Perplexity 的延伸阅读。RSIBench-Infra 跨任务评测基础设施优化，现有 InfraRSI 条目介绍具体优化器。下表日期按论文提交历史的 UTC 日期记录。

| 资源 | 首次日期／本次核实的最新版本 | 核实的入口与证据范围 | 已检查索引的覆盖 |
| --- | --- | --- | --- |
| [JevRSI](https://arxiv.org/abs/2611.22432) | **2026-11-17 → v3，2026-11-19** | [官方源码 `825a4e8`](https://github.com/usail-hkust/JevRSI/tree/825a4e83e6c6805c7b7255d514e62b3668a20a76)。读 §§3.1–3.2 和 §4.3，追踪环境反馈如何写成可复用模块。离线 mock 无需模型，实跑完成一个回合和一次 System-2 审查，未发布新模块。真实运行需要模型访问与任务资产。默认评测仍可写入技能库，论文的推理延迟口径为 System-1 模型调用。 | [pinkbubble 方法条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/a1a573c71443056ce5c9dcc6eaa58f4372e6da0e/README.md#L270)、[Follow RSI 11 月 19 日刊](https://github.com/adongwanai/follow-rsi/blob/818ffb7e86609780da093541af1ee281bea7fd3f/daily/2026-11-19.md#L31)。 |
| [AutoMaster](https://arxiv.org/abs/2611.26510) | **2026-11-19 → v2，2026-11-20**（首版台北 11 月 20 日） | [官方源码 `116c295`](https://github.com/RUCAIBox/AutoMaster/tree/116c295dfdb7729e8f8684d85dea867c5fd9806e)。读 §§3.1–3.3 和 §§5.2–5.3。教师模型固定，在技能指导下生成轨迹，每轮 SFT 从同一学生检查点开始。公开版提供九套技能和推理评测配置，研究控制器、教师生成服务与 SFT 编排在本次发布范围之外。 | [Follow RSI 11 月 20 日刊](https://github.com/adongwanai/follow-rsi/blob/818ffb7e86609780da093541af1ee281bea7fd3f/daily/2026-11-20.md#L36)。 |
| [CoEvoBench](https://arxiv.org/abs/2611.27116) | **2026-11-20 · v1** | [官方源码 `d39a924`](https://github.com/AlibabaResearch/CoEvoBench/tree/d39a924c8985806933c94777d8e969d6e756262c)。读 §§3.2–3.4 和 §§5.1–5.3，查看模型与 Harness 联合编辑和独立评测划分。本机以 Docker 运行 CPU 示例，两道可见算术题均完成（`n=2`、`score=1.0000`），无需模型或 GPU。论文研究设置为 24 小时预算、四张 GPU。所查版本仍将正式终评和结果对照标为实验功能。 | [Follow RSI 11 月 20 日刊](https://github.com/adongwanai/follow-rsi/blob/818ffb7e86609780da093541af1ee281bea7fd3f/daily/2026-11-20.md#L47)。 |
| [RSIBench-Infra](https://arxiv.org/abs/2611.24395) | **2026-11-18 · v1** | [项目网站快照 `5bb554a`](https://github.com/rsibench-infra/rsibench-infra.github.io/tree/5bb554a6d622736a31cc9d711168ab8f041e3b30)。读 §§3–4 → §5，查看公开榜单的 20 个任务、五任务 Lite 子集及部分轨迹。评测协议在质量约束下度量加速。官网将评测运行器标为待发布，本轮核实的入口为论文和公开工件。 | [Prism 基准列表](https://github.com/Prism-Shadow/awesome-rsi/blob/0674413ab210a460c0c6c4080b0cf0f749d8aa98/README.md#L523)、[论文数据](https://github.com/Prism-Shadow/awesome-rsi/blob/0674413ab210a460c0c6c4080b0cf0f749d8aa98/site/src/data/papers.js#L4)、[pinkbubble 基准条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/a1a573c71443056ce5c9dcc6eaa58f4372e6da0e/README.md#L508)、[Observatory 论文流](https://github.com/Fucheng1245/RSI-Observatory/blob/fb92cda01aa5b713f6b87c1f330f4bd887800f42/README.md#L167)和[雷达](https://github.com/Fucheng1245/RSI-Observatory/blob/fb92cda01aa5b713f6b87c1f330f4bd887800f42/radar/LATEST.md#L37)。 |
| [Self-Improvement Memory（SIM）](https://arxiv.org/abs/2611.18856) | **2026-11-13 · v1**（台北 11 月 14 日） | 读 §§3.2–3.3 → §4.4 → 附录 D–F 和[作者讲解](https://lucasxinyu.github.io/sim/)。配对试验从同一个已演化 Harness 开始，对比携带修改历史与只携带 Harness 两种延续方式。编码实验十组配对的终局平均相差 +2.36 点，九组为正，一组为负。本轮核实为阅读入口。 | [Prism 方法列表](https://github.com/Prism-Shadow/awesome-rsi/blob/0674413ab210a460c0c6c4080b0cf0f749d8aa98/README.md#L116)和[方法数据](https://github.com/Prism-Shadow/awesome-rsi/blob/0674413ab210a460c0c6c4080b0cf0f749d8aa98/site/src/data/methods.js#L93)。 |

**覆盖范围。** 按名称、标题、编号和官方路径在 6 个已收录索引的 26 个公开文件中匹配本轮条目。上游版本未变的文件沿用前一次核验结果。自动论文流与编辑条目分别注明。

| 来源快照 | 核验文件 | 相对 11 月 23 日的变动 |
| --- | --- | --- |
| [Prism `0674413`](https://github.com/Prism-Shadow/awesome-rsi/tree/0674413ab210a460c0c6c4080b0cf0f749d8aa98) | `README.md`、`site/src/data/{methods,papers,systems}.js`（四个） | 新增 Embodied-Harness、SkillBridge、MULTILOOP 等条目。 |
| [pinkbubble `a1a573c`](https://github.com/pinkbubblebubble/awesome-rsi/tree/a1a573c71443056ce5c9dcc6eaa58f4372e6da0e) 与 [natnew `7152191`](https://github.com/natnew/awesome-recursive-self-improvement/tree/7152191ed372ecbc540cfab0601a1f61de2d0d82) | 各自 `README.md`（两个） | 两个来源版本均未变。 |
| [LobeHub `c7ae25e`](https://github.com/lobehub/awesome-rsi/tree/c7ae25edef882b9af5bcc8049d086b400b121d6a) | `README.md`（一个） | 更新已有 *First Steps Toward Automated AI Research* 条目的链接。 |
| [Follow RSI `818ffb7`](https://github.com/adongwanai/follow-rsi/tree/818ffb7e86609780da093541af1ee281bea7fd3f) | `README.md`、`data/papers.yaml`、`site/papers.json` 与 11 月 11–23 日各刊期（十六个） | 发布 11 月 19–23 日各刊期，并更新此前材料。所查版本的 11 月 24 日刊期路径返回 404。 |
| [RSI Observatory `fb92cda`](https://github.com/Fucheng1245/RSI-Observatory/tree/fb92cda01aa5b713f6b87c1f330f4bd887800f42) | `README.md`、`PAPERS.md`、`radar/LATEST.md`（三个） | 11 月 23 日周更刷新自动论文流及雷达。 |

**Follow RSI 状态。** [线上日报索引](https://adongwanai.github.io/follow-rsi/daily/index.html)与固定源码均更新至 [11 月 23 日简报](https://github.com/adongwanai/follow-rsi/blob/818ffb7e86609780da093541af1ee281bea7fd3f/daily/2026-11-23.md)。简报记载当日无入选，并按先前刊期补录。README 仍将订阅 Skill 标为即将推出。[11 月 19 日刊的 SkillDiff 条目](https://github.com/adongwanai/follow-rsi/blob/818ffb7e86609780da093541af1ee281bea7fd3f/daily/2026-11-19.md#L47)为本目录既有条目补充了索引覆盖。

运行核验覆盖 JevRSI mock 和 CoEvoBench 教学示例。五项条目均核对了原论文及可用的公开工件。

<a id="verification-2026-11-25"></a>

### 2026-11-25：运行时钩子、任务生成与评测证据

**核验日期为 11 月 25 日，Asia/Taipei。** 本轮新增五项，目录从 **131 增至 136**。按资源名、别名、arXiv 编号和官方链接与仓库已跟踪的 Markdown 排重，覆盖历史记录和配套链接。Embodied-Harness 与 MULTILOOP 已出现在 [11 月 24 日记录](#verification-2026-11-24)。FinEvo 与近名的 [FinEvo-Bench](https://arxiv.org/abs/2608.06144) 是两项独立工作。下表论文日期按提交历史的 UTC 日期记录。

| 资源 | 首次日期／本次核实的最新版本 | 核实的入口与证据范围 | 已检查索引的覆盖 |
| --- | --- | --- | --- |
| [HookEvo](https://arxiv.org/abs/2611.27294) | **2026-11-20 · v1** | 读 §§3.1–3.3 与图 3。外部改进器修改可共享回合状态的钩子，固定控制器将获准代码带入下一轮。[11 月 24 日源码 `6322d74`](https://github.com/huangshengzebluesky/HookEvo/tree/6322d7448b297a1553b79b3532a429aacd9ade36)包含控制器和 ALFWorld、DBBench、WebShop 插件。论文报告的 OSBench narrow 配置随发布提供 80 条训练任务 ID。所查版本缺少 README 链接的复现指南。使用脚本化 provider 跑通官方合成练习的 A、B、C，A 保留基线，B/C 各晋级 `v01`。练习需要 Python 3.10–3.12 和 Node.js 22.19 或更新版本。 | 所查文件未匹配。 |
| [FinEvo](https://arxiv.org/abs/2611.28239) | **2026-11-20 · v1**（台北 11 月 21 日） | 读 §§3.2–3.3、§§4.2–4.3 与图 1，了解如何从工作簿构造挑战并计算可执行奖励。[源码 `c94868d`](https://github.com/pcj-sudo/FinEvo/tree/c94868d3246047e4dbd04133a5e72ccc34831baa)提供 20 道示例。官方校验脚本在 Python 3.12 通过，检查任务包、文件哈希及训练配置，运行中没有重算工作簿或调用模型。论文评估一个生成—学习周期，88 个训练任务和 22 个留出任务来自 11 份源工作簿。真实电子表格任务需要 Python 3.12、Docker、LibreOffice 和模型端点。 | [pinkbubble 自改进条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/f38e3a07368d856fa3852922f8c891b6daa2dc54/README.md#L346)。 |
| [REAL Lab RSI Interactive Tutorial](https://real-lab-nu.github.io/rsi-interactive-tutorial/general/) | **2026-11-24 · 源码 `134733b`**（台北 11 月 25 日） | 打开通用双语课程，从社区活动教学推演及其十张文献卡入手。[源码快照 `134733b`](https://github.com/REAL-Lab-NU/rsi-interactive-tutorial/tree/134733b92427650c36b68cad9ae392d252db3212)提供课程和文献数据。推演使用固定教学逻辑，在浏览器内即可运行。线上通用课程返回 HTTP 200，固定版本的课程测试通过全部七项。 | 所查文件未匹配。 |
| [ComputeWise](https://arxiv.org/abs/2611.31027) | **2026-11-23 · v1**（台北 11 月 24 日） | 读 §§4–5 和 §§7.2–8，了解模拟 GPU 时间、可比干预与比较的边界。[源码 `ed09795`](https://github.com/SalesforceAIResearch/computewise/tree/ed097953b307f5ef8a0bc28048b21641272d804f)和[公开数据 `9bdd145`](https://huggingface.co/datasets/Salesforce/computewise/tree/9bdd145383a7d823ca9d3125da69e04e5374e1dc)区分相对参考值的额外耗时与单次运行中的多余 GPU 工作。本轮离线查阅公开数据的 45 项任务、748 条运行记录。论文主实验使用九项任务。新模拟实验需要 Linux x86-64、Docker、特权环境配置、存储和模型访问。 | [pinkbubble 效率评测条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/f38e3a07368d856fa3852922f8c891b6daa2dc54/README.md#L586)。 |
| [Which Failure Does an Intervention Repair?](https://arxiv.org/abs/2611.29290) | **2026-11-22 · v1** | 读 §2 和 §§4–6。查看一次只变动一个因素的配对对照，再看反馈何时带来修复、冻结的技能何时迁移失败。[源码 `183fa2a`](https://github.com/Zihan-Zoe/same-skill-different-harness/tree/183fa2a0012e07f7e2678a3fba626bc882900454)和[数据 `e9b538f`](https://huggingface.co/datasets/Zihan-Zoe/same-skill-different-harness/tree/e9b538f93a16647ddd38dd1f9bb5cf6a139fb8d9)提供 718,848 条运行记录和 3,939 条失败队列记录。在本机用公开的 §6 小样本脚本回放固定的运行记录，无需模型或 GPU。20 题小样本配置重算结果为 57.39，始终使用 GPT-5.6-sol 的对照为 53.47。公开表格未附原始轨迹与原题。 | 所查文件未匹配。 |

**覆盖范围。** 按名称、标题、编号和官方链接，在六个既有索引的 26 个公开文件中匹配条目。版本未变的文件沿用此前核验结果。

| 来源快照 | 核验文件 | 相对 11 月 24 日的变动 |
| --- | --- | --- |
| [Prism `0674413`](https://github.com/Prism-Shadow/awesome-rsi/tree/0674413ab210a460c0c6c4080b0cf0f749d8aa98) | `README.md`、`site/src/data/{methods,papers,systems}.js`（四个） | 版本未变。 |
| [pinkbubble `f38e3a0`](https://github.com/pinkbubblebubble/awesome-rsi/tree/f38e3a07368d856fa3852922f8c891b6daa2dc54) | `README.md`（一个） | 11 月 24 日更新加入 FinEvo 和 ComputeWise。 |
| [LobeHub `c7ae25e`](https://github.com/lobehub/awesome-rsi/tree/c7ae25edef882b9af5bcc8049d086b400b121d6a) 与 [natnew `7152191`](https://github.com/natnew/awesome-recursive-self-improvement/tree/7152191ed372ecbc540cfab0601a1f61de2d0d82) | 各自 `README.md`（两个） | 两个版本均未变。 |
| [Follow RSI `818ffb7`](https://github.com/adongwanai/follow-rsi/tree/818ffb7e86609780da093541af1ee281bea7fd3f) | `README.md`、`data/papers.yaml`、`site/papers.json` 与 11 月 11–23 日各刊期（十六个） | 版本未变。11 月 24 和 25 日的日刊路径均返回 404。 |
| [RSI Observatory `3e6e55f`](https://github.com/Fucheng1245/RSI-Observatory/tree/3e6e55f3c8394a7fe7a5dd6bb4902b1a3d9b32f2) | `README.md`、`PAPERS.md`、`radar/LATEST.md`（三个） | 11 月 24 日自动更新了 README 中的仓库指标。论文列表和雷达文件未变。 |

**Follow RSI 状态。** [线上日报索引](https://adongwanai.github.io/follow-rsi/daily/index.html)和固定源码当前都更新至 [11 月 23 日简报](https://github.com/adongwanai/follow-rsi/blob/818ffb7e86609780da093541af1ee281bea7fd3f/daily/2026-11-23.md)。README 仍将订阅 Skill 标为即将推出。

<a id="verification-2026-11-26"></a>

### 2026-11-26：机器人协同演化与纵向评测

**核验日期为 11 月 26 日，Asia/Taipei。** 本轮新增两项，目录从 **136 增至 138**。按名称、别名、arXiv 编号与官方链接，在上一版目录全部已跟踪的 Markdown 中排重，涵盖配套链接和历史核验记录。下表论文日期按提交历史的 UTC 日期记录。

| 资源 | 首次日期／本次核实的最新版本 | 核实的入口与证据范围 | 已检查索引的覆盖 |
| --- | --- | --- | --- |
| [RoboEvo²](https://arxiv.org/abs/2611.34675) | **2026-11-25 · v1**（台北 11 月 26 日） | 按 §§3.1–3.4 → §4.1 与图 3 → 附录 D 阅读，了解策略与 Harness 如何相互更新。策略失败引导 Harness 搜索，成功的纠错轨迹监督下一轮策略。[源码 `cd0a8ee`](https://github.com/kaiknower/RoboEvo2/tree/cd0a8ee12dd9e4616d8804ef5ffed537d4f5d63d)提供演化与混合评测入口。在 Python 3.12 上通过官方配置校验，并用自带命令列出了五个初始技能，无需模拟器、模型或 GPU。完整仿真实验需要 LIBERO-PRO 运行时、策略检查点和规划模型。配套运行时地址仍为占位符，[作者权重](https://huggingface.co/Liukaikai/RoboEvo2)需通过审批获取。 | 所查文件未匹配。 |
| [EvoLink-Bench](https://arxiv.org/abs/2611.34400) | **2026-11-25 · v1** | 读 §§4–5.5 和[评测协议](https://github.com/BUAA-Self-Evolving/EvoLink-Bench/blob/110adacd7339040a12ecacd8da795d9fcbd0d21f/docs/protocol.md)，沿有依赖关系的任务追踪 Reset、Frozen 和 Evolving 三种条件。[源码 `110adac`](https://github.com/BUAA-Self-Evolving/EvoLink-Bench/tree/110adacd7339040a12ecacd8da795d9fcbd0d21f)附离线脚本示例。用 Python 3.12 实跑完成两个回合、三次交互和零次模型调用，覆盖重试通过及跨轮保留文件。论文的 19,635 个评分位置按评测事件计数。所查源码缺少完整重放所需的版本化任务包、历史配置和评分资产。 | 所查文件未匹配。 |

[AHE](https://arxiv.org/abs/2604.25850v5)于 4 月 28 日提交首版，11 月 22 日更新至 v5，均为 UTC 日期。AHE 已作为 [SelfImprove-Bench/Farm](practice-guide_zh.md#selfimprove-bench) 的后端出现，本轮在该处补充论文与[官方实现 `182ea06`](https://github.com/china-qijizhifeng/agentic-harness-engineering/tree/182ea06e578df7b1d503eca537503c1e4c5a8a58)，并指向示例分析和变更清单供阅读。AHE 已收录于 [Prism](https://github.com/Prism-Shadow/awesome-rsi/blob/0674413ab210a460c0c6c4080b0cf0f749d8aa98/README.md#L171)、[pinkbubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/f38e3a07368d856fa3852922f8c891b6daa2dc54/README.md#L749)、[LobeHub](https://github.com/lobehub/awesome-rsi/blob/07e735c48efe02305bd8e8d40f631f4988e2af8a/README.md#L198)、[Follow RSI](https://github.com/adongwanai/follow-rsi/blob/818ffb7e86609780da093541af1ee281bea7fd3f/README.md#L88)与 [RSI Observatory](https://github.com/Fucheng1245/RSI-Observatory/blob/a6fdac54ef85ee2cc5fc86c28d35a3b6fffe3e24/PAPERS.md#L135)。

**覆盖范围。** 核查六个已收录索引的 27 个公开文件。上游版本未变的文件沿用此前结果。

| 来源快照 | 核验文件 | 相对 11 月 25 日的变动 |
| --- | --- | --- |
| [Prism `0674413`](https://github.com/Prism-Shadow/awesome-rsi/tree/0674413ab210a460c0c6c4080b0cf0f749d8aa98) | `README.md`、`site/src/data/{methods,papers,systems}.js`（四个） | 版本未变。 |
| [pinkbubble `f38e3a0`](https://github.com/pinkbubblebubble/awesome-rsi/tree/f38e3a07368d856fa3852922f8c891b6daa2dc54) 与 [natnew `7152191`](https://github.com/natnew/awesome-recursive-self-improvement/tree/7152191ed372ecbc540cfab0601a1f61de2d0d82) | 各自 `README.md`（两个） | 两个版本均未变。 |
| [LobeHub `07e735c`](https://github.com/lobehub/awesome-rsi/tree/07e735c48efe02305bd8e8d40f631f4988e2af8a) | `README.md`、`docs/evidence-comparison.md`（两个） | 11 月 26 日在现有索引中增加[六项研究的证据对照](https://github.com/lobehub/awesome-rsi/blob/07e735c48efe02305bd8e8d40f631f4988e2af8a/docs/evidence-comparison.md)，梳理每项研究有哪些内容传到下一轮、基线对照可以说明什么。README 也为 SkillDiff、Continual-ARC 等既有条目补充了索引覆盖。 |
| [Follow RSI `818ffb7`](https://github.com/adongwanai/follow-rsi/tree/818ffb7e86609780da093541af1ee281bea7fd3f) | `README.md`、`data/papers.yaml`、`site/papers.json` 与 11 月 11–23 日各刊期（十六个） | 版本未变。11 月 24–26 日的日刊路径均返回 404。 |
| [RSI Observatory `a6fdac5`](https://github.com/Fucheng1245/RSI-Observatory/tree/a6fdac54ef85ee2cc5fc86c28d35a3b6fffe3e24) | `README.md`、`PAPERS.md`、`radar/LATEST.md`（三个） | 11 月 25 日更新 README 仓库指标和自动论文流，人工整理的论文表与雷达文件内容未变。 |

**Follow RSI 状态。** [线上日报索引](https://adongwanai.github.io/follow-rsi/daily/index.html)和固定源码都更新至 [11 月 23 日简报](https://github.com/adongwanai/follow-rsi/blob/818ffb7e86609780da093541af1ee281bea7fd3f/daily/2026-11-23.md)。README 仍将订阅 Skill 标为即将推出。

<a id="verification-2026-12-01"></a>

### 2026-12-01：综述路线、GUI Harness 测量与游戏评分表演化

**核验日期：12 月 1 日，Asia/Taipei。** 新增三项，目录由 **138 增至 141**。已按名称、别名、arXiv ID 与官方 URL 对照上一目录版本的全部受 Git 跟踪 Markdown 排重，包含伴随资源与历史记录。新综述与作者文献库合计一项。下列论文日期使用 UTC 提交历史。

| 资源 | 首次日期／最新核验版本 | 入口与核验范围 | 已检查索引中的覆盖 |
| --- | --- | --- | --- |
| [What Improves, Who Drives It](https://arxiv.org/abs/2611.37168) | **2026-11-27 · v1** | 读 §2.2 → §9.3 → §10.2，理解七个里程碑、改进对象、驱动变化的反馈，以及如何评估改进后的改进器。[作者文献库 `9f5366e`](https://github.com/DEEP-JLU/Awesome-RSI/tree/9f5366e87ebbeeefb15d99b8516b44791bd35f18)整理配套文献，11 月 30 日更新补入 arXiv 引用。属于综述与阅读索引，不是可执行实验。 | 论文命中 RSI Observatory 的 [README 自动论文流](https://github.com/Fucheng1245/RSI-Observatory/blob/cfcedf9400028b181ac593cc1be0519df6da29dc/README.md#L162)与[周度 radar](https://github.com/Fucheng1245/RSI-Observatory/blob/cfcedf9400028b181ac593cc1be0519df6da29dc/radar/LATEST.md#L32)。其余五个索引所查文件未命中。自动流收录不等于已人工审核论文证据。 |
| [Harness Tax for GUI Agents](https://arxiv.org/abs/2611.36377) | **2026-11-26 → v2，2026-11-30** | 读 v2 §§4.1–4.3 → §5.3 → §5.4。在[源码 `e819323`](https://github.com/MassLab-SII/Harness2/tree/e819323cab6d9a3c9383da34546bacf558de3763)中，官方 `validate`、`prompt`、`decode`、`matrix` 命令均在本地 Python 3.12.12 通过，未安装项目。校验得到 **55 个任务、126 种配置**。矩阵规划每模型 **6,930 个 episode**。解析文档示例得到一条 click 指令，未执行该动作。未调用模型、启动 VM、运行 OSWorld episode 或评分。该发布不含论文中的 validation-feedback 与 SFT 实验。MassLab 的 Harness2 与 Google Harness²、The RSI Tax 分别是不同资源。 | 所查文件未命中名称、论文 ID 或官方 URL。 |
| [PlayCompass](https://arxiv.org/abs/2611.36378) | **2026-11-26 · v1**（台北为 11 月 27 日） | 读 §§3.1–3.3 及[源码 `a9f9aae`](https://github.com/fuxiangzhai/PlayCompass/tree/a9f9aae90581e37b8cedf20caad4af0d9431ca1b)，覆盖安装脚本、mock／完整配置、目标缓冲、主流程与选优。固定评分表检查需求，演化目标引导后续游戏修订。Mock 使用脚本 Agent 与真实 Godot，默认关闭目标／评分表演化。本轮未安装或实跑。完整配置的 `accept_all` 保留发生变化且通过构建／运行检查的版本，不要求分数已提升。模型与更新规则保持固定。 | 论文命中 RSI Observatory 的 [README 自动论文流](https://github.com/Fucheng1245/RSI-Observatory/blob/cfcedf9400028b181ac593cc1be0519df6da29dc/README.md#L167)与[周度 radar](https://github.com/Fucheng1245/RSI-Observatory/blob/cfcedf9400028b181ac593cc1be0519df6da29dc/radar/LATEST.md#L37)。其余五个索引所查文件未命中。 |

**覆盖范围。** 读取下列六个已有索引固定提交中的 30 份公开文件，并与 11 月 26 日快照比较内容。不含仓库其他文件、PDF、历史提交、Issue 或外链。“未命中”仅指此范围。索引更新可能补入较早论文，不代表论文刚发布。

| 来源快照 | 所查文件 | 相比 11 月 26 日的变化 |
| --- | --- | --- |
| [Prism `03c97cb`](https://github.com/Prism-Shadow/awesome-rsi/tree/03c97cb9dd3c4d5c6d1c21365cf159207559dea4) | `README.md`、`site/src/data/{methods,papers,systems}.js`（四份） | 扩充方法条目，包括 ReSight、EmbodiRSI、EvoTER 及技能／图像恢复工作。论文与系统数据文件未变。 |
| [pinkbubble `60c4467`](https://github.com/pinkbubblebubble/awesome-rsi/tree/60c446793e10e5f138d3514e9c5741ddfd04eea6) | `README.md`（一份） | 补入 11 月下旬方法与评测，新增对本库已有 RoboEvo²、EvoLink-Bench 的覆盖。将 RSIBench-Infra 调整为 AI R&D 能力代理评测。 |
| [LobeHub `0c997ae`](https://github.com/lobehub/awesome-rsi/tree/0c997aedc6dc8f56772c71b0105111780359d85b) | `README.md`、`docs/evidence-comparison.md`（两份） | README 新增方法与评测条目，并恢复可见标题。六项研究的证据比较文档未变。 |
| [natnew `7152191`](https://github.com/natnew/awesome-recursive-self-improvement/tree/7152191ed372ecbc540cfab0601a1f61de2d0d82) | `README.md`（一份） | 提交版本与内容未变。 |
| [Follow RSI `f1afa55`](https://github.com/adongwanai/follow-rsi/tree/f1afa557e9417f8bda7c6c93765caaee815e9449) | `README.md`、`data/papers.yaml`、`site/papers.json` 及 11 月 11–26 日刊（十九份） | 新增 11 月 24–26 日刊，并补录 11 月 21–23 日内容。核心 `data/papers.yaml` 文献库未变，生成的论文流与日报内容有更新。 |
| [RSI Observatory `cfcedf9`](https://github.com/Fucheng1245/RSI-Observatory/tree/cfcedf9400028b181ac593cc1be0519df6da29dc) | `README.md`、`PAPERS.md`、`radar/LATEST.md`（三份） | 更新仓库指标与自动论文流，周度 radar 日期为 11 月 30 日。人工整理的 `PAPERS.md` 未变。 |

**Follow RSI 状态。** 直接读取的[线上日报索引](https://adongwanai.github.io/follow-rsi/daily/index.html)与固定源码均截止 [11 月 26 日刊](https://github.com/adongwanai/follow-rsi/blob/f1afa557e9417f8bda7c6c93765caaee815e9449/daily/2026-11-26.md)，该刊收录 SEEK 与 RoboEvo²。11 月 24、25 日刊分别收录十篇、五篇。所查提交的 daily 目录不存在 11 月 27 日至 12 月 1 日刊文件。[README](https://github.com/adongwanai/follow-rsi/blob/f1afa557e9417f8bda7c6c93765caaee815e9449/README.md#L132)仍将订阅 Skill 标为即将推出。最新刊说明 Semantic Scholar 采集不完整。自动证据标记与已核验全文主张仍需区分。

**已有资源的新增覆盖。** RoboEvo² 现命中 [pinkbubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/60c446793e10e5f138d3514e9c5741ddfd04eea6/README.md#L287)与 [Follow RSI 11 月 26 日刊](https://github.com/adongwanai/follow-rsi/blob/f1afa557e9417f8bda7c6c93765caaee815e9449/daily/2026-11-26.md#L20)。EvoLink-Bench 命中 [pinkbubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/60c446793e10e5f138d3514e9c5741ddfd04eea6/README.md#L545)与 [RSI Observatory 自动论文流](https://github.com/Fucheng1245/RSI-Observatory/blob/cfcedf9400028b181ac593cc1be0519df6da29dc/README.md#L172)。这些变化用于更新覆盖记录，不重复增加目录资源。

<a id="verification-2026-12-07"></a>

### 2026-12-07：机器人学习闭环、改进器证据与 Harness 成本

**核验日期：12 月 7 日，Asia/Taipei。** 新增四项，目录从 **141 增至 145 项**。名称、别名、论文标识与官方地址均对照上一目录版本的全部受版本控制 Markdown 排重，包括伴随链接和历史记录。Harness-RSI 综述与 Scale RSI Bench 在原条目内更新。下表论文日期使用 UTC 提交历史。

**论文与仓库检索。** 核验时，arXiv 七个分类（`cs.AI`、`cs.CL`、`cs.LG`、`cs.MA`、`cs.NE`、`cs.RO`、`cs.SE`）的最新列表停在 12 月 4 日。同时检索 GitHub 上 12 月 1–7 日创建的仓库，并通过原始来源核对入选四篇论文。[arXiv AI 新论文列表](https://arxiv.org/list/cs.AI/new)

| 资源 | 首发日期／已核最新版本 | 入口与证据范围 | 所查索引中的覆盖 |
| --- | --- | --- | --- |
| [LoopEngine](https://arxiv.org/abs/2612.06147) | **2026-12-03 · v1** | 先读[源码 `f40f7b5`](https://github.com/BofangJia/LoopEngine/tree/f40f7b5bf3361dbba9fe54e4c556f29e258fe302)的 `docs/method.md` 与 LIBERO 指南，再追踪闭环、advantage 计算与训练代码。部署 rollout 为下一轮策略训练供给数据，训练配方保持固定。论文设置使用 Linux，LIBERO 用两张 80 GB GPU，RoboTwin 用八张。本轮检查源码与说明，未运行训练或评测。 | [pinkbubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/0e7da9de9bd21d2e018a81a10012d6c40f2211bd/README.md#L360)与 [RSI Observatory 自动论文流](https://github.com/Fucheng1245/RSI-Observatory/blob/77056c187dd2578ad0cdb68466c0fc16b5d2b607/README.md#L162)。 |
| [Self-Modification Without Self-Improvement?](https://arxiv.org/abs/2612.04773) | **2026-12-03 · v1**；[证据包](https://zenodo.org/records/24764825) **1.0.0，12 月 3 日** | 阅读 §§3.1–3.6 → §6／附录 G → 附录 J–K。Python 3.12.12 下，官方清单检查通过 **368 个文件**，Study 3 复算通过 **102 项比较**，所选改进器的源码／diff／选择规则检查通过。这些检查从公开导出数据复算算术，没有调用模型或执行候选程序。原始模型日志与多数演化状态未公开；附录 K 另述的回放与模拟流水线不是公开即用实验。 | [pinkbubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/0e7da9de9bd21d2e018a81a10012d6c40f2211bd/README.md#L574)。 |
| [HarnessTax：编程 Agent](https://arxiv.org/abs/2612.05657) | **2026-12-03 · v1** | 阅读 §§3–4 → §6 → §8 与附录 C，再查看[公开轨迹浏览器](https://harnesstax.github.io/traces/)及[数据集版本 `3131f46`](https://huggingface.co/datasets/melissapan/harnesstax/tree/3131f466576ff8f6fd746d71e36d548efbccdb76)。浏览器无需安装，适合学习编码 Agent 的上下文与 token 成本。本轮核对论文及公开材料，未重跑 Agent。未核实 Token Accountant 代码及可安装包可用。该编码研究与已有 GUI Harness Tax、The RSI Tax 分属不同工作。 | 所查文件未匹配到名称、论文 ID 或官方地址。 |
| [RSInfer](https://arxiv.org/abs/2612.05815) | **2026-12-03 · v1** | 阅读[源码 `2cb4788`](https://github.com/open-agent-infra/RSInfer/tree/2cb4788363fc743792a8a34550f5c1d2ca670175)，重点看框架边界与 `tests/framework/formal/README.md`。文档中的协议检查需要 Python ≥3.12、uv 和 Java ≥11；bootstrap 下载 TLC 1.7.4。它结合有界协议探索与 Python 轨迹回放，无需模型或 GPU。本轮只查源码，未执行。持久化的 engine 代码与配置支持外部优化，提案器与核心保持固定。完整推理服务还需要权重、兼容的 CUDA／kernel 与 GPU。 | [pinkbubble](https://github.com/pinkbubblebubble/awesome-rsi/blob/0e7da9de9bd21d2e018a81a10012d6c40f2211bd/README.md#L493)与 [RSI Observatory 自动论文流](https://github.com/Fucheng1245/RSI-Observatory/blob/77056c187dd2578ad0cdb68466c0fc16b5d2b607/README.md#L166)。 |

**覆盖范围。** 将六个已收录索引的 30 个公开文件与 12 月 1 日快照比较。重新获取已变化版本中的八个文件；另外 22 个文件在重核仓库 HEAD 后沿用相同版本。四个文件存在实质内容变化。范围不含仓库其他文件、PDF、历史、issue 和外链页面。“未匹配”仅指此范围；自动论文流收录不代表人工证据审查。

| 来源快照 | 所查文件 | 相比 12 月 1 日的变化 |
| --- | --- | --- |
| [Prism `8f4b19a`](https://github.com/Prism-Shadow/awesome-rsi/tree/8f4b19a95e79fbdd4d1604ccb83f0d465f59a6f7) | `README.md`、`site/src/data/{methods,papers,systems}.js`，共四个 | README 与方法数据新增 RecurNav、EvoSkill3D、VideoRSI 等条目；论文与系统数据未变。 |
| [pinkbubble `0e7da9d`](https://github.com/pinkbubblebubble/awesome-rsi/tree/0e7da9de9bd21d2e018a81a10012d6c40f2211bd) | `README.md`，一个 | 补入 11 月末至 12 月初研究，包括 LoopEngine、RSInfer 和改进器对照；Harness-RSI 综述改链 v3，加入 Scale 发布页面。 |
| [LobeHub `0c997ae`](https://github.com/lobehub/awesome-rsi/tree/0c997aedc6dc8f56772c71b0105111780359d85b) | `README.md`、`docs/evidence-comparison.md`，共两个 | 版本未变。 |
| [natnew `7152191`](https://github.com/natnew/awesome-recursive-self-improvement/tree/7152191ed372ecbc540cfab0601a1f61de2d0d82) | `README.md`，一个 | 版本未变。 |
| [Follow RSI `f1afa55`](https://github.com/adongwanai/follow-rsi/tree/f1afa557e9417f8bda7c6c93765caaee815e9449) | `README.md`、`data/papers.yaml`、`site/papers.json` 及 11 月 11–26 日刊，共十九个 | 版本未变。 |
| [RSI Observatory `77056c1`](https://github.com/Fucheng1245/RSI-Observatory/tree/77056c187dd2578ad0cdb68466c0fc16b5d2b607) | `README.md`、`PAPERS.md`、`radar/LATEST.md`，共三个 | README 仓库统计与自动论文流变化；人工论文清单及 11 月 30 日 radar 未变。 |

**Follow RSI 状态。** 直接获取的[线上日报索引](https://adongwanai.github.io/follow-rsi/daily/index.html)返回 HTTP 200，与 12 月 1 日副本逐字节一致。线上索引与固定源码仍截止 [11 月 26 日刊](https://github.com/adongwanai/follow-rsi/blob/f1afa557e9417f8bda7c6c93765caaee815e9449/daily/2026-11-26.md)。该提交的目录不存在 11 月 27 日至 12 月 7 日日刊文件。[README](https://github.com/adongwanai/follow-rsi/blob/f1afa557e9417f8bda7c6c93765caaee815e9449/README.md#L132)仍将订阅 Skill 标为即将推出。

**已有资源更新。** Harness-RSI 综述官方 [Preprints.org v3](https://www.preprints.org/manuscript/202610.2293/v3)于 11 月 29 日提交、**12 月 2 日发布**。正文保留来自 62 篇论文与一个基准的 95 条分类—来源记录，另有 20 个配置的标注检查。[作者仓库 `c1e2d59`](https://github.com/LucasXinYu/harness-rsi/tree/c1e2d59130d7be1cf27814b10d01ff83d9a299ce)仍链接 11 月 14 日阅读稿与平台 v2，数据集 v0.8.0 独立管理版本。[pinkbubble 综述条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/0e7da9de9bd21d2e018a81a10012d6c40f2211bd/README.md#L75)现已链接 v3。此前日期记录保留当时的版本范围。

Scale 的 [12 月 2 日介绍](https://labs.scale.com/blog/rsi-bench)与[榜单](https://labs.scale.com/leaderboard/rsi-bench)说明 **十个 AI R&D 领域、45 项任务**，采用隐藏测试与固定预算。这是已收录的 Scale RSI Bench，不另计资源。发布内容测量研发任务能力，并注明论文即将推出。45 项任务的评测范围不等于仓库已公开全部任务包。[pinkbubble 条目](https://github.com/pinkbubblebubble/awesome-rsi/blob/0e7da9de9bd21d2e018a81a10012d6c40f2211bd/README.md#L619)已链接新页面。

# Threat Protection Configuration for AI-Assisted Programming

- **ID**: 3cfbe04f
- **原文链接**: https://arxiv.org/abs/2612.49152
- **作者/来源**: arXiv 2612.49152
- **日期**: 2026-12-30
- **分类**: agents
- **来源类型**: paper
- **标签**: hc, ai-coding-assistants, threat-models, policy, arxiv
- **质量评分**: 5/5
- **抓取时间**: 2027-01-01T12:30:00+08:00

---

## 中文解读

arXiv 2612.49152（2026-12-30 提交；cs.HC/cs.AI/cs.SE；Chao Zhang、Abe Davis）。AI 编码助手降低成本，但过度依赖会绕过程序员本应行使的注意、理解与判断；教师、导师、团队负责人等利益相关者关心学习与软件质量这些长期目标，却对 AI 的使用几乎没有直接控制权。论文通过问卷、共同设计工作坊与专家访谈三阶段流程，提出威胁保护配置（TPC）框架：利益相关者把关切表述为威胁模型，并连接到干预与响应机制；归纳出两类威胁——知识威胁（程序员应保留或理解什么）与实现威胁（需要人来判断的软件属性）；并实现了一个编写与测试 TPC 的工具包。首次使用研究让 12 名参与者从自身目标、既往问题、工作流边界与可能的绕过方式构建威胁模型，结果表明 TPC 能表达这些情境。

## 为什么值得关注

上一篇逆向报告（4ec13791）证明隐私开关可以失效，这篇从 HCI 侧补上另一面：给教师/负责人等非直接使用者一个把关切写成可执行配置的框架，是 AI 编码治理少见的落地形态。

以上判断锚定原文抓取内容，具体数字与说法可在下方 Source excerpt 中对照验证。

## 关键信息

- 标题：Threat Protection Configuration for AI-Assisted Programming
- 作者/来源：arXiv 2612.49152
- 原文链接：https://arxiv.org/abs/2612.49152
- 发布时间：2026-12-30
- 关联标签：hc, ai-coding-assistants, threat-models, policy, arxiv

## English Summary

arXiv 2612.49152 (submitted 2026-12-30; cs.HC/cs.AI/cs.SE; Chao Zhang, Abe Davis). Over-reliance on AI coding assistants bypasses programmer attention, understanding, and judgment; stakeholders such as instructors, mentors, and team leads share longer-term goals (learning, software quality) but have little direct control over AI use. Through a three-stage design process (survey, co-design sessions, expert interviews) the paper develops Threat Protection Configurations (TPCs): stakeholders articulate concerns as threat models connected to interventions and responses. Two threat classes emerged — knowledge threats (what programmers should retain or understand) and implementation threats (software properties demanding human judgment) — operationalized in a toolkit for authoring and testing TPCs. A first-use study with 12 participants building threat models from goals, prior problems, workflow boundaries, and circumvention paths suggests TPCs can express these contexts.

## 原文抓取 / Source excerpt

> 抓取时间: 2027-01-01T12:30:00+08:00
> 原文链接: https://arxiv.org/abs/2612.49152

Abstract:
AI coding assistants reduce programming effort, but over-reliance on them can bypass the attention, understanding, and judgment that programmers would otherwise exercise when writing code themselves. A programmer prompting an AI may reasonably want to finish the task at hand with little effort, even when longer-term goals, such as learning and software quality, call for more. Other stakeholders, such as instructors, mentors, and team leads, often share these goals but have little direct control over how the AI is used. We investigate how stakeholders can articulate their concerns as threat models and use them to configure AI coding assistants with protections for those longer-term goals. Through a three-stage design process involving a survey, co-design sessions, and expert interviews, we developed Threat Protection Configurations (TPCs), a framework in which stakeholders define threat models and connect them with interventions and responses. Our design process identified two classes of threats: knowledge threats, which concern what programmers should retain or understand, and implementation threats, which concern software properties that demand human judgment. We operationalized these findings in a toolkit for authoring and testing TPCs. In a first-use study, 12 participants built threat models from their goals, prior problems, workflow boundaries, and ways programmers might circumvent protections. The results suggest that stakeholders can use TPCs to express context-dependent protections, while also revealing deployment challenges around circumvention and privacy.
Comments:
33 pages, 10 figures, 5 tables. Lightning video:
this https URL
and demo video:
this https URL
Subjects:
Human-Computer Interaction (cs.HC)
; Artificial Intelligence (cs.AI); Software Engineering (cs.SE)
Cite as:
arXiv:2612.49152
[cs.HC]
(or
arXiv:2612.49152v1
[cs.HC]
for this version)
https://doi.org/10.48550/arXiv.2612.49152
Focus to learn more
arXiv-issued DOI via DataCite (pending registration)
Submission history
From: Chao Zhang [
view email
]
[v1]
Wed, 30 Dec 2026 18:58:26 UTC (8,797 KB)
Full-text links:
Access Paper:
View a PDF of the paper titled Threat Protection Configuration for AI-Assisted Programming, by Chao Zhang and 1 other authors
View PDF
HTML (experimental)
TeX Source
view license
Additional Features
Audio Summary
Current browse context:
cs.HC
< prev
|
next >
new
|
recent
|
2026-12
Change to browse by:
cs
cs.AI
cs.SE
References & Citations
SciX
Google Scholar
Semantic Scholar
export BibTeX citation
Loading...
BibTeX formatted citation
×
loading...
Data provided by:
Bookmark
Bibliographic Tools
Bibliographic and Citation Tools
Bibliographic Explorer Toggle
Bibliographic Explorer
(
What is the Explorer?
)
Connected Papers Toggle
Connected Papers
(
What is Connected Papers?
)
Litmaps Toggle
Litmaps
(
What is Litmaps?
)
scite.ai Toggle
scite Smart Citations
(
What are Smart Citations?
)
Code, Data, Media
Code, Data and Media Associated with this Article
alphaXiv Toggle
alphaXiv
(
What is alphaXiv?
)
Links to Code Toggle
CatalyzeX Code Finder for Papers
(
What is CatalyzeX?
)
DagsHub Toggle
DagsHub
(
What is DagsHub?
)
GotitPub Toggle
Gotit.pub
(
What is GotitPub?
)
Huggingface Toggle
Hugging Face
(
What is Huggingface?
)
ScienceCast Toggle
ScienceCast
(
What is ScienceCast?
)
Demos
Demos
Replicate Toggle
Replicate
(
What is Replicate?
)
Spaces Toggle
Hugging Face Spaces
(
What is Spaces?
)
Spaces Toggle
TXYZ.AI
(
What is TXYZ.AI?
)
Related 

……（截取窗口，非全文）

## Obsidian Notes

- curl -sL 直抓 arXiv abs 页，仅提取 citation_* meta 与可见摘要作为锚定；内容页为 abs 页元数据锚定。
- 中文导读与价值判断锚定在抓取正文与条目既有摘要上，关键数字已在正文文本中核对。

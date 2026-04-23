# Markdown Analysis Template

Use this as the default structure for `output/<paper_slug>_review.md`. Adapt section names only when the paper type clearly requires it.

## Default Sections

Select the template language according to the user request. If the user does not specify a language, use the current conversation language.

English template:

```markdown
# <Year / Venue or Short Title> Detailed Paper Analysis

## 1. Basic Information
- Title:
- Authors:
- Venue / Source:
- Year:
- DOI / URL:
- Research object:
- Main methods:
- Core objective:

## 2. One-Sentence Summary
Explain in one paragraph what the paper does and why it matters.

## 3. Background and Research Problem
Explain the field context, prior methods / debates / gaps, and the core problem the authors address.

## 4. Method Framework
Explain the core methods, models, algorithms, experimental design, or theoretical framework. For method papers, clarify the workflow, inputs, outputs, key parameters, and decision criteria.

## 5. Data / Experiments / Case Studies
Organize by data set, experiment, case study, or paper section. For each one, describe the data source, selection criteria, method settings, main results, and interpretation.

## 6. Main Results
Summarize the most important findings, distinguishing directly supported paper results from your own inference.

## 7. Main Contributions
Explain what the paper adds relative to prior work, prioritizing reusable methods, data, evidence, theory, or workflows.

## 8. Limitations and Critical Evaluation
Discuss assumptions, data quality, parameter subjectivity, external validation, generalizability, reproducibility, and interpretive boundaries.

## 9. Reproducible Workflow
Convert the paper's method into executable steps that readers can reuse for new data or tasks.

## 10. Overall Assessment
Give a balanced judgment: what problem this paper is best suited to solve, what it cannot solve, and how to use it going forward.
```

Chinese template:

```markdown
# <年份/期刊或短题名> 文章详细分析

## 1. 基本信息
- 文章题目:
- 作者:
- 期刊/会议/来源:
- 年份:
- DOI/URL:
- 研究对象:
- 主要方法:
- 核心目标:

## 2. 一句话概括
用一段话说明这篇文章到底做了什么，以及为什么重要。

## 3. 研究背景与问题意识
说明领域背景、已有方法/争议/缺口，以及作者要解决的核心问题。

## 4. 方法框架
解释核心方法、模型、算法、实验设计或理论框架。方法论文要写清流程、输入、输出、关键参数和判据。

## 5. 数据/实验/案例
按数据集、实验、案例或章节组织。每个案例至少说明数据来源、筛选条件、方法设置、主要结果和解释。

## 6. 主要结果
集中总结最重要的发现，区分作者直接证明的结果和你基于文本做出的推断。

## 7. 主要贡献
说明论文相对已有工作的新增价值。优先写可复用的方法、数据、实证证据、理论解释或工具流程。

## 8. 局限与批判性评价
指出方法假设、数据质量、参数主观性、外部验证、泛化性、可复现性和解释边界。

## 9. 可复现操作流程
将论文方法整理为可执行步骤，适合读者复用到新数据或新任务。

## 10. 总体评价
给出综合判断: 这篇文章最适合解决什么问题，不能解决什么问题，后续如何使用。
```

## Figure Placement

Place each figure immediately after the paragraph that first needs it. Add a one- or two-sentence caption in the output language. In Chinese output, begin captions with `图示说明:`. In English output, begin captions with `Figure note:`. Do not dump all figures at the end.

## Analysis Standards

- Separate paper facts from critical interpretation.
- Include concrete parameter values, data sizes, case names, dates, and thresholds when the paper provides them.
- Mention uncertainty or ambiguity when PDF extraction garbles equations, tables, or symbols.
- Avoid unsupported claims beyond the paper.
- If a section is absent from the paper, state that briefly instead of inventing details.

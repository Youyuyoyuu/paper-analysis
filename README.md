# Paper Analysis

A Codex skill for turning academic PDFs into structured Markdown reviews, with optional key figures rendered from the source PDF.

## What This Skill Does

- Extracts full paper text into a reusable plain-text file.
- Inspects metadata, sections, methods, experiments, results, and conclusions.
- Produces a detailed Markdown review with a stable output layout.
- Optionally renders and crops key figures into a local `assets/` directory.
- Adapts the output language to the user request; if unspecified, it follows the current conversation language.

## Default Output Layout

- Extracted text: `output/tmp/`
- Final Markdown review: `output/`
- Figures and image assets: `output/assets/`

Typical filenames:

```text
output/tmp/<paper_slug>_extracted.txt
output/<paper_slug>_review.md
output/assets/<paper_slug>_figure_<n>_<topic>.png
```

## Skill Scope

Use this skill when you need to analyze:

- academic PDFs
- journal papers
- conference papers
- technical articles
- scholarly reports

The skill is designed for literature review, critical reading, method analysis, and paper-to-workflow conversion.

## Repository Structure

```text
paper-analysis/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── analysis-template.md
    └── figure-workflow.md
```

## How It Works

1. Identify the target PDF.
2. Create or reuse `output/`, `output/tmp/`, and `output/assets/` in the current workspace.
3. Extract full text with page boundaries.
4. Inspect metadata, sections, methods, data, experiments, and conclusions.
5. Draft a structured Markdown review.
6. Render and crop key figures when they materially improve comprehension.
7. Validate image links and final Markdown quality before finishing.

## Writing Defaults

- The review should be detailed but structured.
- The analysis should focus on the research question, method, evidence, contribution, limitations, and reusable workflow.
- Long verbatim extraction should be avoided; summarize and paraphrase instead.
- Domain terms, method names, model names, dataset names, and equations should be preserved when relevant.

## References Included

- `references/analysis-template.md`: default review structure in English and Chinese.
- `references/figure-workflow.md`: figure selection, rendering, cropping, naming, and validation workflow.

## Example Prompt

```text
Use $paper-analysis to review this PDF in Markdown with key figures.
```

## Notes

- Figure captions follow the output language.
- In English output, captions begin with `Figure note:`.
- If figure rendering is unavailable, the skill can still produce a text-only review.

---

# 中文说明

`paper-analysis` 是一个 Codex skill，用于将学术 PDF 转换为结构化的 Markdown 论文分析，并可按需从原始 PDF 中提取关键图片。

## 这个 Skill 能做什么

- 将论文全文抽取为可复用的纯文本文件。
- 分析元数据、章节结构、方法、实验、结果和结论。
- 生成结构清晰、层次明确的 Markdown 分析稿。
- 在需要时渲染并裁剪关键图片，保存到本地 `assets/` 目录。
- 输出语言默认跟随用户请求；如果用户没有指定，则跟随当前对话语言。

## 默认输出目录

- 全文抽取：`output/tmp/`
- 最终 Markdown：`output/`
- 图片资源：`output/assets/`

常见文件名形式：

```text
output/tmp/<paper_slug>_extracted.txt
output/<paper_slug>_review.md
output/assets/<paper_slug>_figure_<n>_<topic>.png
```

## 适用场景

这个 skill 适合处理：

- 学术 PDF
- 期刊论文
- 会议论文
- 技术文章
- 学术报告

它主要面向文献综述、论文精读、方法分析，以及将论文方法整理为可复现流程的任务。

## 仓库结构

```text
paper-analysis/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── analysis-template.md
    └── figure-workflow.md
```

## 工作流程

1. 确定目标 PDF。
2. 在当前工作区创建或复用 `output/`、`output/tmp/` 和 `output/assets/`。
3. 抽取全文，并保留清晰的分页边界。
4. 检查元数据、章节、方法、数据、实验和结论。
5. 按模板撰写结构化 Markdown 分析。
6. 当图片确实有助于理解时，渲染并裁剪关键图。
7. 完成前检查 Markdown 质量和图片链接是否有效。

## 默认写作要求

- 内容要尽量详细，但结构必须清楚。
- 分析重点应放在研究问题、方法、证据、贡献、局限和可复用流程上。
- 避免大段粘贴抽取文本，应以概括和转述为主。
- 在必要时保留领域术语、方法名、模型名、数据集名和公式。

## 附带参考文件

- `references/analysis-template.md`：提供英文和中文版默认分析模板。
- `references/figure-workflow.md`：提供图片选择、渲染、裁剪、命名和校验流程。

## 示例提示词

```text
用 $paper-analysis 分析这篇 PDF，输出带关键图片的 Markdown 综述。
```

## 补充说明

- 图注语言跟随最终输出语言。
- 中文输出时，图注前缀为 `图示说明:`。
- 英文输出时，图注前缀为 `Figure note:`。
- 如果当前环境无法渲染图片，skill 仍然可以输出纯文本分析稿。

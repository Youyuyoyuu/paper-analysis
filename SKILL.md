---
name: paper-analysis
description: "Analyze academic PDFs, papers, articles, and scholarly reports into structured Markdown reviews. Use when Codex needs to extract full paper text, inspect metadata/sections/figures, write a detailed literature analysis or critical review, and optionally render key PDF figures into Markdown. Default outputs: extracted text in output/tmp/, final Markdown in output/, and figures in output/assets/."
---

# Paper Analysis

## Core Workflow

1. Identify the target PDF from the user request or workspace. If multiple plausible PDFs remain after inspection, ask for the intended one.
2. Create or reuse these output directories in the current workspace:
   - `output/tmp/` for extracted text and intermediate notes.
   - `output/assets/` for rendered/cropped figures.
   - `output/` for final Markdown.
3. Build a stable lowercase slug from author/year/title keywords, using ASCII letters, digits, and hyphens or underscores.
4. Extract full text to `output/tmp/<paper_slug>_extracted.txt`, with clear page separators such as `===== PAGE N =====`.
5. Inspect the paper before writing:
   - Metadata, title, authors, venue, DOI, year, abstract, keywords.
   - Section headings and argument flow.
   - Methods, data, experiments/case studies, results, discussion, conclusions.
   - Figure/table captions and which visuals are essential for comprehension.
6. Write the final review to `output/<paper_slug>_review.md`.
7. If key figures are useful or requested, render/crop them into `output/assets/` and link them from Markdown as `assets/<image_name>.png`.
8. Validate the final Markdown: readable structure, no broken image links, no placeholder text, and no unsupported claims.

Use the PDF skill when PDF rendering or extraction details matter. Prefer `pypdf` for text extraction, `pdftoppm`/Poppler for rendering when available, and `pypdfium2` or another local renderer as a fallback.

## Writing Defaults

- Match the output language to the user request. If the user does not specify a language, use the current conversation language.
- Be detailed but structured; prioritize the paper's research question, method, evidence, contribution, limitations, and reusable workflow.
- Do not paste long extracted text. Summarize and paraphrase; use short quotations only when necessary.
- Preserve domain terms, method names, model names, data set names, and equations.
- For method papers, include a reproducible workflow section.
- For empirical papers, include data, experimental setup, metrics, key results, and interpretation.
- For review/theory papers, include taxonomy, argument structure, contribution, and open problems.

## References

- Use `references/analysis-template.md` when drafting the Markdown review or when the user asks for the same article-analysis format.
- Use `references/figure-workflow.md` when rendering/cropping figures or deciding which figures to include.

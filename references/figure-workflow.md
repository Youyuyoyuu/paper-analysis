# Figure Workflow

Use this workflow when the user asks for figures or when figures are essential to understanding the paper.

## Select Key Figures

Prefer 4-8 figures for a detailed review:

- Workflow or method diagram.
- Architecture/model schematic.
- Parameter sensitivity or ablation plot.
- Main experimental result.
- Representative case-study result.
- Comparison table or validation figure.
- Summary/conclusion diagram.

Skip decorative figures, redundant panels, and figures that are unreadable after rendering.

## Render

Use the best available renderer:

1. `pdftoppm -png <input.pdf> <output_prefix>` if Poppler is installed.
2. Python `pdf2image` if Poppler is discoverable.
3. `pypdfium2` or another available local PDF renderer if Poppler is missing.

Render at enough resolution for labels to be legible, typically 150-220 DPI or scale 2.0-2.5. Store raw page renders in `output/assets/` only if useful; otherwise keep only clean crops.

## Crop and Name

Crop page renders to the figure/table area, including panel labels and axis labels. Include the original caption only if it improves readability and does not make the image awkwardly tall.

Use stable names:

```text
output/assets/<paper_slug>_figure_<n>_<short_topic>.png
output/assets/<paper_slug>_table_<n>_<short_topic>.png
```

In Markdown, link images relative to `output/`:

```markdown
![brief alt text in the output language](assets/<paper_slug>_figure_1_workflow.png)
```

## Validate

Before finishing:

- Open representative images and confirm they are not blank or badly cropped.
- Check every Markdown image target exists.
- Make sure labels and axes are readable.
- Ensure image paths are relative `assets/...`, not absolute local paths.
- If rendering is unavailable, write a text-only review and explicitly mention the missing rendering dependency.

---
name: generate-lab-report
description: Generate complete experiment/lab reports from a user-provided Word template and an experiment topic, with optional course/student metadata, requirements, code, screenshots, data, and results. Use when Codex is asked to create, draft, fill, format, or export an experimental report, lab report, course experiment report, Word report, or PDF report based on a template.
---

# Generate Lab Report

## Overview

Generate a polished lab report by combining the user's report template with the experiment topic and any supplied materials. Preserve the template's structure and formatting as the source of truth. Deliver Word only by default; export PDF only when the user explicitly asks for PDF.

Use the `documents` skill or document tooling when working with `.docx` templates, rendering pages, or exporting to PDF.

## Workflow

1. When the user invokes this skill without enough context, prompt them to provide exactly these two required items first:
   - 实验报告模板
   - 实验要求
2. Collect the required inputs:
   - Word template path (`.docx`) or an attached template file.
   - Experiment requirements as screenshots, text, images, or attachments.
   - Desired output format only when the user specifies one. Default to Word (`.docx` or the template's original Word extension).
3. Ask only for missing information that is necessary to proceed. If optional metadata is absent, use neutral placeholders or omit it according to the template.
4. Inspect the template before writing. Identify fixed fields, headings, tables, image placeholders, page constraints, and any repeated formatting patterns.
5. Reproduce the original experiment topic/requirements section exactly when the user provides screenshots, text, or attachments containing the assignment prompt. Do not paraphrase, summarize, rename, reorder, or omit assignment requirements, sample tables, bullet labels, ratios, seeds, feature choices, or requested figures.
6. Fill or create the report as a new output file. Never overwrite the user's original template.
7. Render or otherwise verify the result before claiming completion. Check that headings, tables, images, pagination, and required fields look coherent.
8. Export PDF only when requested, after the Word version is correct.

## User Prompt

If the user only says to use this skill or asks to start a new lab report without providing files, respond with a concise request:

```text
请提供：
1. 实验报告模板
2. 实验要求
```

## Content Policy

When the user provides only an experiment topic, generate plausible educational report content, but avoid claiming fabricated measurements as real. Mark invented data as sample/simulated unless the user supplied actual data or explicitly asks for a hypothetical report.

Prefer concise, course-report style writing:

- State the experiment purpose clearly.
- Explain principles at the level implied by the topic and course.
- Give reproducible steps.
- Include code only when relevant or provided.
- If terminal/console output is important, include it as a screenshot-style image when the user asks for terminal results in picture form. Use a dark background, monospace text, and preserve line breaks/alignment.
- Present results in tables, figures, or short analysis paragraphs.
- End with a realistic conclusion and reflection.
- Indent paragraphs under result analysis, conclusion, and心得体会/reflection sections according to the template's Chinese report style. Use first-line indentation for normal explanatory paragraphs; do not leave these sections flush-left unless the template clearly does so.

For more detailed section guidance, read `references/report-structure.md`.

## Template Handling

Treat the template as authoritative:

- Preserve headers, footers, page size, margins, fonts, numbering, table styling, and cover-page layout where possible.
- Fill explicit placeholders when they exist, such as `{{实验题目}}`, `{{姓名}}`, `[学号]`, or blank table cells.
- If the template has no placeholders, map content to matching headings and sections.
- Keep the assignment prompt section exact. If the prompt includes a data example table or screenshots of requirements, recreate those tables and bullet sections in the report before adding generated solution content.
- Keep generated text proportional to available space. Avoid overlong paragraphs that break tables or cover pages.
- Apply first-line indentation to generated prose paragraphs in analysis and reflection sections, especially headings such as `结果分析`, `实验总结`, `心得体会`, `思考`, or equivalent wording.
- Insert screenshots, charts, code blocks, or tables only when the template has a suitable place or the user asks for them.

## Input Defaults

If the user does not provide a full metadata set, proceed with what is available. Common optional fields include:

- Course name
- Student name
- Student ID
- Class/major
- Instructor
- Experiment date
- Partner/group
- Submitted date

If a required field is visibly present in the template and no value is available, leave a clean placeholder such as `待填写` rather than guessing personal information.

## Output Naming

Name outputs descriptively and avoid overwriting existing files. Prefer:

`实验报告-<实验题目>-<日期>.docx`

Use a shorter ASCII-safe filename if the environment or tooling has trouble with Chinese paths.

## Verification

Before final delivery:

- Confirm the generated `.docx` exists and can be opened or parsed.
- Render the document pages when tooling is available.
- Inspect at least the cover page, first content page, and any page containing tables/images.
- If PDF was requested, confirm the PDF was generated from the verified Word file.
- Mention any fields left as placeholders.

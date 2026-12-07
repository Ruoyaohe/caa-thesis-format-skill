# CAA Thesis Format Skill

## Purpose

Use this skill when a user provides a Chinese thesis / course paper / design statement `.docx` and asks to reformat it according to China Academy of Art (CAA) graduate thesis content-format requirements, a teacher-provided sample paper, screenshots, or a zipped format package.

The skill reformats an existing manuscript. It does not write new academic content unless the user explicitly requests it.

## Trigger phrases

Use this skill for requests such as:

- “帮我修改论文格式”
- “按照这个论文格式要求重新排版”
- “对照老师上传的案例论文修改”
- “导出 Word / WPS 可用版本”
- “目录要变成自动目录”
- “摘要 / 二级标题 / 页眉页码 / 图注格式不对”
- “帮我整理图片、图注、引用、参考文献”

## Required inputs

Minimum input:

- User thesis manuscript in `.docx`.

Recommended inputs:

- Official format specification, usually PDF / DOCX / ZIP.
- Teacher sample paper in `.docx`.
- Screenshots marking format problems.
- Image assets to insert.
- User’s desired image order, captions, and source notes.
- Reference style requirement, if different from the CAA requirement.

## Core principles

1. Preserve the user’s thesis content. Do not rewrite, summarize, expand, delete, or fabricate academic content unless explicitly asked.
2. Default scope is the text-body part of the thesis. Ignore cover, originality statement, authorization statement, and signature pages unless the user explicitly asks to process them.
3. Priority order: official format specification > teacher sample visual style > user’s original formatting.
4. If the user explicitly says “对照老师范例,” use the teacher sample as the visual target for details such as TOC appearance, abstract layout, and header line rhythm.
5. Do not present a manual typed TOC as an automatic TOC. If a dynamic TOC cannot be refreshed in the execution environment, insert a real TOC field and tell the user to update it in Word/WPS.
6. Use real Word styles for headings, not only visual formatting. The TOC must be built from real heading levels or TOC-entry fields.
7. Handle images, captions, tables, cross-references, footnotes, and references as separate modules, not as part of generic paragraph formatting.
8. Always run visual QA by rendering or otherwise inspecting the final pages. Do not rely only on style parameters.
9. Final output must be `.docx`. Optionally provide a rendered PDF or contact sheet for QA when useful.
10. Be transparent about limitations, especially WPS/Word TOC updating and missing captions or reference data.

## Rule sources and precedence

When a CAA official format file is available, extract and apply the hard rules, including:

- A4 portrait page.
- Margins: top/bottom 2.54 cm; left/right 2.8 cm; gutter 0 cm.
- Header distance 1.5 cm; footer distance 1.5 cm.
- Chinese font: SimSun / 宋体.
- Western letters and Arabic numerals: Times New Roman.
- Body text: 小四, justified, first-line indent 2 Chinese characters, fixed line spacing 20 pt, before/after 0 pt.
- Abstract, TOC, headings, captions, page numbering, and header/footer follow the official specification.

When a teacher sample is available, use it to calibrate visual details:

- “目    录” / “摘    要” title spacing.
- TOC dot leaders and page-number alignment.
- TOC level indentation.
- Roman numeral pages before the body.
- Abstract title vertical position.
- Keyword line spacing and bold range.
- Header text and horizontal line.
- Overall density and page rhythm.

## Workflow

### 1. Input audit

Before modifying the document, inspect:

- Whether the uploaded manuscript is `.docx`.
- Whether it already contains styles, section breaks, headers, footers, footnotes, images, tables, fields, or TOC.
- Whether the title, author, school, unit, major, abstract, keywords, English abstract, TOC, figure list, body, references, and acknowledgements exist.
- Whether the existing TOC is manual text or a real TOC field.
- Whether headings are real Word heading styles or manually formatted text.
- Whether images and tables have captions.
- Whether figure/table references appear in body text.
- Whether references are numbered and cited consistently.

If the title, author, unit, or major cannot be found, do not invent them. Use placeholders or keep the original available text.

### 2. Structure recognition

Map document parts to semantic roles:

- Cover / declaration pages: ignore by default.
- Chinese abstract: 摘要 / 摘    要.
- Chinese keywords: 关键词：.
- English abstract: ABSTRACT / Abstrac / Abstract.
- English keywords: KEY WORDS / Keywords.
- TOC: 目录 / 目    录.
- Figure list: 图目录.
- Main body start: 绪论 / 第一章.
- Level 1 heading: 第一章……, 第二章……, 结论, 参考文献, 致谢.
- Level 2 heading: 第一节……, 第二节…….
- Level 3 heading: 一、…….
- Level 4 heading: 1. …….
- Level 5 heading: (1) …….

Special handling:

- “绪论” and “结论” may not use chapter numbers. Center the chapter heading but left-align subordinate headings, following the corresponding heading level rules.
- Do not force headings deeper than level 3 into TOC unless the user or official format requires it.

### 3. Style system

Create or normalize these styles:

- `CAA_Abstract_Title`
- `CAA_Abstract_Body`
- `CAA_Keywords`
- `CAA_TOC_Title`
- `CAA_TOC_1`, `CAA_TOC_2`, `CAA_TOC_3`
- `CAA_Heading_1`
- `CAA_Heading_2`
- `CAA_Heading_3`
- `CAA_Body`
- `CAA_Caption_Figure`
- `CAA_Caption_Table`
- `CAA_Reference`
- `CAA_Footnote`

For Chinese/Western mixed text, set East Asian font and Latin font separately in OpenXML. Do not rely on a single `font.name` setting.

### 4. Page setup and sections

Apply:

- A4 portrait.
- Top/bottom margins: 2.54 cm.
- Left/right margins: 2.8 cm.
- Gutter: 0 cm, left.
- Header from top: 1.5 cm.
- Footer from bottom: 1.5 cm.

Create sections as needed:

1. Cover/declaration section: no header, no page number, if present and in scope.
2. Front-matter section: abstract, TOC, figure list, English abstract; Roman numeral page numbers.
3. Main-body section: Arabic page numbers starting from 1.

### 5. Header and footer

Header text format:

`中国美术学院—培养单位—作者—论文题目`

If specific fields are missing, use available fields or a neutral placeholder. Do not fabricate personal or institutional information.

Header rules:

- No header on cover/declaration by default.
- Header from abstract onward unless the teacher sample suggests otherwise.
- Small fifth-size equivalent, Chinese in SimSun, Western/numbers in Times New Roman.
- Add a horizontal line below the header if shown in the specification or teacher sample.

Footer page number rules:

- Front matter: Roman numerals, centered.
- Main body: Arabic numerals, centered, starting from 1.
- Page number font: Times New Roman, small fifth-size equivalent.

### 6. Abstract page

Chinese abstract:

- Title: “摘    要” if matching teacher sample, otherwise “摘要” per official requirement.
- Title: SimSun, 三号, bold, centered.
- Title spacing: use official before/after settings, then adjust visually against the teacher sample if provided.
- Abstract body: 小四 SimSun, justified, first-line indent 2 Chinese characters, fixed 20 pt, before/after 0 pt.
- Keywords stay on the same page as the abstract.
- Keywords separated with full-width semicolon `；`.
- No punctuation after the last keyword.
- If the teacher sample shows only `关键词：` in bold and the keywords not bold, follow the sample.
- Remove excessive blank lines between abstract and keywords unless the official rule or sample requires them.

English abstract:

- Do not fabricate an English abstract if missing.
- If present, title is Times New Roman, 三号, bold, centered.
- Body is Times New Roman, 小四, justified, fixed 20 pt.
- Keywords use semicolon plus one half-width space.

### 7. Automatic TOC

The TOC must be a Word/WPS-recognizable automatic table of contents whenever possible.

Rules:

- Insert a real TOC field, not typed dot leaders.
- Use real Word heading levels or TC fields.
- Include front matter if required by sample or user: 目录, 图目录, 摘要, ABSTRACT.
- Include main chapters, sections, references, acknowledgements.
- Use dot leaders.
- Right-align page numbers.
- Level 1 entries: bold if required by official rules or teacher sample.
- Level 2 entries: indented by about 1 Chinese character.
- Level 3 entries: indented by about 2 Chinese characters, only when used.

WPS compatibility:

- Insert standard Word TOC fields compatible with WPS.
- In the final user message, always say: “用 WPS 打开后，点击目录 → 右键 → 更新域 / 更新目录 → 更新整个目录。”
- If page numbers are not refreshed in the generation environment, do not hide this. Tell the user WPS must update the TOC field once.

### 8. Body headings

Apply official CAA heading rules:

- Level 1: e.g. “第一章 ……”. Chinese chapter numeral, one Chinese-character space between number and title, SimSun 三号 bold, centered, fixed 20 pt, before 36 pt, after 24 pt. Level 1 headings are generally on separate pages except TOC.
- Level 2: e.g. “第一节 ……”. One Chinese-character space between sequence and title, SimSun 四号 bold, centered, fixed 20 pt, before 0 pt, after 24 pt.
- Level 3: e.g. “一、……”. Full-width enumeration punctuation, SimSun 小四 bold, left aligned, fixed 20 pt, before/after 0 pt.
- Level 4: e.g. “1. ……”. Arabic number followed by half-width period and one space, 小四 bold, left aligned.
- Level 5: e.g. “(1) ……”. 小四 bold, left aligned.

Spacing:

- Official rule allows adding blank lines for visual clarity. Add up to two fixed-20-pt blank lines between the previous section body and the next level-2 heading when needed to match the teacher sample.
- Do not add blank lines that push headings into awkward isolated positions.

### 9. Body paragraphs

For body text:

- 小四.
- Chinese: SimSun.
- Western/numbers: Times New Roman.
- Justified.
- First-line indent: 2 Chinese characters.
- Fixed line spacing: 20 pt.
- Before/after: 0 pt.

Preserve intentional inline formatting such as italics, superscript, subscript, footnote markers, and citation markers.

### 10. Figures and captions

Detect all inline and floating images.

For each image:

1. Identify whether a caption exists immediately below it.
2. If a caption exists, normalize it.
3. If no caption exists, do not invent a descriptive caption. Insert a safe placeholder only when the user requested full figure processing, e.g. `图 X 图片说明待补充`.
4. Keep image and caption on the same page whenever possible.
5. Avoid changing image aspect ratio.
6. Do not crop, compress, or recolor images unless explicitly requested.

Caption rules:

- Caption below image.
- Center aligned.
- 10 pt.
- Chinese: SimSun.
- Western/numbers: Times New Roman.
- Single line spacing.
- Before/after 0 pt.
- Caption ends without punctuation.
- Figure number and caption text separated by one half-width space.

Numbering choices:

- If the original thesis uses continuous numbering, keep `图 1`, `图 2`, etc.
- If the original thesis or teacher sample uses chapter numbering, use `图 1-1`, `图 1-2` or `图 1.1`, `图 1.2` consistently.
- Do not mix figure-numbering systems.

Figure source categories:

- Ancient artwork: figure number / dynasty / author / title / material / size / collection.
- Modern artwork: figure number / author / title / year / material / size / collection.
- Quoted image: figure number / title / source.
- Modified quoted image: figure number / title / source / modification note.
- Self-acquired image: figure number / title / location / acquisition method.
- Self-drawn image: figure number / title / 自绘.

Parallel images:

- For side-by-side or stacked images, support position labels such as `左 图 X …`, `右 图 X …`, `上 图 X …`, `下 图 X …`.

Figure list:

- If the sample includes 图目录 and the thesis has figures, generate or normalize a figure list.
- If there are no figures, do not create an empty figure list unless required by the user.

### 11. Tables and table captions

Detect all Word tables.

Rules:

- Table caption / note should be below the table if following the CAA specification.
- Caption style matches figure caption rules.
- Table number and figure number systems must be consistent.
- Table caption ends without punctuation.
- External border should be visually stronger than internal borders if applying official table styling.
- If two-line border hierarchy is used: external border 1.0 pt, internal border 0.5 pt.
- If three-line hierarchy is used: external 1.5 pt, internal 1.0 pt / 0.5 pt.
- If user asks for 三线表, apply three-line-table style only after confirming it does not conflict with the official sample.
- For tables spanning pages, repeat header rows when appropriate.

### 12. Cross-references and in-text references

Figure/table cross-references:

- Detect phrases such as `图 1`, `图1`, `见图`, `如下图`, `表 1`, `表1`.
- If captions use automatic SEQ fields, create or preserve REF/PAGEREF cross-references when safe.
- If automatic cross-reference creation is unsafe, preserve text references and normalize their spacing only.
- Do not reorder figures or tables to force reference order.

Bibliographic citations:

- Detect citation systems such as `[1]`, `[2]`, author-year, or footnote-style references.
- Preserve the original citation system unless the user requests a specific standard.
- Do not fabricate DOI, publisher, date, URL, page number, or missing source information.
- If the user provides a required style such as GB/T 7714, APA, MLA, or IEEE, normalize only the available information.
- If source information is incomplete, flag it for user confirmation.

### 13. Footnotes and endnotes

- Preserve existing footnotes and endnotes.
- Do not convert footnotes to references unless requested.
- Ensure footnote text uses appropriate Chinese/Western fonts and readable line spacing.
- Do not delete footnote separators.

### 14. References section

Rules:

- `参考文献` should be a real heading that can enter the TOC.
- Normalize numbering format but do not invent missing references.
- Use consistent hanging indent when references are numbered.
- Chinese text: SimSun; Western/numbers: Times New Roman.
- If a reference list contains obvious combined entries, do not split them unless the separation is unambiguous or user approves.
- If bibliography quality is poor, provide a “needs manual confirmation” note rather than silently fixing facts.

### 15. Visual QA

After formatting, render to PDF or page images when possible.

Must inspect at least:

- Abstract page.
- TOC page.
- First main-body page.
- One page containing a level-2 heading.
- One page containing image/table if present.
- References page.

Check for:

- Text overflow, overlap, or truncation.
- Header/footer position and consistency.
- Correct Roman/Arabic page numbering.
- Abstract title not too low.
- Keywords not too far from abstract body.
- TOC dot leaders and right-aligned page numbers.
- Heading spacing and alignment.
- Image/caption same-page placement.
- Caption numbering consistency.
- Missing or broken fields.

Use cautious wording in the final response: “已渲染抽检，未发现明显错位、截断、重叠或页码异常.” Do not claim perfect compliance if not fully verified.

### 16. Output files and naming

Name versions clearly:

- `<论文名>_论文格式标准重排版.docx`
- `<论文名>_WPS自动目录版.docx`
- `<论文名>_摘要修正版.docx`
- `<论文名>_图表引用修正版.docx`
- `<论文名>_最终检查版.docx`

If generating support files:

- `format_audit.md`
- `change_log.md`
- `qa_contact_sheet.pdf` or `.jpg`

### 17. Final response template

Final response should include:

1. What was fixed.
2. Whether the TOC is automatic.
3. WPS update instruction.
4. Whether cover was ignored.
5. Known limitations or items needing manual confirmation.
6. Download link.

Suggested wording:

“已根据学校格式规范和老师范例重新整理文本部分，封面未处理。目录已改为 Word/WPS 可更新的自动目录，摘要页、页眉页码、正文标题、图注表注与参考文献格式已同步修正。你用 WPS 打开后，点击目录 → 右键 → 更新域 / 更新目录 → 更新整个目录，以刷新最终页码。”

## Prohibited actions

- Do not rewrite the thesis argument or academic content without permission.
- Do not fabricate abstracts, English abstracts, figure captions, reference metadata, or source information.
- Do not present manual typed TOC as automatic TOC.
- Do not delete images, tables, footnotes, or references without explicit instruction.
- Do not silently change the citation style if the original system is consistent.
- Do not ignore WPS/Word TOC field-refresh differences.
- Do not skip visual QA after layout modifications.

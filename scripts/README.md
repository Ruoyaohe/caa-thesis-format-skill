# Scripts Placeholder

This skill can be implemented with Python + python-docx + direct OpenXML editing.

Recommended helper scripts:

- `audit_docx.py`: inspect styles, fields, sections, images, tables, references.
- `normalize_styles.py`: create CAA styles and apply heading/body styles.
- `rebuild_toc_fields.py`: insert Word/WPS-compatible TOC fields.
- `fix_images_captions.py`: normalize image/table captions and figure lists.
- `fix_references.py`: normalize reference section without fabricating data.
- `render_check.py`: export or render pages for visual QA.

For complex Word features such as TOC, SEQ fields, REF fields, section-specific page numbering, and East Asian font settings, use direct OpenXML when python-docx is insufficient.

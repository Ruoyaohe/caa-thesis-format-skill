# Image, Caption, Table, and Cross-Reference Rules

## Image insertion

When the user provides images to insert:

1. Ask for placement if not clear, unless the context strongly indicates where each image belongs.
2. Preserve aspect ratio.
3. Fit within page margins.
4. Prefer inline placement for stable WPS compatibility.
5. Keep the image and caption together on the same page.
6. Do not alter visual content unless explicitly requested.

## Missing captions

If an image lacks caption text:

- Do not invent a factual description.
- Use placeholder only if the user requests a complete layout: `图 X 图片说明待补充`.
- Mark placeholders in the change log.

## Caption numbering

Choose one system and keep it consistent:

- Continuous: 图 1, 图 2, 表 1, 表 2.
- Chapter-based: 图 1-1 / 图 1.1, 表 1-1 / 表 1.1.

Do not switch between hyphen and dot systems in the same document.

## Caption source types

- Quoted image: `图 X 图名，来源：……`
- Modified image: `图 X 图名，资料来源：……，改绘`
- Self-made: `图 X 图名，自绘`
- Self-shot: `图 X 图名，地点，自摄`

## Cross-references

For in-text references:

- Normalize spacing: `图 1`, not `图1` if using spaced style.
- If automatic fields are available and stable, use SEQ + REF fields.
- If field creation is unsafe, leave text references but make them visually consistent.
- Never change the semantic reference target without user confirmation.

## Figure list and table list

Generate 图目录 / 表目录 only when:

- The teacher sample requires it and figures/tables exist.
- The user asks for it.
- The official specification or local requirement requires it.

Do not create an empty list.

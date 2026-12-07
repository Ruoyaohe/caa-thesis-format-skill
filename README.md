# CAA Thesis Format Skill

面向中国美术学院研究生论文、课程论文和设计说明的 Word 排版 skill。

## 功能

- 统一 A4 页面、页边距、中文与西文字体、字号、缩进和行距。
- 规范标题层级、摘要、关键词和 Word/WPS 自动目录。
- 整理页眉、页脚、分节与罗马数字／阿拉伯数字页码。
- 处理图注、表注、交叉引用和参考文献的格式。
- 保留原文内容，并要求在交付前进行页面渲染与视觉检查。

## 安装与使用

将本仓库放入项目的 `.codex/skills/caa-thesis-format-skill/` 目录，入口文件为 `SKILL.md`。

例如，在项目根目录执行：

```sh
git clone https://github.com/Ruoyaohe/caa-thesis-format-skill.git .codex/skills/caa-thesis-format-skill
```

在支持本地 skill 的 Codex 环境中，提供论文文件，并输入：

> 请使用 caa-thesis-format-skill，按照中国美术学院论文格式要求整理这份 Word 文档，保留原文内容，完成后进行页面检查并导出 .docx。

如有学校最新规范或老师范例，请一并提供。具体规则以实际提供的学校要求为准。

## 文件结构

```text
SKILL.md
references/
  caa-format-rules.md
  teacher-example-rules.md
  image-caption-crossref.md
  quality-gates.md
examples/
  audit-report-template.md
  final-response-template.md
scripts/
  README.md
```

`scripts/README.md` 列出建议的辅助脚本；当前仓库提供排版工作流、规则和模板，不包含这些脚本的具体实现。实际生成和渲染文档需要执行环境提供相应的文档处理工具。

本仓库不包含论文原稿、个人文档或字体文件。

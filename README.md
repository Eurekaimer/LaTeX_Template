# LaTeX Template

[![XeLaTeX](https://img.shields.io/badge/engine-XeLaTeX-008080)](https://www.tug.org/xetex/)
[![Yuri](https://img.shields.io/badge/theme-yuri%20novel-ff69b4)](#)
[![Adachi](https://img.shields.io/badge/Adachi-Shimamura-8A2BE2)](#)
[![Bloom](https://img.shields.io/badge/Bloom%20Into%20You-template-9370DB)](#)
[![NKU](https://img.shields.io/badge/NKU-course%20paper-701E5E)](#)

## 中文说明

这是一个面向中文用户整理的 LaTeX 模板仓库，包含课程论文、幻灯片、书籍式笔记、作业和短笔记五类模板。示例文字统一替换为百合小说主题占位内容——包含原创同人叙事、百合学理论分析、定理/定义/问题/示例等学术整活，主要致敬《安达与岛村》《终将成为你》和《一周一次买下同班同学》的关系结构与日常叙事。

示例文本用于测试中文排版、目录、公式、长段落引用、自定义环境（定义框、示例框、问题框、提示框、解答环境、评注环境等）和 Beamer 页面结构。模板中的作品名称仅作主题致敬和排版占位，同人扩写内容为原创叙事，相关原作版权归各自权利人所有。公开发布或正式使用时，请根据实际用途替换示例内容。

## 模板结构

| 目录 | 主文件 | 用途 |
| --- | --- | --- |
| `NKU_course_paper_template` | `main.tex` | 南开大学课程论文模板，包含封面、摘要、目录、正文、致谢和参考文献。示例内容为百合叙事的信息不对称分析。 |
| `Beamer_template` | `Beamer_template.tex` | 幻灯片模板，包含标题页、分节目录、分栏、公式、内容块（block/exampleblock/alertblock）和列表。示例内容为百合小说札记演示。 |
| `Book_template` | `Book_template.tex` | 书籍式笔记模板，适合较长讲义或读书笔记。使用 noteBox 提示框环境，正文为百合小说同人扩写与分析，以叙述性文本代替表格。 |
| `HW_template` | `HW_template.tex` | 作业模板，包含题目（problem）、解答（solution）和评注（commentary）环境。示例为百合学概论课后作业，含 5 道整活题目。 |
| `Note_template` | `Note_template.tex` | 短笔记模板，包含定义（definition）、示例（example）、问题（question）和备注（remark）四种环境，全部使用共享计数器编号。示例内容为百合学概念体系与同人叙事。 |

## 环境说明

各模板定义的自定义环境均已在示例正文中充分展示：

| 模板 | 环境 | 展示内容 |
| --- | --- | --- |
| Note | `definition` / `example` / `question` / `remark` | 百合学公理定义、同人扩写示例、深度问答、叙事分析备注 |
| HW | `problem` / `solution` / `commentary` | 安达递归、命题逻辑、仙台悖论、综合论述、加分设计题 |
| Book | `noteBox` | 段子、修辞分析、岛村情感时钟、叙事理论框 |
| Beamer | `block` / `exampleblock` / `alertblock` | 核心论点、命题、悖论、定理展示 |
| NKU | 标准 `\section` / `quote` | 学术论文结构 + 岛村之刃完整引文 |

所有模板的示例内容均为百合题材——同人故事、理论分析、数学整活，已去除表格（改用叙述文本），确保每个定义的环境都被充分使用作为展示。

## 编译方式

建议使用 XeLaTeX 编译中文模板：

```bash
xelatex main.tex
```

对于 `NKU_course_paper_template`，若需要参考文献，请在该目录下运行：

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

其他模板通常运行一次或两次 XeLaTeX 即可生成 PDF。

## English

This repository provides LaTeX templates for Chinese course papers, Beamer slides, book-style notes, homework, and short notes. The example texts use yuri-novel themed placeholders — including original fan-fiction narratives, "Yuri Studies" theoretical analysis, and playful academic-style definitions/theorems/exercises — inspired by *Adachi and Shimamura*, *Bloom Into You*, and *A Classmate I Bought Once a Week*.

All custom environments (definition, example, question, remark, problem, solution, commentary, noteBox, and Beamer blocks) are fully demonstrated in the example content. Tables have been replaced with narrative text for better visual presentation in literature-oriented templates.

The examples are intended for layout testing only. Mentioned work titles belong to their respective copyright holders. Fan-fiction expansions are original content. Replace the placeholder text before formal or public use when needed.

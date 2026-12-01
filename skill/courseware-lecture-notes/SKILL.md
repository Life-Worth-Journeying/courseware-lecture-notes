---
name: courseware-lecture-notes
version: "1.1.0"
display_name: 课件讲解与复习笔记
display_name_en: Courseware Lecture Notes
description_zh: 把 PPT/PDF 课件写成逐页中文讲解稿或可直接抄的复习笔记：按版面顺序分层讲解，公式、字母、上下标与数值零删减，符号给中文名与含义（不逐个注音），图表接回本页结论，并做整篇定名与程序化质检。
description_en: Turn PPT/PDF slide decks into page-by-page Chinese lecture notes or exam-ready study notes, with layout-aware explanations, zero deletion of formulas and symbols, meaning-first notation (no needless pronunciation glosses), figure-to-text links, whole-deck naming, and scripted QA.
description: 把 PPT/PDF 课件写成逐页中文讲解稿或可直接抄的复习笔记：按版面顺序分层讲解，公式、字母、上下标与数值零删减，符号给中文名与含义（不逐个注音），图表接回本页结论，并做整篇定名与程序化质检。适用于“逐页讲解 / 写讲义 / 把课件讲透 / 生成复习笔记”。
---

# 课件讲解与复习笔记

把课件写成可交付的 Markdown 讲解稿或复习笔记。先看清每一页的版面，再按页写作；公式、字母、上下标、条件和数值一律保留，只调整讲解方式。

## 先选模式

- “逐页讲解、讲义、讲课、把课件讲透、生成讲解” → `detail`
- “复习笔记、笔记、能直接抄、考前复习” → `note`
- 只说“写一份 / 处理这份课件”且没提笔记 → 默认 `detail`
- 已有 `_讲解模板.md` 或 `_笔记模板.md` → 直接使用，不要重复生成

## 工作流

1. **确认材料。** 找到原始 PDF / PPT / 逐页截图，以及可选术语表。PPT/PPTX 先导出 PDF（或导出页面图片）；不要凭文件名猜内容。
2. **没有模板就先建模板。** 用脚本把材料位置、逐页截图、规范和 `## Pn` 骨架写进模板：

```bash
python scripts/build_template.py --input 课件.pdf --out 课件_讲解模板.md
python scripts/build_template.py --input 课件.pdf --out 课件_笔记模板.md --kind note
python scripts/build_template.py --images 页面目录 --out 课件_讲解模板.md
```

   可选 `--depth brief|standard|deep|max`（默认 `deep`，每页 900 字起）、`--glossary-file 术语表.txt`。已有模板时跳过此步。
3. **只读对应规范。** `detail` 读 `references/lecture-spec.md`；`note` 读 `references/notes-spec.md`。不要同时读两份，也不要把规范原文抄进成品。
4. **逐页写作。** 把每个 `**【逐页讲解】**` / `**【本页笔记】**` 换成正文，`## Pn` 和材料中的页序原样保留。先看截图再写；每页按版面顺序推进。连续推导/例题只在块首页定位一次；编号只做行首标记，不解释“这是第几个子目”。
5. **程序化质检。** 写完后运行：

```bash
python scripts/qa_check.py 成品.md
# 只自动修复确定安全的两类问题（### 空行、页首复述上页）
python scripts/qa_check.py --fix 成品.md
```

   有硬错误就定点改对应页，再跑一次；不要为通过检查而删公式、符号、条件或数值。
6. **收尾。** 删掉模板里的“材料”“讲解规范”“本页小标题线索”等说明，只留标题、`## Pn`、课件原有的 `###` 小标题、正文和章末回顾。按整篇内容定一个 6–20 字的中文名，写进 `# 《新名字》`；能改文件名就改为 `新名字_讲解.md` / `新名字_笔记.md`。
7. **可选复查。** 需要再挑一遍错时，按 `references/handoff-prompts.md` 的复查提示词做第二遍：只列 Pn、问题、课件依据、建议改法，不重写正文。

## 不可协商的硬规则

- **公式、字母、上下标、矢量记号、系数、单位、适用条件、页码、`==高亮==`、`###` 小标题、编号列举的逐条分行，一个都不能少。** 只调整叙述顺序和呈现方式。
- **不编造课件里没有的数值、条件、例子、结论或出处。** 看不清就回去看原图，或写“需对照原图确认”；不要把猜测伪装成课件原文。
- 小标题只认课件版面上独立成行的编号行、加粗/大号短行、中文短语；译成中文，用 `### 中文小标题` 单独成行。没有小标题的页不要硬加。
- **编号只做行首标记，正文不解释编号本身。** 不写“(2) 是第二个子目”“课件写 (2)，与前面的 (1) 对应”“本页分为几块”“下面进入……”这类报幕；只有编号之间的关系影响理解时才提。指小节写“上一小节”“本节”，不要写“前一小时”。
- **符号的括号只解释“它是什么”，不教“它怎么念”。** 普通字母加数字下标（\(Z_1\)、\(R_2\)、\(C_3\)）一律不注音，不写“读作 Z 一、Z 二”；写“\(Z_1(s)\)（端口 1 阻抗）”就够了。只有花体/正体易混或生僻字形才用半句点明。
- **字数不是每页必须凑到的下限。** 内容少的页讲清即可，宁可短；不许用结构复述、编号报幕或重复解释凑字数，也绝不能为压字数跳步、删公式或把推导压成结论。
- 公式用 LaTeX；独立公式前后要有中文引子和解读；矩阵/行列式用 `bmatrix` / `vmatrix`，矩阵内不写中文；不要用 `aligned` 的 `&` 对齐符。
- 引用其它页写“第9页”，不要写“P9”；本页写“这一页”。
- 全篇只在末尾写一次 `# 章末回顾`；不要在每页重复整章总结。

## 资源

- `references/lecture-spec.md` — 逐页讲解的完整规范（含自检、篇幅、格式、去 AI 味）。
- `references/notes-spec.md` — 复习笔记的完整规范（更短，只留要抄的内容）。
- `references/handoff-prompts.md` — 可复制给其他模型的全套提示词；把模板交给外部模型时使用，执行本 Skill 时不需要照读。
- `scripts/build_template.py` — 从 PDF/页面图片生成模板；需要 PyMuPDF。
- `scripts/qa_check.py` — 零 token 的程序化质检：公式闭合、环境配对、页码连续、小标题空行、编号揉段、页首复述、正/花体 Z 表述、编号报幕与逐个注音。
- `scripts/headings.py` — 从文字层识别小标题线索；只是线索，最终以截图为准。

## 成品结构

```markdown
# 《整篇中文名》

## P1 ｜ 第 1 页

### 中文小标题（原文）

正文……

## P2 ｜ 第 2 页

……

# 章末回顾

……
```

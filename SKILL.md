---
name: paper-to-academic-ppt
description: >-
  Convert a research paper or scientific material into an editable academic
  presentation (.pptx) with a real narrative main line, one page-level claim
  per slide, figure/table evidence mapping back to the paper, separate speaker
  notes, and rendered PDF/PNG previews. Trigger when the user asks to turn a
  paper into slides — "论文转PPT", "学术汇报", "make slides from this paper",
  "academic presentation", "organize this paper into a deck", "讲稿", "把这篇
  论文做成幻灯片" — or when /input/case.json plus a paper PDF are present.
---

# 论文转学术 PPT（v4.1 零 DSL 轻外骨骼工作流）

## 前置约定与禁止行为
- 执行前必读同目录 `FORMAT.md`；脚本默认位于 `/skills/weekly-skill/scripts/paper_ppt_tool.py`（或 `<skill_dir>/scripts/paper_ppt_tool.py`）；临时文件放 `/app/work`，最终产物放 `/app/output/`（始终以 `/input/case.json` 与原件为最高依据）。
- **禁止行为**：禁止按论文段落切块搬运；禁止编造论文不存在的图/表号或未报告数据；禁止把示意图当实验数据或把他人工作当本文结论；禁止覆盖模板母版、拉伸图片或篡改保留页；禁止将页面正文复读当讲稿；禁止在 `result.json` 混入 `$schema`/`$defs`/`allOf` 等 Schema 元键；禁止未渲染谎报 `success` 或无理由空标 `partial`。

## 步骤 1：一键探底与论文建档（1 步完成）
- **交付要求**：运行 `python3 <skill_dir>/scripts/paper_ppt_tool.py inspect --input /input --work /app/work`，一步获取 `case_id`、受众/时长/`max_slides`、动态 `output_contract`（含 `allOf`/`$defs`）必填键、带 `[Page N]` 页标的 `/app/work/paper_text.txt`、中英文 `Fig./Table/图/表` 白名单、模板母版 Layout 与缺字体清单，以及（如有）`starting_deck` 复合基线。
- **事实边界**：若环境已提供专用 PDF 解析 Skill 可优先复用；论文原图优先用 `pdfimages -png` 或 `pdftoppm -png -r 150` + Pillow 裁剪，公式若提取乱码则从渲染页裁图贴入（标 `derived`）；有 `starting_deck` 或 `preserve_slides` 判 `edit`，否则 `generate`。
- **异常处理**：检测到 `any_pdf_scanned`（扫描件 PDF）时调用环境 OCR 或在 `uncertainty` 披露局限，严禁猜数。

## 步骤 2：主线重写与原生 `python-pptx` 成稿
- **交付要求**：
  - `generate` 模式：将论文重组为“**研究问题 → 核心方法/机制 → 关键图表证据 → 量化结果 → 局限与结论**”叙事主线；先列“核心贡献 → 必需机制 → 支撑证据”覆盖清单；直接用标准 `python-pptx` 基于目标模板母版与真实 Layout 构建 `/app/output/slides.pptx`（清样板页需同步 `drop_rel`），每页 1 句核心 `claim` + 3~5 条简短要点 + 原生 `add_table` 可编辑表格或等比贴图（禁用裁切宽图的占位符填满）+ 80~150 字独立演讲备注（过渡 + 重点 + 追问应对，不复读页面）；中文字体显式设东亚字体 `a:ea`。
  - `edit` 模式：基于 `starting_deck` 原地编辑或追加，严守 `preserve_slides`（文本、图、表、隐藏状态与备注零篡改）与 `max_slides`，逐页记录 `change_records`。
  - 落盘 `/app/output/result.json`（优先严格服从 `output_contract` 顶层字段，缺省时按 `FORMAT.md` 核心键与四要素 `evidence_map` 输出）。
- **事实边界**：保留原始数值、有效位、单位与限定词；差值写明比较对象与“相对 `%`”或“绝对百分点”；原文客观未报告项标注 `"未报告"` 并登记 `uncertainty`（**主成品与渲染完整时仍标 `"success"`，切勿无谓自降 `partial`**）。
- **异常处理**：缺图或不可取数时写诚实占位说明并标 `missing_or_unextractable` + `needs_review`；缺字体时选用系统可用替代字体并记入 `rendering` / `uncertainty`。

## 步骤 3：一键渲染、回填与确定性审计（≤2 轮）
- **交付要求**：运行 `python3 <skill_dir>/scripts/paper_ppt_tool.py audit --input /input --output /app/output --work /app/work --sync-rendering`；脚本自动清理旧预览、执行 `soffice`→PDF + `pdftoppm`→PNG、一次回填 `rendering` 至 `result.json`，并核验 `.pptx` 可打开、页数上限、契约必填键、Schema 无污染、保留页未损、PNG 非损坏以及三方页数一致。
- **事实边界**：仅当退出码非 0（存在 `[ERROR]`）时定向修复并重跑，**最多 2 轮**；`[WARN]`（图/表白名单复核、近空白 PNG、PDF 疑似截断、密文本、缺备注、缺 `a:ea`、未复现数值等）作核对提示，不阻断也不强制返工。
- **异常处理**：环境缺渲染器或 2 轮后仍存在阻塞局限时，诚实标 `status="partial"` 并保证 `uncertainty` 或 `limits` 非空后立即落盘。

## 步骤 4：聚焦语义复核与预算收口
- **交付要求**：交付前依据 `audit_report.json`（确认 0 `[ERROR]`、检查 `[WARN]` 提示项）并做 1 轮文本语义复核：① 主体与对照组归属；② 比较方向（升/降、相对 `%` vs 绝对百分点）；③ 限定词强度（相关性/样本量/局限性）；④ 四要素 `evidence_map` 与 `sources` 含原论文路径。
- **事实边界**：纯文本环境不依赖肉眼看图，以确定性审计结果为准；尽早保存可用产物，单案控制在 **≤45 次请求、≤600 秒**安全预算内完成（官方硬限 64 请求 / 900 秒）。

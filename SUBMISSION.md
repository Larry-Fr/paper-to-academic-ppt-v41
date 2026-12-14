# 论文转学术 PPT（paper-to-academic-ppt）— 参赛 Skill 说明（v4.1）

## 一、好任务（解决什么真实问题）

- **真实痛点**：科研人员将长篇学术论文转化为组会、答辩或学术报告 PPT 时，难点在于**提炼叙事主线、跨页对齐图表与原始量化证据、保护模板母版与保留页，并确保最终 `.pptx` 可编辑、无截断且可追溯**。
- **基础 Agent 的常见短板**：无 Skill 指导时，模型常按论文段落切块搬运、编造或错配图/表号、把绝对百分点误写成相对百分比、篡改 `edit` 模式保留页、将正文原文照搬作讲稿，或在未做真实渲染导出时直接声明 `success`。
- **核心交付目标**：在 64 次请求 / 900 秒官方预算内，交付主线清晰、一页一主张、原生可编辑表格与等比原图、带独立演讲备注与四要素 `evidence_map`、且经 LibreOffice + `pdftoppm` 真实渲染三方一致复核的 `slides.pptx` 与 `result.json`。

## 二、好作品（v4.1 精准零 DSL 轻外骨骼架构与边界）

- **架构演进依据（同场官方评测复盘）**：
  - 早期版本（v3.4 Attempt 157342 得分 `62.00`，v3.5 Attempt 158200 得分 `66.67`）采用私有 `deck_plan.json` 中间 DSL + 1180 行三脚本编译器，模型预算大量消耗于多轮 DSL 编译；而同期零 DSL 轻外骨骼对照版本稳定在 `74.00–74.33`。
  - v4.1 坚持 **5 文件零 DSL 精准轻外骨骼**：不向模型暴露任何额外私有构建 API，让模型直接用标准 `python-pptx` 原生创作，仅配套单个纯标准库微工具 `scripts/paper_ppt_tool.py`（299 行）负责前段探底与后段渲染审计，并将所有启发式质量探针严控为 `[WARN]`，杜绝误报 `rc=1` 返工死锁。
- **文件分工（5 文件精简结构，零冗余）**：
  - `SKILL.md`（39 行）：清晰触发条件、默认路径 `/skills/weekly-skill/scripts/paper_ppt_tool.py`、纯文本环境确定性验收（不依赖肉眼看图）与 4 步执行闭环。
  - `FORMAT.md`（136 行）：交付清单、`output_contract` **100% 优先**规则、`result.json` 与四要素 `evidence_map` 规范，以及消除自我降级陷阱的标准 `"status": "success"` 虚构示意样例。
  - `scripts/paper_ppt_tool.py`（299 行，单文件纯标准库核心）：
    - `inspect`：兼容 UTF-8 BOM `case.json`、`allOf`/`$defs` 异构契约、`draft.pptx + preserve_slides` 自动判 `edit`、无 `-layout` 双栏安全 `paper_text.txt`（含 `NFKC` 连字与跨行断词归一、牛津逗号 `Figs. 1, 2, and 3` / `Figs. S1-S3` / `图 1-1` / 中文防误触发白名单）、模板 Layout 与缺字体检测、以及 `starting_deck` 复合基线。
    - `audit --sync-rendering`：清理旧 `preview.pdf`/`slide-*.png` 后调用 `soffice` + `pdftoppm` 导出预览并将 `rendering` 一次回填 `result.json`（消除两遍重写）；硬错误 `[ERROR]`（`rc=1`）严限于 5 类零误报事实（产物损坏/打不开、超页数含字符串、契约缺失/Schema 元键污染/无说明空 `partial`、`status=success` 缺少三方一致预览或 PNG 损坏、保留页复合指纹被篡改）；图/表白名单、近空白 PNG、渲染 PDF 疑似丢字、母版提示、缺 `a:ea` 东亚字体、正文偏密（已排除原生 `<a:tbl>` 单元格）、缺备注与未复现数值均仅输出 `[WARN]` 不误阻断。
  - `SUBMISSION.md` & `GITHUB_URL.txt`：作品说明与公开代码仓库链接。
- **依赖与运行边界**：
  - `paper_ppt_tool.py` 仅依赖 Python 3.9+ 标准库；幻灯片生成由环境预装 `python-pptx` / `Pillow` 原生完成；真实渲染需 `soffice` + `pdftoppm`（缺失时诚实标 `status="partial"` 并填写 `uncertainty`/`limits`）。

## 三、好效果（本地回归验证与合规体检）

- **注：以下均为本地单元测试、真实库端到端校验与合规体检结果，非官方隐藏评测集成绩。**
- **标准库自动化回归测试（`tests/test_skill_scripts.py`）**：**13/13 项全部通过（`0.468s`, `OK`）**，覆盖 `Figs. 1, 2, and 3`/`S1-S3`/`图 1-1`/`\ufb01gure`/`图表` 边界、`allOf`/`$defs` 契约、UTF-8 BOM `case.json`、`draft.pptx + preserve_slides` 识别、表格不误报正文偏密、`--sync-rendering` 一次回填、损坏 PNG 拦截 vs 近空白 PNG / PDF 丢段 / 图号白名单软告警、`max_slides="1"` / `$schema` 污染 / 空 `partial` / 空 `{}` 拦截、扫描件 PDF 不受 `README.md` 污染、以及保留页删图复合指纹拦截。
- **真实库端到端校验（`python-pptx` + `Pillow` + `pypdf`）**：基于真实 `draft_v1.pptx`（含封面原图）、真实 `pypdf` 空白扫描 PDF、UTF-8 BOM `case.json` 与原生 4×4 `add_table` 表格 + `Noto Sans CJK SC` 东亚字体，CLI `inspect` 与 `audit --sync-rendering` 正向 0 errors 且表格无误报，删除保留页图片后准确触发 `rc=1` 拦截。
- **官方合规体检（`check_submission.py`）**：**0 项红线错误，0 项提醒**（5/50 文件、`SKILL.md` 39 行、`paper_ppt_tool.py` 299 行 ≤ 300 行、UTF-8 纯文本、无二进制与敏感凭证）。

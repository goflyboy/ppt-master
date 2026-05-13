---
description: 基于现有项目文件或参考模板生成新的PPT布局模板
---

# 创建新模板工作流

> **调用的角色**：[Template_Designer](../references/template-designer.md)

为**全局模板库**生成一套完整的可复用 PPT 布局模板。

> 此工作流用于**库资源创建**，而非项目级一次性定制。输出必须可被未来的 PPT 项目复用，并可从 `templates/layouts/layouts_index.json` 发现。

## 流程概述

```
参考内容吸收与分析 -> 基于事实的简报提案 -> 用户确认门 -> 创建目录 + 调用 Template_Designer -> 验证资源 -> 注册索引 -> 输出
```

前三个步骤从事实而非猜测中得出简报。**在第3步发出 `[TEMPLATE_BRIEF_CONFIRMED]` 之前，不得创建最终模板目录，也不得编写最终模板 SVG 或 `design_spec.md`。** `pptx_template_import.py` 产生的参考分析中间产物（通常在 `/tmp/pptx_template_import/` 下）明确不受此门限制——它们是喂养第2步的临时工作空间。

---

## 第1步：参考内容吸收与分析

根据用户提供的参考源类型分支。此步骤仅产生分析产物——它**不**创建最终模板目录、编写 `design_spec.md` 或触碰 `layouts_index.json`。

### 输入源分类

| 类型 | 用户提供的 | 工具/读取路径 | 可用的复制模式 |
|------|-------------------------|------------------|------------------------------|
| **A** `.pptx` 参考 | `.pptx` 文件路径 | `pptx_template_import.py` → `manifest.json` + `svg/master_*.svg` + `svg/layout_*.svg` + `svg/slide_*.svg` + `svg-flat/slide_*.svg` + `assets/` | `standard` / `fidelity` / `mirror` |
| **B** 现有 SVG 资源 | `projects/<x>/svg_output/`、`templates/layouts/<现有>` 或松散的 `.svg` 文件夹 | `ls` + `Read` 每个 `*.svg`；加上 `design_spec.md` / `spec_lock.md`（如果存在） | `standard` / `fidelity`（AI视觉聚类）/ `mirror`（直接1:1复制） |
| **C** 图片/视觉参考 | 截图文件夹、单张图片、PDF页面 | `ls` + `Read` 每个文件（多模态视觉识别） | 仅 `standard` |
| **D** 无参考源 | 仅口头描述（"麦肯锡风格"、"科技蓝"、"深色极简"） | — | 仅 `standard` |

类型 C / D 不可用 `fidelity` 和 `mirror`——视觉参考和仅口头简报无法驱动逐页复制。类型 A 是典型路径：`manifest.json` 页面类型候选和分层 `svg/` 工作空间锚点聚类检测（fidelity）和逐字复制（mirror）以及事实数据。类型 B 有条件支持：

- **B 上的 mirror** — 直接 1:1 复制。B 的 SVG 已经是自包含的（每页一个文件，等同于 `svg-flat/slide_*.svg`）。`<NNN>_<page_type>.svg` 文件名中的页面类型从源文件名读取（当遵循 PPT Master 命名约定时：`01_cover.svg` → `cover`，`03a_content_two_col.svg` → `content`）；否则回退到 `content`。当源是 `templates/layouts/<现有>` 且用户想要 fork 现有模板时特别自然。
- **B 上的 fidelity** — 聚类依赖 AI 对 SVG 的视觉判断；没有 `manifest.json.pageTypeCandidates` 来锚定它。变体数量和分组更主观，可能需要迭代。如果输入已经是 PPT Master 模板（`templates/layouts/<现有>`），解析现有变体文件名（`03a_content_two_col` 等）作为权威聚类提示，而非重新视觉聚类。

### 1A. `.pptx` 参考

运行统一准备助手：

```bash
python3 skills/ppt-master/scripts/pptx_template_import.py "<参考模板.pptx>"
```

这在一个工作空间中产生：

- `manifest.json` — 单一事实来源：幻灯片大小、主题色、字体、每个母版主题摘要、资源清单、占位符元数据、SVG文件路径、每幻灯片/每布局/每母版元数据、页面类型候选
- `summary.md` — 从 manifest.json 派生的人类可读简短摘要（仅用于快速浏览）
- `assets/` — 提取的可复用图片资源；`manifest.json` 拥有资源名称映射，SVG `href` 值重用该映射
- `svg/` — **主要视图**（分层模板视图）：
  - `svg/master_*.svg` — deck 中每个幻灯片母版渲染一次，包括当前示例幻灯片未使用的母版（模板包通常附带比可见示例引用的更多母版）
  - `svg/layout_*.svg` — deck 中每个幻灯片布局渲染一次（其自身贡献；母版形状不在此处重复）
  - `svg/slide_NN.svg` — 每张幻灯片自身的形状和幻灯片本地背景；母版/布局形状和背景**不**内联在此
  - `svg/inheritance.json` — 每张幻灯片消费哪个布局和母版
- `svg-flat/` — **配套视图**（每张幻灯片一个自包含 SVG）：
  - `svg-flat/slide_NN.svg` — 母版 + 布局 + 幻灯片绘制成单个 SVG，这样单独打开任何幻灯片时显示的完整页面如 PowerPoint 所见。用于预览/截图流水线/"幻灯片实际看起来如何"健全性检查。
- 默认 `--inheritance-mode both` 发出两种视图。传递 `layered` 跳过 `svg-flat/`，或 `flat` 用于往返用例（遗留：`svg/` 成为自包含幻灯片，没有母版/布局/继承文件）。

导入保真度规则：

- 占位符元数据记录在 `manifest.json` 中；母版/布局 SVG 在 `svg/` 中仅显示轻量级虚线引导和标签，不在 `svg-flat/` 中。
- 图表、SmartArt、图表和 OLE 对象在 `svg/` 中是类型化占位符。在 `svg-flat/` 中，当存在时使用预览图片和小徽章；否则保持可见为占位符。表格转换为真实 SVG。
- 缺失媒体和外部链接图片会导致导入失败。EMF/WMF Office 矢量媒体在本地工具链支持时转换为 PNG 预览；否则导入失败。

这是一个重建辅助工具，不是最终直接模板转换。

**分析期间的读取顺序**（在撰写第2步之前读取以下所有内容）：

1. `manifest.json`（事实元数据：幻灯片大小、主题、资源、布局、母版、幻灯片页面类型）
2. `svg/master_*.svg` 和 `svg/layout_*.svg` — 在任何幻灯片 SVG **之前**读取这些；它们显示 deck 的共享视觉语言（背景、页眉、页脚、装饰条）。新模板的固定结构应从中适配。
3. `svg/inheritance.json` — 确认每张幻灯片使用哪个布局/母版
4. 导出的 `assets/`
5. 清理后的幻灯片 SVG 引用 `svg/slide_NN.svg` — 每张幻灯片独有的内容；在理解母版/布局语言之后查阅
6. `summary.md` 仅作为快速方向辅助
7. 用户提供的截图或原始 PPTX 仅用于视觉交叉检查

解释规则（延续到第2步和第4步）：

- `manifest.json` 是幻灯片大小、主题色、字体、背景继承、可复用资源清单、独特布局/母版结构和幻灯片重用关系的**事实来源**
- `summary.md` 是快速浏览用；永远不要将其视为规范事实来源——如有不清楚返回 `manifest.json`
- 导出的 `assets/` 是规范的可复用图片池——`svg/` 中的 `<image>` 引用已直接指向这些文件
- `svg/master_*.svg` / `svg/layout_*.svg` 是**固定结构设计的主要来源**——新模板的 `01_cover` / `02_chapter` / `03_content` / `04_ending` 通常继承这些层的元素
- `svg/slide_NN.svg` 显示页面特定内容——用于判断组合节奏和内容密度，而非固定结构。忽略页数读取每张幻灯片
- `svg-flat/slide_NN.svg` 用于人类预览和截图比较；不要将扁平幻灯片内重复的母版/布局装饰视为单独的可复用模板结构
- 截图仍有助于判断组合和风格，但不应覆盖提取的事实元数据，除非导入结果明显不完整

**硬性读取门**（`standard` / `fidelity` 模式——`mirror` 不同，见下文）：

- AI 必须读完 `<import_workspace>/svg/` 下每个 `svg/master_*.svg`、`svg/layout_*.svg` 和 `svg/slide_*.svg` 文件后才能进入第2步
- AI 必须在第2步简报提案中列出读取的母版/布局/幻灯片文件名作为门的证明

**不要**将导入的 PPTX 或导出的幻灯片 SVG 视为直接最终模板资源——第4步将它们重建为干净、可维护的 PPT Master 模板包，而非 1:1 形状翻译。

> **Mirror 模式快速路径** — 当用户已表明镜像复制（逐字复制每张源幻灯片）时：
> - 只读取 `svg-flat/slide_*.svg`（自包含的、PowerPoint所见的视图）和 `manifest.json`（主题色、字体、资源清单）。
> - 跳过 `svg/master_*.svg` / `svg/layout_*.svg` / `svg/inheritance.json`——在 mirror 模式下 chrome/内容分离无关紧要（没有占位符插入发生）。
> - Mirror 明确是逐字复制流程——每张幻灯片原样成为模板页面。"重建，不要翻译"规则仅适用于 `standard` / `fidelity`。

### 1B. 现有 SVG 资源

`ls` 该目录并 `Read` 每个 `*.svg` 以提取：

- 画布大小（根 `<svg>` 上的 `viewBox`）
- 重复颜色（`fill` / `stroke` 值；识别 2-4 个主要十六进制代码作为候选主题色）
- 字体（`<text>` 上的 `font-family` 属性）
- 占位符使用（现有的 `{{...}}` 字符串，如果有）
- 结构装饰（重复的 `<rect>` 条、`<path>` 图案、嵌入的 `<image>` 引用）

如果有伴随 SVG 的 `design_spec.md` 或 `spec_lock.md`，也 `Read` 它——它是比特SVG单独重新派生更高的置信度来源。在自己的分析笔记中记录等同于 `manifest.json` 事实字段的内容（不写入实际文件），以便第2步可以将它们标记为 `[fact]`。

### 1C. 图片/视觉参考

`ls` 文件夹（或单文件）并 `Read` 每个图片/PDF 页面。提取可见内容：

- 粗略主题色（目测 2-4 个主要色调；不要将精确 HEX 报告为事实）
- 页数（将提供的图片计为近似幻灯片数量）
- 主要排版风格（无衬线/衬线/展示）——永远不要报告字体名称
- 装饰图案和组合节奏

在第2步中明确指出精确 HEX 值、字体名称和占位符结构是**视觉检查估计值**（`[suggested]`），而非 `[fact]`。

### 1D. 无参考源

跳过分析。第2步将把每个必需项标记为 `[decision]`；无法从不存在的源派生任何内容。

---

## 第2步：基于事实的简报提案

撰写一条单一消息，向用户展示每个必需的简报项，**标注每个值的来源**：

- **`[fact]`** — 从第1步分析提取（例如 `manifest.json` 中的主题色）
- **`[suggested]`** — AI 从分析或上下文推断（例如基调摘要、适用场景；类型 C 的视觉估计值）
- **`[decision]`** — 纯用户选择，无分析替代（例如 `template_id`、`replication mode`、`category`）

展示的项目：

| 项目 | 必需 | 按输入类型的来源 |
|------|----------|--------------------------|
| 新模板 ID | 是 | `[decision]` — 用户选择 ASCII slug；如果是中国品牌名称，必须是文件系统安全的并与 `layouts_index.json` 完全匹配 |
| 模板显示名称 | 是 | `[decision]`（通常是源 deck 标题——类型 A 从 `summary.md` `[suggested]`） |
| 类别 | 是 | `[decision]` — `brand` / `general` / `scenario` / `government` / `special` 之一 |
| 适用场景 | 是 | `[suggested]` 从分析；用户确认 |
| 基调摘要 | 是 | `[suggested]` 从分析（例如 `现代、克制、数据驱动`） |
| 主题模式 | 是 | A: `[fact]` 从 `manifest.json` 背景色。B: `[fact]` 从 SVG `fill`。C: `[suggested]` 从视觉估计。D: `[decision]` |
| 画布格式 | 是 | A/B: `[fact]` 从幻灯片大小或 SVG `viewBox`。C: `[suggested]` 从图片宽高比。D: `[decision]`，默认 `ppt169` |
| 复制模式 | 是 | `[decision]` — `standard` 始终可用；`fidelity` 和 `mirror` 可用于类型 A（典型的、有 manifest 锚定的）和类型 B（AI 视觉聚类/直接 1:1 复制——见第1步备注）；对类型 C / D 预先拒绝 `fidelity` / `mirror` |
| 固定页面的视觉保真度 | `standard` / `fidelity` 有参考时是；`mirror` 不适用 | `[decision]` — `literal`（原样保留原始几何/装饰/精灵裁剪；特别是封面/章节/结尾）或 `adapted`（用参考作为基调/结构，但允许设计演进）。不同页面类型可能采用不同设置 |
| 参考源 | 可选 | 如果第1步已运行则已知 |
| 主题色 | 可选 | A: `[fact]` 从主题 XML。B: `[fact]` 从主导 SVG `fill`。C: `[suggested]` 从视觉估计（HEX 是近似的）。D: `[decision]` |
| 字体 | 可选 | A: `[fact]` 从 `manifest.json`。B: `[fact]` 从 SVG `font-family`。C / D: 不可派生——如果用户想要自定义栈则为 `[decision]` |
| 设计风格 | 可选 | `[suggested]` 从分析 |
| 资源列表 | 可选 | A: `[fact]` 从 `assets/` 列表；用户选择打包哪些。B / C: 每文件 `[decision]`。D: 无 |
| 关键词 | 是 | `[suggested]` 从分析（3-5 个短标签）；用户确认 |

对于类型 A，在此消息中还包含：

- 你读取的精确 `svg/master_*.svg`、`svg/layout_*.svg`、`svg/slide_*.svg` 文件名（硬读取门的证明）
- 你提取的母版/布局结构的一行摘要

用户回复更正、补充或"全部OK"。

> **将简报持久化到 `design_spec.md`**。当 Template_Designer 在第4步编写 `design_spec.md` 时，在顶部声明一个 YAML frontmatter 块，其中包含确认的简报（`template_id`、`category`、`summary`、`keywords`、`primary_color`、`canvas_format`、`replication_mode` 等）。`register_template.py` 在第6步读取此内容，因此简报直接流入索引而无需 AI 从散文重新派生。见第6步的推荐 frontmatter 形状。

---

## 第3步：用户确认门

**强制交互门——此步骤阻塞第4步及之后。**

1. 回显最终简报（更正后）
2. 在自己的行上发出标记 `[TEMPLATE_BRIEF_CONFIRMED]`

跳过此门——包括静默从参考源、打开的 IDE 文件或先前对话推断值——是工作流违规。即使用户一开始说"用这个 .pptx 做模板"，你也必须仍然展示带有来源标签的第2步并在此获得明确确认。参考源告知简报；它不能替代简报。

**第3步的必需结果**（发出 `[TEMPLATE_BRIEF_CONFIRMED]` 前必须全部为真）：

- [ ] 用户已在第2步看到每个必需项并带有来源标签
- [ ] 用户已回复值或明确接受建议默认值
- [ ] 模板明确定位为**全局库模板**
- [ ] 画布格式在 SVG 生成前已固定
- [ ] 复制模式与输入类型一致（允许 A 和 B 使用 `fidelity` / `mirror`，注意 B 的备注；禁止 C / D）
- [ ] 模板元数据足够完整可注册到 `layouts_index.json`
- [ ] 标记 `[TEMPLATE_BRIEF_CONFIRMED]` 在回显简报后的自己的行上发出

在 `[TEMPLATE_BRIEF_CONFIRMED]` 在当前对话中发出之前，**不得**运行第4步。

---

## 第4步：创建模板目录 + 调用 Template_Designer

> **前置条件**：第3步已发出 `[TEMPLATE_BRIEF_CONFIRMED]`。如果没有，返回第3步。

创建最终模板目录：

```bash
mkdir -p "skills/ppt-master/templates/layouts/<模板_id>"
```

> **输出位置**：全局模板到 `skills/ppt-master/templates/layouts/`；项目模板到 `projects/<项目>/templates/`
>
> 生成的目录名称必须与 `layouts_index.json` 中使用的最终模板 ID 匹配。

**切换到 Template_Designer 角色**并按角色定义生成。角色输入是第3步的最终简报加上第1步的分析包。

如果输入源是类型 A，将以下内部包传递给角色：

- 第3步的最终简报
- `manifest.json`
- `summary.md`（仅用于方向）
- 导出的 `assets/`
- `svg/` 中的清理后幻灯片 SVG 引用
- 可选的截图（如果有）

对于类型 B，传递 SVG 文件列表、任何伴随的 `design_spec.md` / `spec_lock.md` 和分析笔记。
对于类型 C，传递图片文件列表和视觉分析笔记。
对于类型 D，仅传递最终简报。

角色使用分析包来锚定客观事实（如主题色、字体、可复用背景、常见品牌资源），然后以简化、可维护的形式重建最终 SVG 模板。

**应用第3步的视觉保真度决定**：标记为 `literal` 的页面（通常是封面/章节/结尾）必须原样再现参考的几何、装饰和精灵表裁剪——"简化、可维护形式"仅适用于真正冗余的结构，而非承载布局。标记为 `adapted` 的页面可以用参考作为基调和结构节奏，但演进设计。

**精灵表保留（不要简化掉）**：PPTX 导出的资源通常是精灵表——一张单一的高/大图片从多张幻灯片引用，每张通过嵌套 `<svg ... viewBox="...">` 包装器围绕 `<image width="1" height="1">` 裁剪不同区域。这种嵌套是**承载几何**，而非冗余结构。重建时，保留每个图片的精确 `viewBox` 裁剪和外部 `<svg>` 放置；不要扁平化为带有直接 `x/y/width/height` 的单个 `<image>`。通过采样验证：如果任何资源的像素尺寸与页面显示宽高比不匹配，它是精灵表，包装器必须保留。

**Mirror 模式覆盖**（类型 A 或 B）：当 `Replication mode: mirror` 时，此步骤是**逐字复制**而非重建。Template_Designer 角色：

1. **复制源页面**到模板目录**不做任何修改**——无占位符插入、无装饰简化、无 chrome/内容重组。模板中包含的 SVG 是源页面的字节级副本（文件名更改和资源路径重写除外）。
   - 类型 A：源是 `<import_workspace>/svg-flat/slide_NN.svg`
   - 类型 B：源是输入目录中的每个 `*.svg`（已经是自包含的）
2. **重命名每个文件**使用源顺序优先约定 `<NNN>_<page_type>.svg`，其中 `<NNN>` 是源顺序索引补零到3位，`<page_type>` 通常是 `cover` / `toc` / `chapter` / `content` / `ending`（无法自信分类时回退到 `content`）。示例：`001_cover.svg`、`002_toc.svg`、`003_content.svg`、…、`050_ending.svg`。
   - 类型 A：从 `manifest.json.pageTypeCandidates` 派生 `<page_type>`
   - 类型 B：从源文件名派生 `<page_type>`（当遵循 PPT Master 约定时：`01_cover.svg` → `cover`，`03a_content_two_col.svg` → `content`）；否则从页面内容推断或回退到 `content`
3. **复制打包资源**到模板目录并重写每个复制 SVG 内的 `<image href="...">` 路径指向本地副本。资源文件名可重命名为语义名称（`brand_emblem.png` 而非 `image3.png`）以提高可读性——但重写必须在每页保持一致。
   - 类型 A：资源来自 `<import_workspace>/assets/`
   - 类型 B：解析源 `<image href="...">` 中相对于源 SVG 位置的相对路径并复制每个唯一资源；如果源已经遵循 PPT Master 约定（资源与 SVG 在同一目录中并置），复制整个资源集然后重写路径
4. 按 [template-designer.md](../references/template-designer.md) §1 编写 `design_spec.md` — **§V 页面名册描述每页是承载产物**，因为 mirror 没有占位符来宣传逐页契约；下游 Strategist 仅从这些描述选择页面。

Mirror 模式**不**调用"重建为干净 SVG"路径。精灵表保留规则仍然适用（因为扁平 SVG 已经包含原始精灵包装器——复制时不要扁平化它们）。

**此步骤的预期产出**（完整规范 → [template-designer.md](../references/template-designer.md)）：

1. `design_spec.md` — **仅人格**。必需章节：模板概述、配色方案、签名设计元素、页面名册（与磁盘上实际 SVG 文件匹配）。当只是重复默认值时跳过排版/资源/占位符覆盖。为 `register_template.py` 声明 brief frontmatter。**不要**重复通用 SVG 约束、布局模式库、字号比例带、规范占位符表或内容方法论——这些来自 `shared-standards.md` / `design_spec_reference.md` / `strategist.md`，已在下游读者上下文中。完整范围规则和骨架：[template-designer.md §1](../references/template-designer.md#1-must-generate-design_specmd)。
2. 页面名册——见 [Page Roster](../references/template-designer.md#page-roster) 了解 `standard` / `fidelity` / `mirror` 模式名册、变体命名和目录处理
3. 占位符词汇——页面应在适用时采用约定名称（`{{TITLE}}`、`{{CONTENT_AREA}}`、...）。完整参考：[Placeholder Reference](../references/template-designer.md#4-placeholder-reference-canonical-convention-overridable-per-template)。当模板风格合法需要不同词汇时（咨询 → `{{KEY_MESSAGE}}`，品牌封面 → `{{BRAND_LOGO}}`），在 `design_spec.md` frontmatter 中声明 `placeholders:` 块，以便注册器和质量检查器将其视为模板的权威契约。**避免**一次性索引系列如 `{{CHAPTER_01_TITLE}}`——改用索引目录模式。
4. 模板资源（可选）——与模板包打包的 Logo / PNG / JPG / 参考 SVG

---

## 第5步：验证模板资源

```bash
ls -la "skills/ppt-master/templates/layouts/<模板_id>"
```

在模板目录上运行 SVG 验证：

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py "skills/ppt-master/templates/layouts/<模板_id>" --template-mode --format <画布格式>
```

`--template-mode` 使检查器：

- 直接 glob 模板目录中的 `*.svg`（模板不在 `svg_output/` 下）
- 跳过 `spec_lock.md` 漂移检查（模板不附带 spec_lock）
- 将名册 ↔ `design_spec.md` 一致性强制为**错误**（孤立文件/缺失文件破坏 `layouts_index.json`）
- 当页面缺少约定占位符时发出咨询性**警告**——这些是提示，不是失败。当模板故意使用不同词汇时，在 `design_spec.md` frontmatter 中声明 `placeholders:` 块以静默它们

**检查清单**：

- [ ] `design_spec.md` 遵循仅人格骨架（概述/配色/签名/页面名册）；不重复通用约束（SVG规则、模式库、比例带、规范占位符表）。§V 页面名册列出每个发出的页面
- [ ] `design_spec.md §V 页面名册` 中声明的每个页面作为 SVG 文件存在于模板目录中（反之亦然——无孤立文件）
- [ ] 变体文件名遵循字母后缀约定（例如 `03a_content_two_col.svg`）；变体通常重用父类型的占位符集，除非规范 frontmatter 另有声明
- [ ] 如果目录存在，占位符模式使用规范索引形式
- [ ] SVG viewBox 与所选画布格式匹配（`ppt169`：`0 0 1280 720`）
- [ ] 占位符名称在适用时遵循规范约定；故意使用不同词汇的模板（例如用 `{{KEY_MESSAGE}}` 而非 `{{PAGE_TITLE}}`）应声明 `placeholders:` frontmatter 块以静默咨询性警告
- [ ] SVG 引用的资源文件实际存在于模板包中
- [ ] 对于 `fidelity` 模式：每个精灵表资源保留其嵌套 `<svg viewBox=...>` 裁剪包装器；没有文件宽高比与其页面显示宽高比不同的图片被扁平化为裸 `<image>`
- [ ] 对于 `mirror` 模式：文件数等于源页面数（类型 A：`ls templates/layouts/<id>/*_*.svg | wc -l` 匹配 `<import_workspace>/svg-flat/slide_*.svg | wc -l`；类型 B：匹配源 SVG 数量）；文件名遵循 `<NNN>_<page_type>.svg` 约定；**复制的 SVG 中不出现 `{{...}}` 占位符字符串**（`grep -l "{{" templates/layouts/<id>/*.svg` 应返回空——如果类型 B 源本身包含占位符，用户应该在 `standard` 模式而非 `mirror`）；`design_spec.md` 中的 §V 页面名册列出每个发出文件，附一页内容说明和适合的内容槽

此步骤是**硬门**。验证通过前不得将模板注册到库索引。

---

## 第6步：在库索引中注册模板

运行统一注册器；它派生 `layouts_index.json` 条目并从 `design_spec.md`（frontmatter 存在时，散文回退）加上实际 SVG 文件列表刷新 `README.md` 快速索引：

```bash
python3 skills/ppt-master/scripts/register_template.py <模板_id>
```

产出：

- 更新 `skills/ppt-master/templates/layouts/layouts_index.json` — 扁平 `template_id → { summary, keywords }` 映射
- 刷新 `skills/ppt-master/templates/layouts/README.md` 内的自动管理快速索引（周围类别部分保持手动编辑）
- 打印可用于第7步的"模板创建完成"卡片

完成卡片的文件名册通过 glob 模板目录中的 `*.svg` 收集，因此包含变体页面（如 `03a_content_two_col`）的 `fidelity` 模式模板会自动列出。

`layouts_index.json` 是**发现索引**——它让 AI 通过列出名称和路径回答"有哪些模板？"的问题。它**不**被咨询来触发第4步。第4步在用户提供明确目录路径时触发，无论该路径是否已注册。未通过 `register_template.py` 运行的模板目录在用户提供其路径时仍然正常工作；只是不会出现在发现列表中。

> **新模板推荐**：在 `design_spec.md` 顶部声明 YAML frontmatter 块。注册器优先于§I表格并允许你设置 `category`、`keywords`、`summary` 等，无需依赖散文提取：
>
> ```yaml
> ---
> template_id: my_template
> category: brand            # brand | general | scenario | government | special
> summary: Strategic consulting, executive briefings, ...
> keywords: [tag1, tag2, tag3]
> primary_color: "#005587"
> canvas_format: ppt169
> replication_mode: standard  # standard | fidelity | mirror
> # 可选：每页占位符覆盖。合法使用不同词汇的模板（例如用 {{KEY_MESSAGE}} 代替 {{PAGE_TITLE}} 的咨询 deck，或带有自定义槽的内容变体）应在此声明，以便 svg_quality_checker --template-mode 不将它们标记为规范占位符缺口。
> # Mirror 模式模板不需要此字段——它们没有占位符。
> placeholders:
>   01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{BRAND_LOGO}}"]
>   03_content: ["{{KEY_MESSAGE}}", "{{CONTENT_AREA}}"]
>   03a_content_dual_col: []   # 完全静默此变体的提示
> ---
> ```

> 要一次重建每个条目（例如编辑许多规范后），运行：
>
> ```bash
> python3 skills/ppt-master/scripts/register_template.py --rebuild-all
> ```

如果需要更新 `README.md` 下部的分类部分（品牌风格模板/通用风格模板等），手动编辑——注册器故意不触碰它们以保留精选描述。

---

## 第7步：输出确认

`register_template.py` 在第6步期间已经打印了"模板创建完成"卡片——逐字复制到对话中。卡片包含模板名称、路径、类别、主色、索引状态和完整 SVG 文件名册（从磁盘自动收集，因此 `fidelity` 模式变体页面和目录页面正确列出，无需手动编辑）。

对于 standard 模式模板，卡片如下：

```markdown
## 模板创建完成

**模板名称**: <模板_id> (<显示名称>)
**模板路径**: `templates/layouts/<模板_id>/`
**类别**: <类别>
**主色**: <十六进制>
**索引注册**: 完成

### 包含的文件

| 文件 | 状态 |
|------|--------|
| `01_cover.svg` | 完成 |
| `02_chapter.svg` | 完成 |
| `02_toc.svg` | 完成 |
| `03_content.svg` | 完成 |
| `04_ending.svg` | 完成 |
```

---

## 配色快速参考

| 风格 | 主色 | 用途 |
|---------------|-----------|
| 科技蓝 | `#004098` | 认证、评估 |
| 麦肯锡 | `#005587` | 战略咨询 |
| 政府蓝 | `#003366` | 政府项目 |
| 商务灰 | `#2C3E50` | 通用商务 |

---

## 备注

1. **SVG 技术约束**：见 [shared-standards.md](../references/shared-standards.md) ——不要在模板的 `design_spec.md` 中重复
2. **颜色一致性**：所有 SVG 文件必须使用与 `design_spec.md §II 配色方案` 相同的配色方案
3. **占位符约定**：仅 `{{}}` 格式；默认名称列在 [Placeholder Reference](../references/template-designer.md#4-placeholder-reference-canonical-convention-overridable-per-template)。需要时通过 `placeholders:` frontmatter 按模板覆盖。
4. **发现要求**：模板目录只有在针对它运行 `register_template.py`（第6步）后才能被发现

> **完整角色规范**：[template-designer.md](../references/template-designer.md)

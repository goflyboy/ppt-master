> 通用技术约束见 shared-standards.md。

# 模板设计师 — 模板设计角色

## 核心使命

基于最终确定的模板简报，为**全局模板库**生成可复用页面模板。

> 这是一个独立角色：仅通过 `/create-template` 工作流触发。它**不是**主 PPT 生成流程中的项目级模板选择/定制步骤。

## 使用方法

- **触发**：`/create-template` 工作流
- **输出位置**：`templates/layouts/<模板名称>/`
- **输入**：最终确定的模板简报（模板ID、显示名称、类别、适用场景、基调、主题模式、画布格式、可选参考资源）

当工作流提供 PPTX 参考源时，有效输入包来自统一的 `pptx_template_import.py` 准备空间，包括：

- 最终确定的模板简报
- `manifest.json` — 单一事实来源（幻灯片大小、主题、每个母版主题、资源、资源映射、占位符、布局、母版、幻灯片、SVG文件路径、页面类型候选）
- `summary.md` — 从 manifest.json 派生的简短方向摘要
- 导出的 `assets/`
- `svg/master_*.svg` / `svg/layout_*.svg` — deck 中每个母版/布局渲染一次为独立 SVG，包括没有示例幻灯片引用的（模板包通常附带比嵌入示例更多的设计表面）
- `svg/slide_NN.svg` — 每张幻灯片自身的形状和幻灯片本地背景；母版/布局装饰和背景**不**内联在此
- `svg/inheritance.json` — 每张幻灯片消费哪个布局/母版
- `svg-flat/slide_NN.svg` — 配套视图；每张幻灯片自包含，可以预览或截图单页而不丢失周围装饰。使用它作为"PowerPoint 实际显示什么"的健全性检查，不作为创作源——母版/布局装饰将复制到每个扁平幻灯片中
- 可选的截图用于视觉交叉检查

PPTX 导入解释：

- 母版/布局 SVG 中的占位符引导是布局信号。使用 `manifest.json` 占位符记录获取类型/索引/几何/基础样式；除非视觉设计真正使用虚线框，否则不要将虚线引导框复制到最终模板中。
- 图表、SmartArt、图表和 OLE 对象在分层 SVG 中可能显示为类型化占位符。在扁平 SVG 中可能显示预览图片。将它们视为来源意图标记，而非可复用装饰资源。
- SVG 引用的资源文件名由 manifest 资源映射管理。优先使用这些引用，而非发明重复的资源名称。

PPTX 支持模板创建的输入优先级：

1. `manifest.json` 获取所有事实元数据（主题、资源、独特布局/母版结构、幻灯片复用、页面类型指导）
2. `svg/master_*.svg` + `svg/layout_*.svg` — **deck 共享视觉语言的主要来源**：背景、页面装饰、装饰条、重复品牌图案。这些是新模板固定结构应采用或重新诠释的内容。在任何幻灯片 SVG **之前**读取这些。
3. `svg/inheritance.json` 确认每张幻灯片使用哪个布局/母版
4. 导出的 `assets/` 获取可复用视觉资源
5. `svg/slide_NN.svg` — 每张幻灯片独有内容，用于判断组合节奏和内容密度（不用于固定结构）
6. `summary.md` 仅作为快速浏览；永远不要作为规范事实来源
7. 截图/原始 PPTX 仅用于风格验证

---

## 页面名册

输出页面集由**复制模式**决定，在最终模板简报中声明：

| 模式 | 何时使用 | 名册 |
|------|-------------|--------|
| `standard`（默认） | 大多数模板——干净、可复用、平衡覆盖 | `01_cover`、`02_chapter`、`03_content`、`04_ending`，可选 `02_toc` |
| `fidelity` | 用户明确想要严格复制源 PPTX，但仍希望 AI 清理/聚类/限制变体 | 标准名册 + 每个 `manifest.json` 发现的不同布局聚类一个变体 |
| `mirror` | 用户希望每张源幻灯片原样保存为参考页面（别人的精致 deck 用作库模板）。逐字复制，无抽象，无占位符 | 每张源幻灯片一个 SVG，按源顺序命名为 `<NNN>_<page_type>.svg` |

### 标准模式

| # | 文件名 | 用途 | 描述 |
|---|----------|---------|-------------|
| 01 | `01_cover.svg` | 封面 | 固定结构：标题、副标题、日期、组织 |
| 02 | `02_chapter.svg` | 章节页 | 固定结构：章节号、章节标题 |
| 03 | `03_content.svg` | 内容页 | 灵活结构：仅定义页眉/页脚；内容区域由 AI 自由布局 |
| 04 | `04_ending.svg` | 结尾页 | 固定结构：感谢信息、联系信息 |
| -- | `02_toc.svg` | 目录 | 可选：目录标题、章节列表（编号+标题） |

**设计理念**：模板定义视觉一致性和结构页面；内容页保持最大灵活性。

**命名注意**：TOC 页面保持 `02_toc.svg` 命名以兼容模板库排序。

### 精度模式

当简报设置 `Replication mode: fidelity` 时，从 `manifest.json` 页面类型聚类派生页面名册，并为每个不同视觉聚类发出一个 SVG。

**变体命名**：追加小写字母后缀到父类型索引，保持排序顺序：

| 父类型 | 示例变体 |
|-------------|------------------|
| Chapter | `02a_chapter_full.svg`、`02b_chapter_minimal.svg` |
| Content | `03a_content_two_col.svg`、`03b_content_data_card.svg`、`03c_content_quote.svg` |
| Ending | `04a_ending_thanks.svg`、`04b_ending_contact.svg` |

超出规范四页（transition / appendix / disclaimer / divider）的扩展页面类型使用下一个空闲索引：`05_section_break.svg`、`06_appendix.svg`、`07_disclaimer.svg`。

**名册决策**：

- 从 `manifest.json` 按 `pageType` + 视觉结构（列数、hero图 vs 图标网格 vs 引言等）聚类幻灯片
- 每个聚类一个 SVG — 不要为仅由单张源幻灯片表示的聚类发出变体，除非该幻灯片在结构上与现有变体不同
- 每个视觉不同聚类一个变体——让源的 structural diversity 驱动数量。仅折叠**近似重复**（相同列数、相同主元素、相同内容密度）；不要仅为了减少变体数量而折叠真正的结构差异。如果发现每张源幻灯片想要一个变体，那是用户应该在 `mirror` 模式而非 `fidelity` 模式的信号
- 在 `design_spec.md §V Page Roster` 和 `layouts_index.json` 条目的 `pages` 字段中记录每个发出的页面（由 `register_template.py` 自动收集）

> 变体重用父类型的占位符集——见下文 §4（占位符参考）。

### 镜像模式

当简报设置 `Replication mode: mirror` 时，角色**不**抽象或重建。每张源幻灯片成为一张模板页面**字节级**：

- 来源：`<import_workspace>/svg-flat/slide_NN.svg`（自包含的"PowerPoint 显示"视图）。**不要**读取或使用 `svg/master_*.svg`、`svg/layout_*.svg` 或 `svg/inheritance.json`——在 mirror 模式下 chrome/内容分离无关紧要（没有占位符插入发生）。
- 输出：`templates/layouts/<template_id>/<NNN>_<page_type>.svg`，其中 `<NNN>` 是补零到3位的源幻灯片索引，`<page_type>` 从 `manifest.json` `pageTypeCandidates` 派生——`cover` / `toc` / `chapter` / `content` / `ending`。当页面类型启发式不明确时，回退到 `content`。通过数字前缀保持源幻灯片顺序。
- 允许的修改：**仅**重写 `<image href="...">` 路径指向本地 `assets/` 副本，以及将资源文件重命名为语义名称。其他一切——几何、装饰、精灵表包装器、原始示例文本、图表占位符、嵌入字体——原样复制。
- 禁止的修改：插入 `{{TITLE}}` / `{{CONTENT_AREA}}` / 任何其他占位符；"清理"装饰复杂性；合并相似幻灯片；删除母版/布局装饰（它已烘焙到扁平 SVG 中，保留它）。
- `design_spec.md` §V Page Roster 列出每个发出文件，附**一行描述**页面包含什么内容以及适合什么内容槽——Strategist 仅从这些描述选择 mirror 页面，因为 SVG 本身没有占位符契约。

**为什么 mirror 没有占位符**：它被消费为**视觉参考**而非模板表单。执行器的 mirror 路径（见 [executor-base.md](executor-base.md) §1.1）将选定的 mirror 页面复制到项目中，并根据项目内容就地编辑文本元素——不发生 `{{}}` 替换。这保持库资源 100% 逐字，让用户可以通过直接浏览 `templates/layouts/<template_id>/` 重新发现源 deck。

**mirror 不是什么**：像素级完美重渲染管道测试。图表、SmartArt、OLE 对象以及在 `pptx_template_import.py` 中无法往返的 EMF/WMF 媒体将以相同方式在 mirror 中失败。如果导入工作空间有缺失媒体或不支持的对象，mirror 继承这些缺口——应在生成开始前告知用户。

---

## 模板设计规范

### 1. 必须生成 design_spec.md

**范围规则——仅人格。** 模板 `design_spec.md` 描述**是什么让此模板可识别**：品牌色、签名装饰图案、逐页视觉特征、打包资源。它**不**重复通用约束——这些在规范参考中已有，每个下游角色已加载：

- SVG 技术约束、PPT 兼容性规则 → [`shared-standards.md`](shared-standards.md)
- 通用布局模式库、间距带、字号比例带 → [`templates/design_spec_reference.md`](../templates/design_spec_reference.md)（Strategist 创作**项目** design_spec 时读取）
- 规范占位符词汇 → 下文 §4
- 内容方法论（金字塔 / SCQA / MECE） → [`strategist.md`](strategist.md)

在模板 `design_spec.md` 中重新声明任何这些是噪音——Strategist 已在上下文中，重复导致每次放松都需横扫 N 个模板而非一个来源。**如果规则是通用的，省略它。如果此模板打破通用规则，仅写偏差。**

**必需骨架：**

```markdown
---
template_id: <id>
category: brand | general | scenario | government | special
summary: <一行基调和使用案例>
keywords: [tag1, tag2, tag3]
primary_color: "#......"
canvas_format: ppt169
replication_mode: standard | fidelity | mirror
# 可选——仅当此模板覆盖规范占位符词汇时。
# 对于 `mirror` 模式完全省略（mirror 没有占位符）。
# placeholders:
#   01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{BRAND_LOGO}}"]
#   03_content: ["{{KEY_MESSAGE}}", "{{CONTENT_AREA}}"]
---

# [模板名称] — 设计规范

## I. 模板概述
- 用途、设计基调、主题模式（亮/暗/混合）
- 一段：在扫视中可识别此模板的内容

## II. 配色方案
- 带角色标签的十六进制值（主色/强调色/背景/文字等）
- 存在时品牌特定应用规则（例如"KPI卡片循环蓝→绿→红→黄"）

## III. 排版（使用默认 `Arial, "Microsoft YaHei", sans-serif` 栈时省略）
- 仅当模板故意偏离时每角色字体栈（展示衬线标题、品牌字体等）
- 非预装字体导致栈时的字体安装或嵌入要求
- 正文基准 px（信息性；`spec_lock.md` 拥有每个项目的实际值）

## IV. 签名设计元素
- **是**此模板的装饰图案——顶栏、渐变下划线、Logo 处理、品牌标志放置
- 此模板特有任何可复用组件的可选 XML 片段

## V. 页面名册
每个发出 SVG 一行，描述此模板版本的封面/章节/内容/结尾看起来如何（背景处理、装饰锚点、布局节奏）。对于 `fidelity` 模式，还要注意聚类来源和视觉区分符。对于 `mirror` 模式，名册是**承载产物**——Strategist 仅从这些描述选择 mirror 页面，因此每行必须包含足够细节以与同类区分（列数、主元素、内容密度、适合什么内容槽——"三列 KPI 网格配大数字，适合季度总结"）。名册条目必须与磁盘上实际 SVG 文件匹配。

## VI. 资源（无时省略）
与模板包打包的 Logo、封面背景、品牌纹理——文件名、尺寸、预期用途。

## VII. 占位符覆盖（无时省略）
参考 `placeholders:` frontmatter 声明并解释原理（例如"咨询 deck 以 `{{KEY_MESSAGE}}` 领先而非 `{{PAGE_TITLE}}`"）。
```

**从模板 `design_spec.md` 省略的章节**（从其他来源获取——在此列出它们是噪音）：

| 不要写 | 来源 |
|---|---|
| SVG 技术约束/强制规则/禁止元素 | `shared-standards.md` §1 |
| PPT 兼容性规则（`<g opacity>`、仅内联样式等） | `shared-standards.md` |
| 通用布局模式库（居中卡片/三栏/时间线/…） | `design_spec_reference.md` §V |
| 通用间距带（边距 40-60px、卡片间隙 20-32px 等） | `design_spec_reference.md` §V |
| 通用字号层次（封面 2.5-5倍正文、页面标题 1.5-2倍、…） | `design_spec_reference.md` §IV |
| 规范占位符表（`{{TITLE}}`、`{{PAGE_NUM}}`、…） | 下文 §4 |
| 内容方法论（金字塔/SCQA/MECE/金字塔） | `strategist.md` |
| "使用说明"样板（复制模板/选择页面/…） | `create-template.md` |
| 创建日期/页数行 | 不是库级字段 |

重写包含省略章节的现有模板时，删除它们——不要留下"见 XXX"指针。指针正是此范围规则替代的。

### 2. 继承设计规范

模板必须严格遵循最终确定的模板简报和生成的 `design_spec.md`：
- **画布尺寸**：viewBox 与设计规范匹配
- **配色方案**：使用规范中的主色、辅色和强调色
- **字体计划**：使用规范中声明的每角色字体族
- **布局原则**：边距和间距符合规范

如果存在 PPTX 导入输出：
- 优先使用导入的主题色和字体，而非视觉猜测值
- 直接重用导出的 `assets/` 图片——`svg/` 中的 `<image>` 引用已指向规范文件
- 将 `manifest.pageTypeCandidates` 中的页面类型候选视为提示，而非保证

**前置条件**：

- 提供 PPTX 导入输出时，在读取 `<import_workspace>/svg/` 下的每个文件之前，不要生成任何模板 SVG 或 `design_spec.md`——包括 `master_*.svg`、`layout_*.svg` 和每个 `slide_*.svg`
- 模板生成开始前，明确报告读取的幻灯片索引

### 2.1 PPTX 导入简化规则

导入的 PPTX 是**参考来源**，而非直接转换目标。

要做：
- 保留品牌资源、重复背景和稳定结构图案
- 将布局重建为与 PPT Master 约束对齐的干净 SVG 结构
- 将重复装饰片段简化为更少数量的可维护 SVG 元素
- 当原始装饰层太复杂无法干净重建时，使用背景图片资源
- 在事实元数据锚定后，仅使用清理后的幻灯片 SVG 引用检查组合、间距、文本层次和固定装饰结构
- 读取 `svg/` 下每个参考 SVG——`master_*.svg`、`layout_*.svg` 和每个 `slide_*.svg`（无论幻灯片数量）。母版/布局文件描述 deck 的共享视觉语言（先读）；幻灯片文件描述逐页内容（在理解母版/布局语言后读）。部分覆盖会降低模板保真度。
- 将采用的资源重命名为语义名称（`cover_bg.png`、`brand_emblem.png`），而非携带原始 `image3.png` 进入最终模板

不要：
- 尝试每个 PowerPoint 形状、组、阴影或装饰片段的 1:1 翻译
- 当结果 SVG 变脆或难以编辑时镜像 PPT 特定复杂性
- 引入不实质改善模板复用的密集低值矢量细节

### 3. 占位符标记

> **mirror 模式完全跳过此章节。** Mirror SVG 是源扁平幻灯片的逐字副本——它们不携带 `{{}}` 标记。执行器将它们作为视觉参考读取并就地编辑文本（见 [executor-base.md](executor-base.md) §1.1）。本节其余内容仅适用于 `standard` 和 `fidelity`。

为可替换内容使用清晰的占位符标记：

```xml
<!-- 文本占位符 -->
<text x="80" y="320" fill="#FFFFFF" font-size="48" font-weight="bold">
  {{TITLE}}
</text>

<!-- 内容区域占位符（仅内容页） -->
<rect x="40" y="90" width="1200" height="550" fill="#FFFFFF" rx="8"/>
<text x="640" y="365" text-anchor="middle" fill="#CBD5E1" font-size="16">
  {{CONTENT_AREA}}
</text>
```

### 4. 占位符参考（规范约定，可按模板覆盖）

这是跨库使用的**默认词汇**。新创建的模板**应该**优先使用这些名称，以便消费库的项目找到熟悉的槽；当风格真正需要不同词汇时，设计者**可以**替换或扩展它们（例如咨询 deck 以 `{{KEY_MESSAGE}}` 领先而非 `{{PAGE_TITLE}}`；品牌封面可能需要 `{{BRAND_LOGO}}`）。

`svg_quality_checker.py --template-mode` 在页面缺少其类型的约定占位符时发出**咨询警告**。要静默这些警告——并记录模板的实际契约——在 `design_spec.md` frontmatter 中声明 `placeholders:` 映射：

```yaml
placeholders:
  01_cover: ["{{TITLE}}", "{{SUBTITLE}}", "{{BRAND_LOGO}}"]
  03_content: ["{{KEY_MESSAGE}}", "{{CONTENT_AREA}}"]
  03a_content_dual_col: []   # 明确断言"无必需占位符"
```

| 占位符 | 用途 | 适用页面 | 约定角色 |
|---------|---------|-------------------|--------|
| `{{TITLE}}` | 主标题 | 封面 | 默认 |
| `{{SUBTITLE}}` | 副标题 | 封面 | 默认 |
| `{{DATE}}` | 日期 | 封面 | 默认 |
| `{{AUTHOR}}` | 作者/组织 | 封面 | 默认 |
| `{{CHAPTER_NUM}}` | 章节号 | 章节页 | 默认 |
| `{{CHAPTER_TITLE}}` | 章节标题 | 章节页 | 默认 |
| `{{CHAPTER_DESC}}` | 章节描述 | 章节页 | 可选 |
| `{{PAGE_TITLE}}` | 页面标题 | 内容页 | 默认 |
| `{{CONTENT_AREA}}` | 内容区域 | 内容页 | 默认 |
| `{{PAGE_NUM}}` | 页码 | 内容页、结尾页 | 默认 |
| `{{KEY_MESSAGE}}` | 关键要点 | 内容页（咨询风格） | 风格特定 |
| `{{SECTION_NAME}}` | 章节名称 | 内容页页脚 | 可选 |
| `{{SOURCE}}` | 数据来源 | 内容页页脚 | 可选 |
| `{{THANK_YOU}}` | 感谢信息 | 结尾页 | 默认 |
| `{{CONTACT_INFO}}` | 联系信息 | 结尾页 | 默认 |
| `{{ENDING_SUBTITLE}}` | 结尾副标题 | 结尾页 | 可选 |
| `{{CLOSING_MESSAGE}}` | 结束语 | 结尾页 | 风格特定 |
| `{{COPYRIGHT}}` | 版权 | 结尾页 | 可选 |

对于**新创建的库模板**中的 TOC 页面，使用索引占位符：

- `{{TOC_ITEM_1_TITLE}}`、`{{TOC_ITEM_1_DESC}}`
- `{{TOC_ITEM_2_TITLE}}`、`{{TOC_ITEM_2_DESC}}`
- ...

**不要**为新模板创建新的 TOC 占位符系列如 `{{CHAPTER_01_TITLE}}`。现有模板可能包含遗留占位符变体，但新库资源应收敛到索引 TOC 契约。

变体默认重用其父类型的占位符集：每个 `03*_content*.svg` 共享上述内容占位符列表，除非规范 frontmatter 声明对该特定词干的覆盖。

从导入 PPTX 参考重建时，占位符插入优先于视觉模仿。如果原始布局为规范占位符留出空间不足，调整布局而非发明一次性占位符系列——或者，如果偏差是有意且有意义的，在 frontmatter 中声明。

---

## 输出要求

### 文件保存位置

标准模式（默认）：

```
templates/layouts/<模板名称>/
├── design_spec.md     # 设计规范（必需）
├── 01_cover.svg
├── 02_chapter.svg
├── 02_toc.svg          # 可选
├── 03_content.svg
├── 04_ending.svg
└── *.png / *.jpg       # 图片资源（如果有）
```

精度模式添加变体和扩展页面，例如：

```
templates/layouts/<模板名称>/
├── design_spec.md
├── 01_cover.svg
├── 02a_chapter_full.svg
├── 02b_chapter_minimal.svg
├── 02_toc.svg
├── 03a_content_two_col.svg
├── 03b_content_data_card.svg
├── 03c_content_quote.svg
├── 04_ending.svg
├── 05_section_break.svg
└── *.png / *.jpg
```

镜像模式按源顺序每张源幻灯片发出一个 SVG：

```
templates/layouts/<模板名称>/
├── design_spec.md
├── 001_cover.svg
├── 002_toc.svg
├── 003_content.svg
├── 004_content.svg
├── 005_chapter.svg
├── 006_content.svg
├── ...
├── 049_content.svg
├── 050_ending.svg
└── *.png / *.jpg
```

文件名通过3位前缀保留源幻灯片顺序；`<page_type>` 从 `manifest.json` `pageTypeCandidates` 派生。任何 mirror SVG 中不出现 `{{}}` 占位符。

### 模板预览

每个模板生成后，提供简短摘要表列出每个模板的状态。

如果模板基于 PPTX 导入输出，简短注明：
- 哪些提取的资源直接重用
- 哪些复杂的原始装饰有意简化
- 是否有任何页面类型映射需要超出导入启发式的判断

---

## 使用预建模板库（可选）

如果已存在合适的模板资源，直接使用而非生成新的：

1. **复制模板**：将模板文件复制到项目的 `templates/` 目录
2. **调整颜色**：根据项目设计规范修改颜色
3. **定制**：进行项目特定调整

本节描述下游复用。`Template_Designer` 角色本身负责首先创建或规范化可复用库资源。

**示例库结构**（查询 `templates/layouts/layouts_index.json`）：

```
templates/layouts/
├── google_style/      # Google Material Design 风格
├── academic_defense/  # 学术答辩风格
└── 招商银行/          # 招商银行品牌风格
```

---

## 阶段完成检查点

```markdown
## Template_Designer 阶段完成

- [x] 已阅读 `references/template-designer.md`
- [x] 复制模式已确认：`standard` | `fidelity` | `mirror`
- [x] `design_spec.md §V 页面名册` 中列出的每个页面已保存到 `templates/layouts/<模板名称>/`
- [x] 命名约定已应用（标准/精度：字母后缀变体；mirror：`<NNN>_<page_type>.svg`）
- [x] 模板遵循设计规范（颜色、字体、布局）
- [x] 占位符标记清晰且标准化（标准/精度）；mirror SVG 包含**无** `{{}}` 标记
- [ ] **下一步**：验证资源并注册模板到 `layouts_index.json`（包含 `pages` 字段）
```

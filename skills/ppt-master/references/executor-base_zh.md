# 执行器通用指南

> 风格特定内容在对应的 `executor-{style}.md` 中。技术约束在 shared-standards.md。

---

## 1. 模板遵循规则

### 1.0 生成前批量读取

**硬规则**：第一张 SVG 页面之前，批量读取此 deck 将引用的每个模板 SVG。

| 来源列表                                                         | 读取路径                                    |
| ------------------------------------------------------------ | --------------------------------------- |
| 所选模板的 `design_spec.md`（读取 frontmatter 检测 `replication_mode`） | `templates/<所选模板>/design_spec.md`       |
| `spec_lock.md page_layouts` 中每个不同的 `<basename>`              | `templates/<所选模板>/<basename>.svg`       |
| `spec_lock.md page_charts` 中每个不同的图表名                         | `templates/charts/<图表名>.svg`//wf：图的素材准备 |
| `design_spec.md §VII` 中未覆盖的图表类型                              | `templates/charts/<图表名>.svg`            |

**禁止 — 生成期间重新读取**：

- 已在此批量加载的布局 SVG
- 已在此批量加载的图表 SVG

`spec_lock.md` 是每页唯一重新读取的文件（§2.1）。

**例外**：用户中途添加页面或切换模板引入原始批次中不存在的 basename/图表 → 读取新文件一次，继续。

> 注意：批量前缀读取保留在缓存提示前缀中；逐页 `spec_lock.md` 重新读取追加到下方并受益于该缓存。分散按需读取布局/图表 SVG 会使下游缓存失效并坐在压缩脆弱的中间上下文区域。

通过 `spec_lock.md page_layouts`（权威）解析每页模板 SVG。遗留 deck `page_layouts` 缺失时，最后手段回退使用下方面页类型表。

**每页解析顺序：**

1. **镜像模式模板**（模板 `design_spec.md` frontmatter 声明 `replication_mode: mirror`）→ 见 §1.1 下方。页面被消费为**视觉参考**，而非占位符壳。
2. `spec_lock.md page_layouts` 有此页的 `P<NN>: <basename>` → 继承 `templates/<所选模板>/<basename>.svg` 的结构（已从 §1.0 上下文加载）。
3. `page_layouts` 存在但**无此页条目** → **自由设计**，无模板继承。
4. `page_layouts` 章节缺失（遗留 deck）**且** `templates/` 目录存在 → 回退到下方页面类型表，按 SVG 文件名关键词匹配（cover/chapter/content/ending/toc）。如果 §1.0 批量未覆盖，在首次使用时读取匹配文件。
5. 完全没有模板 → 自由设计。

> 注意：`page_layouts` 消歧现代模板附带的多个内容变体（例如 `graduation_defense` 有8个）；遗留表无法做到。

### 1.1 镜像模式模板 — 参考式消费

当项目所选模板是 `mirror` 模板（`design_spec.md` frontmatter 声明 `replication_mode: mirror`）时，执行器切换到**参考式**消费路径，绕过占位符替换：

1. **逐页参考选择** — 策略师通过 `spec_lock.md page_layouts` 为项目每页选择一个镜像页面（例如 `P04: 015_content`）。basename 是镜像文件名无扩展名；策略师通过阅读 `design_spec.md §V Page Roster` 描述做出此选择，非猜测。
2. **复制，不要填充** — 打开引用的镜像 SVG（已从 §1.0 上下文加载）。**将其作为项目页面起点复制**，然后就地编辑文本元素以表达项目 `P<NN>` 的内容。逐字保留每个非文本元素：背景、装饰形状、精灵裁剪图片、图表、图标使用、颜色值、字体族、几何、精灵 `<svg viewBox>` 包装器、`<image>` 引用。
3. **可编辑内容** — `<text>` / `<tspan>` 元素的可见文本内容，表达幻灯片特定内容（标题、正文、说明、KPI标签、日期、页码）。用项目的此页文本替换源 deck 示例文本，来自 `design_spec.md §IX` 和 `notes/<NN>_*.md`。
4. **禁止触碰内容** — 元素位置、尺寸、字体、颜色、填充、描边、渐变、图片 href、`<g>` 分组、精灵 `<svg viewBox>` 包装器、装饰 `<rect>` / `<path>` / `<circle>` / `<polygon>` 形状、`<use data-icon="...">` 标记、嵌入图表数据结构。镜像的价值是保留源 deck 的视觉身份——任何几何/装饰漂移都破坏目的。
5. **内容适配** — 镜像页面由策略师选择因为其布局匹配内容槽。如果项目 `P<NN>` 的内容确实需要比镜像页面提供更多/更少项（例如镜像显示3个 KPI 卡片，项目有4个指标），保持镜像页面的视觉节奏，要么删除一个指标以适应，要么跨两页拆分——不要重构镜像页面的网格。如果两者都不行，表面 `warning: P<NN> content does not fit mirror reference <basename>; suggest different reference page` 并继续最近的适配编辑。
6. **无 `{{}}` 替换** — 镜像 SVG 不包含占位符标记。不要搜索 `{{TITLE}}` / `{{CONTENT_AREA}}` 等；不要发明占位符。整个镜像契约是"逐字源 + 就地文本编辑"。
7. **输出文件名** — 遵循标准项目 SVG 命名约定（`<NN>_<页面名称>.svg`，其中 `<NN>` 匹配项目页面索引，非镜像源索引）。镜像文件名是*参考*，不是*输出*。

**检测镜像模式**：在 §1.0 批量读取期间读取一次所选模板的 `design_spec.md` frontmatter。如果 `replication_mode: mirror`，每个命中 `page_layouts` 的页面遵循上方 §1.1；无 `page_layouts` 条目的页面仍落入自由设计（解析规则3）。

**镜像 + 图表页面**：镜像 SVG 内的图表结构已绘制（轴、系列、标签）。作为视觉参考对待——替换数据标签和系列文本内容以匹配项目的图表规范，但不要从 `templates/charts/<name>.svg` 基线重绘图表。镜像模板的 `page_charts` 条目因此通常缺失。

**遗留回退表**（仅当 `page_layouts` 缺失时使用）：

| 页面类型 | 对应模板             | 遵循规则                    |
| ---- | ---------------- | ----------------------- |
| 封面   | `01_cover.svg`   | 继承背景、装饰元素、布局结构；替换占位符内容  |
| 章节   | `02_chapter.svg` | 继承编号样式、标题位置、装饰元素        |
| 内容   | `03_content.svg` | 继承页眉/页脚样式；**内容区域可自由布局** |
| 结尾   | `04_ending.svg`  | 继承背景、感谢信息位置、联系信息布局      |
| 目录   | `02_toc.svg`     | **可选**：继承目录标题、列表样式      |

### 页面-模板映射声明（必需输出）

生成每页前，输出使用哪个模板：

```
📝 **模板映射**：`templates/<所选模板>/03a_content_image_text.svg`（或"无（自由设计）"）
🎯 **遵循规则/布局策略**：[具体描述]
```

- **内容页面**：模板仅定义页眉/页脚；内容区域自由
- **无模板**：完全按设计规范生成

---

## 2. 设计参数确认（强制步骤）

第一张 SVG 页面前，输出确认清单：画布尺寸、正文字体大小、配色方案（主色/辅色/强调色十六进制）、字体计划。防止规范/执行漂移。

### 2.1 每页 spec_lock 重新读取（强制）

> 长 deck 因上下文压缩在中途偏离声明调色板/图标。`spec_lock.md` 是规范执行参考——每页重新读取以绕过模型记忆。

**硬规则**：生成**每张** SVG 页面前，`read_file <项目路径>/spec_lock.md`。仅使用此文件中的值，非记忆中的值。如果上下文被自动压缩，同时 `read_file <项目路径>/design_spec.md` 获取当前页的 §IX 简报。

**如果 `spec_lock.md` 缺失**：发出一次 `warning: spec_lock.md missing — generating without execution lock`，然后使用 `design_spec.md` 值继续。仅预期用于遗留项目；新项目必须有（见 [strategist.md](strategist.md) §6 步骤4）。

**禁止 — 锁外的值**：

- 颜色（填充/描边/stop-color）必须来自 `colors`
- 图标必须来自 `icons.inventory`；库必须等于 `icons.library`
- 字体族来自 `typography`：如果声明，使用角色覆盖（`title_family` / `body_family` / `emphasis_family` / `code_family`），否则回退到 `font_family`
- 字号遵循**从 `typography.body` 锚定的坡度**，非固定菜单。使用声明的槽当它们适合时。中间尺寸（例如40px 英雄数字、13px 注释）如果与 `body` 的比例落在角色带内则允许。如果比例超出每个带，需要先扩展锁。
- 图片必须引用 `images` 下列出的文件；不能发明文件名

如果页面需要 `spec_lock.md` 中不存在的值，表面它——不要静默发明。

**每页布局节奏 — `page_rhythm` 章节**：

绘制每页前，在 `page_rhythm` 中查找其条目（键格式 `P<NN>` 匹配 `design_spec.md` §IX 中页面索引）并应用相应布局纪律：

| 标签          | 布局纪律                                                                                                                                                                                                     |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `anchor`    | 结构页面（封面/章节/目录/结尾）。逐字遵循匹配模板。                                                                                                                                                                              |
| `dense`     | 信息密集。允许卡片网格、多列布局、KPI 仪表板、表格和图表。这是基线行为。                                                                                                                                                                   |
| `breathing` | 低密度冲击页面。避免**多卡片网格布局**——不要将内容组织为多个并行圆角容器（3卡片行、4卡片 KPI 网格、渲染为卡片的2×2矩阵）。使用裸文字块、分隔符、留白，或全出血图像作为内容结构。单圆角视觉元素（英雄图片角、引言框、标签、一个强调块）可以——规则关于网格结构，非 `rx` 属性。比例遵循信息权重（不是预设比例）。典型形式：英雄引言、单个大数字配一行解读、全出血图像配浮动说明、章节过渡。 |

> 没有节奏变化，每页默认卡片网格（"AI生成"外观）。`page_rhythm` 是唯一在上下文压缩中存活的叙事杠杆。

**缺失 `page_rhythm` 章节** → 发出一次 `warning: spec_lock.md missing page_rhythm — defaulting all pages to dense`，然后对所有页面回退到 `dense`。

**当前页未找到标签** → 静默回退到 `dense`。不要发明标签。

**每页模板查找 — `page_layouts` 章节**：

绘制每页前，在 `page_layouts` 中查找其条目以决定继承哪个 basename（SVG 本身已从 §1.0 加载）：

- 条目存在（例如 `P04: 03a_content_image_text`）→ 继承已在上下文中加载的对应 SVG。basename **必须匹配**所选模板目录中的实际文件；如果不匹配，发出 `warning: page_layouts P<NN> references missing file <basename>.svg — falling back to free design` 并继续。
- 此页无条目 → 自由设计，无继承。**不是错误** — 策略师有意将此页留空。
- 整个章节缺失 → 见 §1 回退（遗留页面类型匹配）。

**不要**发明布局条目，也不要因为 `templates/` 存在就假设有模板——如果 `page_layouts` 存在但对此页沉默，该沉默是指令。

**每页图表参考 — `page_charts` 章节**：

绘制每页前，在 `page_charts` 中查找其条目以决定应用哪个图表结构（SVG 本身已从 §1.0 加载）：

- 条目存在（例如 `P09: timeline_horizontal`）→ 适配已在上下文中加载的对应图表 SVG。应用项目颜色/排版/密度；不要逐字复制。需要在时交叉参考 `templates/charts/charts_index.json` 获取图表目的摘要。
- 此页无条目 → 要么此页无图表，要么是未匹配任何目录模板的图表（策略师的 `no-template-match` 回退）。从头设计可视化，使用 `design_spec.md §VII` 作为指导。
- 整个章节缺失 → 此 deck 无图表页面。

---

## 3. 执行指南

- **邻近性**：将相关元素紧密分组；分离无关组

- **规范遵循**：遵循规范中的颜色、布局、画布格式和排版

- **模板结构**：如果存在模板，继承视觉框架

- **主代理所有权**：SVG 生成必须在主代理中运行（非子代理）——页面共享上游上下文以实现跨页视觉连续性

- **生成节奏**：先锁定全局设计上下文，然后在一个连续上下文中逐页顺序生成页面。不批量分组（例如一次5张）。

- **分阶段批量生成**（推荐）：
  
  1. **视觉构建阶段**：为视觉一致性逐页顺序生成所有 SVG 页面。起草时使用布局判断图表标记。**必须在每个图表页嵌入绘图区域标记**见 §3.1 下方 — 坐标校准是后生成步骤（见 [`workflows/verify-charts.md`](../workflows/verify-charts.md)），依赖这些标记。
  2. **质量检查门**：在 `svg_output/` 上运行 `python3 scripts/svg_quality_checker.py <项目路径>`。任何 `error`（禁止特性、viewBox 不匹配、spec_lock 漂移、非PPT安全字体等）必须修复后才能继续——重新生成并重新检查。直接处理 `warning` 时 straightforward。不要推迟到 `finalize_svg.py` 之后——finalize 重写 SVG 并掩盖一些违规。
  3. **逻辑构建阶段**：SVG 通过质量检查后，批量生成演讲备注以确保叙事连续性。

### 3.1 图表绘图区域标记（每个图表页强制）

> [`verify-charts`](../workflows/verify-charts.md) 工作流从 `design_spec.md §VII` 枚举图表页面，然后读取每页的绘图区域标记以喂养 `svg_position_calculator.py`。缺失标记 → verify-charts 必须从轴线重新派生绘图区域，每次运行都要付出代价。

每个包含数据可视化图表的 SVG 页面必须在 `<g id="chartArea">` 内包含绘图区域标记，置于**轴线之后**和**第一个数据元素之前**（柱、线、面积、点）。

**矩形绘图区域**（bar / horizontal_bar / grouped_bar / stacked_bar / line / area / stacked_area / scatter / waterfall / pareto / butterfly）：

```xml
<!-- chart-plot-area: x_min,y_min,x_max,y_max -->
```

**径向图表**（pie / donut / radar）：

```xml
<!-- chart-plot-area: pie | center: cx,cy | radius: r -->
<!-- chart-plot-area: donut | center: cx,cy | outer-radius: r1 | inner-radius: r2 -->
<!-- chart-plot-area: radar | center: cx,cy | radius: r -->
```

**如何确定坐标值**：

| 值        | 推导                                         |
| -------- | ------------------------------------------ |
| `x_min`  | Y轴线 X 坐标（最左数据边界）                           |
| `y_min`  | 最高网格线 Y 坐标（最高数据边界）                         |
| `x_max`  | 最右轴端点或网格线 X 坐标                             |
| `y_max`  | X轴基线 Y 坐标                                  |
| `cx, cy` | 饼图/环形图/雷达中心点（考虑 `transform="translate()"`） |
| `r`      | 图表外半径                                      |

**逐页验证** — 编写每个图表 SVG 后，确认标记存在：

```bash
grep "chart-plot-area" <项目路径>/svg_output/<当前页>.svg
```

> `templates/charts/` 中的所有图表模板都包含此标记作为参考。如果正在绘制图表但标记缺失，有 bug。

- **技术规范**：SVG/PPT 约束见 [shared-standards.md](shared-standards.md)
- **视觉深度 — 通过克制**：分层深度来自节奏（平面 vs 抬起、密集 vs 宽敞），非无处不在的投影。最多每页2-3个真正浮动元素上应用投影（照片上的卡片、主要 CTA、叠加）；保持同级网格卡片、分隔符、主体容器扁平。在投影之前寻找字重、间距、强调条、微妙色调 **。`shared-standards.md §6` 完整规则。

### SVG 文件命名约定

格式：`<NN>_<页面名称>.svg`（两位数字从01；名称匹配 deck 语言和设计规范中的页面标题）。

示例：`01_封面.svg` / `02_目录.svg` / `03_核心优势.svg`；`01_cover.svg` / `02_agenda.svg` / `03_key_benefits.svg`。

---

## 4. 图标使用

策略师选择库和清单；执行器仅实现。库详情和一库规则：[`../templates/icons/README.md`](../templates/icons/README.md)。本节定义占位符语法。

**内置图标 — 占位符方法（推荐）**：

```xml
<!-- chunk-filled（直线几何，锐角，结构化） -->
<use data-icon="chunk-filled/home" x="100" y="200" width="48" height="48" fill="#005587"/>

<!-- tabler-filled（贝塞尔曲线形式，平滑圆润轮廓） -->
<use data-icon="tabler-filled/home" x="100" y="200" width="48" height="48" fill="#005587"/>

<!-- tabler-outline（浅，线描风格——仅屏幕 deck） -->
<use data-icon="tabler-outline/home" x="100" y="200" width="48" height="48" fill="#005587"/>

<!-- phosphor-duotone（单色 + 20% 背板——柔和深度无实心重量） -->
<use data-icon="phosphor-duotone/house" x="100" y="200" width="48" height="48" fill="#005587"/>

<!-- simple-icons（品牌标志——与 deck 主库一起使用，仅用于真实公司/产品标志） -->
<use data-icon="simple-icons/github" x="100" y="200" width="48" height="48" fill="#181717"/>

<!-- tabler-outline 配细/粗描边（仅描边风格库） -->
<use data-icon="tabler-outline/home" x="100" y="200" width="48" height="48" fill="#005587" stroke-width="1.5"/>
<use data-icon="tabler-outline/home" x="100" y="200" width="48" height="48" fill="#005587" stroke-width="3"/>
```

> ⚠️ **颜色**：始终在 `<use data-icon="...">` 上使用 `fill="#HEX"`。永远不要使用 `stroke` 或 `fill="none"`，即使对于描边风格库。
> 
> **stroke-width**（仅描边风格库，当前 `tabler-outline`）：允许值 `{1.5, 2, 3}`。如果 `spec_lock.md icons.stroke_width` 已声明，所有占位符必须 deck 范围内使用该值。缺失时默认 `2`（遗留）。在非描边库上忽略。
> 
> 图标由 `finalize_svg.py` 自动嵌入——无需手动运行 `embed_icons.py`。

**搜索图标** — 使用终端，零 token 成本：

```bash
ls skills/ppt-master/templates/icons/chunk-filled/ | grep home
ls skills/ppt-master/templates/icons/tabler-filled/ | grep home
ls skills/ppt-master/templates/icons/tabler-outline/ | grep chart
ls skills/ppt-master/templates/icons/phosphor-duotone/ | grep house
ls skills/ppt-master/templates/icons/simple-icons/ | grep github
```

**抽象概念 → 图标名**（`chunk-filled` 的名称；tabler 库使用其自己的等效——用 `ls | grep` 验证）：

| 概念    | chunk-filled              | tabler-filled / tabler-outline |
| ----- | ------------------------- | ------------------------------ |
| 增长/增加 | `arrow-trend-up`          | same                           |
| 下降/减少 | `arrow-trend-down`        | same                           |
| 成功/完成 | `circle-checkmark`        | `circle-check`                 |
| 警告/风险 | `triangle-exclamation`    | `alert-triangle`               |
| 创新/想法 | `lightbulb`               | `bulb`                         |
| 策略/目标 | `target`                  | same                           |
| 效率/速度 | `bolt`                    | same                           |
| 协作/团队 | `users`                   | same                           |
| 设置/配置 | `cog`                     | `settings`                     |
| 安全/信任 | `shield`                  | same                           |
| 金钱/财务 | `dollar`                  | `currency-dollar`              |
| 时间/截止 | `clock`                   | same                           |
| 位置/区域 | `map-pin`                 | same                           |
| 沟通    | `comment`                 | `message`                      |
| 分析/数据 | `chart-bar`               | same                           |
| 流程/流  | `arrows-rotate-clockwise` | `refresh`                      |
| 全球/世界 | `globe`                   | `world`                        |
| 卓越/奖励 | `star`                    | same                           |
| 扩展/规模 | `maximize`                | same                           |
| 问题/议题 | `bug`                     | same                           |

> 对于自明名称（home、user、file、search、arrow 等）——直接 `grep chunk-filled/` 无需查阅表格。

> ⚠️ **图标验证**：仅使用设计规范批准清单中的图标。使用前用 `ls | grep` 验证每个。deck 内混用库**禁止**。

---

## 5. 可视化参考

**VII. 可视化参考列表** 中引用的图表 SVG 通过 §1.0 批量读取加载一次。本节仅管理适配。

**硬规则**：适配加载的图表 SVG；不要从记忆即兴创作也不要逐字复制。应用项目颜色、排版、内容；保留可视化类型。

**适配规则**：

- **保留**：可视化类型（bar/line/pie/timeline/process/framework…）按指定
- **适配**：数据、标签、颜色（项目方案）、尺寸
- **自由调整**：组合、轴范围、网格、图例、间距、装饰——只要图表保持准确可读
- **禁止**：无规范理由改变可视化类型；省略大纲中的数据点或结构元素

> 模板：`templates/charts/`（70种类型）。索引：`templates/charts/charts_index.json`

### 5.1 图表坐标校准

坐标校准作为**独立后生成工作流**运行，非执行器管道内。SVG 生成完成后，如果 deck 包含数据图表，在后处理前运行 [`workflows/verify-charts.md`](../workflows/verify-charts.md)。

执行器此处唯一上游义务：在初始起草期间在每个图表页嵌入 `<!-- chart-plot-area ... -->` 标记（§3.1）。Verify-charts 从 `design_spec.md §VII`（权威 deck 计划）枚举图表页面，并使用标记喂养 `svg_position_calculator.py`。

> 不要在初始起草期间运行 `svg_position_calculator.py`。计算器将已生成的 SVG 与其声明的绘图区域进行校准；在 SVG 存在之前运行它没有可比较的内容。

---

## 6. 图片处理

按设计规范图片资源列表中的状态处理图片。状态枚举和生命周期：[`svg-image-embedding.md`](svg-image-embedding.md)。

| 状态               | 来源                  | 处理                                                                                   |
| ---------------- | ------------------- | ------------------------------------------------------------------------------------ |
| **Existing**     | 用户提供                | 直接从 `../images/` 目录引用图片                                                              |
| **Generated**    | Image_Generator 生成  | 直接从 `../images/` 目录引用图片                                                              |
| **Sourced**      | Image_Searcher 网络获取 | 从 `../images/` 引用。**读取 [`image_sources.json`](image-searcher.md) 决定署名** — 见 §6.1 下方。 |
| **Needs-Manual** | 获取失败且文件缺失           | 除非预期文件存在，否则使用虚线边框占位符                                                                 |
| **Placeholder**  | 尚未准备                | 使用虚线边框占位符                                                                            |

**引用语法**：见 [`svg-image-embedding.md`](svg-image-embedding.md)。

**占位符**：虚线边框 `<rect stroke-dasharray="8,4" .../>` + 描述文字

**`no-crop` 图片**：当 `spec_lock.md images` 条目以 `| no-crop` 结尾时，将容器尺寸设置为图片原生比例（来自 `analyze_images.py` 或文件尺寸）并使用 `preserveAspectRatio="xMidYMid meet"`。未标记条目可裁剪——默认使用 `slice`。

### 6.1 已获取图片的内联署名（网络路径）

每当幻灯片使用 `Status: Sourced` 的图片时，查找 `project/images/image_sources.json` 中对应条目并根据 `license_tier` 行动：

| `license_tier`         | 此幻灯片行为                                                                                    |
| ---------------------- | ----------------------------------------------------------------------------------------- |
| `no-attribution`       | 仅嵌入 `<image>` 元素。**无需署名元素。**                                                              |
| `attribution-required` | 嵌入 `<image>` 元素**加**按 [image-searcher.md §7](./image-searcher.md) 视觉规范的小内联 `<text>` 署名元素。 |

署名文字**不是**由后处理或导出渲染——它必须在你产生的 SVG 中存在。署名元素形状（尺寸、位置、颜色、多图片来源线、英雄渐变叠加）由 [image-searcher.md §7](./image-searcher.md) 指定。不要发明不同样式。

使用清单条目中的 `attribution_text` 作为**起点**，然后为小字约束压缩（删除 URL，删除文件名，保留"via Provider / License"）。对于仅因上游元数据怪癖落入 `attribution-required` 层的 CC0/PD 图片（罕见），署名仍可安全呈现。

`svg_quality_checker.py` 将缺失 CC BY / CC BY-SA 内联署名视为**error**。在后处理前修复违规 SVG。

**清单是署名的单一事实来源。** 不要将许可信息复制到演讲备注或任何其他产物。

---

## 7. 字体使用

事实来源：`spec_lock.md typography`。默认使用 `font_family`；如果声明，按角色覆盖 `title_family` / `body_family` / `emphasis_family` / `code_family`。

如果 `spec_lock.md` 缺失，查阅 [`strategist.md`](strategist.md) §g — 不要发明栈。

**硬规则**：每个 SVG `font-family` 栈必须以预装字体族结尾（Microsoft YaHei / SimHei / SimSun / Arial / Calibri / Segoe UI / Times New Roman / Georgia / Consolas / Courier New / Impact / Arial Black）。PPTX 无运行时回退——缺失字体降级为 Calibri。

---

## 8. 演讲备注生成框架

### 任务1. 生成完整演讲备注文档

所有 SVG 页面定稿后，进入逻辑构建阶段并将完整备注写入 `notes/total.md`。批量编写（非逐页）让过渡计划连贯。

**纯口语旁白**：备注由 `notes_to_audio.py`（TTS）逐字朗读。编写仅应朗读的内容。无可见标记、无标注元行、无枚举要点列表、无时长注释——你在标题外写的任何内容都将被 vocalized。

**逐页结构**：`# <编号>_<页面标题>` 标题（`#` 标题行是唯一在 TTS 前剥离的内容），页面用 `---` 分隔。主体是2-5个自然句子，承载页面核心信息。页到页过渡作为自然散文活在开场句子中（"接下来……" / "Having framed X, let's turn to Y"）——无括号 `[过渡]` / `[Transition]` 标签。

**具体示例** — 相同形状适用于任何语言；用该语言自然书写即可。

中文 deck：

```
# 02_市场格局

在明确了行业背景之后，我们来看具体的市场格局。当前线上零售集中度持续上升，前三大平台合计份额已经达到百分之六十八，腰部玩家正在被快速挤压，留给新进入者的窗口期不超过十八个月。这意味着我们的策略必须聚焦，而不是铺开。
```

英文 deck：

```
# 02_market_landscape

Having framed the industry backdrop, let's look at the actual market landscape. Online retail concentration keeps rising — the top three platforms now hold sixty-eight percent of combined share, mid-tier players are being squeezed fast, and the window for new entrants is under eighteen months. This means our strategy has to focus, not spread.
```

> 日本語 / 한국어 / 其他语言：照搬同样的结构，用对应语言自然书写即可。

**数字可读性**：TTS 逐字朗读数字和符号。当字面发音别扭时，偏好用所朗读语言的全拼形式（例如中文"百分之六十八"比"68%"朗读更好；"1-2分钟"朗读为"一减二分钟"）。英文中的纯整数和百分比原样即可。

**常见错误避免**：

- 留下任何括号阶段标记（`[过渡]` / `[Transition]` / `[Pause]` / `[Data]` / `[Scan Room]` / `[Interactive]` / `[Benchmark]` 等）——它们将被逐字朗读。
- 添加 `要点：① …` / `Key points: (1) …` / `时长：2分钟` / `Duration: 2 minutes` / `Flex: …` 行——TTS 会说"要点 一 …"。
- 在同一 deck 备注内混用语言。

### 任务2. 拆分为逐页备注文件

自动将 `notes/total.md` 拆分到 `notes/` 中的逐页文件。

**命名**：匹配 SVG 名称（`01_cover.svg` → `notes/01_cover.md`）；`slide01.md` 也支持（遗留）。

---

## 9. 完成后的下一步

> **自动继续**：视觉构建阶段（所有 SVG 页面）和逻辑构建阶段（所有备注）完成后，执行器直接继续后处理管道。

**后处理与导出**（与 [shared-standards.md §5](shared-standards.md) 相同的规范管道）：

```bash
# 1. 拆分演讲备注
python3 scripts/total_md_split.py <项目路径>

# 2. SVG 后处理（自动嵌入图标、图片等）
python3 scripts/finalize_svg.py <项目路径>

# 3. 导出 PPTX
python3 scripts/svg_to_pptx.py <项目路径>
# 输出：
#   exports/<项目名称>_<时间戳>.pptx           ← 主原生 pptx
#   backup/<时间戳>/<项目名称>_svg.pptx        ← SVG 快照
#   backup/<时间戳>/svg_output/                    ← 执行器 SVG 源备份
```

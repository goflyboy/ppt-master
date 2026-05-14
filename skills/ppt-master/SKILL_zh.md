---
name: ppt-master
description: >
  AI驱动的多格式SVG内容生成系统。将源文档（PDF/DOCX/URL/Markdown）转换为高质量SVG页面，
  通过多角色协作导出为PPTX。当用户要求"创建PPT"、"制作演示文稿"、"生成PPT"、"做PPT"
  或提及"ppt-master"时使用。
---

# PPT Master 技能文档

> AI驱动的多格式SVG内容生成系统。通过多角色协作将源文档转换为高质量SVG页面，并导出为PPTX。

**核心流程**：`源文档 → 创建项目 → [模板] → 策略师 → [图片生成器] → 执行器 → 后处理 → 导出`

> [!CAUTION]
> 
> ## 🚨 全局执行纪律（强制）//wf

> **本工作流是严格的串行流程。以下规则具有最高优先级——违反任一条款即构成执行失败：**

> 1. **串行执行** — 各步骤必须按顺序执行；每个步骤的输出是下一个步骤的输入。前置条件满足后，不阻塞的相邻步骤可持续进行，无需等待用户说"继续"
> 2. **阻塞 = 硬性停止** — 标记为 ⛔ 阻塞的步骤需要完全停止；AI必须等待用户明确响应后才能继续，不得代用户做决定
> 3. **禁止跨阶段捆绑** — 禁止跨阶段捆绑。（注意：第4步的八项确认是 ⛔ 阻塞——AI必须展示建议并等待用户明确确认后才能继续。用户确认后，所有后续非阻塞步骤——设计规范输出、SVG生成、演讲备注和后处理——可自动进行，无需进一步用户确认）
> 4. **入口前检查** — 每个步骤顶部列出了前置条件（🚧 检查点）；在开始该步骤前必须验证
> 5. **禁止推测性执行** — 禁止"预准备"后续步骤的内容（例如在策略师阶段编写SVG代码）
> 6. **禁止子代理生成SVG** — 执行器第6步SVG生成为上下文相关，必须由当前主代理端到端完成。禁止将页面SVG生成委托给子代理
> 7. **仅顺序页面生成** — 在执行器第6步中，全局设计上下文确认后，SVG页面必须按顺序一页一页生成。禁止批量页面组（例如一次生成5页）
> 8. **每页重读SPEC_LOCK** — 生成每个SVG页面前，执行器必须`read_file <项目路径>/spec_lock.md`。所有颜色/字体/图标/图片必须来自该文件——不得使用记忆中的值或凭空编造。执行器还必须查看当前页面的`page_rhythm`（`anchor`/`dense`/`breathing`）、`page_layouts`（继承哪个模板SVG，如果有）和`page_charts`（改编哪个图表模板，如果有）。空/缺失条目是有意的策略师信号——见executor-base.md §2.1。此规则旨在防止长演示文稿的上下文压缩漂移，打破"每页都是卡片网格"的默认统一风格  //wf 能否把内容和 页眉页脚分块  //wf 企业内部很多模版怎么转换  根据模版来生成  类似华为上面图标怎么弄？

> [!IMPORTANT]
> 
> ## 🌐 语言与沟通规则

> - **回复语言**：匹配用户的输入和源材料。明确的用户覆盖优先（例如"请用英文回答"）
> - **模板格式**：`design_spec.md` 必须遵循其原始英文模板结构（章节标题、字段名称），无论对话使用何种语言。内容值可使用用户语言 //wf很关键

> [!IMPORTANT]
> 
> ## 🔌 与通用编码技能的兼容性

> - `ppt-master` 是仓库特定的工作流，不是通用应用程序脚手架
> - 默认不创建 `.worktrees/`、`tests/`、分支工作流或通用工程结构
> - 与通用编码技能冲突时，遵循本技能，除非用户明确要求其他做法

## 主流程脚本

| 脚本                                                 | 用途                                                                                            |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `${SKILL_DIR}/scripts/source_to_md/pdf_to_md.py`   | PDF转Markdown                                                                                  |
| `${SKILL_DIR}/scripts/source_to_md/doc_to_md.py`   | 文档转Markdown — DOCX/HTML/EPUB/IPYNB原生Python，遗留格式（.doc/.odt/.rtf/.tex/.rst/.org/.typ）使用pandoc回退 |
| `${SKILL_DIR}/scripts/source_to_md/excel_to_md.py` | Excel工作簿转Markdown — 支持.xlsx/.xlsm；遗留.xls应另存为.xlsx                                             |
| `${SKILL_DIR}/scripts/source_to_md/ppt_to_md.py`   | PowerPoint转Markdown                                                                           |
| `${SKILL_DIR}/scripts/source_to_md/web_to_md.py`   | 网页转Markdown（通过`curl_cffi`支持微信公众号）                                                             |
| `${SKILL_DIR}/scripts/project_manager.py`          | 项目初始化/验证/管理                                                                                   |
| `${SKILL_DIR}/scripts/analyze_images.py`           | 图片分析                                                                                          |
| `${SKILL_DIR}/scripts/image_gen.py`                | AI图片生成（多提供商）                                                                                  |
| `${SKILL_DIR}/scripts/svg_quality_checker.py`      | SVG质量检查  //wf 这个重点看一下                                                                         |
| `${SKILL_DIR}/scripts/total_md_split.py`           | 演讲备注拆分                                                                                        |
| `${SKILL_DIR}/scripts/finalize_svg.py`             | SVG后处理（统一入口）                                                                                  |
| `${SKILL_DIR}/scripts/svg_to_pptx.py`              | 导出PPTX //wf这个看一下                                                                              |
| `${SKILL_DIR}/scripts/update_spec.py`              | 将`spec_lock.md`颜色/字体变更传播到所有生成的SVG                                                             |

完整工具文档见`${SKILL_DIR}/scripts/README.md`。

## 模板索引

| 索引    | 路径                                                  | 用途                                                                  |
| ----- | --------------------------------------------------- | ------------------------------------------------------------------- |
| 布局模板  | `${SKILL_DIR}/templates/layouts/layouts_index.json` | 查询可用页面布局模板                                                          |
| 可视化模板 | `${SKILL_DIR}/templates/charts/charts_index.json`   | 查询可用可视化SVG模板（图表、信息图、图表、框架）                                          |
| 图标库   | `${SKILL_DIR}/templates/icons/`                     | 见`${SKILL_DIR}/templates/icons/README.md`；用`ls templates/icons/<库>/ |

## 独立工作流

| 工作流                    | 路径                                  | 用途                                                       |
| ---------------------- | ----------------------------------- | -------------------------------------------------------- |
| `topic-research`       | `workflows/topic-research.md`       | 预流程——当用户只提供主题而无源文件时，收集网络资料                               |
| `create-template`      | `workflows/create-template.md`      | 独立模板创建工作流                                                |
| `resume-execute`       | `workflows/resume-execute.md`       | 阶段B入口——在另一会话完成阶段A（第1-5步）后，在新聊天中恢复执行（分拆模式） //wf有点意思，什么意思？ |
| `verify-charts`        | `workflows/verify-charts.md`        | 图表坐标校准——如果演示文稿包含数据图表，在SVG生成后运行                           |
| `customize-animations` | `workflows/customize-animations.md` | 对象级PPTX动画定制——仅在用户明确要求调整动画顺序/效果/时间时运行                     |
| `visual-edit`          | `workflows/visual-edit.md`          | 基于浏览器的可视化编辑器，用于精细编辑——仅在用户导出后明确要求时运行//wf 有点意思             |

---

## 工作流程

### 第1步：源内容处理

🚧 **检查点**：用户提供了源材料（PDF/DOCX/EPUB/URL/Markdown文件/文字描述/对话内容——任何形式均可）。

> **没有源内容？** 当用户只提供主题名称或需求而没有任何文件或实质性描述时，先运行[`topic-research`](workflows/topic-research.md)工作流，然后用其产出作为输入返回此处。

当用户提供非Markdown内容时，立即转换：

| 用户提供                   | 命令                                                                                                   |
| ---------------------- | ---------------------------------------------------------------------------------------------------- |
| PDF文件                  | `python3 ${SKILL_DIR}/scripts/source_to_md/pdf_to_md.py <文件>`                                        |
| DOCX/Word/Office文档     | `python3 ${SKILL_DIR}/scripts/source_to_md/doc_to_md.py <文件>`                                        |
| XLSX/XLSM/Excel工作簿     | `python3 ${SKILL_DIR}/scripts/source_to_md/excel_to_md.py <文件>`                                      |
| CSV/TSV                | 直接读取为纯文本表格源                                                                                          |
| PPTX/PowerPoint演示文稿    | `python3 ${SKILL_DIR}/scripts/source_to_md/ppt_to_md.py <文件>`                                        |
| EPUB/HTML/LaTeX/RST/其他 | `python3 ${SKILL_DIR}/scripts/source_to_md/doc_to_md.py <文件>`                                        |
| 网页链接                   | `python3 ${SKILL_DIR}/scripts/source_to_md/web_to_md.py <URL>`                                       |
| 微信公众号/高安全站点            | `python3 ${SKILL_DIR}/scripts/source_to_md/web_to_md.py <URL>`（需要`curl_cffi`，包含在`requirements.txt`中） |
| Markdown               | 直接读取                                                                                                 |

**✅ 检查点 — 确认源内容已就绪，继续第2步。** //wf 怎么做的？

---

### 第2步：项目初始化

🚧 **检查点**：第1步完成；源内容已就绪（Markdown文件、用户直接提供的文本或在对话中描述的需求均有效）。

```bash
python3 ${SKILL_DIR}/scripts/project_manager.py init <项目名称> --format <格式>
```

格式选项：`ppt169`（默认）、`ppt43`、`xhs`、`story`等。完整格式列表见`references/canvas-formats.md`。

导入源内容（根据情况选择）：//wf:switch的表达方式

| 情况            | 操作                                                                                      |
| ------------- | --------------------------------------------------------------------------------------- |
| 有源文件（PDF/MD等） | `python3 ${SKILL_DIR}/scripts/project_manager.py import-sources <项目路径> <源文件...> --move` |
| 用户直接在对话中提供文本  | 无需导入——内容已在对话上下文中；后续步骤可直接引用 //wf：怎么理解                                                    |

> ⚠️ **必须使用 `--move`**（而非复制）：所有源文件——第1步生成的Markdown、原始PDF/MD/图片——通过`import-sources --move`进入`sources/`。执行后它们在原位置不再存在。中间产物（例如`_files/`）自动处理。

**✅ 检查点 — 确认项目结构创建成功，`sources/`包含所有源文件，转换材料已就绪。继续第3步。**

---

### 第3步：模板选项

🚧 **检查点**：第2步完成；项目目录结构已就绪。

**默认——自由设计。** 直接继续第4步。除非触发，否则不查询`layouts_index.json`。不询问用户。不主动建议、暗示或模糊匹配任何模板。//wf :没有看到这个文件

**模板流程仅在用户在其初始消息中提供明确的模板目录路径时触发。** 触发规则是机械性的，而非解释性的：//wf:什么意思？

| 用户输入包含                                                                                                                                | 第3步操作                                |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| 明确的模板目录路径（例如`skills/ppt-master/templates/layouts/academic_defense/`、`projects/foo/template/`或任何包含`design_spec.md`和一个或多个页面SVG的绝对/相对路径） | 将该目录的SVG+`design_spec.md`+资源复制到项目，继续 |
| 其他任何内容——包括裸模板名称（"用academic_defense模板"）、风格描述（"麦肯锡风格"/"Google风格"）、品牌提及（"招商银行风格"）、模糊意图（"想用个模板"）或沉默                                       | 跳过第3步，自由设计                           |

没有slug匹配、名称查找或模糊解析。无语境路径的模板名称不触发——用户必须提供AI可以`cd`进入的路径。

路径可以位于任何位置——`skills/ppt-master/templates/layouts/<名称>/`（内置库）、`projects/<其他项目>/template/`（复用先前项目的模板）或其他任何位置。位置无关紧要；关键在于用户提供了路径。

```bash
TEMPLATE_DIR=<用户提供的路径>
cp ${TEMPLATE_DIR}/*.svg <项目路径>/templates/
cp ${TEMPLATE_DIR}/design_spec.md <项目路径>/templates/
cp ${TEMPLATE_DIR}/*.png <项目路径>/images/ 2>/dev/null || true
cp ${TEMPLATE_DIR}/*.jpg <项目路径>/images/ 2>/dev/null || true
```

> 风格描述（"麦肯锡风格"/"Keynote风"/"极简风"等）永不触发第3步。它们自然流入策略师的八项确认作为用户输入的一部分——策略师在确认e和g中将其用作风格简报来提出配色/排版/调性建议。

> 裸模板名称（"academic_defense"、"招商银行"）不触发第3步，即使库中存在同名文件夹。用户必须提供路径。AI不得"好心"地将名称解析为路径。

> "有哪些模板？"是带外问答——通过列出`layouts_index.json`的条目及其路径来回答。单独列出不推进流程；用户仍需发送路径才能触发第3步复制。

> 创建新模板，阅读`workflows/create-template.md`。

**✅ 检查点 — 默认路径无需用户交互直接继续第4步。如果用户输入包含明确的模板目录路径，该目录在继续前被复制。**

---

### 第4步：策略师阶段（强制——不可跳过）

🚧 **检查点**：第3步完成；默认自由设计路径已采用，或（如果触发）模板文件已复制到项目。

首先阅读角色定义：

```
阅读 references/strategist.md
```

> ⚠️ **强制检查点**：在编写`design_spec.md`之前，策略师必须`read_file templates/design_spec_reference.md`并遵循其完整I–XI章节结构。见`strategist.md`第1节。

**八项确认**（完整模板：`templates/design_spec_reference.md`）：

⛔ **阻塞**：将八项确认为单一捆绑建议集展示，并**等待用户明确确认或修改**后再输出设计规范和内容大纲。这是单一核心确认点——一旦确认，所有后续步骤自动进行。

1. 画布格式
2. 页面数量范围
3. 目标受众
4. 风格目标
5. 配色方案
6. 图标使用方式
7. 字体排版计划
8. 图片使用方式

**强制——分拆模式说明**（不是第九项确认）：在列出八项确认详情后，必须追加一行简短说明（使用用户语言，前缀💡），说明生成模式。根据阶段A信号的定性读取来选择变体——推荐页面数量、源材料体量、`topic-research`是否有大量网络获取积累：//wf 这个干什么？

| 信号读取                      | 行的内容                                                                                                                                |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 重型（长页面数量/大体量源材料/大量网络获取积累） | 说明预估页面数量和大源材料体量；建议在第5步后切换到[分拆模式](workflows/resume-execute.md)——停止此聊天，打开新窗口并输入`继续生成 projects/<项目名称>`进入阶段B（SVG生成+导出）；无响应或"继续"=默认连续模式。 |
| 普通（默认）                    | 说明规模适中，默认连续模式一次性生成；如果中途需要切换窗口，在第5步后输入`继续生成 projects/<项目名称>`切换到[分拆模式](workflows/resume-execute.md)。                                  |

此行必须每次运行都输出——用户必须始终看到模式选择的存在。是否响应由用户决定。

如果用户提供了图片，在输出设计规范**之前**运行分析：

```bash
python3 ${SKILL_DIR}/scripts/analyze_images.py <项目路径>/images
```

> ⚠️ **图片处理**：永不直接读取/打开/查看图片文件（`.jpg`、`.png`等）。所有图片信息来自`analyze_images.py`输出或设计规范的图片资源列表。

**输出**：

- `<项目路径>/design_spec.md` — 人类可读的设计叙事
- `<项目路径>/spec_lock.md` — 机器可读的执行契约（骨架：`templates/spec_lock_reference.md`）；执行器在每页前重新读取

**✅ 检查点 — 阶段产出完成，自动继续下一步**：

```markdown
## ✅ 策略师阶段完成
- [x] 八项确认完成（用户已确认）
- [x] 分拆模式说明已追加（重型或普通变体）
- [x] 设计规范和内容大纲已生成
- [x] 执行锁（spec_lock.md）已生成
- [ ] **下一步**：自动继续[图片生成器/执行器]阶段
```

---

### 第5步：图片获取阶段（条件执行）//wf: 有点意思

🚧 **检查点**：第4步完成；设计规范和内容大纲已生成并经用户确认。

> **触发条件**：资源列表中至少有一行`获取方式: ai`和/或`获取方式: web`。如果每一行都是`user`或`placeholder`，跳过第6步。

**始终加载通用框架**：

```
阅读 references/image-base.md
```

然后对每条实际需要的行**惰性加载**路径特定参考：

| 获取方式                   | 加载参考（仅当存在此类行时）                  | 运行                                                 |
| ---------------------- | ------------------------------- | -------------------------------------------------- |
| `ai`                   | `references/image-generator.md` | `python3 ${SKILL_DIR}/scripts/image_gen.py ...`    |
| `web`                  | `references/image-searcher.md`  | `python3 ${SKILL_DIR}/scripts/image_search.py ...` |
| `user` / `placeholder` | （跳过）                            | （跳过）                                               |

只有`ai`行的演示文稿不加载`image-searcher.md`；只有`web`行的演示文稿不加载`image-generator.md`。混合演示文稿加载两者，每行通过各自的路径处理，同时写入`image_prompts.md`和`image_sources.json`。

工作流：

1. 从设计规范中提取所有`状态: 待处理`且`获取方式 ∈ {ai, web}`的行
2. 按[image-base.md](references/image-base.md) §2调度表生成提示（ai行）和/或运行搜索（web行）
3. 验证每行达到终止状态：`已生成`（ai成功）、`已获取`（web成功）或`需手动`

**✅ 检查点 — 确认已尝试获取每行**：

```markdown
## ✅ 图片获取阶段完成
- [x] image_prompts.md已创建（处理任何ai行时）
- [x] image_sources.json已创建（处理任何web行时）
- [x] 每行：状态为`已生成`/`已获取`/`需手动`（无剩余`待处理`）
```

**默认——自动继续第6步。** 仅当用户在第4步响应中明确选择分拆模式时（在回复可选提示时），输出以下阶段A交接并停止此对话：

```markdown
## ✅ 阶段A完成
- [x] 规范：`design_spec.md`、`spec_lock.md`
- [x] 资源：`sources/`、`images/`、`templates/`
- [ ] **下一步**：打开新聊天窗口并输入`继续生成 projects/<项目名称>`通过[`resume-execute`](workflows/resume-execute.md)工作流进入阶段B。
```

> 获取失败时，不要停止——遵循[image-base.md](references/image-base.md) §5失败处理规则：重试一次，然后将行标记为`需手动`、报告用户并继续到上面的检查点。

---

### 第6步：执行器阶段

🚧 **检查点**：第4步（及第5步，如果触发）完成；所有前置产出已就绪。

根据选择的风格阅读角色定义：

```
阅读 references/executor-base.md          # 必需：通用指南
阅读 references/shared-standards.md       # 必需：SVG/PPT技术约束
阅读 references/executor-general.md       # 通用灵活风格
阅读 references/executor-consultant.md    # 咨询风格
阅读 references/executor-consultant-top.md # 顶级咨询风格（MBB级别）
```

> 只阅读executor-base + shared-standards + 一个风格文件。

**设计参数确认（强制）**：在第一个SVG之前，从规范中输出关键设计参数（画布尺寸、配色方案、字体计划、正文字号）。见executor-base.md §2。

**预生成批量读取（强制）**：在第一个SVG之前，批量读取`spec_lock.page_layouts`中引用的每个不同布局SVG和`spec_lock.page_charts`中引用的每个不同图表SVG（加上§VII备用图表）。每个文件读取一次，预先完成——不要在页面生成期间重新读取。见executor-base.md §1.0。

**每页spec_lock重读（强制）**：在**每个**SVG页面之前，`read_file <项目路径>/spec_lock.md`并仅使用其中的颜色/字体/图标/图片，加上每页`page_rhythm`/`page_layouts`/`page_charts`查找（解析为已在上面批量读取中加载的模板SVG）。防止长演示文稿的上下文压缩漂移。见executor-base.md §2.1。

> ⚠️ **仅主代理**：SVG生成必须保留在当前主代理中——页面设计依赖完整的上游上下文。不可委托给子代理。
> ⚠️ **生成节奏**：按顺序逐页生成，在同一连续上下文中。不要批量（例如一次5页）。

**视觉构建阶段**：按顺序逐页生成SVG → `<项目路径>/svg_output/`

**质量检查门（强制）** — 所有SVG之后、演讲备注之前：

```bash
python3 ${SKILL_DIR}/scripts/svg_quality_checker.py <项目路径>
```

- 任何`error`（禁止的SVG特性、viewBox不匹配、spec_lock漂移等）必须在继续前修复——返回视觉构建，重新生成该页面，重新运行检查。
- `warning`条目（低分辨率图片、非PPT安全字体尾部等）：简单时修复，否则确认并释放。
- 对`svg_output/`运行（在`finalize_svg.py`之后不运行——finalize会重写SVG并掩盖违规）。

**逻辑构建阶段**：生成演讲备注 → `<项目路径>/notes/total.md`

**✅ 检查点 — 确认所有SVG和备注已完全生成并通过质量检查。直接继续第7步后处理**：

```markdown
## ✅ 执行器阶段完成
- [x] 所有SVG已生成到svg_output/
- [x] svg_quality_checker.py通过（0个错误）
- [x] 演讲备注已生成到notes/total.md
```

> **有图表页面？** 如果此演示文稿包含数据图表（柱状/折线/饼图/雷达等），在第7步之前运行独立[`verify-charts`](workflows/verify-charts.md)工作流来校准坐标。AI模型在将数据映射到像素位置时经常引入10-50像素误差；verify-charts消除此类错误。无图表页面时跳过。

---

### 第7步：后处理与导出

🚧 **检查点**：第6步完成；所有SVG已生成到`svg_output/`；演讲备注`notes/total.md`已生成。

🚧 **图片就绪检查点**（当第5步留下ai行为`需手动`时）：在运行7.1之前，每个预期文件必须存在于`project/images/<filename>`。

> 如果文件缺失：暂停，列出缺失的文件名，提示用户`images/image_prompts.md`（每个`### Image N:`块可直接粘贴到ChatGPT/Gemini/Midjourney）和所需放置位置`project/images/<filename>`。仅在所有预期文件就位后恢复第7.1。`finalize_svg.py`和`svg_to_pptx.py`在此层不检测缺失文件——带着缺口继续会产生带有损坏图片引用的演示文稿。

> ⚠️ 三个子步骤**一次运行一个**——每个必须成功完成后才能继续下一个。
> ❌ **禁止**将它们合并为单个代码块或shell调用。

标准三命令流程（镜像`references/shared-standards.md` §5）：

**第7.1步** — 拆分演讲备注：

```bash
python3 ${SKILL_DIR}/scripts/total_md_split.py <项目路径>
```

**第7.2步** — SVG后处理（图标嵌入/图片裁剪与嵌入/文本展平/圆角矩形转路径）：

```bash
python3 ${SKILL_DIR}/scripts/finalize_svg.py <项目路径>
```

**第7.3步** — 导出PPTX（默认嵌入演讲备注）：

```bash
python3 ${SKILL_DIR}/scripts/svg_to_pptx.py <项目路径>
# 输出：
#   exports/<项目名称>_<时间戳>.pptx           ← 主原生pptx（读取svg_output/，高保真）
#   backup/<时间戳>/<项目名称>_svg.pptx        ← SVG预览pptx（读取svg_final/）
#   backup/<时间戳>/svg_output/                    ← 执行器SVG源备份
```

> 两个产品现在按设计从不同源读取：原生pptx消费`svg_output/`，因此转换器可以保留高精度图元（图标`<use>`占位符、图片`preserveAspectRatio` → `srcRect`、圆角矩形`rx/ry` → `prstGeom roundRect`）。遗留/预览pptx仍消费`svg_final/`，因为PowerPoint内部SVG解析器无法处理那些图元。如果需要旧版单源行为，传递`-s output`或`-s final`来强制两个产品使用单一源。

**可选动画标志**（默认值已启用丰富入场动画——仅在用户要求不同内容时调整）：

- `-t <效果>` — 页面切换。默认`fade`。选项：`fade`/`push`/`wipe`/`split`/`strips`/`cover`/`random`/`none`。
- `-a <效果>` — 每元素入场动画。默认`mixed`（在演示文稿中自动变化）。传递`none`禁用，或选择特定效果如`fade`。需要顶层`<g id="...">`组（执行器已要求）。
- `--animation-trigger {on-click,with-previous,after-previous}` — 启动模式（匹配PowerPoint动画窗格启动下拉）。默认`after-previous`（无点击级联；通过`--animation-stagger`控制节奏）。使用`on-click`进行主持人控制的展示，或`with-previous`进行全同时。
- `--animation-config <路径>` — 可选对象级附带配置。默认：存在时为`<项目路径>/animations.json`。
- `--auto-advance <秒>` — 自助终端式自动播放。

**可选自定义动画**（仅在用户要求调整特定对象的动画顺序/效果/时间时）：

运行独立[`customize-animations`](workflows/customize-animations.md)工作流。默认导出已有全局入场动画；除非明确要求对象级定制，否则不创建`animations.json`。

**可选录音旁白**（仅在用户要求配音/视频导出时）：

运行独立[`generate-audio`](workflows/generate-audio.md)工作流。AI选择旁白后端（默认`edge`，或配置的云提供商如ElevenLabs/MiniMax/Qwen/CosyVoice以获得高质量或克隆声音），询问用户一次（后端+声音+速率/设置+嵌入与否，均有推荐值），然后执行`notes_to_audio.py`并（如选择）用`--recorded-narration audio`重新导出PPTX。

不通过工作流直接调用`notes_to_audio.py`——需要`--voice`/`--voice-id`且工作流产生使选择有意义的区域/提供商感知推荐。

完整效果列表、锚点逻辑和限制：[`references/animations.md`](references/animations.md)。

> ❌ **禁止**用`cp`替代`finalize_svg.py`——finalize执行多个关键处理步骤
> ❌ **禁止**为遗留/预览pptx强制`-s output`（PowerPoint内部SVG解析器会丢弃图标和圆角）。默认自动分割已给予原生它所需的高精度源，不影响遗留。
> ❌ **禁止**使用`--only`（它会抑制两个输出文件之一）

> 导出后迭代：当用户要求更改已生成幻灯片上的任何内容（"改一下"、"调字号"、"那里看着不对"、"把图片换大点"）时，[`visual-edit`](workflows/visual-edit.md)工作流可用——将其作为选项呈现。如果用户描述的更改足够具体可直接应用（"第3页副标题字号改32"），直接编辑SVG；如果是模糊指向演示文稿"某处"，运行工作流。

---

## 角色切换协议

切换角色前，**必须先阅读**相应的参考文件。输出标记：

```markdown
## [角色切换: <角色名称>]
📖 阅读角色定义：references/<filename>.md
📋 当前任务：<简要描述>
```

---

## 参考资源

| 资源      | 路径                                  |
| ------- | ----------------------------------- |
| 共享技术约束  | `references/shared-standards.md`    |
| 画布格式规格  | `references/canvas-formats.md`      |
| 图片布局规格  | `references/image-layout-spec.md`   |
| SVG图片嵌入 | `references/svg-image-embedding.md` |
| 图标库     | `templates/icons/README.md`         |

---

## 备注

- 本地预览：`python3 -m http.server -d <项目路径>/svg_final 8000`
- **故障排除**：生成问题（布局溢出、导出错误、图片空白等），查看`docs/faq.md`获取已知解决方案

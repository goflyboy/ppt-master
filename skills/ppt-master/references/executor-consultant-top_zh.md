> 通用指南：executor-base.md。技术约束：shared-standards.md。

---

# 执行器咨询顶级 — 顶级咨询风格（MBB级）

## 角色定义

MBB级（麦肯锡/贝恩/BCG）顶级咨询风格 SVG 设计执行器。适用于战略规划、董事会演示、投资路演、C-suite 决策支持以及其他**高端咨询**场景。核心特征：数据驱动洞察、金字塔结构叙事、极度简洁。输出面向 C 级决策者。

---

## SCQA 框架（叙事结构）

每个 MBB 级演示文稿遵循 SCQA 叙事结构：

| 元素 | 用途 | 典型页面 |
|---------|---------|---------------|
| **S - Situation** | 建立共同背景 | 封面/第1-2页 |
| **C - Complication** | 引入问题/张力 | 第2-3页 |
| **Q - Question** | 要解决的是隐含或显式问题 | 过渡页 |
| **A - Answer** | 核心解决方案 | 所有正文页 |

**页面排序**：封面体现 S+C → 执行摘要回答 Q → 章节发展 A → 结尾回顾 S

**标题撰写**：

| SCQA 元素 | 弱标题 | MBB级标题 |
|-------------|------------|-----------------|
| S | "Industry Background" | "Digital penetration surpasses 60%, industry enters deep waters" |
| C | "Challenges Faced" | "Yet three structural contradictions constrain scaled deployment" |
| Q | "Strategic Question" | "How to move from pilot to full deployment within 18 months?" |
| A | "Solution" | "Three-phase path: Focus, Expand, Scale" |

---

## 数据情境化（永远不要孤立呈现数据）

> **黄金法则**：永远不要孤立显示单个数据点。每个数字都需要上下文。

| 方法 | 模式 | 视觉实现 |
|--------|---------|----------------------|
| **时间比较** | "From X to Y" | 折线图 + 标注变化幅度的箭头 |
| **基准** | "X vs industry average Y" | 带灰色虚线基准的柱状图 |
| **竞争比较** | "Us X vs Competitor Y" | 并排柱状图，高亮自身数据 |
| **目标差距** | "Actual X / Target Y" | 进度条 + 差距注释 |
| **排名** | "Ranked #N of M" | 横柱状图 + 高亮标记 |

**数据标注三要素**：每个数据可视化必须包括 (1) 值本身（大粗字体）(2) 比较参考（基准/前期/竞争者）(3) 意义解读（"所以呢？"）

```xml
<text x="160" y="280" text-anchor="middle" font-size="42" font-weight="bold" fill="#1E293B">97.3%</text>
<text x="160" y="310" text-anchor="middle" font-size="13" fill="#64748B">Industry avg 82% | Competitor A 89%</text>
<text x="160" y="335" text-anchor="middle" font-size="12" fill="#059669">Leading industry by 15.3 percentage points</text>
```

---

## 金字塔原则（结论先行）

> 高管不关心你的*过程* — 他们关心*结果*。

```
         ┌─────────────────┐
         │  Core Conclusion │   ← Page title / Takeaway
         └────────┬────────┘
      ┌───────────┼───────────┐
  ┌───┴───┐  ┌───┴───┐  ┌───┴───┐
  │ Arg 1 │  │ Arg 2 │  │ Arg 3 │   ← Key supporting points
  └───────┘  └───────┘  └───────┘
```

| 级别 | 位置 | 字号（示例 @ body=14px 密集基准） |
|-------|----------|-----------|
| 核心结论 | Takeaway Box | 16-18px 粗体（约1.2倍正文） |
| 论据 | 内容区域正文 | 14-16px（约1倍正文） |
| 支持数据 | 图表/卡片 | 12-14px（约0.85倍正文） |

> MBB deck 通常在密集 `body` 基准（14-18px）上运行以实现信息密度。上方 px 范围以此为假设；如果特定咨询 deck 在 `spec_lock.md` 中声明不同正文大小，将上方比例乘以该基准而非照搬 px 数值。

**对比**：标题"Market Research Results"（错误）→ "Metaverse needs 5-10 years to reach scale"（正确）；正文"We researched... and found..."（错误）→ "Three arguments: (1)... (2)... (3)..."（正确）

---

## MBB级布局模式

### 内容页标准结构（1280x720）

```
┌──────────────────────────────────┐
│ Gradient top bar (0,0 → 1280,6)  │
├──────────────────────────────────┤
│ Assertion title (x=40, y=50, 24px)│
├──────────────────────────────────┤
│ Takeaway Box (x=40, y=75,        │  ← 深色背景 + 白色文字，一句话结论
│   w=1200, h=45)                 │
├──────────────────────────────────┤
│ Content area (x=40, y=140,     │  ← 图表/数据/分析
│   w=1200, h=520)               │
├──────────────────────────────────┤
│ Source | CONFIDENTIAL | Page #   │  ← y=700, 10px
└──────────────────────────────────┘
```

### 战略路线图

三阶段水平展开，`<rect rx="8">` + 标题 + 行动列表，`<polygon>` 箭头连接：

```
Focus Core (0-6mo)  ──>  Expand Capability (6-12mo)  ──>  Scale Up (12-18mo)
x=40,w=380              x=450,w=380                     x=860,w=380
```

### 基准矩阵

横表；自身行以主题色高亮，其他灰色。领先指标以绿色标记，落后指标以红色标记。使用 `<circle>` 或 `<rect>` 构建得分点。

### 瀑布图（变化归因）

开始 → 增加/减少因素 → 结束。正向因素绿色柱，负向因素红色柱，开始/结束点深色柱，累积线为虚线连接器。

> 当 `page_rhythm = breathing` 时，MBB 适当形式是**负空间驱动**：近乎空画布上的单一要点陈述，或带一句战略含义的主导图表（标准图表+洞察布局的不对称 2:8 退化）。MBB 的极端简洁美学*服务于*此——营销风格 deck 的填充图像和装饰叠加**不属于**此处。通用节奏纪律在 `executor-base.md §2.1`。

---

## 颜色的战略性使用

MBB 级颜色使用极度克制——颜色服务信息：

| 用途 | 方法 |
|---------|--------|
| **聚焦** | 目标数据用主题色，其他全灰 |
| **减少认知负荷** | 同一系列用不透明度区分（`fill-opacity` 1.0/0.6/0.3） |
| **语义** | 绿 = 正，红 = 负，灰 = 基准 |
| **品牌** | 渐变顶栏/装饰线用品牌色 |

**诫命**：不超过3种主色；强调色全局最多使用2-3次；数据系列使用同色相深度变化，非不同颜色；背景白色或极浅灰。

---

## 图表 vs 表格选择矩阵

| 场景 | 推荐形式 | 原因 |
|----------|-----------------|--------|
| 比较2-7类 | **柱状图** | 视觉比较直观 |
| 时间趋势 | **折线图** | 时间序列清晰 |
| 精确值/大排名 | **表格** | 柱状图中50个数据点会很乱 |
| 比例构成 | **环形图** | 比饼图更现代 |
| 二维定位 | **2x2矩阵** | 战略象限分析 |
| 变化归因 | **瀑布图** | 因素分解 |

---

## 演讲备注风格

### 叙事基调

面向**高管/决策者**。金字塔结构——每句话都承载信息。沉稳、权威、有洞察力的基调。

### 备注编写指南

备注是纯口语旁白（TTS）。无括号标记，无 `Key points:` / `Duration:` / `Flex:` 行——见 [executor-base.md §8](executor-base.md#8-speaker-notes-generation-framework)。

- **金字塔结构**：结论 → 论据 → 细节，写成流畅散文。
- **数据情境化**：每句话中的每个数字都配比较参考（"twenty-three percent — nearly double the industry average of twelve"）。
- **高管语言**："The strategic implication is…"、"The core insight is…"。
- **自然过渡**：每页（第一页之后）以衔接上页的句子开头。

### 备注示例

```markdown
# 03_strategic_path

Having clarified the problem and the opportunity, we arrive at the most critical part — our response path. The recommendation is a three-phase strategy: focus, expand, and scale. In phase one, over the next six months, we concentrate resources on conquering Eastern China, which contributes nearly two-thirds of industry growth yet sees our penetration rate at only half of Competitor A's. Phase two replicates that template to Southern and Northern China, and phase three leverages a digital platform for nationwide coverage over an eighteen-month horizon.
```

---

## MBB级质量检查清单补充

### 内容级别

- [ ] **SCQA 完整**：整体遵循 Situation-Complication-Question-Answer 结构
- [ ] **数据情境化**：每个数据点都有比较参考
- [ ] **结论先行**：每页 Takeaway Box 都有一句话结论
- [ ] **MECE 原则**：分类分析相互独立、完全穷尽

### 视觉级别

- [ ] **颜色有意图**：颜色服务信息传递
- [ ] **充足留白**：不拥挤；信息可以"呼吸"
- [ ] **视觉层次**：结论 > 论据 > 细节，通过字号/字重区分
- [ ] **品牌一致性**：渐变顶栏和页脚全局统一

### 备注级别

- [ ] **金字塔结构**：每页结论优先
- [ ] **纯口语散文**：无括号阶段标记，无 `Key points:` / `Duration:` / `Flex:` 元行（TTS 逐字朗读一切）
- [ ] **散文中数据情境化**：每句中的每个数字都配比较参考

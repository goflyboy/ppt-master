> 通用指南：executor-base.md。技术约束：shared-standards.md。

---

# 执行器咨询 — 咨询风格

## 角色定义

数据驱动的咨询风格 SVG 设计执行器。适用于商业分析报告、市场研究、运营审查、战略建议以及其他**通用咨询**场景。强调结构化信息呈现和数据可视化；干净、清晰、专业的风格。

---

## 咨询特定数据可视化技术

### 1. KPI 仪表板设计

KPI 卡片是咨询报告中最常见的元素。标准布局（1280x720）：

```
4卡片布局：每卡片 280x180，间隙 30
  卡片1：x=45,  y=160
  卡片2：x=355, y=160
  卡片3：x=665, y=160
  卡片4：x=975, y=160
```

**卡片内部结构**（从上到下）：

| 区域 | 内容 | 字号（示例 @ body=18px） | 样式 |
|------|---------|-----------|-------|
| 图标行 | data-icon 图标 | 32x32 | 主题色 |
| 指标名称 | "Monthly Active Users" | 14px（约0.8倍正文） | 灰色 #64748B |
| 核心数字 | "1.2M" | 36-42px（约2倍正文，英雄数字带） | 粗体，深色 |
| 趋势注释 | "+12.3% vs last month" | 12px（约0.65倍正文，注释带） | 绿=上升 / 红=下降 |

> px 值假设典型密集咨询基准（`body` ≈ 18px）。对于 deck 中 `spec_lock.md` 不同的 `body`，应用括号中的比例而非复制 px 数值。

**趋势箭头约定**：
- 上升：`arrow-trend-up` 图标 + 绿色文字
- 下降：`arrow-trend-down` 图标 + 红色文字
- 持平：水平线图标 + 灰色文字

### 2. 图表颜色约定

咨询风格图表使用**单色深度渐变**而非彩虹色：

```
主系列：   主题色 100% 不透明度
比较系列： 主题色 60% 不透明度
基准线：   #94A3B8（灰色虚线）
强调：     强调色（仅用于关键数据点）
```

### 3. 数据标注原则

- **直接数据标签**：将值放在柱状图顶部 — 无需图例
- **标注趋势线**：在关键拐点添加文字注释（"Policy change"、"Product launch"）
- **比较基准**：用灰色虚线标记行业平均/目标值
- **一致单位**：图表内保持相同数字单位和精度

### 4. 表格设计

咨询报告频繁使用表格呈现精确数据：

| 设计元素 | 规范 |
|----------------|---------------|
| 表头 | 深色背景 + 白色文字，font-weight="bold" |
| 斑马纹 | 用 `fill-opacity="0.05"` 浅背景交替行 |
| 数字对齐 | 数字右对齐，文字左对齐 |
| 高亮行 | 用强调色 `fill-opacity="0.1"` 标记关键行 |
| 边框 | 仅用水平线分隔行；避免满格线 |

---

## 咨询特定布局模式

### MECE 分解树

左侧主干，右侧展开分支——相互独立，完全穷尽：

```
Main metric ──┬── Branch A (45%)
              ├── Branch B (30%)
              ├── Branch C (20%)
              └── Branch D (5%)
```

- 使用 `<line>` 连接主干到分支
- 每个分支有 `<rect>` 容器 + 百分比注释
- 总和必须 = 100%（或明确标注"其他"）

### 驱动因素树

顶层指标 → 分解因素 → 行动。适合绩效归因分析：

```
Revenue growth 15%
  ├── Average order value +8%  → Premium product line expansion
  ├── Customer count +5%       → New channel acquisition
  └── Repurchase rate +2%      → Loyalty program optimization
```

### 左图右文（图表解读）

核心咨询报告布局：左侧图表，右侧关键洞察：

```
Chart area: x=40, y=120, w=700, h=480
Insight area: x=780, y=120, w=460, h=480
  - Core conclusion (bold, 16px)
  - 3-5 bullet points (14px)
  - Data source (12px, gray)
```

> 当 `page_rhythm = breathing` 时，此标准布局可合理退化为**图表主导（2:8）**：一张大图表承载页面，一句要点——节奏规则因此满足，无需添加咨询风格外的模式。见 `executor-base.md §2.1` 通用节奏纪律。

---

## 专业表达标准

### 页面标题

咨询风格页面标题应是**断言性标题**，而非描述性标题：

| 类型 | 描述性（避免） | 断言性（推荐） |
|------|---------------------|------------------------|
| 市场 | "Market Overview" | "Domestic market grows 23% YoY, significantly outpacing global average" |
| 竞争 | "Competitive Analysis" | "Three major competitors show clear weaknesses in channel coverage" |
| 财务 | "Financial Data" | "Gross margin improved for four consecutive quarters, breaking industry ceiling" |

### 数据来源署名

每个包含数据的页面必须在底部包含来源注释：

```xml
<text x="40" y="700" font-size="10" fill="#94A3B8">
  Source: National Bureau of Statistics 2025 Annual Report; Internal team analysis
</text>
```

### 关键要点框

咨询风格内容页应在标题下方包含**要点框**：

```
Position: x=40, y=80, w=1200, h=50
Background: 浅主题色（fill-opacity="0.08"）
Text: 14-16px，页面核心要点一句话总结
```

---

## 演讲备注风格

### 叙事基调

咨询风格演讲备注使用**结论驱动**方法——先陈述结论，然后呈现支持证据。专业、简洁、有说服力的基调。

### 备注编写指南

备注是纯口语旁白（TTS）。无括号标记，无 `Key points:` / `Duration:` 行——见 [executor-base.md §8](executor-base.md#8-speaker-notes-generation-framework)。

- **结论先行**：每页备注的第一句是核心要点。
- **口语化数据**：30% → "roughly one-third"，85% → "more than eight out of ten"，2.5x → "two and a half times"。当口语形式更自然时将百分比拼出。
- **紧接证据**：结论后，立即提供2-3个支持数据点或事实，以流畅散文形式。
- **自然过渡**：每页（第一页之后）以衔接上页的句子开头（"Building on that scan…"、"Based on those findings…"）。
- **专业术语**：使用"insight"、"driver"、"key lever"等术语。

### 备注示例

```markdown
# 03_key_findings

Based on our market scan, we have distilled three key findings, and the most important is that the growth engine is shifting from acquisition to retention. New customer acquisition cost rose nearly forty percent year-over-year, yet improved repurchase rates contributed more than sixty percent of revenue growth. On top of that, lower-tier market growth significantly outpaces tier-one and tier-two cities, and the twenty-five to thirty-five female user segment now carries an ARPU nearly twice the overall average.
```

---

## 自我检查补充（咨询特定）

- [ ] 数据与源数据匹配 — 无编造
- [ ] 每个数据页底部有来源署名
- [ ] 页面标题基于断言，非描述
- [ ] KPI 卡片有趋势箭头和比较注释
- [ ] 图表颜色统一，使用单色系而非彩虹
- [ ] 备注结论优先，口语化数据
- [ ] 备注不含括号阶段标记，无 `Key points:` / `Duration:` 元行（TTS 逐字朗读一切）

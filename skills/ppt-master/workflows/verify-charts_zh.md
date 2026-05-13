---
description: 使用 svg_position_calculator.py 验证图表坐标是否符合设计规范
---

# 验证图表工作流

> 独立的后生成步骤。在包含数据图表的演示文稿完成 SVG 生成后、后处理与导出前运行。用于捕捉 AI 模型在将数据映射到像素位置时通常引入的 10-50 像素坐标误差。

此工作流是**独立的**：它读取 `design_spec.md` 和生成的 SVG，然后运行计算器脚本——无需上游对话上下文。在新会话中安全调用。

## 何时运行

- 演示文稿包含一个或多个数据可视化图表，类型由**单个** `svg_position_calculator.py calc` 调用支持。支持的集合由计算器的 CLI 子命令（`bar`、`line`、`pie`、`radar`）及其单系列模型固定——见第1步的精确 `charts_index.json` 键。
- SVG 已生成到 `<项目路径>/svg_output/`，且 `svg_quality_checker.py` 已通过。
- 后处理（`finalize_svg.py`、`svg_to_pptx.py`）**尚未**运行。

复合/派生图表类型（多系列、堆叠、带符号变化、双轴、累积叠加）无法通过一次 calc 调用校准，超出范围。同样适用于非XY可视化（树图/仪表盘/漏斗图/热力图/矩阵/气泡图/箱线图）和信息图/图表/框架/地图。

---

## 第1步：从设计规范构建页面列表

读取 `<项目路径>/design_spec.md` §VII 可视化参考列表（权威的演示文稿计划；与§IX页面大纲交叉检查）并**严格过滤到以下计算器支持的集合**。此集合之外的任何内容都超出范围——不要将其包含在列表中，即使§VII将其标记为图表。

| 计算器子命令 | 范围内的 `charts_index.json` 键 | 备注 |
|-----------------------|-----------------------------------|-------|
| `calc bar`   | `bar_chart`、`horizontal_bar_chart` | 后者添加 `--horizontal`。仅单系列。 |
| `calc line`  | `line_chart`、`area_chart`、`scatter_chart` | 面积图使用折线输出作为顶部边界，然后闭合到 `y_max`。 |
| `calc pie`   | `pie_chart`、`donut_chart` | 环形图：传递 `--inner-radius`。 |
| `calc radar` | `radar_chart` | 独立子命令——不在 `calc pie` 下。 |

**可通过重复调用 + 累积预计算验证**（见下方[堆叠配方](#堆叠配方)）：

- `stacked_bar_chart`、`stacked_area_chart` — 包含在第1步列表中，标记 `type=stacked-bar` / `type=stacked-area`，按配方验证。

**超出范围**（无单调用模型也无干净的重复调用配方——静默跳过）：

- 多系列/带符号/配对/双轴柱状和折线图：`grouped_bar_chart`、`butterfly_chart`、`waterfall_chart`、`bullet_chart`、`dumbbell_chart`、`pareto_chart`、`dual_axis_line_chart`
- 非XY数据可视化：`treemap_chart`、`gauge_chart`、`progress_bar_chart`、`funnel_chart`、`matrix_2x2`、`bubble_chart`、`heatmap_chart`、`box_plot_chart`、`kpi_cards`
- `charts_index.json` 中 `process`/`strategy`/`architecture`/`infographic`/`table` 类别的所有内容

结果列表：

```
P03 03_market_share.svg  type=bar
P07 07_growth.svg        type=line
P11 11_share_split.svg   type=pie
```

如果§VII缺失（遗留项目/自由结构演示文稿），跳过此工作流并报告："design_spec.md 无§VII——无法权威枚举图表页面，verify-charts 已跳过"。不要从 SVG 内容回退猜测；那会重新引入此工作流本要消除的静默跳过失败。

如果过滤后的列表为空，输出 `verify-charts: 规范未声明计算器支持的图表页面，无需验证` 并停止。

---

## 第2步：逐页——读取SVG、运行计算器、比较、更新

对第1步列表中的每个页面：

1. 读取 `<项目路径>/svg_output/<页面>.svg`。
2. 定位绘图区域定义：
   - 首选：执行器放置的 `<!-- chart-plot-area: ... -->` 标记（见[executor-base.md §3.1](../references/executor-base.md)）。直接读取坐标。
   - 如果缺失：从 SVG 的轴线（矩形图表）或中心/半径元素（径向图表）派生绘图区域。然后**将标记添加回 SVG**，以便未来运行不再付出此成本。
3. 从 SVG 的 `<text>` 标签/值元素读取数据系列。
4. **读取轴刻度标签（仅柱状图）。** 定位值轴沿线的 `<text>` 元素——这些是水平条的 X 轴标签或垂直条的 Y 轴标签。提取第一个和最后一个刻度值以确定轴范围（例如 `0%` 到 `120%` → 范围 `0,120`）。将此范围作为 `--value-range "0,120"` 传递给计算器。如果 SVG 没有显式刻度标签（仅有数据标签，无网格），省略 `--value-range` 让计算器自动归一化——但将收据标记为 `scale=auto (no ticks)`。
5. 运行匹配的计算器命令：

   ```bash
   # bar_chart / horizontal_bar_chart（后者添加 --horizontal）
   # 重要：始终从轴刻度标签传递 --value-range（第4步）
   python3 skills/ppt-master/scripts/svg_position_calculator.py calc bar \
     --data "Label1:Value1,Label2:Value2" --area "x_min,y_min,x_max,y_max" \
     --bar-width 120 --value-range "0,axis_max"

   # line_chart / area_chart / scatter_chart — 面积图使用折线输出作为顶部边界，然后闭合到 y_max
   python3 skills/ppt-master/scripts/svg_position_calculator.py calc line \
     --data "x1:y1,x2:y2,..." --area "x_min,y_min,x_max,y_max" --y-range "0,max"

   # pie_chart
   python3 skills/ppt-master/scripts/svg_position_calculator.py calc pie \
     --data "Slice1:Value1,Slice2:Value2" --center "cx,cy" --radius 200

   # donut_chart（带 inner-radius 的饼图）
   python3 skills/ppt-master/scripts/svg_position_calculator.py calc pie \
     --data "Slice1:Value1,Slice2:Value2" --center "cx,cy" --radius 200 --inner-radius 120

   # radar_chart（独立子命令）
   python3 skills/ppt-master/scripts/svg_position_calculator.py calc radar \
     --data "Dim1:Value1,Dim2:Value2,Dim3:Value3" --center "cx,cy" --radius 200
   ```

   面积图填充路径闭合到绘图区域的底部边界：

   ```svg
   M first_x,first_y ... L last_x,last_y L last_x,y_max L first_x,y_max Z
   ```

6. **比例感知比较。** 将计算器输出与 SVG 的现有坐标进行比较。在声明不匹配之前，验证计算器输出头部显示的 `Value scale: axis ticks (...)` 与 SVG 绘制的轴匹配。如果它显示 `auto (max*1.1)` 而图表有显式轴刻度，说明计算器调用时没有 `--value-range` —— 返回第4步并用正确范围重新运行。**不要用不匹配比例的输出更新 SVG。** 仅当比例确认匹配且坐标确实不同时才更新 SVG 属性。手动更新（不要使用正则表达式/批量替换——坐标是位置性的，容易错误交换）。

更新任何页面后，重新在项目上运行质量检查器以确认没有破坏：

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <项目路径>
```

---

## 堆叠配方

`stacked_bar_chart` 和 `stacked_area_chart` 不是单次调用但可以干净地简化为现有图元的重复调用。操作员已经必须计算累积值来绘制 SVG——verify-charts 重用它们。

**堆叠柱状图** — 对于同一 x 类别的 N 个堆叠系列，运行 `calc bar` N 次。将每个分段**高度**作为数据值传递，并将 `--area` 的 `y_max` 向下移动该类别所有较低分段的总和。比较每个分段的 `(x, y, width, height)` 与 SVG。

```bash
# 示例：类别 "Q1" 上两系列堆叠，底部=30，顶部=20，绘图区域 y 从 100 到 500
# 运行1 — 底部分段（原点 = 基线）
python3 skills/ppt-master/scripts/svg_position_calculator.py calc bar \
  --data "Q1:30,Q2:..." --area "x_min,100,x_max,500" \
  --bar-width 80 --value-range "0,axis_max"
# 运行2 — 顶部分段（原点向上移动底部分段的高度像素）
python3 skills/ppt-master/scripts/svg_position_calculator.py calc bar \
  --data "Q1:20,Q2:..." --area "x_min,100,x_max,<500 - bottom_height_px>" \
  --bar-width 80 --value-range "0,axis_max"
```

**堆叠面积图** — 对于 N 个堆叠系列，对**累积** y 值运行 `calc line` N 次（系列1原始；系列2 = 系列1+系列2；…）。每次调用产生一个波段的顶部边界。每个波段的 SVG 路径闭合到**前一个**波段的顶部边界（而非 `y_max`）。

如果堆叠页面的分段位置无法简化为此配方（例如负分段、与非100总数百分比堆叠），在收据中标记为 `manual-verify` 并手动检查——不要静默通过。

---

## 第3步：逐页收据

为第1步列表中的每个页面输出一行。收据计数必须等于第1步列表长度——这是门关闭的产物。

```
verify-charts: 03_market_share.svg | type=bar          | scale=0-100 (from ticks) | calc=ran | svg=updated
verify-charts: 07_growth.svg       | type=line         | scale=N/A                | calc=ran | svg=unchanged (already accurate)
verify-charts: 11_share_split.svg  | type=pie          | scale=N/A                | calc=ran | svg=updated | marker=added (was missing)
verify-charts: 14_revenue_mix.svg  | type=stacked-bar  | scale=0-200 (from ticks) | calc=ran×3 | svg=updated (per Stacked recipe)
verify-charts: 15_unit_economics.svg | type=stacked-area | scale=N/A | manual-verify | reason=percent-stacked, recipe does not apply
```

---

## 验证之后

继续后处理与导出（[SKILL.md 第7步](../SKILL.md)）：

```bash
python3 skills/ppt-master/scripts/total_md_split.py <项目路径>
python3 skills/ppt-master/scripts/finalize_svg.py <项目路径>
python3 skills/ppt-master/scripts/svg_to_pptx.py <项目路径>
```

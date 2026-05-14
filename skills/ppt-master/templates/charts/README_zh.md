# SVG 可视化模板库

本目录包含 PPT Master 使用的标准化 SVG 可视化模板——图表、信息图、流程图、关系图和战略框架。为向后兼容保留目录名 `charts/`；库范围比图表更广。

## 单一事实来源

[`charts_index.json`](./charts_index.json) 是库的单一事实来源：总数、分类、每个模板的用途/用例/尺寸提示，以及快速查找关键词。人类读者和 AI 角色都应直接使用它。

浏览库时，打开 `charts_index.json`——其 `categories` 块将每个模板分组，`quickLookup` 将常见意图（排名、比较、趋势、构成等）映射到推荐模板。

## 风格规则

所有模板必须遵循的配色方案、排版和 SVG 创作规范见 [`CHART_STYLE_GUIDE.md`](./CHART_STYLE_GUIDE.md)。

## 使用方法

生成图表页前，打开对应 `<key>.svg` 文件读取其结构和布局。文件按 `charts_index.json` 中的 `key` 字段命名（例如 `bar_chart.svg`、`bcg_matrix.svg`）。

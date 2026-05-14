# 模板资源

## 设计规范与大纲参考

`design_spec_reference.md` 是定义以下内容的综合参考模板：
1. **视觉规范**：画布尺寸、配色方案、排版、布局原则
2. **内容大纲**：逐页页面结构规划
3. **技术约束**：SVG 生成和 PPT 兼容性的硬性要求

[查看设计规范参考](./design_spec_reference.md)

## 页面布局模板

`layouts/` 目录包含按设计风格组织的预建页面布局模板：

- **通用（General）**：通用现代风格，简洁灵活
- **咨询（Consultant）**：咨询风格，专业结构化
- **咨询顶级（Consultant Top）**：顶级咨询风格（MBB级）
- **学术答辩（Academic Defense）**：学术答辩风格，研究导向

- **人工浏览**：[layouts/README.md](./layouts/README.md)
- **快速查找（仅用于发现）**：[layouts/layouts_index.json](./layouts/layouts_index.json) — 用于回答"存在哪些模板？"第3步仅在用户提供明确目录路径时触发，不基于此索引中的名称。

## 可视化模板

`charts/` 目录包含 57 个标准化可视化模板。为向后兼容，目录名保留 `charts/`，但其范围包括图表、信息图、流程图、关系图、战略框架和系统架构图：

- KPI 卡片
- 柱状图 / 堆叠柱状图
- 折线图 / 双轴折线图
- 环形图
- 雷达图
- 漏斗图
- 矩阵（2x2）
- 时间线
- 甘特图
- 流程图
- 组织架构图
- 分层架构 / 模块组合 / 带描述的轮毂 / 阶段管道 / 客户端-服务器流

- **库索引（单一事实来源）**：[charts/charts_index.json](./charts/charts_index.json)
- **目录概览**：[charts/README.md](./charts/README.md)

## 图标库

`icons/` 目录包含 5 个图标库共 11,600+ 个矢量图标：

| 库 | 风格 | 数量 |
|---------|-------|-------|
| `chunk-filled` | 填充 / 直线几何 | 640 |
| `tabler-filled` | 填充 / 贝塞尔曲线形式 | 1000+ |
| `tabler-outline` | 描边 / 线描 | 5000+ |
| `phosphor-duotone` | 双色调 / 单色 + 0.2 不透明度背板 | 1200+ |
| `simple-icons` | 品牌标志（公司/产品标志） | 3400+ |

- **使用与风格规则**：[icons/README.md](./icons/README.md)
- **搜索图标**：`ls skills/ppt-master/templates/icons/<库>/ | grep <关键词>`

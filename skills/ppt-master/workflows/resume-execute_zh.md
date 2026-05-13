---
description: 阶段B入口——在上一会话完成阶段A（SKILL.md 第1-5步）后，在新聊天中恢复PPT执行。从磁盘读取项目状态并运行第6步+第7步，无阶段A上下文延续。
---

# 恢复执行工作流

> 独立阶段B入口。当阶段A（SKILL.md 第1-5步）在上一会话完成且用户想继续 SVG 生成+导出时运行。从磁盘加载项目状态并在干净会话中运行第6步+第7步。

此工作流是**独立的**：它拥有从新聊天开始的阶段B——无需上游对话上下文。通过在独立会话中隔离 SVG 生成，模型通过不携带阶段A的八项确认对话、图片搜索/获取结果或 Strategist 参考，获得 20-40K 上下文余量。

## 何时运行

用户打开新聊天并给出命名项目路径并表示继续的短语时识别。识别以下任一：

| 模式 | 示例 |
|---|---|
| "继续生成 projects/<项目名称>" | "继续生成 projects/ppt169_joe_hisaishi" |
| "resume execution projects/<项目名称>" | "resume execution projects/ppt169_joe_hisaishi" |
| 项目路径 + 任何"继续/恢复/继续做/接着做"语义 | "把 projects/ppt169_joe_hisaishi 继续做完" |

**前置条件**：命名项目中必须已完成阶段A。在第1步通过文件存在验证；不要在缺失状态时自动触发阶段A。

---

## 第1步：健全性检查

在做任何其他事情之前验证项目的阶段A产物：

| 文件/目录 | 何时必需 | 原因 |
|---|---|---|
| `<项目路径>/spec_lock.md` | 始终 | Strategist 的执行契约；执行器每页读取 |
| `<项目路径>/design_spec.md` | 始终 | 第IX页大纲；执行器交叉引用 |
| `<项目路径>/images/` | `spec_lock images` 引用任何图片时 | 图片必须存在才能嵌入 |
| `<项目路径>/templates/` | `spec_lock page_layouts` / `page_charts` 引用任何时 | 布局/图表 SVG 需批量读取 |

如果任何必需产物缺失 → 报告哪些缺失并停止。不要自动回退到阶段A；用户必须在原始会话完成阶段A或明确重新开始。

---

## 第2步：加载 SKILL.md，从第6步继续

```
Read skills/ppt-master/SKILL.md
```

然后跳转到 `### Step 6: Executor Phase` 并运行记录流程：

- 读取参考（executor-base + shared-standards + 所选风格文件 + image-layout-spec + svg-image-embedding）
- 设计参数确认
- 预生成批量读取（每个 `spec_lock` 引用的布局/图表 SVG）
- 逐页 `spec_lock` 重读 + 顺序页面生成
- 质量检查门
- 演讲备注生成
- 第7步：后处理与导出（`total_md_split` → `finalize_svg` → `svg_to_pptx`）

新会话付出重新读取参考（~14K tokens）的成本，但通过丢弃阶段A的累积上下文获得更多余量。在窗口压力和每页推理预算方面净收益。

**源材料**：阶段B是全新会话；`<项目路径>/sources/<文件>.md` 不在上下文中。执行器在制作逐页内容时**应该**读取相关 `sources/` 文件——它们包含将骨架大纲转化为实质性幻灯片的具体事实、引用、名称和细节。`design_spec.md §IX` 仅承载逐页意图；源材料承载质感。阶段A → 阶段B 的拆分设计用于精确释放上下文预算来做这种高质量充实。

> 注意：此工作流不重复第6步/第7步内容。SKILL.md 是权威程序；resume-execute 仅添加恢复入口（何时运行 + 第1步健全性检查）和上面的源材料指导。

---

## 第3步：交接

当第7步完成并产生 `exports/<项目名称>_<时间戳>.pptx` 时，工作流结束。向用户报告导出路径。

如果 deck 包含数据图表，[`verify-charts`](verify-charts.md) 工作流在第6步和第7步之间运行——resume 模式与连续模式处理方式相同。

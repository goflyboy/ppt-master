# AGENTS.md

本文件是通用 AI 代理的项目入口点。

在进行任何 PPT 生成任务之前，**你必须先阅读 [`skills/ppt-master/SKILL.md`](skills/ppt-master/SKILL.md)**——这是项目创建、角色切换、串行执行、质量门、后处理和导出的权威工作流程。

## 项目概述

PPT Master 是一个 AI 驱动的演示文稿生成系统。多角色协作（策略师 → 图片生成器 → 执行器）将源文档（PDF/DOCX/URL/Markdown）转换为原生可编辑的 PPTX，使用真实的 PowerPoint 形状（DrawingML）。

**核心流程**：`源文档 → 创建项目 → [模板] → 策略师八项确认 → [图片生成器] → 执行器 → 质量检查 → 后处理 → 导出 PPTX`

> 仅主题请求（无源材料）：在 SKILL.md 第1步之前运行独立 [`topic-research`](skills/ppt-master/workflows/topic-research.md) 工作流来收集网络资料。
>
> 阶段B恢复（分拆模式执行）：当用户打开新聊天并说"继续生成 projects/<x>"或类似内容时，运行独立 [`resume-execute`](skills/ppt-master/workflows/resume-execute.md) 工作流进入阶段B（SVG生成+导出），无需重新运行阶段A。
>
> 包含数据图表的演示文稿：在执行器和后处理步骤之间运行独立 [`verify-charts`](skills/ppt-master/workflows/verify-charts.md) 工作流来校准图表坐标。
>
> 录音旁白/视频导出：在后处理之后运行独立 [`generate-audio`](skills/ppt-master/workflows/generate-audio.md) 工作流。
>
> 对象级动画调整：当用户要求更改动画顺序、效果、时间或特定对象的呈现行为时，运行独立 [`customize-animations`](skills/ppt-master/workflows/customize-animations.md) 工作流。默认导出已有全局动画；除非明确要求定制，否则不要创建 `animations.json`。
>
> 导出后迭代：当用户要求更改已生成幻灯片上的任何内容（"改一下"、"调字号"、"那里看着不对"、"把图片换大点"）时，[`visual-edit`](skills/ppt-master/workflows/visual-edit.md) 工作流可用——将其作为选项呈现。如果用户描述的更改足够具体可直接应用（"第3页副标题字号改32"），直接编辑SVG；如果是模糊指向演示文稿"某处"，运行工作流。

## 执行要求

- 在开始 PPT 任务前阅读 [`skills/ppt-master/SKILL.md`](skills/ppt-master/SKILL.md)。
- 独立模板创建，阅读 [`skills/ppt-master/workflows/create-template.md`](skills/ppt-master/workflows/create-template.md)。
- 角色特定规则位于 [`skills/ppt-master/references/`](skills/ppt-master/references/)。
- 技术 SVG/PPT 约束位于 [`skills/ppt-master/references/shared-standards.md`](skills/ppt-master/references/shared-standards.md)。
- 画布选择位于 [`skills/ppt-master/references/canvas-formats.md`](skills/ppt-master/references/canvas-formats.md)。
- 图标库详情位于 [`skills/ppt-master/templates/icons/README.md`](skills/ppt-master/templates/icons/README.md)。
- 编辑 `skills/ppt-master/references/` 下的提示文件或 `skills/ppt-master/scripts/` 下的 Python 文件前，查阅 [`docs/rules/`](docs/rules/) 中匹配的风格规则。

## 兼容性边界

- 本仓库是工作流/技能包，不是应用程序或服务脚手架。
- 除非用户明确要求，否则不要假设 `.worktrees/`、`tests/` 或强制性分支设置等约定。
- 与通用编码技能冲突时，优先遵循 [`skills/ppt-master/SKILL.md`](skills/ppt-master/SKILL.md) 和本仓库内的文件。

## 命令快速参考

仅为方便参考——完整工作流程见 [`skills/ppt-master/SKILL.md`](skills/ppt-master/SKILL.md)。

```bash
# 源内容转换
python3 skills/ppt-master/scripts/source_to_md/pdf_to_md.py <PDF文件>
python3 skills/ppt-master/scripts/source_to_md/doc_to_md.py <DOCX或其他文件>
python3 skills/ppt-master/scripts/source_to_md/excel_to_md.py <XLSX或XLSM文件>
python3 skills/ppt-master/scripts/source_to_md/ppt_to_md.py <PPTX文件>
python3 skills/ppt-master/scripts/source_to_md/web_to_md.py <URL>

# 项目管理
python3 skills/ppt-master/scripts/project_manager.py init <项目名称> --format ppt169
python3 skills/ppt-master/scripts/project_manager.py import-sources <项目路径> <源文件或URL...> --move
python3 skills/ppt-master/scripts/project_manager.py validate <项目路径>

# 图片工具和SVG质量检查
python3 skills/ppt-master/scripts/analyze_images.py <项目路径>/images
python3 skills/ppt-master/scripts/image_gen.py "提示词" --aspect_ratio 16:9 --image_size 1K -o <项目路径>/images
python3 skills/ppt-master/scripts/svg_quality_checker.py <项目路径>
python3 skills/ppt-master/scripts/animation_config.py scaffold <项目路径>  # 可选，仅用于自定义对象级动画
python3 skills/ppt-master/scripts/animation_config.py validate <项目路径>  # 可选，导出前验证

# 后处理流程：按顺序运行，一次一个命令
python3 skills/ppt-master/scripts/total_md_split.py <项目路径>
python3 skills/ppt-master/scripts/finalize_svg.py <项目路径>
python3 skills/ppt-master/scripts/svg_to_pptx.py <项目路径>
```

## 核心目录

- `skills/ppt-master/SKILL.md` — 主要工作流权威。
- `skills/ppt-master/references/` — 角色定义和技术规范。
- `skills/ppt-master/scripts/` — 可运行工具脚本。
- `skills/ppt-master/scripts/docs/` — 主题聚焦脚本文档。
- `skills/ppt-master/templates/` — 布局模板、图表模板、图标库。
- `examples/` — 示例项目。
- `projects/` — 用户项目工作区。

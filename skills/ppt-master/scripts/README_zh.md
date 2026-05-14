# PPT Master 工具集

本目录包含用于转换、项目设置、SVG 处理、导出、录音旁白和图片生成的面向用户脚本。

## 目录结构

- 顶层 `scripts/`：可运行入口脚本
- `scripts/source_to_md/`：源文档 → Markdown 转换器（`pdf_to_md.py`、`doc_to_md.py`、`excel_to_md.py`、`ppt_to_md.py`、`web_to_md.py`）
- `scripts/image_backends/`：`image_gen.py` 使用的内部提供商实现
- `scripts/tts_backends/`：`notes_to_audio.py` 使用的内部 TTS 提供商实现
- `scripts/template_import/`：`pptx_template_import.py` 使用的内部 PPTX 参考准备辅助
- `scripts/svg_finalize/`：`finalize_svg.py` 使用的内部后处理辅助
- `scripts/docs/`：面向主题的脚本文档
- `scripts/assets/`：脚本使用的静态资源

## 快速开始

典型端到端工作流程：

```bash
python3 scripts/source_to_md/pdf_to_md.py <file.pdf>
# 或
python3 scripts/source_to_md/ppt_to_md.py <deck.pptx>
python3 scripts/source_to_md/excel_to_md.py <workbook.xlsx>
python3 scripts/project_manager.py init <project_name> --format ppt169
python3 scripts/project_manager.py import-sources <project_path> <source_files...> --move
python3 scripts/total_md_split.py <project_path>
python3 scripts/finalize_svg.py <project_path>
python3 scripts/animation_config.py scaffold <project_path>  # 可选对象级动画覆盖
python3 scripts/svg_to_pptx.py <project_path>
```

仓库更新：

```bash
python3 scripts/update_repo.py
```

## 脚本索引

| 领域 | 主要脚本 | 文档 |
|------|-----------------|---------------|
| 转换 | `source_to_md/pdf_to_md.py`、`source_to_md/doc_to_md.py`、`source_to_md/excel_to_md.py`、`source_to_md/ppt_to_md.py`、`source_to_md/web_to_md.py` | [docs/conversion.md](./docs/conversion.md) |
| 项目管理 | `project_manager.py`、`batch_validate.py`、`generate_examples_index.py`、`error_helper.py`、`pptx_template_import.py` | [docs/project.md](./docs/project.md) |
| SVG 管道 | `finalize_svg.py`、`svg_to_pptx.py`、`total_md_split.py`、`svg_quality_checker.py`、`animation_config.py`、`notes_to_audio.py` | [docs/svg-pipeline.md](./docs/svg-pipeline.md) |
| 规范维护 | `update_spec.py` | [docs/update_spec.md](./docs/update_spec.md) |
| 图片工具 | `image_gen.py`、`analyze_images.py`、`gemini_watermark_remover.py` | [docs/image.md](./docs/image.md) |
| 仓库维护 | `update_repo.py` | README 安装/更新部分 |
| 故障排除 | 验证、预览、导出、依赖问题 | [docs/troubleshooting.md](./docs/troubleshooting.md) |

## 高频命令

转换：

```bash
python3 scripts/source_to_md/pdf_to_md.py <file.pdf>
python3 scripts/source_to_md/ppt_to_md.py <deck.pptx>
python3 scripts/source_to_md/doc_to_md.py <file.docx>
python3 scripts/source_to_md/excel_to_md.py <workbook.xlsx>
python3 scripts/source_to_md/web_to_md.py <url>
```

项目设置：

```bash
python3 scripts/project_manager.py init <project_name> --format ppt169
python3 scripts/project_manager.py import-sources <project_path> <source_files...> --move
python3 scripts/project_manager.py validate <project_path>
```

模板源导入：

```bash
python3 scripts/pptx_template_import.py <template.pptx>
python3 scripts/pptx_template_import.py <template.pptx> --manifest-only
python3 scripts/pptx_template_import.py <template.pptx> --inheritance-mode both
```

后处理和导出：

```bash
python3 scripts/total_md_split.py <project_path>
python3 scripts/finalize_svg.py <project_path>
python3 scripts/svg_to_pptx.py <project_path>
```

图片生成：

```bash
python3 scripts/image_gen.py "A modern futuristic workspace"
python3 scripts/image_gen.py --list-backends
python3 scripts/analyze_images.py <project_path>/images
```

仓库更新：

```bash
python3 scripts/update_repo.py
python3 scripts/update_repo.py --skip-pip
```

## 建议

- 每个工作流在 `scripts/` 顶层保留一个面向用户入口点
- 将提供商特定或内部辅助工具移入子目录
- 优先使用统一入口点 `project_manager.py`、`finalize_svg.py` 和 `image_gen.py`
- 导出时优先使用 `svg_final/` 而非 `svg_output/`

## 相关文档

- [转换工具](./docs/conversion.md)
- [项目工具](./docs/project.md)
- [SVG 管道工具](./docs/svg-pipeline.md)
- [图片工具](./docs/image.md)
- [故障排除](./docs/troubleshooting.md)
- [技能入口](../SKILL.md)

_最后更新：2026-04-09_

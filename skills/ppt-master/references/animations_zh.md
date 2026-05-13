# 页面切换与逐元素动画

PPT Master 导出的 PPTX 支持**页面切换**（幻灯片间）和**逐元素入场动画**（幻灯片内）。两者都由 `svg_to_pptx.py` CLI 标志控制，作为真实 OOXML 导出——它们在 PowerPoint 和 Keynote 中动画，无需嵌入视频。

## 默认值

| 层级 | 默认 | 原因 |
|---|---|---|
| 页面切换 | `fade`, 0.4s | 适合大多数 deck 的平静基线 |
| 逐元素动画 | `mixed` 效果 + `after-previous` 触发，0.4s 时长 + 0.5s 交错 | 组在幻灯片进入时自动级联——零交互，以典型内容 deck 的可测量节奏进行 |

要使用不同设置重新生成 deck，对相同 `svg_output/`（或 `svg_final/`）重新运行 `svg_to_pptx.py` — 无需重新运行 AI。要完全关闭逐元素动画，传递 `-a none`。

## 自定义对象级动画

默认动画是全局的。当 deck 需要特定对象时序时——例如标题先、图表第二、注释最后——使用可选 `animations.json` 附带配置。SVG 保持静态视觉源；附带配置仅控制 PPTX 导出行为。

当用户要求调整动画顺序、效果、时序或对象级呈现时，运行独立 [`customize-animations`](../workflows/customize-animations.md) 工作流。

```bash
# 从真实顶层 <g id> 锚点构建可编辑脚手架
python3 skills/ppt-master/scripts/animation_config.py scaffold <project>

# 导出前验证引用
python3 skills/ppt-master/scripts/animation_config.py validate <project>

# 导出时自动读取 <project>/animations.json
python3 skills/ppt-master/scripts/svg_to_pptx.py <project>
```

最小附带配置：

```json
{
  "version": 1,
  "slides": {
    "03_market": {
      "groups": {
        "title": { "effect": "fade", "order": 1 },
        "chart": { "effect": "wipe", "order": 2, "duration": 0.6 },
        "insight": { "effect": "fly", "order": 3, "delay": 0.2 },
        "footer": { "effect": "none" }
      }
    }
  }
}
```

规则：

- `slides` 键匹配 SVG 词干（`03_market.svg` → `03_market`）。
- `groups` 键匹配顶层 `<g id="...">` 锚点。
- `effect: none` 将该组从入场序列中移除。
- `order` 仅改变动画顺序；不改变幻灯片层叠。
- `delay` 是该组在 `after-previous` 模式下开始的秒数。
- `duration` 覆盖逐组入场时长。
- `--animation none` 覆盖附带配置并禁用所有逐元素动画。

## 页面切换

```bash
# 选择不同效果
python3 skills/ppt-master/scripts/svg_to_pptx.py <project> -t push --transition-duration 0.6

# 禁用
python3 skills/ppt-master/scripts/svg_to_pptx.py <project> -t none

# 每5秒自动前进（自助终端式播放）
python3 skills/ppt-master/scripts/svg_to_pptx.py <project> --auto-advance 5
```

可用效果：`fade`、`push`、`wipe`、`split`、`strips`、`cover`、`random`。

标志：

- `-t/--transition` — 效果名称，或 `none` 禁用。默认：`fade`。
- `--transition-duration` — 秒，默认 `0.4`。
- `--auto-advance` — 秒；省略为演示者控制前进。

## 逐元素动画

默认启用（`mixed` 效果 + `after-previous` 触发）。三种启动模式可用——镜像 PowerPoint 动画窗格"启动"下拉：

- **`on-click`** — 进入幻灯片 → 首次点击揭示第一个语义组；每次后续点击按 z 顺序揭示下一组。适合现场演示，演讲者控制呈现节奏。`--recorded-narration` 禁止因为视频就绪导出需要免点击播放。
- **`with-previous`** — 所有组在幻灯片进入时一起开始，播放其入场动画并行。忽略交错。
- **`after-previous`**（默认） — 第一组在幻灯片进入时触发，后续组在前一组完成后级联，通过 `--animation-stagger` 额外间隔。适合自助终端播放、录制演示或任何想要视觉流程而无点击的人。

```bash
# 默认行为（无需标志）：mixed 效果 + after-previous 级联
python3 skills/ppt-master/scripts/svg_to_pptx.py <project>

# 完全禁用逐元素动画
python3 skills/ppt-master/scripts/svg_to_pptx.py <project> -a none

# 使用单一效果（仍通过默认 after-previous 触发级联）
python3 skills/ppt-master/scripts/svg_to_pptx.py <project> --animation fade

# 切换到 on-click 用于现场演示（演示者控制节奏）
python3 skills/ppt-master/scripts/svg_to_pptx.py <project> --animation-trigger on-click

# 自定义节奏
python3 skills/ppt-master/scripts/svg_to_pptx.py <project> --animation mixed \
        --animation-stagger 0.7 --animation-duration 0.5

# 所有组在幻灯片进入时一起动画
python3 skills/ppt-master/scripts/svg_to_pptx.py <project> --animation-trigger with-previous
```

22个单一效果：`appear`、`fade`、`fly`、`cut`、`zoom`、`wipe`、`split`、`blinds`、`checkerboard`、`dissolve`、`random_bars`、`peek`、`wheel`、`box`、`circle`、`diamond`、`plus`、`strips`、`wedge`、`stretch`、`expand`、`swivel`。加两个自动变化模式：

- `mixed` — 确定的。Deck 中每个幻灯片上的第一个动画组使用 `fade`；后续组循环遍历精选可见效果池。
- `random` — 从同一池中采样。

池排除 `appear` 因为它没有可见运动。

标志：

- `-a/--animation` — 效果名称、`mixed`、`random` 或 `none`。默认：`mixed`。
- `--animation-trigger` — 启动模式（匹配 PowerPoint）：`on-click`、`with-previous` 或 `after-previous`（默认）。
- `--animation-duration` — 逐元素入场秒数，默认 `0.4`。
- `--animation-stagger` — `after-previous` 模式下元素间间隔（秒，默认 `0.5`）。其他模式忽略。
- `--animation-config` — 附带配置路径。默认：存在时为 `<项目>/animations.json`。

> 注意：`--recorded-narration` 拒绝 `on-click`；视频就绪配音 deck 使用 `after-previous` 或 `with-previous`。

## 锚点逻辑 — 顶层 `<g id="...">`

逐元素动画锚定在 SVG 中的**顶层 `<g id="...">` 内容组**（例如 `<g id="cover-title">`、`<g id="card-1">`）。一组 = 一次点击揭示。

每幻灯片目标 **3-8 个内容组**。这也是 PowerPoint 用于组选择/组移动的粒度，因此无论动画如何都改善编辑人体工程学。

**装饰组自动跳过。** 看起来像页面装饰的顶层组（背景、页眉/页脚、装饰、水印、页码）在点击序列中自动排除并与幻灯片一起出现。检测在 `id` 上进行：在 `-` 和 `_` 拆分后，如果任何 token 匹配 `background` / `bg` / `decoration` / `decorations` / `decor` / `header` / `footer` / `chrome` / `watermark` / `pagenumber` / `pagenum`，该组被视为装饰。自动跳过的示例：`<g id="background">`、`<g id="bg-texture">`、`<g id="cover-footer">`、`<g id="p03-header">`、`<g id="bottom-decor">`、`<g id="watermark">`。仍然动画的示例：`<g id="card-1">`、`<g id="cover-title">`、`<g id="step-discover">`。不要剥离 `<g>` 包装以避免动画——保留它（PowerPoint 组选择需要它）并适当命名。

**扁平 SVG 回退**（无顶层 `<g>` 包装，仅顶层 `<rect>` / `<text>` / `<path>` 在根）：

- ≤8 个可见顶层图元 → 每个成为一个锚点（上限避免密集页面上70+原子级联）。
- > 8 → 该幻灯片动画跳过。幻灯片仍然渲染，只是没有入场动画。

执行器应无论是否计划动画都包装逻辑部分到 `<g id>`。执行器参考（`skills/ppt-master/references/shared-standards.md`）要求它。

## 限制

- **仅原生形状模式。** 逐元素动画需要可编辑形状锚点。`--only legacy` 每幻灯片生成一张图片，没有元素粒度可动画；该模式不受 `-a/--animation` 影响，仅尊重 `-t/--transition`。
- **元素动画的 Office 版本漂移。** 效果使用 `<p:animEffect filter=...>` 路径（而非 `presetID` 查找表）以跨 Office 版本保持稳定。大多数效果在 PowerPoint 2016+ 中渲染相同；旧版 Office 可能将某些效果降级为纯 Appear。
- **PNG 回退（兼容模式）仅用于视觉渲染。** 切换和动画活在幻灯片 XML 中，不在 PNG 中，因此禁用兼容模式不影响任一层。

## 快速参考

| 目标 | 命令 |
|---|---|
| 禁用切换 | `-t none` |
| 改变切换效果 | `-t push`（或上方列表任一） |
| 更慢切换 | `--transition-duration 0.8` |
| 自动播放 | `--auto-advance 5` |
| 禁用元素动画 | `-a none` |
| 切换到 on-click 触发 | `--animation-trigger on-click` |
| 使用单一效果而非混合 | `--animation fade` |
| 所有组一起动画 | `--animation-trigger with-previous` |
| 更慢逐元素揭示 | `--animation-duration 0.5` |
| after-previous 中更大间隔 | `--animation-stagger 0.7` |

另见：[`scripts/docs/svg-pipeline.md`](../scripts/docs/svg-pipeline.md) 完整 `svg_to_pptx.py` 参考。

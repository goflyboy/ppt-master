# 共享技术标准

PPT Master 的通用技术约束，消除跨角色文件重复。

---

## 1. SVG 禁止特性黑名单

以下在生成的 SVG 中**禁止** — 否则 PPT 导出失败：

### 1.0 文字字符：必须是格式正确的 XML

SVG 是严格 XML。两条规则适用于所有文字和属性值：

| 字符类别 | 必需形式 | 禁止形式 |
|---|---|---|
| 排版与符号（em-dash、en-dash、©、®、→、·、NBSP、全角标点、emoji…） | **原始 Unicode 字符** — 直接写 `—` `–` `©` `®` `→` | HTML 命名实体 — `&mdash;` `&ndash;` `&copy;` `&reg;` `&rarr;` `&middot;` `&nbsp;` `&hellip;` `&bull;` 等 |
| XML 保留字符（`&`、`<`、`>`、`"`、`'`） | **仅 XML 实体** — `&amp;` `&lt;` `&gt;` `&quot;` `&apos;`（例如 `R&amp;D`、`error &lt; 5%`） | 裸 `&` `<` `>`（例如 `R&D`、`error < 5%`） |

一个违规字符使文件无效并中止导出。数字引用（`&#160;` / `&#xa0;`）是 XML 合法的但不推荐。

**结构黑名单**（除上述字符规则外）：

| 禁止特性 | 描述 |
|----------------|-------------|
| `mask` | 遮罩 |
| `<style>` | 内嵌样式表 |
| `class` | CSS 选择器属性（`<defs>` 内的 `id` 是合法引用，**不是**禁止） |
| External CSS | 外部样式表链接 |
| `<foreignObject>` | 嵌入外部内容 |
| `<symbol>` + `<use>` | 符号引用重用 |
| `textPath` | 沿路径文字 |
| `@font-face` | 自定义字体声明 |
| `<animate*>` / `<set>` | SVG 动画 |
| `<script>` / 事件属性 | 脚本和交互性 |
| `<iframe>` | 嵌入框架 |

> **`marker-start` / `marker-end` 有条件允许** — 见 §1.1 约束。转换器将符合条件的标记映射到原生 DrawingML `<a:headEnd>` / `<a:tailEnd>`。
>
> **`<image>` 上的 `clipPath` 有条件允许** — 见 §1.2 约束。转换器将符合条件的裁剪形状映射到原生 DrawingML 图片几何（`<a:prstGeom>` 或 `<a:custGeom>`）。
>
> **替换 `<mask>` 效果** — DrawingML 无每像素 alpha。按效果路由：
> - 图片渐变叠加（晕影/淡出/色调）→ 堆叠 `<rect>` 加 `<linearGradient>`/`<radialGradient>`（§6 图片叠加）
> - 非矩形图片裁剪（圆形/圆角/六边形）→ `<image>` 上的 `clipPath`（§1.2）
> - 内发光/柔边 → 带 `<feGaussianBlur>` 的 `<filter>`（§6 发光）
> - 投影 → filter shadow 或堆叠 rect（§6 投影）
>
> 像素级 alpha 效果（文字 knockout 图片填充、任意 alpha 合成）无 PPT 路径——在 Image_Generator 阶段烘焙到源图片中。

---

### 1.1 线端标记（条件允许）

`<line>` 和 `<path>` 元素上的 `marker-start` 和 `marker-end` **仅当**引用的 `<marker>` 满足以下所有条件时允许：

| 要求 | 原因 |
|-------------|--------|
| 标记 `<marker>` 元素定义在 `<defs>` 内 | 转换器通过 id 索引查找标记 defs |
| `orient="auto"` | DrawingML 箭头沿线切线自动旋转；其他 orient 值不会往返 |
| 标记形状**是其中之一**：闭合3顶点路径/多边形（三角形）、闭合4顶点路径/多边形（菱形）、`<circle>` / `<ellipse>`（椭圆） | 这三种干净映射到 DrawingML `type="triangle" / "diamond" / "oval"`。任何其他形状被静默丢弃并警告。 |
| 标记子元素的 `fill` **匹配**父线 `stroke` 颜色 | DrawingML 中箭头头部继承线颜色——不匹配的标记填充将看起来错误。 |
| `markerWidth` / `markerHeight` 大约在 `3–15` 范围内 | 映射到 `sm`（<6）/ `med`（6–12）/ `lg`（>12）大小桶。 |

**使用边界**：

- `marker-start` / `marker-end`：仅用于线是主要的连接器箭头
- 对于块/厚/实心箭头（箭头身体是视觉对象），使用独立闭合 `<path>` / `<polygon>`；见 `templates/charts/chevron_process.svg` 或 `templates/charts/process_flow.svg`

**支持的 DrawingML 映射**：

| SVG 标记形状 | DrawingML 输出 |
|------------------|------------------|
| `<path d="M0,0 L10,5 L0,10 Z"/>`（三角形） | `<a:tailEnd type="triangle" w="med" len="med"/>` |
| `<polygon points="0,0 10,5 0,10"/>` | `<a:tailEnd type="triangle" w="med" len="med"/>` |
| 4顶点闭合路径/多边形 | `<a:tailEnd type="diamond" .../>` |
| `<circle cx="5" cy="5" r="4"/>` | `<a:tailEnd type="oval" .../>` |

**推荐模板** — 可复用的标准箭头头部定义：

```xml
<defs>
  <marker id="arrowHead" markerWidth="10" markerHeight="10" refX="9" refY="5"
          orient="auto" markerUnits="strokeWidth">
    <path d="M0,0 L10,5 L0,10 Z" fill="#1976D2"/>
  </marker>
</defs>
<line x1="100" y1="200" x2="400" y2="200" stroke="#1976D2" stroke-width="3"
      marker-end="url(#arrowHead)"/>
```

> ⚠️ 不可分类的标记形状（曲线路径、多段、>4顶点）被静默丢弃——线渲染无箭头。异形使用手动 `<polygon>`。

---

### 1.2 图片裁剪（条件允许）

`<image>` 元素上的 `clip-path` **仅当**引用的 `<clipPath>` 满足以下条件时允许：

| 要求 | 原因 |
|-------------|--------|
| `<clipPath>` 元素定义在 `<defs>` 内 | 转换器通过 id 索引查找裁剪 defs |
| 包含**单个**形状子元素 | 使用第一个子元素；多个子元素不合成 |
| 形状是其中之一：`<circle>`、`<ellipse>`、`<rect>`（带 rx/ry）、`<path>`、`<polygon>` | 这些映射到 DrawingML 几何（预设或自定义） |
| **仅用于 `<image>` 元素** | 非图片元素上的 clip-path **禁止** |

**使用边界**：

- 仅用于非矩形裁剪的图片（圆形头像、圆角帧、六边形）
- **不用于**形状（`<rect>`/`<circle>`/`<path>`/`<g>`/`<text>`）——直接绘制目标形状。被裁剪到圆形的 rect 就是圆形。
- PowerPoint SVG 渲染器不处理 `clipPath`；仅原生 PPTX 转换器处理。

**支持的 DrawingML 映射**：

| SVG 裁剪形状 | DrawingML 输出 | 用途 |
|----------------|------------------|----------|
| `<circle>` / `<ellipse>` | `<a:prstGeom prst="ellipse"/>` | 圆形头像、椭圆帧 |
| `<rect rx="..."/>` | 带 adj 值的 `<a:prstGeom prst="roundRect"/>` | 圆角矩形照片框 |
| `<path>` / `<polygon>` | 带路径命令的 `<a:custGeom>` | 六边形、菱形、自定义形状 |

**推荐模板** — 圆形图片裁剪：

```xml
<defs>
  <clipPath id="avatarClip">
    <circle cx="200" cy="200" r="100"/>
  </clipPath>
</defs>
<image href="../images/photo.jpg" x="100" y="100" width="200" height="200"
       clip-path="url(#avatarClip)" preserveAspectRatio="xMidYMid slice"/>
```

**圆角矩形裁剪** — 卡片式图片框：

```xml
<defs>
  <clipPath id="cardClip">
    <rect x="60" y="120" width="400" height="250" rx="16"/>
  </clipPath>
</defs>
<image href="../images/banner.jpg" x="60" y="120" width="400" height="250"
       clip-path="url(#cardClip)" preserveAspectRatio="xMidYMid slice"/>
```

> ⚠️ 非图片元素上的 `clip-path` **禁止** — 质量检查器报错。直接绘制目标几何。

---

## 2. PPT 兼容性替代

| 禁止语法 | 正确替代 |
|---------------|---------------------|
| `fill="rgba(255,255,255,0.1)"` | `fill="#FFFFFF" fill-opacity="0.1"` |
| `<g opacity="0.2">...</g>` | 在每个子元素上单独设置 `fill-opacity` / `stroke-opacity` |
| `<image opacity="0.3"/>` | 在图片后叠加 `<rect fill="background-color" opacity="0.7"/>` 遮罩层 |

**助记符**：PPT 不识别 rgba、组不透明度或图片不透明度。

> 箭头：连接器线优先使用 `marker-end`（§1.1）——转换器产生原生自动旋转箭头头部。对于块/厚箭头，使用独立闭合形状；见 `templates/charts/chevron_process.svg` 和 `templates/charts/process_flow.svg`。

---

## 3. 画布格式快速参考

> 完整格式表（演示文稿/社交/营销）和格式选择决策树见 [`canvas-formats.md`](canvas-formats.md)。

---

## 4. 基础 SVG 规则

- **viewBox** 必须匹配画布尺寸（`width`/`height` 必须匹配 `viewBox`）
- **背景**：使用 `<rect>` 定义页面背景色
- **`<tspan>`** 有两个用途：(1) 手动换行（使用 `dy` 或显式 `y`）；(2) 同行内联格式（颜色/粗细/大小）。`<foreignObject>` **禁止**。见下方"单逻辑行"规则。
- **字体**：每个 `font-family` 栈必须以预装字体族结尾（Microsoft YaHei / SimSun / Arial / Times New Roman / Consolas …）；`@font-face` **禁止**。完整规则：[`strategist.md §g`](strategist.md)。
- **样式**：仅内联（`fill=""`、`font-size=""`）；`<style>`/`class` **禁止**（`<defs>` 内的 `id` 可以）
- **颜色**：仅十六进制；透明度通过 `fill-opacity`/`stroke-opacity`
- **图片**：`<image href="../images/xxx.png" preserveAspectRatio="xMidYMid slice"/>`
- **图标**：`<use data-icon="<库>/<名称>" x="" y="" width="48" height="48" fill="#HEX"/>`（后处理自动嵌入）。始终包含库前缀。一 deck 一个风格库（`chunk-filled`/`tabler-filled`/`tabler-outline`/`phosphor-duotone`）；`simple-icons` 仅用于真实品牌标志。见 [`../templates/icons/README.md`](../templates/icons/README.md)。

### 内联文字运行（单逻辑行 = 单 `<text>`）

单逻辑行——即使混合颜色/粗细/大小——**必须**是一个带内联 `<tspan>` 子元素的 `<text>`。永不使用多个相邻 `<text>` 元素。转换器将每个 `<tspan>` 映射到同一 PPT 文字框内的 `<a:r>` 运行，保持行为一个可编辑形状。

✅ **做** — 一个 `<text>` → 带三个运行的文字框：

```xml
<text x="100" y="200" font-size="24" fill="#333333">
  实现<tspan fill="#1A73E8" font-weight="bold">10倍</tspan>效率提升
</text>
```

❌ **不要** — 三个并排 `<text>` 元素在 PPT 中成为三个独立文字框（破坏作为一行编辑，对齐漂移，间距脆弱）：

```xml
<text x="100" y="200" font-size="24" fill="#333333">实现</text>
<text x="160" y="200" font-size="24" fill="#1A73E8" font-weight="bold">10倍</text>
<text x="240" y="200" font-size="24" fill="#333333">效率提升</text>
```

**⚠️ 内联 tspan 不得携带 `x`/`y`/`dy`** — 那些标记新行，`flatten_tspan` 将拆分为独立文字框。`dx` 是安全的（字距调整，保持行内）。仅在真正开始新行的 tspan 上设置 `x`/`y`/`dy`。

**带每行强调的多行 `<text>` 可行**：外层换行 tspan（带 `x` + `dy` 或 `y`）可包含嵌套内联 tspan 用于颜色/粗细/大小——转换器遍历嵌套 tspan 并为每个样式化段发出一个运行：

```xml
<text x="80" y="190" font-size="18" fill="#333333">
  <tspan x="80" dy="0">完成率<tspan fill="#4CAF50" font-weight="bold">98%</tspan>超预期</tspan>
  <tspan x="80" dy="35">成本降低<tspan fill="#F44336" font-weight="bold">¥120万</tspan></tspan>
</text>
```

❌ **不要** — 通过 `<tspan x="...">` 的同行列跳转：

```xml
<text x="100" y="200" font-size="18" fill="#333333">
  <tspan x="100">左列</tspan><tspan x="600" font-weight="bold">右列</tspan>
</text>
```

`tspan` 上的 `x` 开始新行，拆分为两个独立文字框。对于两列布局，写两个 `<text>` 元素。

**默认 — 提升关键信息。** 均匀样式的段落阅读为文字墙。将这些包裹在 `<tspan fill="..." font-weight="bold">` 中：

- **数字结果** — 百分比、倍数（`10x`）、绝对金额（`¥120万`）
- **对比** — 盈/亏、前/后、目标/实际
- **每句一两个承载名词** — 承载洞察的术语

不要高亮：连词、常见动词、每个名词、装饰性形容词、结构文字（页脚/轴/图例/页码/标签）。

颜色：使用 deck 的主品牌色用于强调。保留绿/红用于真正的正/负语义。

❌ **不要** — 均匀样式段落埋没洞察：

```xml
<text x="80" y="200" font-size="20" fill="#333333">
  2024年公司营收同比增长35%达到12亿元创历史新高
</text>
```

✅ **做** — 同一行，关键数据提升：

```xml
<text x="80" y="200" font-size="20" fill="#333333">
  2024年公司营收同比<tspan fill="#1A73E8" font-weight="bold">增长35%</tspan>达到<tspan fill="#1A73E8" font-weight="bold">12亿元</tspan>创历史新高
</text>
```

### 元素分组（强制）

将逻辑相关的元素包装在顶层 `<g id="...">` 组中。产生 PowerPoint 组，使幻灯片更容易选择/移动/编辑，并为可选每元素入场动画提供稳定锚点。

> ⚠️ 仅 `<g opacity="...">` 被禁止（§2）。用于分组的普通 `<g>` 是必需的。

**动画就绪规则**：` <svg>` 的直接子元素应是语义组，而非原始绘图原子。每幻灯片目标 **3-8 个顶层内容 `<g id>` 组**（3-8预算不包括页面装饰——见下方）；每个内容组在所选 `--animation-trigger` 模式下成为一个入场步骤（`on-click` 中一次点击，`after-previous` 中一个级联槽，`with-previous` 中并行）。

**装饰组自动排除。** 导出器将 id 中包含装饰 token 的顶层组视为页面装饰并在动画序列中跳过——它们与幻灯片一起出现。Token（在 `-` / `_` 拆分后匹配 id）：`background`、`bg`、`decoration` / `decorations` / `decor`、`header`、`footer`、`chrome`、`watermark`、`pagenumber` / `pagenum` / `page-number`。因此 `<g id="bg-texture">`、`<g id="cover-footer">`、`<g id="p03-header">`、`<g id="bottom-decor">` 都在动画中跳过，同时保留其 `<g>` 包装用于编辑/分组。使用这些命名约定用于装饰——不要剥离 `<g>` 包装。

**分组内容**：

| 分组单元 | 包含 |
|---------------|----------|
| 卡片/面板 | 背景 rect +（仅当卡片浮动在照片/彩色面板上时才加投影——见 §6）+ 图标 + 标题 + 正文 |
| 流程步骤 | 编号圆 + 图标 + 标签 + 描述 |
| 列表项 | 项目符号/编号 + 图标 + 标题 + 描述 |
| 图标文字组合 | 图标元素 + 邻近标签 |
| 页面页眉 | 标题 + 副标题 + 强调装饰 |
| 页面页脚 | 页码 + 品牌 |
| 装饰集群 | 相关装饰形状（环、球、点） |

**不要**：

- 将整个幻灯片放入一个大 `<g>`；那只剩一步动画。
- 保留许多顶层 `<rect>` / `<text>` / `<path>` 元素未分组；回退动画上限为8个图元，密集扁平页面可能跳过动画。
- 将每个图标、文字行或装饰标记拆分为独立顶层组；那创建太多点击步骤。
- 使用匿名顶层组。每个顶层语义组需要一个描述性 `id`。

**示例**：

```xml
<g id="card-benefits-1">
  <!-- 这个卡片浮动在彩色面板上——投影合适。在平面白色画布上，省略 filter。 -->
  <rect x="60" y="115" width="565" height="260" rx="20" fill="#FFFFFF" filter="url(#shadow)"/>
  <use data-icon="chunk-filled/bolt" x="108" y="163" width="44" height="44" fill="#0071E3"/>
  <text x="105" y="270" font-size="56" font-weight="bold" fill="#0071E3">10×</text>
  <text x="250" y="270" font-size="30" font-weight="bold" fill="#1D1D1F">Faster</text>
  <text x="105" y="310" font-size="18" fill="#6E6E73">Reduce production time from days to hours.</text>
</g>
```

**命名**：顶层 `<g>` 上的描述性 `id` **必需**（例如 `card-1`、`step-discover`、`header`、`footer`）。每个顶层 `<g id>` 成为 PPTX 导出中每元素入场动画的一个锚点；没有它，导出器回退到最多8个顶层图元或在密集页面上跳过动画。

---

## 5. 后处理管道（3步骤）

必须按顺序执行——禁止跳过或添加额外标志：

```bash
# 1. 将演讲备注拆分为逐页备注文件
python3 scripts/total_md_split.py <项目路径>

# 2. SVG 后处理（图标嵌入、图片裁剪/嵌入、文字展平、圆角矩形转路径）
python3 scripts/finalize_svg.py <项目路径>

# 3. 导出 PPTX（从 svg_final/，默认嵌入演讲备注）
python3 scripts/svg_to_pptx.py <项目路径>
# 输出：
#   exports/<项目名称>_<时间戳>.pptx           ← 主原生 pptx
#   backup/<时间戳>/<项目名称>_svg.pptx        ← SVG 快照
#   backup/<时间戳>/svg_output/                    ← 执行器 SVG 源备份
```

**可选动画标志**（仅当用户要求时）：
- `-t <效果>` — 页面切换（`fade` / `push` / `wipe` / `split` / `strips` / `cover` / `random` / `none`；默认 `fade`）
- `-a <效果>` — 每元素入场动画（`fade` / `mixed` / `random` / 22个命名效果之一 / `none`；默认 `mixed`）。锚点在顶层 `<g id="...">` 组上。
- `--animation-trigger {on-click,with-previous,after-previous}` — 启动模式匹配 PowerPoint 动画窗格"启动"下拉。默认 `after-previous`（幻灯片进入时级联；通过 `--animation-stagger <秒>` 控制节奏）；`on-click` 每次点击推进；`with-previous` 一起播放所有组。
- `--animation-config <路径>` — 可选对象级动画附带配置。默认：存在时为 `<项目>/animations.json`。
- `--auto-advance <秒>` — 自助终端式自动播放

**可选录音旁白**（仅当用户要求配音/视频导出时）：

```bash
python3 scripts/notes_to_audio.py <项目路径> --voice zh-CN-XiaoxiaoNeural
python3 scripts/svg_to_pptx.py <项目路径> --recorded-narration audio
```

- `notes_to_audio.py` 读取拆分的 `notes/*.md` 文件并将每幻灯片一个音频文件写入 `audio/`。默认 `edge` 输出 MP3；配置的云提供商可能根据提供商设置输出 MP3 或 WAV。
- `--recorded-narration audio` 准备 PowerPoint 录音时序和旁白：每幻灯片需要匹配的 `m4a` / `mp3` / `wav` 音频，每个时长必须可被 `ffprobe` 读取，且 `on-click` 对象动画被拒绝。
- `--recorded-narration audio` 嵌入匹配音频，保留演讲备注，并从音频时长设置幻灯片时序。
- `--narration-audio-dir audio` 是较低级嵌入路径用于部分音频覆盖；它不准备完整的录音时序导出。
- 不支持长音频导入和自动长音频拆分。

完整参考：[`animations.md`](animations.md)。

**禁止**：
- 永远不要用 `cp` 替代 `finalize_svg.py`
- 永远不要为遗留/预览 pptx 强制 `-s output`（PowerPoint 内部 SVG 解析器丢弃图标和圆角）。默认自动分割已给予原生它所需的高保真源，无需影响遗留。
- 永远不要使用 `--only`（它抑制两个输出文件之一）

> 源目录分割：默认 `svg_to_pptx.py` 从 `svg_output/` 读取原生 pptx（保留图标 `<use>`、图片 `preserveAspectRatio` → `srcRect`、圆角矩形 `rx/ry` → `prstGeom roundRect`）并从 `svg_final/` 读取遗留/预览 pptx（PowerPoint 内部 SVG 解析器需要扁平形式）。仅当专门希望两个产品从单一源读取时传递 `-s output` 或 `-s final`。

**重新运行规则**：`svg_output/` 任何更改后处理后需要重新运行步骤2-3。步骤1仅当 `notes/total.md` 更改时重新运行。

---

## 6. 投影与叠加技术

> `<mask>` 元素和 `<image opacity="...">` 禁止。始终使用堆叠 `<rect>` 或渐变叠加代替（见 §2）。

### 投影

> **投影是克制，不是默认。**"有设计感"来自缺席，而非堆积。

#### 何时使用

仅当元素真正浮动在另一层之上时：
- 照片或彩色面板上的卡片/引言气泡/标注
- 从同行中挑选出的单个主要 CTA 或"推荐"项
- 叠加层（标注、工具提示、模态强调）
- 纹理背景上的浮动图片卡

#### 何时不使用

- 背景面板/分隔符/装饰条——它们是地板
- 2/3/4-up 网格中的同等卡片——保持全部扁平
- 有可见边框、渐变填充或强色调的容器——多余
- 正文段落容器——破坏扫描节奏
- 装饰线/分隔符/图标——它们是符号，不是对象
- 仅有一个内容容器的页面——没有第二层可浮动
- 深色背景——黑色投影消失；使用1px低不透明度白色描边或外发光

**每页预算**：≤2-3个投影元素。如果想到第4个，先删一个。

#### 单光源每页

页面所有 `feOffset` 必须共享相同 `dx`/`dy` 方向。默认：`dx="0"`、`dy="4"`-`dy="8"`（光从上前方）。

#### 克制优于可见性

标准："投影被感觉到，而非看到。"如果被注意到，它太强了。
- 静止卡片：`flood-opacity` 0.06-0.12
- 抬起元素（CTA、叠加）：最大 `flood-opacity` 0.20
- 超过 0.20 = Office 2007 硬投影外观
- 颜色：低不透明度近黑，或背景的深色调。仅在共享该色调的强调元素上使用品牌色投影。

#### 两层高程最大

页面最多可有非地板两层。

| 层 | 何时 | dy | stdDeviation | flood-opacity |
|------|------|----|--------------|---------------|
| 地板（无投影） | 背景、同级网格卡片、分隔符、正文容器 | — | — | — |
| 静止 | 照片/面板上的卡片、次要标注 | 2-4 | 4-8 | 0.06-0.10 |
| 抬起 | 主要 CTA、聚焦/推荐卡片、叠加 | 6-10 | 10-16 | 0.12-0.20 |

#### 不要堆叠视觉权重工具

每个容器选**一个**：投影、边框、渐变填充或强色调。堆叠 = 即时模板外观。

---

#### 滤镜柔和投影 — 推荐

最适合：卡片、浮动面板、抬起元素。`svg_to_pptx` 转换器自动将 `feGaussianBlur` + `feOffset` 转换为原生 PPTX `<a:outerShdw>`。

```xml
<defs>
  <filter id="softShadow" x="-15%" y="-15%" width="140%" height="140%">
    <feGaussianBlur in="SourceAlpha" stdDeviation="12"/>
    <feOffset dx="0" dy="6" result="offsetBlur"/>
    <feFlood flood-color="#000000" flood-opacity="0.10" result="shadowColor"/>
    <feComposite in="shadowColor" in2="offsetBlur" operator="in" result="shadow"/>
    <feMerge>
      <feMergeNode in="shadow"/>
      <feMergeNode in="SourceGraphic"/>
    </feMerge>
  </filter>
</defs>
<rect x="60" y="60" width="400" height="240" rx="12" fill="#FFFFFF" filter="url(#softShadow)"/>
```

推荐参数（见上方"两层高程最大"指导）：

```
stdDeviation:   4–16       (静止卡片：4–8；抬起元素：10–16)
flood-opacity:  0.06–0.12  (静止卡片 — 默认)
                0.12–0.20  (抬起元素仅 — 主要 CTA，叠加)
                永远不要 > 0.20  (Office 2007 硬投影外观)
dy:             2–10       (静止：2–4；抬起：6–10)
dx:             0–2        (必须与页面上每个其他投影匹配 — 单光源)
```

#### 彩色投影

最适合：强调按钮、品牌色卡片。使用元素自己的色系而非黑色。

```xml
<filter id="colorShadow" x="-15%" y="-15%" width="140%" height="140%">
  <feGaussianBlur in="SourceAlpha" stdDeviation="10"/>
  <feOffset dx="0" dy="6" result="offsetBlur"/>
  <feFlood flood-color="#1A73E8" flood-opacity="0.20" result="shadowColor"/>
  <feComposite in="shadowColor" in2="offsetBlur" operator="in" result="shadow"/>
  <feMerge>
    <feMergeNode in="shadow"/>
    <feMergeNode in="SourceGraphic"/>
  </feMerge>
</filter>
```

将 `flood-color` 替换为元素品牌色。保持 `flood-opacity` 0.12-0.20。仅保留用于每页单个主要 CTA——每个按钮都用会失去提示。

#### 发光效果

最适合：标题高亮、关键指标、英雄文字。转换器自动将不带 `feOffset` 的 `feGaussianBlur` 转换为原生 PPTX `<a:glow>`。

```xml
<defs>
  <filter id="titleGlow" x="-30%" y="-30%" width="160%" height="160%">
    <feGaussianBlur in="SourceAlpha" stdDeviation="6" result="blur"/>
    <feFlood flood-color="#1A73E8" flood-opacity="0.45" result="glowColor"/>
    <feComposite in="glowColor" in2="blur" operator="in" result="glow"/>
    <feMerge>
      <feMergeNode in="glow"/>
      <feMergeNode in="SourceGraphic"/>
    </feMerge>
  </filter>
</defs>
<text x="640" y="360" text-anchor="middle" font-size="48" fill="#1A73E8" filter="url(#titleGlow)">Key Insight</text>
```

推荐参数：

```
stdDeviation:   4–8      (小 = 微妙，大 = 突出)
flood-color:    品牌色或强调色（不是黑色）
flood-opacity:  0.35–0.55  (比投影更突出以确保可见性)
```

**vs 投影**：无 `<feOffset>`（或 dx=0/dy=0）。转换器用此区分发光与投影。

#### 堆叠矩形投影 — 高兼容性回退

最适合：与旧版 PowerPoint 版本的最高兼容性。在主卡片后堆叠2-3个半透明矩形：

```xml
<!-- 投影层（从后到前，最大偏移在前） -->
<rect x="68" y="72" width="400" height="240" rx="16" fill="#000000" fill-opacity="0.03"/>
<rect x="65" y="69" width="400" height="240" rx="14" fill="#000000" fill-opacity="0.05"/>
<rect x="62" y="66" width="400" height="240" rx="12" fill="#1A73E8" fill-opacity="0.04"/>
<!-- 主卡片 -->
<rect x="60" y="60" width="400" height="240" rx="12" fill="#FFFFFF"/>
```

### 图片叠加

#### 线性渐变叠加 — 最常见

最适合：图文页面。渐变方向应匹配文字位置（文字在左 → 渐变向左变暗）。

```xml
<image href="..." x="0" y="0" width="1280" height="720" preserveAspectRatio="xMidYMid slice"/>
<defs>
  <linearGradient id="imgOverlay" x1="0" y1="0" x2="1" y2="0">
    <stop offset="0%"   stop-color="#1A1A2E" stop-opacity="0.85"/>
    <stop offset="55%"  stop-color="#1A1A2E" stop-opacity="0.30"/>
    <stop offset="100%" stop-color="#1A1A2E" stop-opacity="0"/>
  </linearGradient>
</defs>
<rect x="0" y="0" width="1280" height="720" fill="url(#imgOverlay)"/>
```

#### 底部渐变条

最适合：封面幻灯片和底部标题的满图页面。

```xml
<defs>
  <linearGradient id="bottomBar" x1="0" y1="0" x2="0" y2="1">
    <stop offset="0%"   stop-color="#000000" stop-opacity="0"/>
    <stop offset="100%" stop-color="#000000" stop-opacity="0.72"/>
  </linearGradient>
</defs>
<rect x="0" y="380" width="1280" height="340" fill="url(#bottomBar)"/>
```

#### 径向渐变叠加 — 晕影效果

最适合：全屏氛围幻灯片；将注意力引向中心。

```xml
<defs>
  <radialGradient id="vignette" cx="50%" cy="50%" r="70%">
    <stop offset="0%"   stop-color="#000000" stop-opacity="0"/>
    <stop offset="100%" stop-color="#000000" stop-opacity="0.58"/>
  </radialGradient>
</defs>
<rect x="0" y="0" width="1280" height="720" fill="url(#vignette)"/>
```

#### 品牌色叠加

最适合：需要强烈视觉品牌识别的幻灯片。

```xml
<defs>
  <linearGradient id="brandOverlay" x1="0" y1="0" x2="1" y2="0">
    <stop offset="0%"   stop-color="#005587" stop-opacity="0.80"/>
    <stop offset="100%" stop-color="#005587" stop-opacity="0.10"/>
  </linearGradient>
</defs>
<rect x="0" y="0" width="1280" height="720" fill="url(#brandOverlay)"/>
```

### 快速参考表

| 场景 | 推荐技术 | 避免 |
|----------|-----------------------|-------|
| 卡片/面板投影（仅当浮动在照片/彩色面板上） | 滤镜柔和投影（`flood-opacity` 0.06–0.12，单光源） | 硬黑投影、全页堆积 |
| 网格中同等卡片 | 全部扁平（无投影） | 均匀抬起每张卡片 |
| 页面区域背景面板 | 扁平填充，无投影 | 将面板当作浮动卡片 |
| 强调/CTA 按钮（每页一个） | 彩色投影（相同色系，`flood-opacity` 0.12–0.20） | 通用灰色投影、应用于每个按钮 |
| 标题/指标高亮 | 发光滤镜（品牌色，无偏移） | 正文过度使用 |
| 文字叠加图片 | 线性渐变叠加（方向匹配文字侧） | 整个图片上均匀扁平透明度 |
| 封面/满图幻灯片 | 底部渐变条 + 品牌色 | 纯黑叠加 |
| 氛围/英雄幻灯片 | 径向晕影 | 未处理的原始图片 |
| 需要最大 PPT 兼容性 | 堆叠矩形投影 | 基于滤镜的投影 |

---

## 7. 描边、文字与形状效果

### stroke-dasharray — 虚线/点线

转换为原生 PPTX `<a:prstDash>`。使用预设图案效果最佳：

| SVG 值 | PPTX 预设 | 最佳用于 |
|-----------|-------------|----------|
| `4,4` | Dash | 通用虚线、分隔符 |
| `2,2` | Dot (sysDot) | 微妙的点边框、占位符轮廓 |
| `8,4` | Long dash | 时间线连接器、流程箭头 |
| `8,4,2,4` | Long dash-dot | 技术图纸、尺寸线 |

```xml
<rect x="60" y="60" width="400" height="240" rx="12"
  fill="none" stroke="#999999" stroke-width="2" stroke-dasharray="4,4"/>

<line x1="100" y1="360" x2="1180" y2="360"
  stroke="#CCCCCC" stroke-width="1" stroke-dasharray="2,2"/>
```

### stroke-linejoin

控制线段在拐角处连接方式。支持的值转换为原生 PPTX 线连接类型：

| SVG 值 | PPTX 等效 | 最佳用于 |
|-----------|-----------------|----------|
| `round` | Round join | 平滑折线图表、有机形状 |
| `bevel` | Bevel join | 技术图表 |
| `miter` | Miter join（默认） | 锐角矩形、箭头 |

```xml
<polyline points="100,200 200,100 300,200" fill="none"
  stroke="#1A73E8" stroke-width="3" stroke-linejoin="round"/>
```

### text-decoration

支持文本装饰转换为原生 PPTX 文本格式：

| SVG 值 | PPTX 等效 | 最佳用于 |
|-----------|-----------------|----------|
| `underline` | Single underline | 强调、链接、关键术语 |
| `line-through` | Strikethrough | 已删除项、前后比较 |

```xml
<text x="100" y="200" font-size="20" fill="#333333" text-decoration="underline">Important Term</text>

<!-- 每 tspan 装饰 -->
<text x="100" y="240" font-size="18" fill="#333333">
  Regular text <tspan text-decoration="line-through" fill="#999999">old value</tspan> new value
</text>
```

### 渐变填充 — linearGradient & radialGradient

在 `<defs>` 中定义渐变并通过 `fill="url(#id)"` 引用，转换为原生 PPTX `<a:gradFill>`。将它们用作形状填充（不仅是叠加）以获得抛光表面。

**线性渐变** — 最适合按钮、页眉条、背景面板：

```xml
<defs>
  <linearGradient id="btnGrad" x1="0" y1="0" x2="1" y2="0">
    <stop offset="0%" stop-color="#1A73E8"/>
    <stop offset="100%" stop-color="#0D47A1"/>
  </linearGradient>
</defs>
<rect x="540" y="600" width="200" height="48" rx="24" fill="url(#btnGrad)"/>
```

**径向渐变** — 最适合聚光灯背景、圆形强调：

```xml
<defs>
  <radialGradient id="spotBg" cx="50%" cy="50%" r="70%">
    <stop offset="0%" stop-color="#1A73E8" stop-opacity="0.15"/>
    <stop offset="100%" stop-color="#1A73E8" stop-opacity="0"/>
  </radialGradient>
</defs>
<circle cx="640" cy="360" r="300" fill="url(#spotBg)"/>
```

### transform: rotate — 元素旋转

旋转转换为原生 PPTX `<a:xfrm rot="...">`。支持所有元素类型：`rect`、`circle`、`ellipse`、`line`、`path`、`polygon`、`polyline`、`image` 和 `text`。

```xml
<!-- 旋转装饰元素 -->
<rect x="100" y="100" width="60" height="60" fill="#1A73E8" fill-opacity="0.1"
  transform="rotate(45, 130, 130)"/>

<!-- 旋转文字标签 -->
<text x="50" y="400" font-size="14" fill="#999999"
  transform="rotate(-90, 50, 400)">Y-Axis Label</text>
```

**语法**：`rotate(angle)` 或 `rotate(angle, cx, cy)` 其中 `cx,cy` 是旋转中心。正角度顺时针旋转。

### 弧线路径 — 环形/饼图

使用三角学精确计算弧端点坐标。永远不要估计——小误差产生完全错误的形状。

**计算公式**（中心 `cx,cy`，半径 `r`，角度 `θ` 以度为单位）：
```
x = cx + r × cos(θ × π / 180)
y = cy + r × sin(θ × π / 180)
```

**关键规则**：
1. 从 **-90°**（12点钟位置）开始，顺时针
2. 每个扇区跨越 `percentage × 360°`
3. 当扇区 > 180° 时使用 **large-arc flag = 1**，否则为 0
4. sweep-direction = 1（顺时针）用于外弧，0（逆时针）用于内弧返回
5. **始终验证**所有扇区角度总和等于 360°，且最后一个扇区终点匹配第一个扇区起点

**示例 — 75% 环形扇区**（中心 400,400，外 r=180，内 r=100）：
```
Start angle: -90°    → outer(400, 220), inner(400, 300)
End angle: -90+270=180° → outer(220, 400), inner(300, 400)
Large-arc flag: 1 (270° > 180°)

<path d="M 400,220 A 180,180 0 1,1 220,400 L 300,400 A 100,100 0 1,0 400,300 Z"/>
```

### 多边形箭头在斜线上

> 连接器线优先使用 `marker-end`/`marker-start`（§1.1）。对于块状/宽实心/非连接器箭头，使用独立多边形或路径。

水平/垂直线可用简单点偏移用于 `<polygon>` 箭头头部。斜线需要三角形顶点旋转以匹配线方向。

**方法** — 使用线的方向向量计算三角形点：

```
Given line from (x1,y1) to (x2,y2):
1. Direction vector: dx = x2-x1, dy = y2-y1
2. Normalize: len = √(dx²+dy²), ux = dx/len, uy = dy/len
3. Perpendicular: px = -uy, py = ux
4. Arrow tip = (x2, y2)
5. Back point 1 = (x2 - ux×12 + px×5,  y2 - uy×12 + py×5)
6. Back point 2 = (x2 - ux×12 - px×5,  y2 - uy×12 - py×5)
```

**示例 — 斜线**从 (260,310) 到 (370,430)：
```
dx=110, dy=120, len≈162.8, ux=0.676, uy=0.737
px=-0.737, py=0.676
Tip: (370, 430)
Back1: (370-8.1-3.7, 430-8.8+3.4) = (358.2, 424.6)
Back2: (370-8.1+3.7, 430-8.8-3.4) = (365.6, 417.8)

<polygon points="370,430 365.6,417.8 358.2,424.6" fill="#C8A96E"/>
```

⚠️ 永远不要在斜线上使用固定向下/向右三角形——箭头会指向错误。

---

## 8. 项目目录结构

```
project/
├── svg_output/    # 原始 SVG（执行器输出，包含占位符）
├── svg_final/     # 后处理最终 SVG（finalize_svg.py 输出）
├── images/        # 图片资源（用户提供 + AI生成）
├── notes/         # 演讲备注（.md 文件匹配 SVG 名称）
│   └── total.md   # 完整演讲备注文档（拆分前）
├── templates/     # 项目模板（如果有）
└── *.pptx         # 导出的 PPT 文件
```

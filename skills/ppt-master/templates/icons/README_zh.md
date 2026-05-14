# SVG 图标库

本目录提供 5 个图标库共 **11,600+ 个高质量 SVG 图标**，可直接嵌入 PPT Master 生成的 SVG 文件。四个是风格库（deck 选一个）；一个是品牌标志库（`simple-icons`）作为所选风格库的补充使用。

## 库

| 库 | 风格 | 数量 | viewBox | 前缀 |
|---------|-------|-------|---------|--------|
| `chunk-filled` | 填充 · 直线几何（锐角、矩形） | 640 | `0 0 16 16` | `chunk-filled/` |
| `tabler-filled` | 填充 · 贝塞尔曲线形式（平滑、圆润轮廓） | 1000+ | `0 0 24 24` | `tabler-filled/` |
| `tabler-outline` | 描边 / 线描 | 5000+ | `0 0 24 24` | `tabler-outline/` |
| `phosphor-duotone` | 双色调 · 单色 + 0.2 不透明度背板（柔和深度） | 1200+ | `0 0 256 256` | `phosphor-duotone/` |
| `simple-icons` | **品牌标志**（真实公司/产品标志）—— 单色轮廓，通过 `fill` 上色 | 3400+ | `0 0 24 24` | `simple-icons/` |

---

## 使用方法

SVG 生成期间使用占位符语法：

```xml
<!-- chunk-filled（锐利、几何——科技/工程/企业基调） -->
<use data-icon="chunk-filled/home" x="100" y="200" width="48" height="48" fill="#0076A8"/>

<!-- tabler-filled（圆润、有机——生活方式/健康/家居基调） -->
<use data-icon="tabler-filled/home" x="100" y="200" width="48" height="48" fill="#0076A8"/>

<!-- tabler-outline（轻盈、线描——精致的仅屏幕展示） -->
<use data-icon="tabler-outline/home" x="100" y="200" width="48" height="48" fill="#0076A8"/>

<!-- phosphor-duotone（柔和深度——单色以20%不透明度渲染背板） -->
<use data-icon="phosphor-duotone/house" x="100" y="200" width="48" height="48" fill="#0076A8"/>

<!-- simple-icons（品牌标志——与 deck 主库一起使用，不作为替代） -->
<use data-icon="simple-icons/github" x="100" y="200" width="48" height="48" fill="#181717"/>
```

**属性**：
- `data-icon` — `<库>/<图标名>`（文件名不含 `.svg`）
- `x`, `y` — 位置
- `width`, `height` — 尺寸（建议 32–48px 以保证可读性）
- `fill` — 颜色

`finalize_svg.py` 在后处理期间自动嵌入所有占位符。手动运行：

```bash
python3 scripts/svg_finalize/embed_icons.py svg_output/*.svg
```

---

## 搜索图标

使用 `ls | grep` — 零 token 成本：

```bash
ls skills/ppt-master/templates/icons/chunk-filled/ | grep home
ls skills/ppt-master/templates/icons/tabler-filled/ | grep home
ls skills/ppt-master/templates/icons/tabler-outline/ | grep chart
ls skills/ppt-master/templates/icons/phosphor-duotone/ | grep house
ls skills/ppt-master/templates/icons/simple-icons/ | grep github
```

---

## 风格规则

**无默认库——根据 deck 视觉需求主动选择。** 先阅读源材料，然后选择视觉特征最适合演示的库。每个库都有独特的视觉个性：

- **`chunk-filled`** — **填充**风格，仅由直线命令构建（M/L/H/V/Z）。锐利、精确的直角；矩形几何；结构化，在小尺寸下高度可读。视觉重量：厚重、坚实、建筑感。
- **`tabler-filled`** — **填充**风格，由贝塞尔曲线和弧线构建（C/A）。平滑、圆润、有机轮廓；比 `chunk-filled` 更温暖柔和。视觉重量：中等、亲切。
- **`tabler-outline`** — **描边**风格（线描，默认 stroke-width 2）。通透、精致、轻盈；使用负空间。视觉重量：轻盈、优雅。最适合仅屏幕查看，因为打印或投影时细描边可能难以阅读。
- **`phosphor-duotone`** — **双色调**风格；主形状全不透明度加同色 20% 不透明度背板，产生柔和的深度感。视觉重量：中等、分层、当代。

> **选择时考虑两个轴**：
> 1. **几何**：直线（`chunk-filled`）vs. 曲线（`tabler-filled` / `phosphor-duotone`）vs. 开放描边（`tabler-outline`）
> 2. **视觉重量**：厚重实心（`chunk-filled`）→ 中等实心（`tabler-filled`）→ 中等分层（`phosphor-duotone`）→ 轻盈描边（`tabler-outline`）

**一个演示文稿 = 一个风格库。** 在开始时选择 `chunk-filled` / `tabler-filled` / `tabler-outline` / `phosphor-duotone` 并在整个通用图标（首页、图表、用户等）中使用。如果所选库没有确切图标，在同一库内找最接近的可用替代——永远不要跨风格库填补空白。

**品牌标志例外（`simple-icons`）。** `simple-icons` **不是**风格库，不参与"一库"规则。它的职责是品牌识别——Slack 的紫色、GitHub 的猫、AWS 的彩色——本质上是有意异质的。与所选风格库一起使用，但**仅**用于真实公司/产品/服务品牌标志。**不要**在所选风格库缺少通用图标时用它作为替代。

| 用 `simple-icons` 用于 | 不要用 `simple-icons` 用于 |
|------------------------|-------------------------------|
| "可信赖"页上的客户/合作伙伴/生态系统标志 | 通用概念（首页、图表、设置等） |
| 架构/集成图上的技术栈图标 | 替换 `chunk-filled` / `tabler-*` / `phosphor-duotone` 中缺失的图标 |
| 页脚中的社交媒体账号 | 装饰/插图目的 |

⚠️ **不要**混用不同**风格**库（`chunk-filled` / `tabler-filled` / `tabler-outline` / `phosphor-duotone`）的图标。`simple-icons` 是唯一例外，可作为品牌标志补充共存——见上方品牌标志例外。

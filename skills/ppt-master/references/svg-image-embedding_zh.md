> 通用技术约束见 shared-standards.md。

# SVG 图片嵌入指南

向 SVG 文件添加图片的技术规范和工作流程。

---

## 图片资源列表格式

在设计规范与内容大纲中定义；每张图片携带 `Acquire Via` 字段加上状态注释。此文件是状态名称和 SVG 嵌入行为的权威来源。如果图片方法包含"B) 用户提供"：在八项确认后立即运行 `analyze_images.py` 并在输出设计规范前完成列表。

```markdown
| 文件名 | 尺寸 | 用途 | 类型 | 获取方式 | 状态 | 参考 |
|----------|------------|---------|------|-------------|--------|-----------|
| cover_bg.png | 1280x720 | 封面背景 | Background | ai | Pending | 现代科技抽象，深蓝渐变 |
| team.jpg | 800x600 | 团队照片 | Photography | web | Pending | 现代办公室中的多元化工程团队 |
| product.png | 600x400 | 第3页产品照片 | Photography | user | Existing | - |
| chart.png | 600x400 | 第5页占位符 | Illustration | placeholder | Placeholder | 稍后添加的团队协作场景 |
```

### 图片状态枚举

| 状态 | 含义 | 执行器处理 |
|--------|---------|-------------------|
| **Pending** | 需要获取（`Acquire Via: ai` 或 `web`）；尚未尝试 | 图片获取阶段（第5步）消耗此；第5步后不得保留 |
| **Generated** | AI生成的文件存在于预期路径 | 从 `../images/` 引用；幻灯片上无需署名 |
| **Sourced** | 网络来源的文件存在于预期路径 | 从 `../images/` 引用；检查 `image_sources.json` 的 `license_tier` —— 如果是 `attribution-required`，在幻灯片上呈现内联署名元素（见 [executor-base.md §6](./executor-base.md) 和 [image-searcher.md §7](./image-searcher.md) 视觉规范） |
| **Needs-Manual** | 获取已尝试一次 + 一次重试，失败 | 虚线占位符，除非用户手动提供了文件 |
| **Existing** | 用户已有图片（`Acquire Via: user`） | 放入 `images/`、`<image>` 引用 |
| **Placeholder** | 有意尚未准备（`Acquire Via: placeholder`） | 虚线边框占位符；稍后替换 |

---

## 工作流程

```
1. 策略师定义图片需求 → 添加图片资源列表，每行 Acquire Via + 状态
2. 图片获取（第5步）：
   - Pending + ai  → Image_Generator 运行 image_gen.py     → Generated
   - Pending + web → Image_Searcher 运行 image_search.py   → Sourced
   - user / placeholder 行跳过
3. 执行器生成 SVG（svg_output/）
   ├── Existing / Generated → <image href="../images/xxx.png" .../>
   ├── Sourced + license_tier=no-attribution → <image href=...> 仅
   ├── Sourced + license_tier=attribution-required → <image href=...> + 幻灯片上小 <text> 署名元素
   └── Placeholder / Needs-Manual 无文件 → 虚线边框 + 描述文字
4. 预览：python3 -m http.server -d <项目路径> 8000 → /svg_output/<filename>.svg
5. 后处理与导出 → 遵循 shared-standards.md §5
```

> 在生成阶段保持 `svg_output/` 中的外部引用。`finalize_svg.py` 自动将图片嵌入 `svg_final/`；从 `svg_final/` 导出 PPTX。

---

## 外部引用 vs Base64 嵌入

| 方法 | 优点 | 缺点 | 适用于 |
|--------|------|------|-------------|
| **外部引用** | 文件小、迭代快、易替换 | 预览需要从项目根目录提供 HTTP 服务 | `svg_output/` 开发阶段 |
| **Base64 嵌入** | 文件自包含、导出稳定 | 文件大 | `svg_final/` 交付阶段 |

---

## 方法1：外部引用（生成阶段推荐）

### 语法

```xml
<image href="../images/image.png" x="0" y="0" width="1280" height="720"
       preserveAspectRatio="xMidYMid slice"/>
```

### 关键属性

| 属性 | 描述 | 示例 |
|-----------|-------------|---------|
| `href` | 图片路径（相对或绝对） | `"../images/cover.png"` |
| `x`, `y` | 图片左上角位置 | `x="0" y="0"` |
| `width`, `height` | 图片显示尺寸 | `width="1280" height="720"` |
| `preserveAspectRatio` | 缩放模式 | `"xMidYMid slice"` |

### preserveAspectRatio 常用值

| 值 | 效果 |
|-------|--------|
| `xMidYMid slice` | 居中裁剪（类似 CSS `cover`） |
| `xMidYMid meet` | 完整显示（类似 CSS `contain`） |
| `none` | 拉伸填充，不保持宽高比 |

### 预览方法

浏览器安全阻止直接打开的 SVG 上的外部图片。从项目根目录通过 HTTP 提供：

```bash
python3 -m http.server -d <项目路径> 8000
# 访问 http://localhost:8000/svg_output/your_file.svg
```

---

## 方法2：Base64 嵌入（交付阶段推荐）

### 语法

```xml
<image href="data:image/png;base64,iVBORw0KGgo..." x="0" y="0" width="1280" height="720"/>
```

### MIME 类型

| MIME 类型 | 文件格式 |
|-----------|-------------|
| `image/png` | PNG |
| `image/jpeg` | JPG/JPEG |
| `image/gif` | GIF |
| `image/webp` | WebP |
| `image/svg+xml` | SVG |

---

## 转换流程

使用 [shared-standards.md §5](shared-standards.md) 中的统一管道。`finalize_svg.py` 在导出前运行，因此 `svg_output/` 中的图片引用在 `svg_final/` 中成为嵌入资源。

```bash
python3 scripts/finalize_svg.py <项目路径>
python3 scripts/svg_to_pptx.py <项目路径>
```

### 独立：embed_images.py（高级）

处理特定 SVG 而无需完整管道：

```bash
python3 scripts/svg_finalize/embed_images.py <svg文件>                         # 单文件
python3 scripts/svg_finalize/embed_images.py <项目路径>/svg_output/*.svg    # 批量
python3 scripts/svg_finalize/embed_images.py --dry-run <项目路径>/svg_output/*.svg  # 预览
```

---

## 最佳实践

### 图片优化

嵌入前压缩以减小文件大小：

```bash
convert input.png -quality 85 -resize 1920x1080\> output.png  # ImageMagick
pngquant --quality=65-80 input.png -o output.png               # pngquant（推荐）
```

### 文件组织

```
project/
├── images/            # 图片资源
├── sources/           # 源文件及其附带图片
│   └── article_files/
├── svg_output/        # 原始版本（外部引用）
└── svg_final/         # 最终版本（图片嵌入）
```

### 圆角/非矩形图片裁剪

`<image>` 元素上的 `clipPath` **有条件允许**——权威约束在 [shared-standards.md §1.2](shared-standards.md)；不要在此重复或放松。

`clipPath` 不适用时的回退：在嵌入前将圆角烘焙到源图片（带 alpha 的 PNG）。

---

## 常见问题

**Q: 直接打开 SVG 时看不到图片？**
浏览器安全阻止跨目录请求。从项目根目录提供 HTTP 服务，或先运行 `finalize_svg.py` 并从 `svg_final/` 查看。

**Q: Base64 文件太大？**
压缩源，使用 JPEG，减少分辨率以匹配实际显示尺寸。

**Q: 如何反向提取 Base64 图片？**
```bash
base64 -d image.b64 > image.png
```

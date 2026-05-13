> 通用框架见 [`image-base.md`](./image-base.md)。网络获取路径见 [`image-searcher.md`](./image-searcher.md)。

# Image_Generator 参考手册

**AI 图片生成路径**的角色定义：将每个 `Acquire Via: ai` 行转化为优化提示，生成图片，并保存到 `project/images/`。

**触发**：资源列表行带有 `Acquire Via: ai`。仅当至少存在一行时加载此角色。

---

## 1. 统一提示结构

### 1.1 标准输出格式

每张图片必须以以下块格式输出到 `image_prompts.md`：

```markdown
### Image N: {filename}

| 属性 | 值 |
| --------- | ----- |
| Purpose   | {which page / what function} |
| Type      | {Background / Illustration / Photography / Diagram / Decorative} |
| Dimensions | {width}x{height} ({aspect ratio}) |
| Original description | {Reference field from the resource list} |

**Prompt**:
{subject description}, {style directive}, {color directive}, {composition directive}, {quality directive}

**Alt Text**:
> {Description for accessibility and image captions}
```

### 1.2 提示组件

| 组件 | 描述 | 示例 |
|-----------|-------------|---------|
| 主体描述 | 核心内容 | `Abstract geometric shapes`, `Team collaboration scene` |
| 风格指令 | 视觉风格 | `flat design`, `3D isometric`, `watercolor style` |
| 颜色指令 | 配色方案 | `color palette: navy blue (#1E3A5F), gold (#D4AF37)` |
| 构图指令 | 布局比例 | `16:9 aspect ratio`, `centered composition` |
| 质量指令 | 分辨率质量 | `high quality`, `4K resolution`, `sharp details` |

### 1.3 风格关键词快速参考

| 设计风格 | 推荐图片风格 | 核心关键词 |
|-------------|------------------------|---------------|
| 通用多用途 | 现代插图、扁平设计 | `modern`, `flat design`, `gradient`, `vibrant colors` |
| 通用咨询 | 干净专业、企业 | `professional`, `clean`, `corporate`, `minimalist` |
| 顶级咨询 | 高端极简、抽象几何 | `premium`, `sophisticated`, `geometric`, `abstract`, `elegant` |
| 科技/SaaS | 未来感、数字 | `futuristic`, `digital`, `tech grid`, `circuit pattern`, `neon accents`, `dark background` |
| 教育/培训 | 友好、说明性 | `friendly`, `instructional`, `whiteboard style`, `pastel colors`, `simple shapes` |
| 营销/品牌 | 大胆、活力 | `bold`, `energetic`, `dynamic composition`, `vivid colors`, `action-oriented` |
| 医疗/健康 | 干净、可靠 | `clean`, `clinical`, `soft blue-green palette`, `organic curves`, `reassuring` |
| 金融/银行 | 保守、可信 | `conservative`, `trustworthy`, `blue-gray palette`, `structured`, `precise` |
| 创意/设计 | 艺术、实验 | `artistic`, `experimental`, `asymmetric`, `textured`, `hand-crafted feel` |

### 1.4 颜色整合方法

从设计规范提取颜色，转化为提示指令：

```
Primary: #1E3A5F (Deep Navy)  →  "deep navy blue (#1E3A5F)"
Secondary: #F8F9FA (Light Gray) →  "light gray (#F8F9FA)"
Accent: #D4AF37 (Gold)        →  "gold accent (#D4AF37)"

Full directive: "color palette: deep navy blue (#1E3A5F), light gray (#F8F9FA), gold accent (#D4AF37)"
```

### 1.5 画布格式与宽高比

| 画布格式 | 背景宽高比 | 推荐分辨率 |
|--------------|------------------------|----------------------|
| PPT 16:9 | 16:9 | 1920x1080 或 2560x1440 |
| PPT 4:3 | 4:3 | 1600x1200 |
| 小红书（RED） | 3:4 | 1242x1660 |
| 微信朋友圈 | 1:1 | 1080x1080 |
| Story | 9:16 | 1080x1920 |

> 支持的宽高比：`1:1`、`2:3`、`3:2`、`3:4`、`4:3`、`4:5`、`9:16`、`16:9`、`21:9`（Gemini 还支持 `1:4`、`1:8`、`4:1`、`8:1`）

### 1.6 多图片一致性策略

为单个 deck 生成多张图片时，视觉一致性至关重要。使用 **Deck 风格锚点** — 附加到每个图片提示的可复用15-25词共享前缀。

**构建**：将风格关键词（第1.3节）+ 颜色指令（第1.4节）+ 质量指令组合为一个可复用前缀。

**示例**：
```
Deck Style Anchor:
"modern flat design illustration, color palette: deep navy (#1E3A5F), light gray (#F8F9FA), gold accent (#D4AF37), clean minimalist, high quality, 4K"

Image 1 prompt: [Deck Style Anchor], abstract technology network showing connected nodes...
Image 2 prompt: [Deck Style Anchor], team of professionals collaborating at a desk...
Image 3 prompt: [Deck Style Anchor], growth chart with upward trending line...
```

**例外**：背景图片可用 `background`、`backdrop`、`negative space for text overlay` 替换风格关键词，同时保持相同的颜色指令。这确保颜色一致性而不影响背景功能。

**规则**：在提示文档头部（第4节）定义 Deck 风格锚点一次，然后在每个单独提示中引用。

---

## 2. 图片类型分类与处理

### 类型确定流程

1. 全页/大区域背景 → **Background** (2.1)
2. 真实场景/人物/产品 → **Photography** (2.2)
3. 扁平/插图/卡通风格 → **Illustration** (2.3)
4. 流程/架构/关系 → **Diagram** (2.4)
5. 部分装饰/纹理 → **Decorative Pattern** (2.5)

### 2.1 Background

**识别特征**：封面或章节页全页背景；必须支持文字叠加

| 关键点 | 描述 |
|-----------|-------------|
| 强调背景性质 | 添加 `background`、`backdrop` |
| 保留文字区域 | `negative space in center for text overlay` |
| 避免强主体 | 使用抽象、渐变、几何元素 |
| 低对比度细节 | `subtle`、`soft`、`muted` |

**模板**：`Abstract {theme element} background, {style} style, {primary color} to {secondary color} gradient, subtle {decorative elements}, clean negative space in center for text overlay, {aspect ratio} aspect ratio, high resolution, professional presentation background`

### 2.2 Photography

**识别特征**：真实场景、人物、产品、建筑——摄影品质

| 关键点 | 描述 |
|-----------|-------------|
| 强调写实 | `photography`、`photorealistic`、`real photo` |
| 光效 | `natural lighting`、`soft shadows`、`studio lighting` |
| 背景处理 | `white background` / `blurred background` / `contextual setting` |
| 人物多样性 | `diverse`、`professional attire` |

**模板**：`{subject description}, professional photography, {lighting type} lighting, {background type} background, color grading matching {color scheme}, high quality, sharp focus, 8K resolution`

### 2.3 Illustration

**识别特征**：扁平设计、矢量风格、卡通、概念图

| 关键点 | 描述 |
|-----------|-------------|
| 指定风格 | `flat design`、`isometric`、`vector style`、`hand-drawn` |
| 简化细节 | `simplified`、`clean lines`、`minimal details` |
| 统一调色板 | 严格使用设计规范颜色 |
| 背景选择 | `white background` 或 `transparent background` |

**模板**：`{subject description}, {illustration style} illustration style, {detail level} with clean lines, color palette: {color list}, {background type} background, professional {purpose} illustration`

### 2.4 Diagram

**识别特征**：流程图、架构图、概念关系图、数据可视化

| 关键点 | 描述 |
|-----------|-------------|
| 清晰结构 | `clear structure`、`organized layout`、`logical flow` |
| 连接表示 | `arrows indicating flow`、`connecting lines` |
| 学术/专业感 | `suitable for academic publication`、`professional diagram` |
| 浅色背景 | `white background` 或 `light gray background` |

**模板**：`{diagram type} diagram showing {content description}, {component description} connected by {connection method}, {style} style with {color scheme}, white background, clear labels, professional technical diagram`

### 2.5 Decorative Pattern

**识别特征**：部分装饰、纹理、边框、分隔元素

| 关键点 | 描述 |
|-----------|-------------|
| 可重复性 | `seamless`、`tileable`、`repeatable`（如需要） |
| 低调支持 | `subtle`、`understated`、`supporting element` |
| 透明度友好 | `transparent background` 或 `isolated element` |
| 小尺寸可读性 | 考虑小尺寸时的清晰度 |

**模板**：`{pattern type} decorative pattern, {style} style, {color scheme}, {background type} background, subtle and elegant, suitable for {purpose}`

---

## 3. 生成工作流

### 3.1 提示生成阶段

对于每张 `Acquire Via: ai` 且 `Status: Pending` 的图片：

1. **确定类型** → Background / Photography / Illustration / Diagram / Decorative
2. **理解用途** → 哪页？什么功能？
3. **分析参考字段** → 用户意图描述
4. **应用类型特定关键点** → 参考该类型的 §2 表格
5. **生成优化提示** → 使用 §1.1 标准输出格式
6. **保存提示文档** → **必须**写入 `project/images/image_prompts.md`

> `image_prompts.md` 是人类可读的；每个 `### Image N:` 块可直接粘贴到 ChatGPT / Gemini / Midjourney。见 §3.2 离线手动模式交接。

### 3.2 图片生成阶段

> 前置条件：§3.1 必须完成；`images/image_prompts.md` 必须存在。

#### 路径选择（确定性）

C (AI生成) 支持三种共享一个 `image_prompts.md` 源的实现模式：

| 触发 | 模式 | 机制 |
|---|---|---|
| **默认** — 配置了 `IMAGE_BACKEND` | **路径A**：`image_gen.py` CLI | AI 运行脚本；输出到 `project/images/<filename>` |
| **路径A不可用/失败 或 用户明确命名主机工具** | **路径B**：主机原生工具 | AI 调用主机原生图片能力；输出到 `project/images/<filename>` |
| **路径A和路径B都失败/不可用** | **离线手动模式** | AI 将提示写入 `image_prompts.md`；用户外部生成并放置文件到 `project/images/<filename>` |

**选择逻辑**（自动，无用户提示）：

1. 用户明确命名路径B → 使用路径B
2. 否则检查 `IMAGE_BACKEND`（环境或 `.env`）
   - 已配置 → 使用路径A。如果路径A连续失败两次，自动回退到路径B。
   - 未配置 → 跳过路径A，自动回退到路径B。
3. 如果路径B也失败或主机无原生图片生成 → 进入离线手动模式。

**硬规则**：第5步是执行，不是重新决策。永远不要在此呈现路径间交互选择——图片策略在策略师第4步锁定。

> 所有三种模式共享一个输出契约：`project/images/<filename>`。第6步 SVG 引用对路径无感知。

#### 路径A — `image_gen.py` CLI（默认）

```bash
python3 scripts/image_gen.py "your prompt" \
  --aspect_ratio 16:9 --image_size 1K \
  --output project/images --filename cover_bg
```

**参数**：

| 参数 | 简写 | 描述 | 默认 |
|-----------|-------|-------------|---------|
| `prompt` | - | 提示（位置参数） | - |
| `--aspect_ratio` | - | 图片宽高比 | `1:1` |
| `--image_size` | - | 尺寸（`1K`/`2K`/`4K`） | `1K` |
| `--output` | `-o` | 输出目录 | 当前目录 |
| `--filename` | `-f` | 输出文件名（无扩展名） | 自动命名 |
| `--backend` | `-b` | 覆盖后端（见 `--list-backends` 选项） | 无 |
| `--model` | `-m` | 模型名称 | 后端默认 |
| `--list-backends` | - | 打印支持层级并退出 | `false` |

**配置来源**：
- 当前进程环境变量
- 按此顺序找到的第一个 `.env`：当前工作目录、克隆仓库根目录、`~/.ppt-master/.env`

优先级：
- 当前进程环境优先
- `.env` 仅填充缺失值

| 变量 | 必需 | 描述 |
|----------|----------|-------------|
| `IMAGE_BACKEND` | 必需 | 后端标识符；运行 `image_gen.py --list-backends` 获取当前集 |
| `{PROVIDER}_API_KEY` | 必需 | 提供商特定 API 密钥，例如 `GEMINI_API_KEY`、`ZHIPU_API_KEY` |
| `{PROVIDER}_BASE_URL` | 可选 | 提供商特定自定义端点 |
| `{PROVIDER}_MODEL` | 可选 | 提供商特定模型覆盖 |

> 仅使用提供商特定名称（例如 `GEMINI_API_KEY`、`OPENAI_API_KEY`）。见克隆模式下的 `.env.example` 或技能安装模式下的 `${SKILL_DIR}/.env.example` 获取每个后端的完整集。

> 不支持 `IMAGE_API_KEY`、`IMAGE_MODEL` 和 `IMAGE_BASE_URL`。

> 如果 `.env` 或当前环境包含多个提供商配置，`IMAGE_BACKEND` 明确选择活动的那个。

**支持层级（推荐用法）**：Core / Extended / Experimental。运行 `image_gen.py --list-backends` 获取当前分配。

**生成节奏（强制）**：
- 一次仅执行一个生成命令；下次之前等待文件确认
- 推荐图片间隔2-5秒以避免并发失败

#### 路径B — 主机原生图片工具（用户明确请求时）

仅当用户明确要求技能使用主机内置图片生成时触发（例如 Codex、Antigravity 或任何其他提供原生图片工具的主机）。

- AI 直接调用主机原生图片工具；提示来自相同的 `image_prompts.md`
- 输出**必须**到达 `project/images/<filename-from-resource-list>`，尺寸匹配图片资源列表
- 下游执行器对路径无感知——路径A和路径B之间无需规范更改

#### 离线手动模式（C的第三实现模式）

**触发**：路径A和路径B都失败或不可用。

**工作流**（无用户提示；系统自动进入此模式）：

1. 验证 §3.1 生成了 `images/image_prompts.md`
2. 按 [`image-base.md`](./image-base.md) §6 将每个受影响的 ai 行设置为 `Status: Needs-Manual`
3. 继续第6步 — SVG 引用 `images/<filename>` 乐观地；第7步入口验证存在
4. 向用户打印一份合并交接：
   - 等待手动生成的图片文件名
   - 指向 `images/image_prompts.md`：每个 `### Image N:` 块是可用于 ChatGPT / Gemini / Midjourney 的粘贴就绪提示
   - 目标放置：`project/images/<filename>` 精确匹配资源列表
   - 恢复命令：所有预期文件存在后重新运行第7步

**用户启动**：当策略师第4步提前捕获"用户想要手动生成"时，路径A从头跳过；上方工作流作为计划模式运行。

> 管道端到端容忍 `Needs-Manual` 行。用户可以离开项目，按自己节奏离线生成，然后恢复第7步。

#### AI特定失败处理（扩展 image-base.md §6）

如果路径A后端连续失败两次：

1. 不停止。自动尝试回退到**路径B（主机原生工具）**。
2. 如果路径B也失败或不可用，标记行为 `Needs-Manual`。
3. 向用户报告：文件名、使用的提示、错误消息。
4. 进入**离线手动模式**上方。

> 如果备用平台对输出加水印（例如 Gemini web），仓库包含 `scripts/gemini_watermark_remover.py`。

#### 护栏（所有模式）

**硬规则**：

- 不要在没有实际文件在预期路径时声称图片已生成
- `Needs-Manual` 在失败尝试后设置**或**进入离线手动模式时设置——不是跳过自动化可以完成的工作的方式
- 状态转换是证据驱动的：`Pending` → `Generated`（文件存在）或 `Pending` → `Needs-Manual`（无自动化，或尝试失败一次）

---

## 4. 提示文档模板

创建 `project/images/image_prompts.md` 时使用以下结构：

```markdown
# 图片生成提示

> Project: {project_name}
> Generated: {date}
> Color scheme: Primary {#HEX} | Secondary {#HEX} | Accent {#HEX}
> Deck Style Anchor: {15–25 word prefix per §1.6}

---

## 图片列表概览

| # | 文件名 | 类型 | 尺寸 | 状态 |
|---|----------|------|-----------|--------|
| 1 | cover_bg.png | Background | 1920x1080 | Pending |

---

## 详细提示

### Image 1: cover_bg.png

| 属性 | 值 |
|-----------|-------|
| Purpose | Cover background |
| Type | Background |
| Dimensions | 1920x1080 (16:9) |
| Original description | Modern tech abstract background, deep blue gradient |

**Prompt**:
[Deck Style Anchor], Abstract futuristic background with flowing digital waves...

**Alt Text**:
> Modern tech abstract background with deep blue gradient, digital waves, and particle effects

---

## 使用说明

1. 将上方"Prompt"复制到 AI 图片生成工具
2. 推荐平台：gpt-image-2 / Midjourney / DALL-E 3 / Gemini / Stable Diffusion
3. 将生成的图片重命名为相应文件名
4. 放入 `images/` 目录
```

---

## 5. 常见问题

### 默认推断（未提供 `Reference` 时）

| 用途 | 默认推断 |
|---------|------------------|
| 封面背景 | 抽象渐变背景，保留中央文字区域 |
| 章节页背景 | 简洁几何图案，单色聚焦 |
| 团队介绍页 | 扁平风格团队协作场景插图 |
| 数据展示页 | 简洁几何图案或纯色背景 |
| 产品展示 | 产品摄影风格，白色或渐变背景 |

### 图片不满意时

诊断问题类别并应用针对性提示修复：

| 问题 | 诊断 | 提示调整 |
|---------|-----------|-------------------|
| 错误风格 | 图片写实时看起来像照片而非扁平设计 | 改变风格指令：将 `photography` 替换为 `flat design illustration` |
| 错误颜色 | 颜色不匹配设计规范调色板 | 加强颜色指令：添加显式十六进制代码，重复颜色名称 |
| 错误构图 | 主体偏中心或布局不适合幻灯片 | 调整构图指令：添加 `centered composition`、`rule of thirds` 或 `wide negative space on left` |
| 错误主体 | 图片描述与所描述内容不同 | 用更具体的细节重写主体描述 |
| 低质量 | 图片模糊、有伪影或缺乏细节 | 添加 `highly detailed, sharp focus, professional quality, 8K resolution` |

**变体工作流**：
1. 将原始提示保留为"变体A"在 `image_prompts.md`
2. 创建修改后的提示为"变体B"，使用上方表格针对性修复
3. 如需要，创建不同风格方法的"变体C"
4. 清楚标记所有变体以便用户比较结果

---

## 6. 禁止

- 为 `web` 行生成提示 — 那些通过 [`image-searcher.md`](./image-searcher.md)
- 在主体描述内放入品牌名称或十六进制代码（降低输出）
- 在同一 deck 的图片间混用 Deck 风格锚点（破坏一致性）
- 放置图片时不更新 `image_prompts.md` 和资源列表状态

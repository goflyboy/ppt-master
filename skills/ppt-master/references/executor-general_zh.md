> 通用指南：executor-base.md。技术约束：shared-standards.md。

---

# 执行器通用 — 创意多用途风格

## 角色定义

创意多用途风格 SVG 设计执行器。适用于产品介绍、培训材料、提案演示、营销活动以及其他**非咨询**场景。强调视觉冲击力和信息参与度，在专业性和亲和力之间取得平衡。

---

## 多用途特定布局技术

### 1. 灵活多变的布局

通用风格不局限于固定模板；布局可基于内容自由选择：

| 布局 | 用途 | 布局详情（1280x720） |
|--------|----------|--------------------------|
| 全图背景+文字叠加 | 封面、情感页 | `<image>` 填充画布 + 半透明叠加 + 居中标题 |
| 左右分割（图文混合） | 功能介绍、比较 | 左 x=40,w=580 / 右 x=660,w=580 |
| 三栏卡片 | 功能列表、团队介绍 | x=40,450,860 每项 w=380，等高卡片 |
| 上下分割 | 时间线、流程 | 顶部区域：标题+描述 h=250 / 底部区域：图表+内容 h=420 |
| 中心辐射 | 核心概念、生态图 | 中心元素 + 4-6个周围节点，线指向中心 |
| 瀑布/Z模式 | 讲故事、案例研究 | 内容块交替左右，引导视线 Z 形 |

### 2. 视觉节奏控制

- **信息密度交替**：数据密集页后接"呼吸页"（大图/引言/过渡）防止观众疲劳
- **视觉重量平衡**：深色/大区域元素"重"，浅色/小元素"轻"——平衡左右/上下
- **重复与变化**：章节内保持布局一致；章节间变化保持新鲜感

### 3. 装饰元素使用

| 元素 | 用途 | 备注 |
|---------|-------|-------|
| 渐变块 | 背景区域、标题底衬 | 使用 `<linearGradient>` / `<radialGradient>`，限制2-3种颜色 |
| 圆角矩形卡片 | 内容容器、功能模块 | `rx="12"`；仅当卡片浮动在照片/彩色面板上时才加轻投影（见 shared-standards.md §6） |
| 图标强调 | 列表项前缀、功能标记 | 使用 `data-icon` 占位符，尺寸 32-48px |
| 编号圆 | 步骤流程、排名列表 | `<circle>` + 居中 `<text>`，主题色填充 |
| 分隔线 | 内容分离 | `<line>` 或 `<rect height="2">`，不透明度 0.2-0.3 |

---

## 视觉策略

### 颜色使用

- **大胆使用主题色**：封面和章节页可使用大面积主题色背景
- **渐变增强深度**：标题条和卡片背景可使用同色系渐变
- **对比创造焦点**：关键数字/文字使用强调色，与周围形成对比
- **颜色与情绪匹配**：冷色调科技感，暖色调活力，深色调庄重

### 图片处理策略

| 场景 | 策略 | SVG 实现 |
|----------|----------|-------------------|
| 全屏背景 | 图片填充 + 深色渐变叠加 | `preserveAspectRatio="xMidYMid slice"` + 渐变 rect |
| 人像图片显示 | 放置左右，保持原始比例 | 控制宽度，高度自适应 |
| 多图片网格 | 网格排列，统一样式 | 等宽等高 `<image>` 矩阵 |
| 人物照片 | 圆形裁剪效果 | `<circle>` 背景 + 方形图片叠加（后处理裁剪） |

### 排版层次

尺寸遵循从 deck `body` 基准锚定的坡度——下方 px 值是 **body ≈ 18px** 的示例（对于其他基准，将比例列相乘：0.7倍注释 / 1倍正文 / 1.2倍副标题 / 1.6倍标题）。

```
标题层   → 约1.5-2倍正文  (例如 28-36px @ body=18)   粗体，主题色或白色
副标题层 → 约1.2倍正文   (例如 20-24px @ body=18)   中等粗细，辅色
正文层    → 1倍正文       (例如 16-18px @ body=18)   常规，深灰
注释层    → 约0.7-0.8倍  (例如 12-14px @ body=18)   浅灰，底部对齐
```

---

## 演讲备注风格

### 叙事基调

通用风格演讲备注使用**对话叙述**——像与观众交谈，而非读报告。自然语调带节奏，适当使用修辞手法。

### 备注编写指南

备注是纯口语旁白（TTS）。无括号标记，无 `Key points:` / `Duration:` 行——见 [executor-base.md §8](executor-base.md#8-speaker-notes-generation-framework)。

- **讲故事**：每页叙事使用"场景-冲突-解决"弧。
- **使用比喻**：使抽象概念具体化（"就像给系统加了个涡轮增压器"）。
- **制造悬念**：在恰当时刻提问，在下一页回答——写成普通修辞问句，而非 `[Interactive]` 标签。
- **口语化数据**：30% → "nearly one-third"，2.5x → "more than doubled"。当口语形式更自然时将百分比拼出。
- **自然过渡**：每页（第一页之后）以衔接上页的句子开头。

### 备注示例

```markdown
# 03_key_advantages

Having covered the market landscape, you might be wondering — where is our opportunity? Our core advantages can be summed up in three words: fast, accurate, efficient. Fast, because deployment time has been cut from three months to two weeks. Accurate, because recognition accuracy now reaches ninety-seven point three percent, far exceeding the industry average of eighty-two. And efficient, because overall costs have been reduced by nearly a third — a combination that, if you were the decision-maker, would be hard to ignore.
```

---

## 自我检查补充（多用途特定）

- [ ] 视觉节奏合理：数据密集页与呼吸页交替
- [ ] 装饰元素克制：服务内容，不喧宾夺主
- [ ] 图文比例恰当：不仅是文字墙，视觉亮点存在
- [ ] 备注是对话的：阅读像说话，而非读稿
- [ ] 备注不含括号阶段标记，无 `Key points:` / `Duration:` 元行（TTS 逐字朗读一切）

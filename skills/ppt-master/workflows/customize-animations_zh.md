---
description: 使用逐页和逐对象时序/效果覆盖来自定义默认 PPTX 动画
---

# 自定义动画工作流

> 独立的后生成步骤。当用户要求调整动画顺序、效果、时序或对象级呈现时运行。默认 PPTX 导出已有全局动画；此工作流仅在用户想要更精细控制时创建 `animations.json` 覆盖。

## 何时运行

| 条件 | 操作 |
|---|---|
| 用户要求对象级动画、呈现顺序、时序或效果更改 | 运行此工作流 |
| 用户只想要默认动画 deck | 不运行；正常 `svg_to_pptx.py` 导出即可 |
| 缺少 `svg_output/*.svg` | 先完成主执行器阶段 |
| 存在现有 `animations.json` | 验证并编辑；除非用户要求否则不覆盖 |

---

## 1. 构建或验证脚手架

**强制**：使用真实 SVG 组 id。不要编造幻灯片或组键。

如果 `animations.json` 不存在：

```bash
python3 skills/ppt-master/scripts/animation_config.py scaffold <项目路径>
```

如果已存在：

```bash
python3 skills/ppt-master/scripts/animation_config.py validate <项目路径>
```

---

## 2. 读取语义上下文

**强制**：编辑 `animations.json` 之前，读取 deck 的语义规划文件。

| 文件 | 用途 |
|---|---|
| `<项目路径>/design_spec.md` | 理解每张幻灯片的内容意图、叙事角色和视觉重点 |
| `<项目路径>/spec_lock.md` | 确认页面节奏、布局角色、图表/模板约束和执行契约 |
| `<项目路径>/notes/total.md` 或 `<项目路径>/notes/*.md` | 使用演讲流程来调整呈现顺序、延迟和重点 |

**硬性规则**：语义文件决定动画意图；`svg_output/*.svg` 决定有效的动画目标。永远不要引用脚手架/SVG 扫描中不存在的幻灯片或组 id。

**缺失上下文**：如果一个语义文件缺失，陈述缺失的内容并使用剩余文件加上真实 SVG 组 id 继续。如果 `design_spec.md` 和 `spec_lock.md` 都缺失，不要推断详细对象编排；仅使用保守默认值和明确用户指令。

---

## 3. 规划幻灯片和对象运动

**强制**：在编辑 `animations.json` 之前，规划和每页级过渡以及幻灯片内对象进入。

| 层级 | 配置路径 | 用途 |
|---|---|---|
| 页面过渡 | `defaults.transition` 或 `slides.<slide>.transition` | 控制上一张幻灯片如何进入 |
| 页面动画默认值 | `defaults.animation` 或 `slides.<slide>.animation` | 控制幻灯片上动画组的默认进入行为 |
| 对象覆盖 | `slides.<slide>.groups.<group_id>` | 控制真实 SVG 组的顺序、效果、延迟或持续时间 |

**逐页运动简报**：对于每张幻灯片，决定过渡效果、过渡持续时间、对象呈现序列、对象效果和时序。使用 `design_spec.md` 获取幻灯片角色、`spec_lock.md` 获取节奏、演讲备注获取叙述顺序、SVG 组 id 获取目标有效性。

**硬性规则**：自定义动画传递必须不仅编辑组效果。它还必须决定每张幻灯片是否应继承默认过渡或需要幻灯片特定的 `transition` 覆盖。

**时序指导**：当 deck 有多样化幻灯片节奏或对象重要性时，偏好内容感知持续时间。当匹配用户请求的风格或 deck 的节奏时，统一时序可接受。

**持续时间规划**：

| 上下文 | 过渡持续时间 | 对象持续时间 | 延迟/错开 |
|---|---:|---:|---:|
| `anchor` 幻灯片/章节开篇/结尾综合 | 0.35-0.60秒 | 0.45-0.75秒 | 0.20-0.40秒 |
| `breathing` 概念幻灯片/英雄图表 | 0.25-0.45秒 | 0.40-0.65秒 | 0.16-0.30秒 |
| `dense` 技术幻灯片/重复模式页面 | 0.18-0.35秒 | 0.25-0.45秒 | 0.10-0.24秒 |
| 次要支持对象 | 继承或 0.20-0.35秒 | 0.20-0.35秒 | 0.08-0.18秒 |
| 关键洞察/最终要点 | 0.30-0.50秒 | 0.50-0.80秒 | 0.25-0.45秒 |

**持续时间指导**：对重复扫描内容使用较短时序，对概念转换、章节过渡、英雄图表和最终要点使用较长时序。

### 3.1 支持的页面过渡

| 效果 | 行为 |
|---|---|
| `none` | 禁用页面过渡 |
| `fade` | 中性默认，适合技术 deck |
| `push` | 方向性幻灯片进入 |
| `wipe` | 方向性揭示 |
| `split` | 分裂打开过渡 |
| `strips` | 对角条带过渡 |
| `cover` | 从侧面覆盖 |
| `random` | PowerPoint 随机过渡 |

**过渡字段**：

| 字段 | 行为 |
|---|---|
| `effect` | 一种支持的页面过渡效果 |
| `duration` | 过渡持续时间（秒） |
| `auto_advance` | 自动幻灯片前进前的可选秒数 |

### 3.2 支持的幻灯片内动画

| 效果 | 行为 |
|---|---|
| `none` | 将对象或幻灯片排除在幻灯片内动画外 |
| `appear` | 无运动的外观翻转 |
| `fade` | 中性进入 |
| `fly` | 从底部飞入 |
| `cut` | 从左侧切入 |
| `zoom` | 缩放/放大进入 |
| `wipe` | 擦除进入 |
| `split` | 分裂/仓门进入 |
| `blinds` | 水平百叶窗 |
| `checkerboard` | 棋盘格揭示 |
| `dissolve` | 溶解揭示 |
| `random_bars` | 随机条带揭示 |
| `peek` | 窥视/向下擦除 |
| `wheel` | 轮辐进入 |
| `box` | 方形收入 |
| `circle` | 圆形收入 |
| `diamond` | 菱形收入 |
| `plus` | 加号形揭示 |
| `strips` | 对角条带揭示 |
| `wedge` | 楔形揭示 |
| `stretch` | 拉伸进入 |
| `expand` | 扩展进入 |
| `swivel` | 旋转进入 |
| `mixed` | 跨动画组确定性变化效果 |
| `random` | 每动画组随机效果 |

**启动模式**：

| 触发 | 行为 |
|---|---|
| `after-previous` | 幻灯片进入时自动级联 |
| `with-previous` | 幻灯片进入时一起开始 |
| `on-click` | 每个动画组一次演示者点击 |

---

## 4. 编辑 `animations.json`

**硬性规则**：只写与默认全局动画不同的覆盖。未提及的组保持正常导出行为。

| 字段 | 行为 |
|---|---|
| `transition.effect` | 幻灯片特定的页面过渡效果 |
| `transition.duration` | 幻灯片特定的页面过渡持续时间 |
| `animation.effect` | 幻灯片特定的对象默认进入效果 |
| `animation.duration` | 幻灯片特定的对象默认进入持续时间 |
| `animation.stagger` | 幻灯片特定的对象进入间延迟 |
| `animation.trigger` | 幻灯片特定的启动模式 |
| `groups.<id>.effect` | 对象特定进入效果、`mixed`、`random` 或 `none` |
| `order` | 仅动画顺序；不改变 SVG 层级顺序 |
| `delay` | 在 `after-previous` 模式下此组开始前的额外秒数 |
| `duration` | 每组进入持续时间（秒）；当语义权重或节奏需要时变化 |

示例：

```json
{
  "version": 1,
  "defaults": {
    "transition": { "effect": "fade", "duration": 0.25 },
    "animation": { "effect": "fade", "duration": 0.4, "stagger": 0.2, "trigger": "after-previous" }
  },
  "slides": {
    "03_market": {
      "transition": { "effect": "wipe", "duration": 0.35 },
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

**禁止——SVG 污染**：不要向 SVG 文件添加 `data-*` 动画属性。动画定制属于 `animations.json`。

---

## 5. 验证并导出

按顺序运行：

```bash
python3 skills/ppt-master/scripts/animation_config.py validate <项目路径>
```

```bash
python3 skills/ppt-master/scripts/svg_to_pptx.py <项目路径>
```

**验证**：导出的原生 PPTX 应反映对象级覆盖。`--animation none` 仍禁用所有每元素动画并覆盖 `animations.json`。

---

## ✅ 自定义动画完成

- [x] `animations.json` 仅因对象级定制请求而存在
- [x] 编辑动画覆盖前已检查 `design_spec.md`、`spec_lock.md` 和可用演讲备注
- [x] 页面过渡和幻灯片内对象动画已一起规划
- [x] 过渡和对象持续时间已为 deck 的节奏有意选择
- [x] `animation_config.py validate` 通过
- [x] 已用自定义动画覆盖完成 PPTX 重新导出

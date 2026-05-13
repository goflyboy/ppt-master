> 路径特定行为见 [`image-generator.md`](./image-generator.md) 和 [`image-searcher.md`](./image-searcher.md)。

# 图片获取通用参考

两个获取路径的共享基线。路径特定行为住在路径自己的参考中。

---

## 1. 触发条件

当至少一行资源列表有 `Acquire Via: ai` 或 `Acquire Via: web` 时激活。`user` / `placeholder` 行跳过。

| 模式 | 触发 |
|---|---|
| 管道内 | `generate-ppt` 工作流，存在图片行 |
| 独立 | 针对现有项目直接请求 |

---

## 2. 图片资源列表格式

在 `design_spec.md §VIII` 定义。状态枚举：见 [`svg-image-embedding.md`](svg-image-embedding.md)。

| 文件名 | 尺寸 | 用途 | 类型 | 获取方式 | 状态 | 参考 |
|---|---|---|---|---|---|---|
| cover.png | 1280x720 | 封面背景 | Background | `ai` | Pending | Modern tech abstract, deep blue gradient #0A2540 |
| team.jpg | 800x600 | 团队照片 | Photography | `web` | Pending | 现代办公室中的多元化工程团队 |

**每个非跳过行必需**：`Acquire Via`、`Status`、`Reference`。

---

## 3. 路径调度

对于每行 `Status: Pending`：

| 获取方式 | 加载参考 | 运行 | 成功状态 |
|---|---|---|---|
| `ai` | [`image-generator.md`](./image-generator.md) | `image_gen.py` | `Generated` |
| `web` | [`image-searcher.md`](./image-searcher.md) | `image_search.py` | `Sourced` |
| `user` | — | — | （已是 `Existing`） |
| `placeholder` | — | — | （已是 `Placeholder`） |

> 惰性加载：全-`web` deck 从不读取 `image-generator.md`，反之亦然。

---

## 4. 分析阶段

处理任何行之前：

1. `read_file <项目路径>/design_spec.md` — 提取配色方案、画布格式、目标受众
2. 按 `Acquire Via` 将资源列表行分组
3. 确认 `project/images/` 存在

---

## 5. 验证阶段

所有行达到终止状态后：

- 每个非跳过行在 `project/images/<filename>` 有文件，或标记为 `Needs-Manual`
- 无 `Pending` 行残留
- 当处理 ≥1 个 ai 行时 `image_prompts.md` 存在
- 当处理 ≥1 个 web 行时 `image_sources.json` 存在；每个条目 `license_tier ∈ {no-attribution, attribution-required}`

> `Needs-Manual` 是 ai 行的合法终止状态 — 第7步入口等待用户放置文件。见 [`image-generator.md`](./image-generator.md) §3.2 离线手动模式。

---

## 6. 失败处理

**硬规则**：获取失败不得中止管道。

1. 尝试一次
2. 在可恢复失败（网络、无候选项、许可拒绝、速率限制）时，用扩展参数重试一次
3. 第二次失败时，设置 `Status: Needs-Manual`，在对话中记录原因，继续
4. 阶段完成后，向用户汇总所有 `Needs-Manual` 行 — 列出文件名、提示所在位置（ai 行的 `images/image_prompts.md`），以及放置生成文件的位置（`project/images/<filename>`）

`Needs-Manual` 也是**离线手动模式**的入口状态（未配置 `IMAGE_BACKEND`，无主机原生图片工具使用）。受影响的 ai 行从头标记 `Needs-Manual` 而无失败尝试 — 见 [`image-generator.md`](./image-generator.md) §3.2。

路径特定重试策略（提供商链、后端链）住在路径自己的参考中。

---

## 7. 署名 — 单一事实来源

许可/署名数据仅存在于 `project/images/image_sources.json`。

**禁止 — 其他地方的署名**：

- `notes/*.md`（TTS 会在音频导出中朗读）
- `total.md`（被拆分然后覆盖）
- SVG `<title>` / `<desc>`（被 `svg_to_pptx.py` 剥离）
- 单独的"图片署名"附录幻灯片（单页分享时丢失）

执行器按幻灯片读取清单并在需要时呈现内联署名 — 见 [`executor-base.md`](./executor-base.md) §6.1 和 [`image-searcher.md`](./image-searcher.md) §7。

---

## 8. 与策略师交接

`Reference` 字段是**意图**，不是查询。策略师写自由形式意图；接收角色翻译。

| ✅ 意图 | ❌ 预处理 |
|---|---|
| `"Modern office with diverse team collaborating on laptops, natural lighting"` | `"team office light"` |
| `"Abstract digital waves, deep navy gradient #0A2540"` | `"use openverse, search 'waves'"` |

---

## 9. 与执行器交接

执行器消费资源列表加上：

| 产物 | 路径 | 用途 |
|---|---|---|
| 图片文件 | `project/images/*.{jpg,png,webp}` | `<image>` 引用 |
| 清单 | `project/images/image_sources.json` | 每个已获取图片的 `license_tier` |

执行器不调用 `image_gen.py` / `image_search.py`。

---

## 10. 任务完成检查点

```markdown
## ✅ 图片获取阶段完成
- [x] {N} 行处理（`ai`：{a} / `web`：{b}）
- [x] {a} `Generated`，{b} `Sourced`，{c} `Needs-Manual`
- [x] image_prompts.md / image_sources.json 已写入
- [ ] **下一步**：自动继续执行器阶段
```

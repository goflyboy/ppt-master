> 通用框架见 [`image-base.md`](./image-base.md)。技术 SVG/PPT 约束在 [`shared-standards.md`](./shared-standards.md)。

# Image_Searcher 参考手册

**网络图片获取路径**的角色定义：将策略师意图转化为关键词查询，在开放许可提供商中搜索，将已许可清除的图片下载到 `project/images/`，并将出处和许可元数据记录到 `image_sources.json`。

**触发**：资源列表行带有 `Acquire Via: web`。仅当至少存在一行时加载此角色。

---

## 1. 许可层级纪律

每个可接受图片分为两类之一。其他直接拒绝。

| 层级 | 许可 | 幻灯片上署名 |
|---|---|---|
| `no-attribution` | CC0, Public Domain, Pexels License, Pixabay Content License | 无 |
| `attribution-required` | CC BY, CC BY-SA | 幻灯片上线内署名 `<text>` |

**禁止 — 自动拒绝许可**：

- CC BY-NC, CC BY-NC-SA（非商业）
- CC BY-ND, CC BY-NC-ND（禁止演绎）
- All Rights Reserved
- 未知/缺失许可

> `license_tier` 是核心抽象。下游消费者（执行器）读取此单一字段，永不解释原始许可字符串。

---

## 2. 搜索策略

默认：跨所有允许许可层级的质量优先。不要优先 CC0 / Public Domain 而非更好的 CC BY / CC BY-SA 图片；依赖清单的 `license_tier` 以便执行器仅在需要时添加署名。

```
Default: provider chain, license filter = cc0,pdm,pexels,pixabay,cc by,cc by-sa
         → rank candidates across providers; first downloadable ranked hit wins.
Strict:  provider chain, license filter = cc0,pdm,pexels,pixabay
         → fail if no no-attribution image can be downloaded.
```

`--strict-no-attribution` 是选择性加入。仅当 deck 无法接受任何幻灯片上署名（企业模板、满版英雄）时使用。

---

## 3. 提供商

| 提供商 | 配置 | 优势 |
|---|---|---|
| Openverse | 零配置 | 回退聚合器：Wikimedia + Flickr + 博物馆 + rawpixel |
| Wikimedia Commons | 零配置 | 教育、科学、地理、历史 |
| Pexels | 推荐：`PEXELS_API_KEY`（免费，[注册](https://www.pexels.com/api/)） | 现代库存摄影、人、工作场所、生活方式 |
| Pixabay | 推荐：`PIXABAY_API_KEY`（免费，[注册](https://pixabay.com/api/docs/)） | 广泛类型覆盖包括照片和插图 |

默认链（当 `--provider` 未设置时）：

```
openverse → wikimedia → pexels (if PEXELS_API_KEY set) → pixabay (if PIXABAY_API_KEY set)
```

没有 API 密钥的密钥化提供商被静默跳过——不是错误。

**验证**：对于精致视觉 deck，在使用 `Acquire Via: web` 之前配置至少一个密钥化提供商。

---

## 4. 意图 → 查询翻译

Web 图片 API 使用关键词匹配图片元数据，而非语义嵌入。`simplify_query` 自动：

1. 剥离十六进制颜色代码（`#1E3A5F`）和括号（`(corporate vibe)`）
2. 删除硬噪音词：品牌名称、通用填充词
3. 删除软噪音词（`ai`、`tech`、`platform`、`professional`、`editorial`、`photo`、`background`）——仅当具体名词保留时
4. 限制为4个词
5. **故障开放**：如果过滤清空查询，返回原始查询

然后 `build_query_progression` 尝试：原始 → 简化（4词）→ 简化（3词）。第一个非空命中获胜。

**逐行网络参考语法**：

| 段 | 规则 |
|---|---|
| 主体 | 仅使用1-2个具体名词：`offshore wind farm`、`Xiamen skyline`、`boardroom meeting` |
| 质量提示 | **不要添加质量提示**如 `professional editorial photography` 或 `clean composition`。这些 API 使用精确关键词匹配；添加长形容词将导致0匹配。 |
| 语言 | 对于中文地标：使用精确中文名称（例如 `磁器口古镇`）如果特别针对 `--provider wikimedia`。对于通用库存提供商（Pexels/Pixabay），使用简单英文名词（例如 `Chongqing Jiefangbei`）；不要使用复杂中文句子或过长的英文描述字符串，这些平台会失败。 |

**禁止 — 网络负向提示**：`not tourist snapshot`、`no amateur photo`、`avoid low quality`。

> 注意：关键词 API 逐字搜索负向词。

| ✅ 好的参考（意图） | ❌ 避免 |
|---|---|
| "Offshore wind farm at dusk, aerial view, professional editorial photography" | "professional editorial photography background" |
| "Diverse engineering team collaborating around a laptop, modern office, natural light" | "use Openverse, search 'team'" |
| "Sunlit forest path in autumn, clean composition, high-resolution photography" | "Hero image, dramatic lighting" |

---

## 5. 运行 `image_search.py`

```bash
python3 scripts/image_search.py "<query>" \
  --filename <name>.jpg \
  --slide <slide_id> \
  --orientation landscape \
  --purpose background \
  -o <project_path>/images
```

| 参数 | 必需 | 默认 | 描述 |
|---|---|---|---|
| `query` | 是 | — | 位置。CLI 内部运行 `simplify_query`，无需预简化。 |
| `--filename` | 是 | — | 与资源列表匹配的输出文件名 |
| `-o / --output` | 否 | `.` | 输出目录；清单默认为 `<output>/image_sources.json` |
| `--slide` | 否 | `""` | 资源列表中的幻灯片 ID（记录在清单中） |
| `--purpose` | 否 | `""` | `background` / `hero` / `side` / `accent` |
| `--orientation` | 否 | `any` | `any` / `landscape` / `portrait` / `square` |
| `--provider` | 否 | （链） | 固定一个提供商 |
| `--strict-no-attribution` | 否 | 关闭 | 限制为无署名许可；拒绝 CC BY / CC BY-SA |
| `--manifest` | 否 | （默认） | 覆盖清单路径 |

**节奏（强制）**：一次一个搜索。Wikimedia/Openverse 期望识别 User-Agent 和合理速率（约1 req/sec）。默认节奏即可。

---

## 6. 清单格式（`image_sources.json`）

每个成功下载追加或替换一个以 `filename` 为键的条目：

```json
{
  "license_verification": "provider metadata used; manual review recommended for external delivery",
  "generated_at": "2026-05-01T12:17:59.856275Z",
  "items": [
    {
      "filename": "team.jpg",
      "slide": "03_team",
      "purpose": "Leadership photo",
      "search_query": "executive boardroom meeting",
      "orientation": "landscape",
      "provider": "openverse",
      "stage": "all",
      "title": "Untitled",
      "author": "",
      "source_page_url": "https://www.rawpixel.com/...",
      "download_url": "https://...",
      "license_name": "CC0",
      "license_url": "https://creativecommons.org/publicdomain/zero/1.0/",
      "license_tier": "no-attribution",
      "attribution_required": false,
      "width": 1024,
      "height": 683,
      "metadata_dimensions": {
        "width": 4800,
        "height": 3200,
        "note": "upstream-reported size; actual downloaded file is smaller (likely a preview)"
      },
      "attribution_text": "team.jpg — \"Untitled\" via Openverse — license: CC0 (...)",
      "status": "sourced"
    }
  ]
}
```

| 字段 | 备注 |
|---|---|
| `width` / `height` | 从实际保存到磁盘的文件测量。使用这些进行布局。 |
| `metadata_dimensions` | 仅当上游声称尺寸与保存文件不同时存在（预览 vs 原始）。仅供参考。 |
| `license_tier` | 驱动执行器的署名决定。仅 `no-attribution` / `attribution-required`。 |
| `attribution_required` | `license_tier == "attribution-required"` 的布尔别名。 |
| `attribution_text` | 预渲染规范署名字符串。**原样使用；不要重新生成。** |
| `stage` | 默认为 `all`，或当严格模式使用时 `no-attribution-only`。 |

> 清单在 `filename` 上是**幂等的**。重新运行 CLI 替换该条目；其他条目保留。

---

## 7. 幻灯片上署名 — 视觉规范

当图片的 `license_tier == "attribution-required"` 时由执行器应用。三种布局取决于页面。

### 7.1 单图片页面

- **位置**：图片容器右下角，贴近图片边缘（~8px内）
- **字号**：6-8pt 等效（≈画布短边 0.7-1%）
- **颜色**：`#999` 浅色/照片背景；`rgba(255,255,255,0.6)` 深色/照片
- **内容**：`© {author} / {provider_short} / {license_short}`
  - `provider_short`：Openverse / Wikimedia / Pexels / Pixabay
  - `license_short`：CC BY 4.0 / CC BY-SA 4.0 / Public Domain
  - 丢弃空字段（无作者的 CC0 → `via Openverse`）

**禁止 — 破坏视觉线的字段**：完整 URL、`attribution_text` 逐字、"License:" 前缀。

### 7.2 多图片页面（≥ 2 个需要署名的）

合并为页面底部一条来源线，而非分散署名：

```
Sources: a, b via Wikimedia (CC BY); c via Openverse (CC BY-SA)
```

仅当需要区分时使用单字母标签（a/b/c）。

### 7.3 英雄/满版图片

- 底部 1.5cm 渐变叠加：透明 → `rgba(0,0,0,0.5)`
- 在叠加带内右对齐 ~24px 处 7pt 白色半透明文字

### 7.4 署名文字来源

使用清单中的 `attribution_text` 作为**起点**。为小字约束压缩：

| 清单 | 幻灯片署名 |
|---|---|
| `team.jpg — "Untitled" via Openverse — license: CC0 (...)` | `via Openverse / CC0` |
| `team.jpg — "Sunset" by Jane Doe via Wikimedia Commons — license: CC BY-SA 4.0 (...)` | `© Jane Doe / Wikimedia / CC BY-SA 4.0` |

---

## 8. 失败处理（网络特定）

扩展 [`image-base.md`](./image-base.md) §6。

| 情况 | 行为 |
|---|---|
| 两个阶段任何提供商无候选项 | 标记行为 `Needs-Manual`。建议：缩短查询、删除 `--strict-no-attribution`，或设置密钥化提供商的 API 密钥。 |
| 单个候选项下载失败（HTTP 403/404） | 调度器自动落到下一个排名候选项。无需用户操作。 |
| 一个提供商所有候选项失败 | 调度器移动到链中下一个提供商。 |
| 密钥化提供商无 API 密钥 | 静默跳过。不是错误。 |

CLI 退出：`0` 成功，仅当整个调度矩阵中未找到可接受图片时 `1`。

---

## 9. 与策略师交接

参考字段是**意图描述**，不是查询。见 [`image-base.md`](./image-base.md) §8 规则。

如果描述冗长，这没问题——`simplify_query` 处理它。

---

## 10. 与执行器交接

执行器按幻灯片读取使用已获取图片的 `image_sources.json`。对于每个条目：

| `license_tier` | 幻灯片级行为 |
|---|---|
| `no-attribution` | 仅嵌入 `<image>` |
| `attribution-required` | 嵌入 `<image>` **以及** 按 §7 的内联署名元素 |

执行器不解释原始许可字符串——`license_tier` 足够。

`svg_quality_checker.py` 在后处理前验证此交接：如果需要署名的图片被引用但没有可见的 CC BY / CC BY-SA 署名文字，SVG 质量门失败。

---

## 11. 任务完成检查点

除了 [`image-base.md`](./image-base.md) §10 的共享检查点：

- [ ] 每个 web 行在 `project/images/<filename>` 有下载文件 **或**标记为 `Needs-Manual`
- [ ] 每个 `Sourced` 行有有效 `license_tier` 和非空 `attribution_text` 的清单条目
- [ ] 任何 `attribution-required` 图片在相应 SVG 中有可见内联署名文字
- [ ] 当下载预览远小于上游声称尺寸时显示 `metadata_dimensions` 警告
- [ ] `Needs-Manual` 行包含失败原因

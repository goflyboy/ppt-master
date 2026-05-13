---
description: 使用 AI 推荐的声音选择生成逐幻灯片叙述音频，然后可选地重新导出嵌入音频的 PPTX
---

# 生成音频工作流

> 独立导出后步骤。当用户要求"生成音频"/"录制旁白"/"narrated PPT"/"带语音的视频导出"，或在 deck 导出后主动提供时运行。通过 `edge-tts` 默认每张幻灯片生成一个音频文件，或当用户选择高质量旁白或克隆声音时使用云 TTS 提供商（`elevenlabs` / `minimax` / `qwen` / `cosyvoice`），然后可选地重新导出带有嵌入音频和逐幻灯片自动前进时序的视频就绪 PPTX。

此工作流是**独立的**：它读取 `notes/*.md` 并查询所选 TTS 声音目录——无需上游对话上下文。在新会话中安全调用。

## 何时运行

- `notes/total.md` 存在且已拆分为 `notes/*.md` 的逐页文件（后处理第7.1步完成）。
- 默认模式：已安装 `edge-tts`（`python3 -m pip install edge-tts`）。
- 工作流仅限页面级：一段备注文件生成一段音频文件。不要使用单个长音频轨道或尝试自动长音频拆分。
- PPT 叙述资产必须是 PowerPoint 可靠的音频：`m4a`（AAC）、`mp3` 或 `wav`。内置 TTS 路径默认为 `mp3`；提供商格式如 `pcm`、`opus` 或 `flac` 必须在嵌入前转码。
- PowerPoint 录音旁白导出需要 `ffprobe` 以便从实际音频时长写入幻灯片时序。
- 高质量云端模式：提供商 API 密钥在使用前已设置：
  - ElevenLabs：`ELEVENLABS_API_KEY`
  - MiniMax：`MINIMAX_API_KEY`
  - Qwen：`QWEN_API_KEY` 或 `DASHSCOPE_API_KEY`
  - CosyVoice：`COSYVOICE_API_KEY` 或 `DASHSCOPE_API_KEY`
  - 密钥可位于当前进程环境或按此顺序找到的第一个 `.env` 中：当前工作目录、克隆仓库根目录、`~/.ppt-master/.env`
- deck 使用单一主要语言（混合语言 deck：选择主要语言——AI 使用判断而非启发式）。

如果 `notes/*.md` 缺失，先运行 `total_md_split.py <项目路径>`。

---

## 第1步：确定 deck 的语言

AI 已从编写备注中知道 deck 的语言。无需检测脚本。

- 从备注内容识别主要语言：`zh` / `en` / `ja` / `ko` 等。
- 对于混合语言 deck（例如带英语技术术语的中文），选择观众听得最多的语言。
- 对于中文：基于上下文选择语言环境——`zh-CN`（大陆普通话，默认）、`zh-TW`（台湾普通话）或 `zh-HK`（粤语）。仅当项目上下文不清楚时询问用户。

---

## 第2步：选择音频后端并拉取声音目录

默认选择 **edge**，除非用户明确要求云提供商/更高质量云端旁白/克隆声音。

**edge 后端**：

```bash
python3 skills/ppt-master/scripts/notes_to_audio.py --list-voices --locale <语言环境>
```

**ElevenLabs 后端**：

```bash
python3 skills/ppt-master/scripts/notes_to_audio.py --provider elevenlabs --list-voices
```

**使用显式声音 ID/名称的云提供商**：

```bash
python3 skills/ppt-master/scripts/notes_to_audio.py --provider minimax --list-voices
python3 skills/ppt-master/scripts/notes_to_audio.py --provider qwen --list-voices
python3 skills/ppt-master/scripts/notes_to_audio.py --provider cosyvoice --list-voices
```

输出是所选提供商所有可用声音的扁平列表。从中列表，AI 挑选 **3-6 个候选**推荐，应用以下规则：

- **覆盖两种性别**当语言环境两种都存在时。
- **对于 edge**：当语言环境有 `COMMON_VOICES` 列出的声音时优先选择——经过实战检验的。
- **对于 ElevenLabs**：优先选择用户账户中已存在的声音；如果用户提供特定 `voice_id`，不要覆盖。
- **对于 MiniMax / Qwen / CosyVoice**：如果用户提供克隆的 `voice_id`，直接使用。不要在叙述工作流内尝试声音克隆。
- **匹配 deck 基调**——根据风格挑选最强推荐：
  - 咨询/数据驱动/财报 → 稳重男声（如 `zh-CN-YunjianNeural`）或清晰女声（如 `zh-CN-XiaoxiaoNeural`）
  - 通用/教学/产品介绍 → 明亮女声/年轻男声（如 `zh-CN-XiaoyiNeural` / `zh-CN-YunxiNeural`）
  - 发布会/播报 → 播报感男声（如 `zh-CN-YunyangNeural`）
  - 英语咨询 deck → `en-US-GuyNeural`（稳重）或 `en-US-JennyNeural`（清晰）
  - 日语/韩语 → 从 `ja-JP-*` / `ko-KR-*` neural 声音中挑选，标记性别+基调

对于每个候选，写一个**一行中文描述**涵盖：性别·调性·适用场景。对于云提供商，包含必须传递给 `--voice-id` 的声音名称/ID。

---

## 第3步：一次性用户交互（强制）

发送一条消息，同时询问三个问题并为每个提供推荐值。不要分成多轮。

**克隆声音快速路径**：如果用户提到克隆声音/克隆音色/复刻音色/"我的声音"以及 `voice_id`，跳过声音推荐列表——将提供商设置为用户命名的那个（`elevenlabs` / `minimax` / `qwen` / `cosyvoice`），固定用户给你的 `voice_id`，仅确认速率+是否嵌入。

**消息模板**（中文；如果不同翻译为用户聊天语言）：

> 检测到 notes 主语言为 **<语言>**（locale: `<locale>`）。基于 deck 调性（<风格>），我推荐以下配置：
>
> **生成模式**：⭐ 推荐 `<edge|elevenlabs|minimax|qwen|cosyvoice>`（理由：<一句话，如"无需配置，稳定生成"或"用户要求高质量云端音色">）。
>
> **音色**：
> - **[1] <ShortName>** — <性别·调性·适用场景> ⭐ **推荐**
> - [2] <ShortName> — <性别·调性·适用场景>
> - [3] <ShortName> — <性别·调性·适用场景>
> - [4] <ShortName> — <性别·调性·适用场景>
> - [5] <ShortName> — <性别·调性·适用场景>
> - 也可直接输入清单中的其他 ShortName。
>
> **语速/风格参数**：⭐ 推荐 `<rate or provider defaults>`（理由：<一句话，如"页均 2-3 句，正常语速听感最稳"或"ElevenLabs 默认 voice settings 保留音色原始表现最稳">）。
>
> **生成完是否重新导出嵌入音频的 PPTX**：⭐ 推荐 **是**（一次到位，自动按音频时长设页面停留）。
>
> 直接回"好"用全部推荐值，或告诉我想改的部分（如"音色 2，语速 -5%"或"用 MiniMax 的 voice_id xxx"）。

**推荐值规则**：
- 生成模式：默认 `edge`；当用户明确追求高质量云端音色或提供 cloud voice ID 时，按用户指定选 `elevenlabs` / `minimax` / `qwen` / `cosyvoice`。
- 音色：从第2步候选里挑最贴合 deck 调性的那一个。
- 语速：edge 默认 `+0%`；notes 字数密集（页均 >4 句长句）建议 `-5%`；notes 简短紧凑建议 `+5%`；超出此范围需说明理由。Cloud providers 默认用 provider defaults，除非用户明确要调速或改风格。
- 嵌入：默认推荐"是"；除非用户已有定制 PPTX 不希望覆盖。

---

## 第4步：执行（无进一步交互）

按顺序运行——不要捆绑：

```bash
# 1A. 使用 edge 生成音频（默认）
python3 skills/ppt-master/scripts/notes_to_audio.py <项目路径> \
  --voice <选定的ShortName> --rate <选定的速率>

# 1B. 或使用 ElevenLabs 生成音频
python3 skills/ppt-master/scripts/notes_to_audio.py <项目路径> \
  --provider elevenlabs --voice-id <选定的voice-id> \
  --elevenlabs-model eleven_multilingual_v2

# 1C. 或使用 MiniMax 生成音频
# 默认中国端点；设置 MINIMAX_TTS_BASE_URL=https://api.minimax.io/v1/t2a_v2 用于海外访问。
python3 skills/ppt-master/scripts/notes_to_audio.py <项目路径> \
  --provider minimax --voice-id <选定的voice-id> \
  --minimax-model speech-2.8-hd

# 1D. 或使用 Qwen TTS 生成音频
python3 skills/ppt-master/scripts/notes_to_audio.py <项目路径> \
  --provider qwen --voice-id <选定的voice> \
  --qwen-model qwen3-tts-flash --qwen-language-type Chinese

# 1E. 或使用 CosyVoice 生成音频
python3 skills/ppt-master/scripts/notes_to_audio.py <项目路径> \
  --provider cosyvoice --voice-id <选定的voice> \
  --cosyvoice-model cosyvoice-v3-flash

# 2. (如果用户保留嵌入) 重新导出嵌入音频的 PPTX
python3 skills/ppt-master/scripts/svg_to_pptx.py <项目路径> \
  --recorded-narration audio
```

如果 `notes_to_audio.py` 因缺失依赖或缺失提供商 API 密钥而报错，修复前置条件并重新运行——不要吞下错误。

`--recorded-narration audio` 准备 PowerPoint 的录音时序和旁白：每张幻灯片必须有匹配的受支持音频文件，每个时长必须可被 `ffprobe` 读取，且对象动画不得使用 `--animation-trigger on-click`。对于配音/视频导出使用 `after-previous` 或 `with-previous`。

---

## 第5步：完成报告

输出摘要块列出：

- 生成的音频文件数量及其位置（`<项目路径>/audio/*`）。
- 实际使用的提供商、声音和速率/设置。
- （如果嵌入）新配音 PPTX 路径在 `<项目路径>/exports/` 下。
- （如果跳过嵌入）一行提示如何在以后嵌入：`python3 skills/ppt-master/scripts/svg_to_pptx.py <项目路径> --recorded-narration audio`。

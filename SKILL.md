---
name: content-to-chinese
description: >
  通用英文内容转中文拆解学习 Skill。支持 YouTube 视频、Substack/Newsletter 长文、
  技术博客、ArXiv 论文等多种内容源。核心流程：识别内容类型 → 获取原始内容 →
  中文拆解 → 学习沉淀 → 可选的多平台输出（公众号/小红书）。
  不依赖特定平台，Adapters 模式扩展不同内容源。
aliases:
  - 内容转中文
  - 英文内容拆解
  - content-to-chinese
  - 多源转中文
  - 学习笔记
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [content, chinese, learning, translation, multi-source]
    related_skills: [youtube-ai-content-to-chinese-social]
---

# Content to Chinese — 通用英文内容转中文拆解

```ascii
┌──────────────┐   ┌──────────┐   ┌─────────┐   ┌──────────────┐
│ 英文内容      │ → │ 内容识别 │ → │ 中文拆解│ → │ 学习笔记     │
│ YouTube/博客 │   │ 获取正文 │   │ 方法提炼│   │ 公众号稿     │
│ Newsletter   │   │ 清洗     │   │ 可执行  │   │ 小红书笔记   │
│ 论文/纯文本   │   │          │   │         │   │              │
└──────────────┘   └──────────┘   └─────────┘   └──────────────┘
```

## 为什么有它而不是直接用 youtube 那个

`youtube-ai-content-to-chinese-social` 只处理 YouTube 视频。这个 Skill 扩展到更多内容源：
Substack 深度长文、技术博客、Newsletter、ArXiv 论文、纯文本。处理逻辑相同——都是
先拆解再做中文沉淀——只是获取原始内容的方式不同。

## 什么时候用它

当你需要拆解一段英文内容时。来源不限定——链接、论文 ID、或直接黏贴文本都行。

| 你说 | 它会 |
|------|------|
| "帮我读这个视频" + YouTube 链接 | 用 youtube-transcript-api 抓字幕 |
| "看看这篇博客在说什么" + 网页链接 | 用 curl/browser 抓正文 |
| "这篇论文帮我总结" + ArXiv ID | 用 arxiv API 获取摘要 |
| 直接黏贴一大段英文文本 | 直接走拆解流程 |

## 工作流程

### Step 0: 识别内容类型

判断输入是哪种内容源，走对应的 Adapter：

| 输入特征 | 内容类型 | Adapter |
|---------|---------|--------|
| youtube.com/watch?v= 或 youtu.be/ | YouTube 视频 | youtube-video |
| xxx.substack.com 或 newsletter | Newsletter/长文 | newsletter-article |
| arxiv.org/abs/ 或 arxiv:2405.xxxxx | ArXiv 论文 | arxiv-paper |
| .com/.org/.io 等网页链接 | 博客/技术文章 | blog-post |
| 无链接，直接黏贴的文本 | 纯文本 | 跳过 Step 1 |

### Step 1: 获取原始内容（按内容类型）

读取对应 Adapter 的说明文件（见 references/adapters/），按其中的步骤获取正文。

每个 Adapter 文件包含：
- 获取方式（命令行、API、浏览器）
- 预期输出格式
- 降级处理方案
- 常见问题

### Step 2: 清洗与结构化

不同类型的内容清洗方式不同：

| 类型 | 清洗内容 |
|------|---------|
| YouTube 字幕 | 去时间轴、去重复、去口头禅、分段 |
| Newsletter/博客 | 去除广告/侧栏/页脚，提取正文 |
| ArXiv 论文 | 提取摘要 + 核心段落，去除参考文献格式噪声 |
| 纯文本 | 按段落切分，去除明显的复制格式问题 |

### Step 3: 中文拆解

必须把英文内容转成中文结构化理解。输出结构固定：

- 中文核心主题
- 中文核心结论
- 中文主要观点（3-7 个）
- 中文关键案例
- 中文方法提炼
- 中文可执行动作

### Step 4: 中文学习沉淀

至少输出以下之一（推荐全部输出）：

- 中文学习笔记 — 学到了什么、哪些点值得记
- 中文方法总结 — 方法、流程、框架、设计思路
- 中文可执行清单 — 今天就能试的 3 个动作
- 中文迁移建议 — 如何用于自己的项目/workflow

### Step 5: 中文平台改写（可选）

如果 `target_platform` 参数指定了平台，再执行改写。

> 改写规则见 `references/rewrite-style-rules.md`

## 主题白名单

> 详见 `references/topic-whitelist.md`

本 Skill 默认面向 AI Agent / LLM / 工作流等主题。不在白名单内的内容会标记"非优先主题"但不拒绝处理。

## 学习优先级分层

| 级别 | 含义 | 特征 |
|:----:|------|------|
| S | 强烈优先 | 有明确问题、完整步骤、框架、案例、演示、可迁移、可实操 |
| A | 优先处理 | 有方法、有结构，对学习有明显帮助 |
| B | 可补充 | 有一定启发，适合补认知和视角 |
| C | 低优先 | 有热度但学习价值一般 |
| D | 淘汰 | 学习帮助很弱，热点/盘点/观点/娱乐 |

## 去 AI 味要求

参见 `youtube-ai-content-to-chinese-social` 的第七节。

## 质量检查清单

- [ ] 中文拆解完整（核心主题/结论/观点/案例/方法/动作）
- [ ] 文章原有数据没有被篡改（数据完整）
- [ ] 没有 AI 味（翻译腔、排比、空洞总结）
- [ ] 学习方法论提炼出来了
- [ ] 可执行清单是具体的

## 内容池对接

这个 Skill 和内容池是配套使用的：

```bash
# 1. 先扫内容池
python3 ~/.hermes/content_pool/scan_content_pool.py

# 2. 看到感兴趣的，直接丢给这个 Skill
"帮我拆解这篇 https://simonwillison.net/2026/Jun/13/sqlite-column-provenance/"
```

## 参考

| 文件 | 说明 |
|------|------|
| `references/topic-whitelist.md` | 主题白名单 |
| `references/learning-value-criteria.md` | 学习优先级分层 |
| `references/rewrite-style-rules.md` | 公众号/小红书改写规则 |
| `references/adapters/youtube-video.md` | YouTube 视频适配器 |
| `references/adapters/newsletter-article.md` | Newsletter/长文适配器 |
| `references/adapters/blog-post.md` | 博客/技术文章适配器 |
| `references/adapters/arxiv-paper.md` | ArXiv 论文适配器 |
| `references/test-cases.md` | 测试用例 |

## 与 youtube-ai-content-to-chinese-social 的关系

| | youtube skill | 本 skill |
|--|---------------|----------|
| 输入 | 仅 YouTube 视频 | 多源通用 |
| 主题白名单 | AI Agent 垂直 | 默认 AI Agent，可扩展 |
| 核心 7 步流程 | 相同 | 相同 |
| 学习沉淀方法 | 相同 | 相同 |
| 平台改写 | 相同 | 相同 |
| 优先使用 | 只做 YouTube 时 | YouTube + 其他所有源 |

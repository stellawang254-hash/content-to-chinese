# Content to Chinese

通用英文内容转中文拆解学习 Skill。支持 YouTube 视频、Substack/Newsletter 长文、技术博客、ArXiv 论文等多种内容源。

```ascii
┌──────────────┐   ┌──────────┐   ┌─────────┐   ┌──────────────┐
│ 英文内容      │ → │ 内容识别 │ → │ 中文拆解│ → │ 学习笔记     │
│ YouTube/博客 │   │ 获取正文 │   │ 方法提炼│   │ 公众号稿     │
│ Newsletter   │   │ 清洗     │   │ 可执行  │   │ 小红书笔记   │
│ 论文/纯文本   │   │          │   │         │   │              │
└──────────────┘   └──────────┘   └─────────┘   └──────────────┘
```

## 安装

```bash
cp -r content-to-chinese ~/.hermes/skills/research/
```

## 使用

```bash
hermes -s content-to-chinese
```

进入会话后：

```
帮我拆解这个视频 https://youtube.com/watch?v=xxx
帮我读一下这篇 https://xxx.substack.com/p/xxx
看看这篇论文：2405.xxxxx
```

## 依赖

- Python 3.8+
- youtube-transcript-api（YouTube 字幕）
- yt-dlp（备用字幕下载）
- openai-whisper（可选，音频转录降级）

## 文件结构

```
content-to-chinese/
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── adapters/
    │   ├── youtube-video.md
    │   ├── newsletter-article.md
    │   ├── blog-post.md
    │   └── arxiv-paper.md
    ├── topic-whitelist.md
    ├── learning-value-criteria.md
    ├── rewrite-style-rules.md
    └── test-cases.md
```

## License

MIT

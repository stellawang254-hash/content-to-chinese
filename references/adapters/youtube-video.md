# Adapter: YouTube 视频

> 当 Step 0 识别到 youtube.com 或 youtu.be 链接时使用本 adapter。

---

## 获取方式

优先级从上到下：

### 方法 A: youtube-transcript-api（推荐）

```python
from youtube_transcript_api import YouTubeTranscriptApi
api = YouTubeTranscriptApi()
result = api.fetch("VIDEO_ID", languages=["en"])
text = " ".join([s.text for s in result.snippets])
```

注意：新版（1.2.x+）必须使用实例方法 `.fetch()`，旧版 `.get_transcript()` 已不可用。

### 方法 B: yt-dlp 下载字幕

```bash
python3 -m yt_dlp --skip-download --write-auto-subs --sub-langs en --convert-subs srt -o "output" "URL"
```

输出为 `.en.srt` 文件，需用 `scripts/clean_subtitles.py` 清洗。

### 方法 C: yt-dlp 搜索（flat-playlist 模式）

```bash
python3 -m yt_dlp --flat-playlist --dump-json "ytsearch5:search query"
```

注意：flat-playlist 模式不返回 upload_date、view_count、duration_string 等字段，需单独请求。

## 降级处理

1. 尝试 `--language en` 抓手动字幕
2. 尝试不带语言参数抓任何可用字幕
3. **Whisper 本地转录**：下载音频 → whisper 转录
4. 仍不可用 → 标记"无法获取英文字幕"

## 清洗

下载的 `.srt` 文件使用 `scripts/clean_subtitles.py` 清洗。清洗后内容按句号分段。

## 常见问题

| 问题 | 解决 |
|------|------|
| SSL 连接失败 | 换用 yt-dlp 下载字幕 |
| yt-dlp SSL 报错 | 添加 `--js-runtimes` 或直接用 python API |
| 字幕为空 | 尝试无 language 参数 |
| 搜索结果无日期 | flat-playlist 模式，需单独获取 upload_date |

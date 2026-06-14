# Adapter: Newsletter / 长文

> 当 Step 0 识别到 Substack、Medium、Newsletter 或任何普通网页链接时使用本 adapter。

---

## 获取方式

### 方法 A: 直接 curl 抓取 HTML 再提取正文（首选）

```bash
curl -sL -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36" "URL" -o /tmp/article.html
```

然后提取正文。使用 Python 简单提取（不需要额外安装库，用内置的 HTMLParser 即可）：

```python
from html.parser import HTMLParser
import re

class TextExtractor(HTMLParser):
    def __init__(self):
        super().__init__()
        self.text_parts = []
        self.skip_tag = False
    def handle_starttag(self, tag, attrs):
        if tag in ('script', 'style', 'nav', 'footer', 'header'):
            self.skip_tag = True
    def handle_endtag(self, tag):
        if tag in ('script', 'style', 'nav', 'footer', 'header'):
            self.skip_tag = False
        if tag in ('p', 'h1', 'h2', 'h3', 'h4', 'li', 'br'):
            self.text_parts.append('\n')
    def handle_data(self, data):
        if not self.skip_tag:
            self.text_parts.append(data)

parser = TextExtractor()
with open('/tmp/article.html') as f:
    parser.feed(f.read())
text = re.sub(r'\n{3,}', '\n\n', ''.join(self.text_parts)).strip()
```

### 方法 B: browser_navigate + browser_snapshot（备用）

当 curl 被拒绝或网站需要 JS 渲染时使用。

```bash
browser_navigate("URL")
browser_snapshot(full=True)
```

snapshot 输出的 StaticText 即为正文。

### 方法 C: 直接黏贴文本

如果用户直接把文章内容黏贴过来，跳过本步骤。

## 清洗内容

| 操作 | 说明 |
|------|------|
| 去广告 | 移除明显的推广段落 |
| 去侧栏 | 移除 nav/aside/sidebar |
| 去页脚 | 移除 footer 版权/订阅提示 |
| 保留链接 | 保留原文中的引用链接 |
| 保持分段 | 保留原文的段落结构 |

## 降级处理

- 如果正文提取不干净（混入大量无关内容）→ 标记"正文提取不完整"，建议人工复核
- 如果网站完全被封 → 让用户提供文本版本

## 常见问题

| 问题 | 解决 |
|------|------|
| Substack 需要登录才能看全文 | browser 方式比 curl 更容易绕过 |
| Medium 付费墙 | 大部分可以靠 Incognito 绕过，不行则标记 |
| 网站返回 403 | 加 User-Agent 或 Referer header |

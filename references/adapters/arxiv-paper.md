# Adapter: ArXiv 论文

> 当 Step 0 识别到 arxiv.org/abs/ 链接或 "arxiv:XXXX.XXXXX" 格式输入时使用本 adapter。

---

## 获取方式

### 方法 A: arxiv API（推荐）

```python
import urllib.request
import xml.etree.ElementTree as ET

arxiv_id = "2405.XXXXX"
url = f"http://export.arxiv.org/api/query?id_list={arxiv_id}"
resp = urllib.request.urlopen(url)
tree = ET.parse(resp)
root = tree.getroot()

# 命名空间
ns = {"a": "http://www.w3.org/2005/Atom"}

title = root.find(".//a:entry/a:title", ns).text.strip()
summary = root.find(".//a:entry/a:summary", ns).text.strip()
authors = [a.find("a:name", ns).text for a in root.findall(".//a:entry/a:author", ns)]
published = root.find(".//a:entry/a:published", ns).text
categories = [c.get("term") for c in root.findall(".//a:entry/a:category", ns)]
link = root.find(".//a:entry/a:id", ns).text
```

### 方法 B: 使用 arxiv skill

如果你已安装 `arxiv` skill，可以直接调用它获取论文摘要。

## 输出结构

论文的拆解结构和视频/文章不同，更适合作者所说的"这个论文在说什么"模式：

```markdown
## 一句话总结
（1-2 句，这论文的核心贡献）

## 背景
（解决了什么问题？之前的做法有什么不足？）

## 方法
（他们提出的方法/系统/框架是什么？）

## 关键发现
（实验证明了什么？数字结果？）

## 对我来说意味着什么
（这篇论文对我的工作/学习有什么实际价值？）
```

## 清洗内容

| 操作 | 说明 |
|------|------|
| 去参考文献格式噪声 | 不要拉全文参考文献列表 |
| 去公式 LaTeX 噪声 | 不需要逐字保留数学公式 |
| 保留核心数字 | 实验结果的数字和对比保留 |
| 保留图表标题 | 图表信息对理解论文很重要 |

## 降级处理

- 如果 API 返回空 → 尝试用 arXiv ID 拼出 abs 页面 URL，用 curl 抓 HTML 提取摘要

## 常见问题

| 问题 | 解决 |
|------|------|
| API 返回空结果 | 确认 ID 格式正确（XXXX.XXXXX 或 arXiv:XXXX.XXXXX） |
| 摘要太短 | 考虑抓取 HTML 版获得更完整的 Introduction 段落 |
| 不需要全文 | 本 adapter 只拉摘要和元数据，不拉全文 PDF |

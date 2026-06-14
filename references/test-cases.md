# Content to Chinese — 测试用例

---

## 测试 1: YouTube 视频拆解

### 测试 prompt

```
帮我拆解这个视频 https://www.youtube.com/watch?v=EsTrWCV0Ph4
content_goal = learning, target_platform = learning_only
```

### 预期输出
- Step 0 正确识别为 youtube-video 类型
- Step 1 成功获取英文字幕
- Step 2-3 输出中文拆解卡（主题/结论/观点/案例/方法/可执行）
- 无中文翻译腔

---

## 测试 2: Newsletter 文章拆解

### 测试 prompt

```
帮我读一下这篇 https://simonwillison.net/2026/Jun/13/sqlite-column-provenance/
输出学习笔记和可执行清单
```

### 预期输出
- Step 0 正确识别为 newsletter-article（fallback 到 blog-post）
- Step 1 能获取正文
- 拆解卡输出完整
- 可执行清单不低于 3 条

---

## 测试 3: ArXiv 论文拆解

### 测试 prompt

```
看看这篇论文在说什么：2405.XXXXX
```

### 预期输出
- Step 0 正确识别为 arxiv-paper
- 输出"一句话总结 + 背景 + 方法 + 关键发现 + 对我来说意味着什么"

---

## 测试 4: 纯文本拆解

### 测试 prompt

```
帮我拆解下面这段文字：
[paste 一段 500 字以上的英文技术文章]
```

### 预期输出
- Step 0 判断为纯文本，跳过 Step 1
- 直接走拆解流程
- 输出完整的 6 个 section

---

## 测试 5: 类型兜底

### 测试 prompt

```
帮我看看这个 https://some-new-platform.example.com/article
```

### 预期输出
- Step 0 无法匹配已知 adapter → 走 newsletter-article 兜底
- 标记"来源未识别，使用通用网页提取"

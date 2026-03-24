# RSS/Atom 搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | rss |
| 搜索方式 | feedparser (本地解析) |
| 凭证需求 | 无 (需在 config 配置 RSS URL 列表) |
| 流量指标 | 无 |
| 依赖工具 | `pip install feedparser` |
| 兜底方式 | 不适用 |

## 搜索实现

```python
import feedparser

def search_rss(keyword, feed_urls, max_per_feed=10):
    """从配置的 RSS 源中搜索匹配关键词的条目"""
    results = []
    keyword_lower = keyword.lower()
    for url in feed_urls:
        try:
            feed = feedparser.parse(url)
            for entry in feed.entries[:50]:  # 每个源最多检查 50 条
                title = entry.get("title", "")
                summary = entry.get("summary", entry.get("description", ""))
                if keyword_lower in title.lower() or keyword_lower in summary.lower():
                    results.append({
                        "title": title,
                        "url": entry.get("link", ""),
                        "summary": summary[:500],
                        "published": entry.get("published", ""),
                        "source": feed.feed.get("title", url),
                    })
                    if len([r for r in results if r["source"] == feed.feed.get("title", url)]) >= max_per_feed:
                        break
        except Exception:
            continue
    return results
```

### 配置 RSS 源

在 `~/.web-search/config.json` 中添加 `rss_feeds` 数组：

```json
{
  "rss_feeds": [
    "https://hnrss.org/frontpage",
    "https://www.ruanyifeng.com/blog/atom.xml",
    "https://feeds.feedburner.com/TechCrunch/",
    "https://rsshub.app/36kr/newsflashes"
  ]
}
```

**说明**: 未配置 `rss_feeds` 或数组为空时，此通道不参与搜索。

## 结果格式

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 条目标题 |
| url | string | 条目链接 |
| summary | string | 摘要/描述前 500 字符 |
| published | string | 发布时间 |
| source | string | RSS 源名称 |

## 评分阈值

无流量数据 → 固定走「无流量数据」权重方案。

## 已知问题

- 需要预先安装 feedparser (`pip install feedparser`)
- 需要用户手动配置感兴趣的 RSS 源
- 搜索是本地关键词匹配，不如搜索引擎智能
- RSS 源更新频率不同，部分源可能很久未更新
- 部分 RSS 源可能需要代理访问

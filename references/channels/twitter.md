# Twitter/X 搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | twitter |
| 搜索方式 | bird CLI (主) / Exa API (备) |
| 凭证需求 | bird: twitter cookies (`auth_token` + `ct0`); Exa: `exa_api_key` |
| 流量指标 | likes + retweets |
| 依赖工具 | npx @nicepkg/bird (主) / requests (备) |
| 兜底方式 | `WebSearch` `site:twitter.com OR site:x.com ${keyword}` |

## 搜索实现

### 决策树

```
bird CLI 可用 + cookies 已配置?
  → 使用 bird (有 engagement 指标, 零费用)
bird 不可用 OR cookies 缺失?
  → 检查 exa_api_key
    → 有 key → 使用 Exa API (可能缺 engagement)
    → 无 key → WebSearch site:twitter.com 兜底
```

### 方式一: bird CLI (主, 零费用)

```bash
# 搜索
npx -y @nicepkg/bird search "${keyword}" --limit 30

# 读取单条推文
npx -y @nicepkg/bird read "${tweet_url}"
```

**首次运行说明**: npx 会自动下载 bird 包（约 5 秒）。

**Cookie 获取方式**: 浏览器登录 X.com → Cookie-Editor 扩展导出 → 复制 `auth_token` 和 `ct0` 值。

**返回字段**: title, text, url, author, likes, retweets, date

### 方式二: Exa API (备)

```python
import requests

def search_twitter_via_exa(keyword, exa_api_key, num_results=30):
    url = "https://api.exa.ai/search"
    headers = {"x-api-key": exa_api_key, "Content-Type": "application/json"}
    payload = {
        "query": keyword,
        "numResults": num_results,
        "category": "tweet",
        "type": "auto",
        "contents": {"text": {"maxCharacters": 500}}
    }
    r = requests.post(url, headers=headers, json=payload, timeout=15)
    data = r.json()
    return [{
        "title": item.get("title", ""),
        "text": item.get("text", ""),
        "url": item.get("url", ""),
        "author": item.get("author", ""),
        "published_date": item.get("publishedDate", "")
    } for item in data.get("results", [])]
```

## 结果格式

| 字段 | bird CLI | Exa API | 说明 |
|------|---------|---------|------|
| title | ✅ | ✅ | 推文摘要 |
| text | ✅ | ✅ | 推文内容 |
| url | ✅ | ✅ | 推文链接 |
| author | ✅ | ✅ | 发布者 |
| likes | ✅ | ❌ (可能缺失) | 点赞数 |
| retweets | ✅ | ❌ (可能缺失) | 转发数 |
| date | ✅ | ✅ | 发布时间 |

## 评分阈值

| 高分 (30) | 中高分 (23) | 中分 (15) | 低分 (8) |
|----------|------------|----------|---------|
| likes+retweets ≥ 500 | 100-500 | 20-100 | < 20 |

**注意**: Exa 方式可能无 engagement 数据 → 走「无流量数据」权重方案。

## 已知问题

- bird CLI cookies 有效期不固定，过期后需重新获取
- Exa API 有请求配额限制（免费版有限）
- Twitter/X 内容碎片化，单条信息量有限，适合发现线索而非获取深度内容
- 部分推文需登录才能查看完整内容

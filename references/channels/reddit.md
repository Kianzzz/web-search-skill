# Reddit 搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | reddit |
| 搜索方式 | API (JSON) |
| 凭证需求 | 无 |
| 流量指标 | score (upvotes), comments |
| 依赖工具 | requests (Bash curl 亦可) |
| 兜底方式 | `WebSearch` `site:reddit.com ${keyword}` |

## 搜索实现

### 全站搜索

```python
import requests

def search_reddit(keyword, limit=15):
    url = "https://www.reddit.com/search.json"
    headers = {"User-Agent": "ContentResearch/1.0"}
    params = {"q": keyword, "sort": "top", "t": "year", "limit": limit}
    r = requests.get(url, headers=headers, params=params, timeout=10)
    posts = r.json()["data"]["children"]
    return [{
        "title": p["data"]["title"],
        "text": p["data"]["selftext"][:500],
        "score": p["data"]["score"],
        "comments": p["data"]["num_comments"],
        "url": f"https://reddit.com{p['data']['permalink']}",
        "created": p["data"]["created_utc"],
        "subreddit": p["data"]["subreddit"]
    } for p in posts]
```

### 定向 subreddit 搜索

当步骤 1 识别了 2-3 个相关 subreddit 时，额外执行定向搜索。

```python
def search_subreddit(subreddit, keyword, limit=10):
    url = f"https://www.reddit.com/r/{subreddit}/search.json"
    headers = {"User-Agent": "ContentResearch/1.0"}
    params = {"q": keyword, "sort": "top", "t": "year", "limit": limit, "restrict_sr": "on"}
    r = requests.get(url, headers=headers, params=params, timeout=10)
    posts = r.json()["data"]["children"]
    return [{
        "title": p["data"]["title"],
        "text": p["data"]["selftext"][:500],
        "score": p["data"]["score"],
        "comments": p["data"]["num_comments"],
        "url": f"https://reddit.com{p['data']['permalink']}",
        "created": p["data"]["created_utc"],
        "subreddit": p["data"]["subreddit"]
    } for p in posts]
```

### 执行策略

1. **全站搜索**：用核心关键词搜 15 条
2. **定向搜索**：用步骤 1 识别的 2-3 个 subreddit 各搜 5-10 条
3. **合并去重**：按 URL 去重，合计 ≤ 30 条
4. **别名覆盖**：如果步骤 1 发现了历史名称/别名，全站和定向搜索都要用所有名称组合搜索

## 结果格式

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 帖子标题 |
| text | string | 正文前 500 字符 |
| score | int | upvotes |
| comments | int | 评论数 |
| url | string | 帖子链接 |
| created | float | Unix 时间戳 |
| subreddit | string | 所属板块 |

## 评分阈值

| 高分 (30) | 中高分 (23) | 中分 (15) | 低分 (8) |
|----------|------------|----------|---------|
| score ≥ 100 | 50-100 | 10-50 | < 10 |

## 已知问题

- 部分地区 IP 被 Reddit 限制，需代理访问
- API 有频率限制（约 60 次/分钟），密集搜索可能触发 429
- 必须设置 User-Agent 头，否则返回 403
- 中文内容极少，主要用于英文技术话题

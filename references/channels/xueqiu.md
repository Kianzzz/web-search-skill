# 雪球搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | xueqiu |
| 搜索方式 | API (Cookie 认证) |
| 凭证需求 | `xueqiu_cookie` (浏览器 Cookie, ~1 个月有效) |
| 流量指标 | reply_count + retweet_count |
| 依赖工具 | requests (Bash curl 亦可) |
| 兜底方式 | `WebSearch` `site:xueqiu.com ${keyword}` |

## 搜索实现

```python
import requests

def search_xueqiu(keyword, cookie, count=20):
    url = "https://xueqiu.com/query/v1/search/status.json"
    params = {
        "q": keyword,
        "count": count,
        "sort": "time",
        "source": "all"
    }
    headers = {
        "Cookie": cookie,
        "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)",
        "Referer": "https://xueqiu.com/",
    }
    r = requests.get(url, headers=headers, params=params, timeout=10)
    items = r.json().get("list", [])
    return [{
        "title": item.get("title", "") or item.get("description", "")[:80],
        "text": item.get("description", "")[:500],
        "author": item.get("user", {}).get("screen_name", ""),
        "reply_count": item.get("reply_count", 0),
        "retweet_count": item.get("retweet_count", 0),
        "like_count": item.get("like_count", 0),
        "created_at": item.get("created_at", 0),
        "url": f"https://xueqiu.com{item.get('target', '')}",
    } for item in items]
```

**Cookie 获取方式**: 浏览器访问 xueqiu.com → 开发者工具 → 复制完整 Cookie 字符串（关键字段: `xq_a_token`）。

## 结果格式

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 标题/描述前 80 字 |
| text | string | 内容前 500 字符 |
| author | string | 发布者昵称 |
| reply_count | int | 回复数 |
| retweet_count | int | 转发数 |
| like_count | int | 点赞数 |
| created_at | int | 发布时间戳 (ms) |
| url | string | 帖子链接 |

## 评分阈值

| 高分 (30) | 中高分 (23) | 中分 (15) | 低分 (8) |
|----------|------------|----------|---------|
| reply+retweet ≥ 200 | 50-200 | 10-50 | < 10 |

## 已知问题

- 必须有 xq_a_token Cookie，否则 API 返回空结果
- Cookie 有效期约 1 个月，比知乎短
- 内容以金融/投资/股市为主，泛话题搜索效果差
- description 字段可能包含 HTML 标签
- created_at 是毫秒级时间戳，需除以 1000 转换

# Bilibili 搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | bilibili |
| 搜索方式 | API (Web 接口) |
| 凭证需求 | 无 |
| 流量指标 | play (播放量), video_review (弹幕数), favorites (收藏) |
| 依赖工具 | requests (Bash curl 亦可) |
| 兜底方式 | `WebSearch` `site:bilibili.com ${keyword}` |

## 搜索实现

```python
import requests

def search_bilibili(keyword, page=1, pagesize=20):
    url = "https://api.bilibili.com/x/web-interface/search/all/v2"
    params = {
        "keyword": keyword,
        "page": page,
        "pagesize": pagesize,
        "search_type": "video"
    }
    headers = {
        "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)",
        "Referer": "https://search.bilibili.com/"
    }
    r = requests.get(url, headers=headers, params=params, timeout=10)
    data = r.json().get("data", {}).get("result", [])
    # 视频结果在 result_type == "video" 的分组中
    videos = []
    for group in data:
        if group.get("result_type") == "video":
            for v in group.get("data", []):
                videos.append({
                    "title": v.get("title", "").replace("<em class=\"keyword\">", "").replace("</em>", ""),
                    "url": v.get("arcurl", ""),
                    "author": v.get("author", ""),
                    "play": v.get("play", 0),
                    "video_review": v.get("video_review", 0),
                    "favorites": v.get("favorites", 0),
                    "duration": v.get("duration", ""),
                    "pubdate": v.get("pubdate", 0),
                    "description": v.get("description", "")[:300],
                })
    return videos
```

**注意**: `yt-dlp bilisearch` 当前返回 HTTP 412 错误，不推荐使用。直接调用 Bilibili Web API 更稳定。

## 结果格式

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 视频标题 (已去 HTML 标签) |
| url | string | 视频链接 |
| author | string | UP 主名 |
| play | int | 播放量 |
| video_review | int | 弹幕数 |
| favorites | int | 收藏数 |
| duration | string | 时长 (如 "12:34") |
| pubdate | int | 发布时间戳 |
| description | string | 简介前 300 字符 |

## 评分阈值

| 高分 (30) | 中高分 (23) | 中分 (15) | 低分 (8) |
|----------|------------|----------|---------|
| play ≥ 50k | 10k-50k | 2k-10k | < 2k |

## 已知问题

- API 返回的 title 包含 `<em>` 高亮标签，需要清除
- 无 Cookie 时部分搜索结果可能受限
- 中文视频为主，适合中文技术教程和科普搜索
- 搜索结果受 B 站推荐算法影响
- 部分地区服务器 IP 可能被限制

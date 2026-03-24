# 知乎搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | zhihu |
| 搜索方式 | API (Cookie 认证) |
| 凭证需求 | `zhihu_z_c0` + `zhihu_d_c0` (~3 个月有效) |
| 流量指标 | voteup_count (赞同数) |
| 依赖工具 | requests (Bash curl 亦可) |
| 兜底方式 | `WebSearch` `site:zhihu.com ${keyword}` |

## 搜索实现

```python
import requests

def search_zhihu(keyword, z_c0, d_c0, offset=0, limit=20):
    url = "https://www.zhihu.com/api/v4/search_v3"
    params = {"q": keyword, "offset": offset, "limit": limit,
              "sort": "default", "vertical": "general"}
    headers = {
        "Cookie": f"z_c0={z_c0}; d_c0={d_c0}",
        "User-Agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)",
        "Referer": "https://www.zhihu.com/",
        "x-zse-93": "101_3_3.0",
    }
    r = requests.get(url, headers=headers, params=params, timeout=10)
    items = r.json().get("data", [])
    results = []
    for item in items:
        obj = item.get("object", {})
        results.append({
            "type": obj.get("type", ""),
            "title": obj.get("question", {}).get("title", "") or obj.get("title", ""),
            "content": obj.get("content", obj.get("excerpt", ""))[:500],
            "author": obj.get("author", {}).get("name", ""),
            "votes": obj.get("voteup_count", 0),
            "url": obj.get("url", ""),
        })
    return results
```

**Cookie 获取方式**: 浏览器登录知乎 → 开发者工具 → Application → Cookies → 复制 `z_c0` 和 `d_c0` 值。

## 结果格式

| 字段 | 类型 | 说明 |
|------|------|------|
| type | string | 内容类型 (answer/article/topic) |
| title | string | 问题/文章标题 |
| content | string | 内容前 500 字符 |
| author | string | 作者名 |
| votes | int | 赞同数 |
| url | string | 链接 |

## 评分阈值

| 高分 (30) | 中高分 (23) | 中分 (15) | 低分 (8) |
|----------|------------|----------|---------|
| 赞同 ≥ 500 | 100-500 | 20-100 | < 20 |

## 已知问题

- Cookie 约 3 个月过期，过期后 API 返回 401
- `x-zse-93` 和 `x-zse-96` 参数可能随知乎版本更新而变化
- 营销号内容较多，需依赖评分筛选过滤
- 中文搜索效果好，英文内容几乎没有

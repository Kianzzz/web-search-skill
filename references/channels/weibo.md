# 微博搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | weibo |
| 搜索方式 | 移动端 API (访客 Cookie) |
| 凭证需求 | 轻量认证 — 访客 Cookie 可自动生成，无需用户登录 |
| 流量指标 | reposts_count + attitudes_count (转发+点赞) |
| 依赖工具 | requests (Bash curl 亦可) |
| 兜底方式 | `WebSearch` `site:weibo.com ${keyword}` |

## 搜索实现

### 步骤一: 获取访客 Cookie

```python
import requests

def get_weibo_visitor_cookie():
    """获取微博访客 Cookie (自动, 无需用户操作)"""
    session = requests.Session()
    # 访问移动版首页触发 Cookie 生成
    session.get("https://m.weibo.cn/", headers={
        "User-Agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 16_6 like Mac OS X)"
    }, timeout=10)
    return session.cookies
```

### 步骤二: 搜索

```python
def search_weibo(keyword, cookies, count=20):
    url = "https://m.weibo.cn/api/container/getIndex"
    params = {
        "containerid": f"100103type=1&q={keyword}",
        "page_type": "searchall",
        "page": 1
    }
    headers = {
        "User-Agent": "Mozilla/5.0 (iPhone; CPU iPhone OS 16_6 like Mac OS X)",
        "Referer": "https://m.weibo.cn/"
    }
    r = requests.get(url, headers=headers, params=params, cookies=cookies, timeout=10)
    cards = r.json().get("data", {}).get("cards", [])
    results = []
    for card in cards:
        if card.get("card_type") == 9:
            mblog = card.get("mblog", {})
            results.append({
                "text": mblog.get("text", "")[:500],
                "author": mblog.get("user", {}).get("screen_name", ""),
                "reposts": mblog.get("reposts_count", 0),
                "comments": mblog.get("comments_count", 0),
                "attitudes": mblog.get("attitudes_count", 0),
                "created_at": mblog.get("created_at", ""),
                "url": f"https://m.weibo.cn/detail/{mblog.get('id', '')}",
            })
    return results[:count]
```

## 结果格式

| 字段 | 类型 | 说明 |
|------|------|------|
| text | string | 微博正文 (前 500 字符, 含 HTML) |
| author | string | 发布者昵称 |
| reposts | int | 转发数 |
| comments | int | 评论数 |
| attitudes | int | 点赞数 |
| created_at | string | 发布时间 |
| url | string | 微博链接 |

## 评分阈值

| 高分 (30) | 中高分 (23) | 中分 (15) | 低分 (8) |
|----------|------------|----------|---------|
| reposts+attitudes ≥ 1000 | 200-1000 | 50-200 | < 50 |

## 已知问题

- 移动端 API 可能被新浪访客系统拦截 (302 redirect)，需先生成访客 Cookie
- text 字段包含 HTML 标签，需清理后提取纯文本
- 微博内容碎片化严重，信息密度低
- 搜索结果混杂广告/推广内容
- 实时热点话题搜索效果好，长尾专业话题效果一般

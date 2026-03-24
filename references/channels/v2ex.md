# V2EX 搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | v2ex |
| 搜索方式 | WebSearch (site:v2ex.com) + V1 API (热帖) |
| 凭证需求 | 无 (V2 API 需付费 token，不使用) |
| 流量指标 | replies (从 API 获取时可用) |
| 依赖工具 | WebSearch 工具 + requests (可选) |
| 兜底方式 | 不适用（自身即 WebSearch 方式） |

## 搜索实现

### 主搜索: WebSearch

V2EX 无免费搜索 API，通过 WebSearch 带 `site:` 限定搜索：

```
WebSearch "site:v2ex.com ${keyword}"
```

### 补充: V1 API 热帖

V1 API 可获取热门话题和节点话题（不支持关键词搜索）：

```python
import requests

def get_v2ex_hot():
    """获取 V2EX 最热话题"""
    url = "https://www.v2ex.com/api/topics/hot.json"
    headers = {"User-Agent": "ContentResearch/1.0"}
    r = requests.get(url, headers=headers, timeout=10)
    return [{
        "title": t.get("title", ""),
        "url": t.get("url", ""),
        "author": t.get("member", {}).get("username", ""),
        "replies": t.get("replies", 0),
        "node": t.get("node", {}).get("title", ""),
        "created": t.get("created", 0),
        "content": t.get("content", "")[:300],
    } for t in r.json()]

def get_v2ex_node(node_name, page=1):
    """获取指定节点的话题"""
    url = f"https://www.v2ex.com/api/topics/show.json"
    params = {"node_name": node_name, "p": page}
    headers = {"User-Agent": "ContentResearch/1.0"}
    r = requests.get(url, headers=headers, params=params, timeout=10)
    return [{
        "title": t.get("title", ""),
        "url": t.get("url", ""),
        "author": t.get("member", {}).get("username", ""),
        "replies": t.get("replies", 0),
        "created": t.get("created", 0),
        "content": t.get("content", "")[:300],
    } for t in r.json()]
```

**常用节点**: `python`, `programmer`, `create`, `apple`, `ai`, `devops`

## 结果格式

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 话题标题 |
| url | string | 话题链接 |
| author | string | 发帖人 |
| replies | int | 回复数 |
| node | string | 所属节点 |
| created | int | 发布时间戳 |
| content | string | 内容前 300 字符 |

## 评分阈值

WebSearch 结果无流量数据 → 走「无流量数据」权重方案。

V1 API 结果有 replies 数据时：

| 高分 (30) | 中高分 (23) | 中分 (15) | 低分 (8) |
|----------|------------|----------|---------|
| replies ≥ 100 | 30-100 | 10-30 | < 10 |

## 已知问题

- V2 API 需要付费 token，V5.0 不使用
- V1 API 无搜索功能，只能获取热帖和节点话题
- 关键词搜索完全依赖 WebSearch `site:v2ex.com`
- 社区偏向程序员群体，适合技术讨论和工具评测

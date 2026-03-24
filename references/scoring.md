# 评分筛选细则

> 本文件由 SKILL.md V5.1 引用，包含评分框架和参考代码。各平台的流量阈值已迁入 `channels/{platform}.md`。

---

## 核心机制：动态权重评分

**核心原则**：流量数据不可用时，不惩罚内容，而是将权重转移到可评估的维度上。

### 两套权重方案

| 维度 | 有流量数据 | 无流量数据 |
|------|-----------|-----------|
| **流量指标** | 30 分 | 0 分（不参与评分） |
| **内容质量** | 35 分 | 50 分 |
| **时效性** | 20 分 | 30 分 |
| **作者权威性** | 15 分 | 20 分 |

**判断规则**：以下情况视为「无流量数据」：
- 无 API 流量指标的通道：通用网页、LinkedIn、抖音、V2EX(WebSearch)、播客、RSS、微信
- Twitter/X（bird CLI 未返回 engagement 或 Exa 未返回 likes/retweets 数据时）
- 任何平台 API 返回的流量字段为空或为 0 且无法区分是「真实零流量」还是「数据缺失」

### 有流量数据的通道

| 通道 | 流量字段 | 阈值参考 |
|------|---------|---------|
| Reddit | score | 详见 `channels/reddit.md` |
| Twitter | likes + retweets | 详见 `channels/twitter.md` |
| Medium | claps | 详见 `channels/medium.md` |
| YouTube | view_count | 详见 `channels/youtube.md` |
| 知乎 | voteup_count | 详见 `channels/zhihu.md` |
| 小红书 | likes, collections | 详见 `channels/xiaohongshu.md` |
| Bilibili | play | 详见 `channels/bilibili.md` |
| 微博 | reposts + attitudes | 详见 `channels/weibo.md` |
| 雪球 | reply + retweet | 详见 `channels/xueqiu.md` |

---

## 各维度评分细则

### 1. 流量指标（有数据时 30 分，无数据时 0 分）

各平台的具体流量阈值（高分 30 / 中高 23 / 中分 15 / 低分 8）已迁入对应的 `channels/{platform}.md` 文件。评分时参考对应通道文件的「评分阈值」段落。

---

### 2. 内容质量（有流量数据时 35 分，无流量数据时 50 分）

| 子维度 | 有流量数据 | 无流量数据 | 评判标准 |
|--------|-----------|-----------|---------|
| **相关度** | 12 分 | 17 分 | 标题和内容是否精准匹配搜索意图（匹配意图而非字面关键词） |
| **深度** | 12 分 | 17 分 | 是否有具体案例/代码/截图/实战经验/数据支撑 |
| **完整性** | 11 分 | 16 分 | 是否覆盖问题的多个方面，信息是否自洽 |

---

### 3. 时效性（有流量数据时 20 分，无流量数据时 30 分）

| 时间范围 | 有流量数据 | 无流量数据 |
|---------|-----------|-----------|
| 7 天内 | 20 分 | 30 分 |
| 1 个月内 | 15 分 | 23 分 |
| 3 个月内 | 10 分 | 15 分 |
| 超过 3 个月 | 5 分 | 8 分 |
| 无日期信息 | 8 分 | 12 分 |

---

### 4. 作者权威性（有流量数据时 15 分，无流量数据时 20 分）

| 类型 | 有流量数据 | 无流量数据 | 举例 |
|------|-----------|-----------|------|
| 官方账号/知名开发者 | 15 分 | 20 分 | OpenAI 官方、知名独立开发者 |
| 活跃贡献者 | 10 分 | 14 分 | 平台活跃博主、经验丰富的用户 |
| 普通用户 | 7 分 | 10 分 | 一般用户帖子 |
| 无法判断 | 7 分 | 10 分 | 匿名或信息不足 |

---

### 5. 信息源层级（±15 分叠加修正）

一手源和三手转述的信息价值天差地别。此维度作为叠加修正，在四维基础分上额外加减。

| 层级 | 特征 | 加分 | 示例 |
|------|------|------|------|
| **一手源** | 原创者/官方直接发布 | +15 | 开发者推文、官方 changelog、原创博客、repo release |
| **二手分析** | 基于一手源的深度加工 | +8 | 技术评测、Reddit/知乎深度讨论、YouTube 教程 |
| **三手转述** | 简单搬运/翻译/聚合 | 0 | 新闻资讯站、翻译搬运、AI 自动摘要 |
| **低质搬运** | 标题党/洗稿/无信息增量 | -10 | 标题党新闻、多层转载、SEO 垃圾 |

**判定启发式**：
- URL 是官方域名（openai.com, github.com/xxx） → 一手
- 作者是产品/项目相关人 → 一手
- 内容含原创截图/代码/实验数据 → 一手或二手
- 内容仅引用/转述其他来源且无新分析 → 三手
- 当 user-dna `info_preference = "一手信息源"` 时，三手降权加倍（从 0 变为 -10）

叠加后总分仍以 100 分封顶、0 分保底。

---

### 6. 话题亲和度加权

评分最终阶段乘以话题亲和度系数：

```
final_score = base_score × (0.7 + 0.3 × affinity)
```

亲和度详见 `references/topic-affinity.md`。高亲和通道的结果天然有分数优势。

---

## 平台多样性约束

最终输出必须满足以下多样性要求：

1. **单一平台上限**：任何平台最多贡献最终结果的 **50%**（如输出 12 条，单平台最多 6 条）
2. **最低平台数**：最终结果必须覆盖 **≥ 3 个不同平台**
3. **替补规则**：如果某平台超出上限，将该平台评分最低的结果替换为下一个未入选平台中评分最高的结果

---

## 用户画像加分（±10 分）

当 config 中配置了 `user_profile` 时，在四维基础分上叠加画像加分。这是一个**叠加修正**，不改变基础评分结构。

### 配置格式

```json
"user_profile": {
    "identity": "独立开发者，关注 AI 工具和内容创作",
    "focus": ["AI Agent", "Claude Code", "内容创业", "独立开发"],
    "low_priority": ["企业级解决方案", "Java 后端", "传统运维"]
}
```

### 匹配规则

| 匹配程度 | 加分 | 判定标准 |
|---------|------|---------|
| **强相关** | +10 | 内容直接命中 `focus` 列表中的关键词/领域 |
| **弱相关** | +5 | 内容与 `focus` 间接关联（如 `focus` 含"AI Agent"，内容是"LLM 应用开发"） |
| **中性** | 0 | 无法判断与 `identity` 或 `focus` 的关系 |
| **低优先级** | -5 | 内容主要关于 `low_priority` 中的话题 |

### 约束

- 叠加后总分 **封顶 100 分、保底 0 分**
- 未配置 `user_profile` 或字段为空时，此维度不生效，不影响任何结果
- 画像匹配基于语义理解，不是字面关键词匹配

---

## 评分参考代码

```python
def has_traffic_data(item, platform):
    """判断是否有可用的流量数据"""
    # 无 API 流量指标的通道
    NO_TRAFFIC = {"general_web", "linkedin", "douyin", "v2ex", "podcast", "rss", "wechat"}
    if platform in NO_TRAFFIC:
        return False
    if platform == "twitter":
        return item.get("likes", 0) > 0 or item.get("retweets", 0) > 0
    if platform == "reddit":
        return "score" in item and item["score"] is not None
    if platform == "youtube":
        return item.get("view_count", 0) > 0
    if platform == "bilibili":
        return item.get("play", 0) > 0
    if platform == "zhihu":
        return "votes" in item and item["votes"] is not None
    if platform == "xiaohongshu":
        return "likes" in item and item["likes"] is not None
    if platform == "medium":
        return item.get("claps", 0) > 0
    if platform == "weibo":
        return item.get("reposts", 0) > 0 or item.get("attitudes", 0) > 0
    if platform == "xueqiu":
        return item.get("reply_count", 0) > 0 or item.get("retweet_count", 0) > 0
    return False


def score_traffic(item, platform):
    """流量指标评分（满分 30）— 阈值与各 channel 文件一致"""
    if platform == "reddit":
        s = item.get("score", 0)
        if s >= 100: return 30
        elif s >= 50: return 23
        elif s >= 10: return 15
        else: return 8
    elif platform == "twitter":
        engagement = item.get("likes", 0) + item.get("retweets", 0)
        if engagement >= 500: return 30
        elif engagement >= 100: return 23
        elif engagement >= 20: return 15
        else: return 8
    elif platform == "medium":
        claps = item.get("claps", 0)
        if claps >= 1000: return 30
        elif claps >= 500: return 23
        elif claps >= 100: return 15
        else: return 8
    elif platform == "youtube":
        views = item.get("view_count", 0)
        if views >= 10000: return 30
        elif views >= 5000: return 23
        elif views >= 1000: return 15
        else: return 8
    elif platform == "bilibili":
        play = item.get("play", 0)
        if play >= 50000: return 30
        elif play >= 10000: return 23
        elif play >= 2000: return 15
        else: return 8
    elif platform == "zhihu":
        votes = item.get("votes", 0)
        if votes >= 500: return 30
        elif votes >= 100: return 23
        elif votes >= 20: return 15
        else: return 8
    elif platform == "xiaohongshu":
        likes = item.get("likes", 0)
        if likes >= 1000: return 30
        elif likes >= 500: return 23
        elif likes >= 100: return 15
        else: return 8
    elif platform == "weibo":
        engagement = item.get("reposts", 0) + item.get("attitudes", 0)
        if engagement >= 1000: return 30
        elif engagement >= 200: return 23
        elif engagement >= 50: return 15
        else: return 8
    elif platform == "xueqiu":
        engagement = item.get("reply_count", 0) + item.get("retweet_count", 0)
        if engagement >= 200: return 30
        elif engagement >= 50: return 23
        elif engagement >= 10: return 15
        else: return 8
    return 0


def score_content(item, platform, keyword):
    """动态权重评分（总分 100）"""
    has_traffic = has_traffic_data(item, platform)

    # 1. 流量指标
    traffic_score = score_traffic(item, platform) if has_traffic else 0

    # 2. 内容质量
    quality_max = 35 if has_traffic else 50
    relevance_max = 12 if has_traffic else 17
    depth_max = 12 if has_traffic else 17
    completeness_max = 11 if has_traffic else 16

    quality_score = 0
    if keyword.lower() in item.get("title", "").lower():
        quality_score += relevance_max
    text = item.get("text", "") or item.get("content", "")
    if len(text) > 300:
        quality_score += depth_max
    if item.get("url") and item.get("author"):
        quality_score += completeness_max

    # 3. 时效性
    import time
    now = time.time()
    created = item.get("created", item.get("pubdate", item.get("created_at", 0)))
    # 处理毫秒时间戳 (雪球等)
    if created and created > 1e12:
        created = created / 1000
    if has_traffic:
        if created > 0:
            days_ago = (now - created) / 86400
            if days_ago <= 7: time_score = 20
            elif days_ago <= 30: time_score = 15
            elif days_ago <= 90: time_score = 10
            else: time_score = 5
        else:
            time_score = 8
    else:
        if created > 0:
            days_ago = (now - created) / 86400
            if days_ago <= 7: time_score = 30
            elif days_ago <= 30: time_score = 23
            elif days_ago <= 90: time_score = 15
            else: time_score = 8
        else:
            time_score = 12

    # 4. 作者权威性
    authority_score = 10 if has_traffic else 14  # 默认活跃贡献者

    return traffic_score + quality_score + time_score + authority_score


# 评分并排序
all_results = []
for platform, items in search_results.items():
    for item in items:
        item["platform"] = platform
        item["total_score"] = score_content(item, platform, keyword)
        all_results.append(item)

ranked = sorted(all_results, key=lambda x: x["total_score"], reverse=True)

# 应用平台多样性约束
from collections import Counter
final_results = []
platform_count = Counter()
max_per_platform = max(1, 15 // 2)  # 50% 上限

for item in ranked:
    p = item["platform"]
    if platform_count[p] < max_per_platform:
        final_results.append(item)
        platform_count[p] += 1
    if len(final_results) >= 15:
        break

# 检查是否覆盖 ≥ 3 个平台
if len(platform_count) < 3:
    for item in ranked:
        if item["platform"] not in platform_count and item not in final_results:
            final_results.append(item)
            platform_count[item["platform"]] += 1
            if len(platform_count) >= 3:
                break
```

---

## 设计说明

### 为什么用动态权重而非固定默认分？

旧方案给无流量数据的内容一个「默认中分」，问题是：
1. 默认分意味着这些内容在流量维度永远拿不到高分，被系统性压低
2. 不同平台的「默认中分」需要人工调整，规则复杂且不一致

动态权重的逻辑：**没有数据就不评这个维度，把权重给有数据的维度**。这样所有内容都在可评估的维度上公平竞争。

### 为什么流量权重从 40% 降到 30%？

流量高 ≠ 内容好。标题党、泛内容也能高播放。内容质量维度（意图匹配、深度、完整性）才是用户最终获得价值的关键，应该是第一权重。

### 为什么平台阈值迁到 channel 文件？

16 个通道的阈值集中在一个文件会膨胀难维护。每个通道的阈值和其搜索实现放在一起，修改单个通道时只需改一个文件。

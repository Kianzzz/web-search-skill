# LinkedIn 搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | linkedin |
| 搜索方式 | WebSearch (site:linkedin.com) |
| 凭证需求 | 无 |
| 流量指标 | 无 |
| 依赖工具 | WebSearch 工具 |
| 兜底方式 | 不适用（自身即 WebSearch 方式） |

## 搜索实现

```
WebSearch "site:linkedin.com ${keyword}"
```

### 关键词优化

LinkedIn 内容以英文为主，关键词建议英文化：

- 搜索文章/帖子：`site:linkedin.com/pulse "${keyword}"`
- 搜索公司页面：`site:linkedin.com/company "${keyword}"`
- 搜索讨论：`site:linkedin.com/posts "${keyword}"`

## 结果格式

WebSearch 返回的标准搜索结果：

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 页面标题 |
| url | string | LinkedIn 链接 |
| snippet | string | 摘要片段 |

## 评分阈值

无流量数据 → 固定走「无流量数据」权重方案。

## 已知问题

- LinkedIn 反爬极其严格，Fetch 提取完整内容几乎总是失败
- 未登录用户只能看到有限内容，深度内容被登录墙拦截
- 适合发现线索（标题+摘要），不适合获取完整内容
- 以英文职场/专业内容为主，中文内容极少

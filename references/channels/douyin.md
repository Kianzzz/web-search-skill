# 抖音搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | douyin |
| 搜索方式 | WebSearch (site:douyin.com) |
| 凭证需求 | 无 |
| 流量指标 | 无 |
| 依赖工具 | WebSearch 工具 |
| 兜底方式 | 不适用（自身即 WebSearch 方式） |

## 搜索实现

```
WebSearch "site:douyin.com ${keyword}"
```

### 关键词优化

抖音内容以视频为主，WebSearch 结果多为视频落地页：

- 搜索用户分享：`"抖音" "${keyword}" 分享`
- 搜索热门话题：`"抖音" "#${keyword}" 话题`

## 结果格式

WebSearch 返回的标准搜索结果：

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 视频标题 |
| url | string | 抖音链接 |
| snippet | string | 摘要片段 |

## 评分阈值

无流量数据 → 固定走「无流量数据」权重方案。

## 已知问题

- 抖音内容是视频优先，WebSearch 能获取的文字信息有限
- 落地页通常需要 App 或登录才能查看完整内容
- Fetch 提取完整内容几乎总是失败（SPA + 反爬）
- 适合发现热门话题/趋势，不适合获取深度内容
- 中文生活/娱乐/知识内容为主

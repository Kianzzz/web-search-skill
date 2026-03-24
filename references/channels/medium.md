# Medium 搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | medium |
| 搜索方式 | DuckDuckGo (site:medium.com) |
| 凭证需求 | 无 |
| 流量指标 | claps (通常不可获取) |
| 依赖工具 | npx ducksearch |
| 兜底方式 | `WebSearch` `site:medium.com ${keyword}` |

## 搜索实现

```bash
npx -y ducksearch search "site:medium.com ${keyword}" -n 20 --json
```

**说明**: DuckDuckGo 不返回 claps 数据，Medium 搜索通常走「无流量数据」权重方案。

## 结果格式

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 文章标题 |
| url | string | Medium 文章链接 |
| snippet | string | 摘要片段 |

## 评分阈值

| 高分 (30) | 中高分 (23) | 中分 (15) | 低分 (8) |
|----------|------------|----------|---------|
| claps ≥ 1000 | 500-1000 | 100-500 | < 100 |

**实际情况**: DuckDuckGo 搜索不返回 claps，绝大多数情况走无流量权重方案（质量 50 + 时效 30 + 权威 20）。

## 已知问题

- Medium 付费墙限制：部分文章需要 Medium 会员才能完整阅读
- DuckDuckGo 的 site: 搜索结果可能不如 Google 全面
- 英文为主，中文内容极少
- ducksearch 偶尔因 DuckDuckGo 反爬返回空结果

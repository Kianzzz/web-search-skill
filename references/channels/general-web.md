# 通用网页搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | general_web |
| 搜索方式 | WebSearch (Claude 内置工具) |
| 凭证需求 | 无 |
| 流量指标 | 无 |
| 依赖工具 | WebSearch 工具 |
| 兜底方式 | 不适用（自身即兜底手段） |

## 搜索实现

直接使用 `WebSearch` 工具，传入搜索关键词。不需要额外 API 或代码。

### 关键词策略

通用网页搜索的关键词应与其他平台不同，侧重于长尾内容：

- **博客/教程**：`"${keyword} tutorial"`, `"${keyword} 教程 实战"`
- **文档站**：`"${keyword} documentation"`, `"${keyword} 官方文档"`
- **Gist/代码片段**：`"${keyword} gist"`, `"${keyword} code example"`
- **论坛讨论**：`"${keyword} forum discussion"`

### 搜索量

每次调用 WebSearch 返回约 5-10 条结果，建议用 2-3 组不同关键词搜索，合计约 **20 条**原始结果。

## 结果格式

WebSearch 返回的标准搜索结果：

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 页面标题 |
| url | string | 页面链接 |
| snippet | string | 摘要片段 |

## 评分阈值

无流量数据 → 固定走「无流量数据」权重方案（质量 50 + 时效 30 + 权威 20）。

## 已知问题

- 无流量指标，无法区分热门/冷门内容
- 优先用于补充，不替代 API 平台的精准搜索
- 当其他平台 API 搜索失败时，可用 `WebSearch` 加 `site:` 限定作为兜底
- 搜索结果受 WebSearch 工具的内部排序算法影响

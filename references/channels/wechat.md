# 微信公众号搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | wechat |
| 搜索方式 | 跨 skill 调用 (wechat-extractor) |
| 凭证需求 | 依赖 wechat-extractor skill 的后端凭证配置 |
| 流量指标 | 无 (阅读数需额外 API, 不在搜索阶段获取) |
| 依赖工具 | wechat-extractor skill |
| 兜底方式 | `WebSearch` `site:mp.weixin.qq.com ${keyword}` |

## 搜索实现

通过 wechat-extractor skill 的 Mode 2 (账号搜索) 能力实现：

### 步骤一: 搜索公众号

```bash
# 调用 wechat-extractor 的搜索 API
curl -s "http://localhost:8080/api/search?query=${keyword}&type=account&limit=5"
```

### 步骤二: 获取文章列表

```bash
# 获取指定公众号的近期文章
curl -s "http://localhost:8080/api/articles?fakeid=${fakeid}&count=10"
```

### 简化方式

如果 wechat-extractor 后端未运行，直接用 WebSearch 兜底：

```
WebSearch "site:mp.weixin.qq.com ${keyword}"
```

## 结果格式

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 文章标题 |
| url | string | 文章链接 |
| author | string | 公众号名称 |
| publish_time | string | 发布时间 |
| digest | string | 摘要 |

## 评分阈值

无流量数据 → 固定走「无流量数据」权重方案。

## 已知问题

- 完全依赖 wechat-extractor skill 的配置和运行状态
- wechat-extractor 后端未启动时只能用 WebSearch 兜底，质量显著下降
- 微信公众号文章 URL 有时效限制，过期后可能无法访问
- 搜索范围受限于微信搜索引擎的覆盖面
- Doctor 健康检查会检测 wechat-extractor 可用性

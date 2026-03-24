# 播客/小宇宙搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | podcast |
| 搜索方式 | WebSearch (site:xiaoyuzhou.com) |
| 凭证需求 | 无 |
| 流量指标 | 无 |
| 依赖工具 | WebSearch 工具 |
| 兜底方式 | 不适用（自身即 WebSearch 方式） |

## 搜索实现

```
WebSearch "site:xiaoyuzhou.com ${keyword}"
```

### 关键词优化

- 搜索播客节目：`site:xiaoyuzhou.com "${keyword}" 播客`
- 搜索特定话题：`site:xiaoyuzhou.com "${keyword}" 聊聊`
- 也可扩展搜索其他播客平台：`"${keyword}" podcast site:podcasts.apple.com`

## 结果格式

WebSearch 返回的标准搜索结果：

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 节目/单集标题 |
| url | string | 小宇宙链接 |
| snippet | string | 节目描述/单集简介 |

## 评分阈值

无流量数据 → 固定走「无流量数据」权重方案。

## 已知问题

- 播客内容是音频为主，WebSearch 只能获取标题和文字描述
- 内容深度依赖节目 shownotes 质量（部分节目无 shownotes）
- 音频转文字需要额外工具（Groq Whisper 等），V5.0 暂不实现
- 适合发现话题线索，不适合获取可引用的具体内容
- 中文播客为主（小宇宙），英文播客需搜索 Apple Podcasts / Spotify

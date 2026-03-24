# 小红书搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | xiaohongshu |
| 搜索方式 | MCP (本地服务) |
| 凭证需求 | MCP 服务自动管理 (~3 个月有效, 扫码登录) |
| 流量指标 | likes, collections |
| 依赖工具 | xiaohongshu-mcp-darwin-arm64 |
| 兜底方式 | `WebSearch` `site:xiaohongshu.com ${keyword}` |

## 搜索实现

```bash
# 启动服务
~/Library/Application\ Support/xiaohongshu-mcp/xiaohongshu-mcp-darwin-arm64 &
XHS_PID=$!
sleep 2

# 搜索
curl -s -X POST http://localhost:18060/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"tools/call","params":{"name":"search_feeds","arguments":{"keyword":"关键词","count":20}},"id":1}'

# 关闭服务
kill $XHS_PID
```

## 结果精简

**[重要] XHS MCP 返回大量冗余 JSON 字段，会严重消耗 token。搜索后必须精简结果。**

从 MCP 响应中仅提取以下字段，丢弃所有其他内容：

| 保留字段 | 说明 |
|---------|------|
| id | 笔记 ID |
| title | 笔记标题 |
| content | 正文（截取前 500 字符） |
| author | 作者昵称 |
| likes | 点赞数 |
| collections | 收藏数 |
| image_urls | 图片 URL 列表（仅保留前 3 张） |

**丢弃字段示例**: user_id, avatar, comments_raw, tag_list_full, share_info, location_info, interaction_info 等大体积嵌套对象。

## 评分阈值

| 高分 (30) | 中高分 (23) | 中分 (15) | 低分 (8) |
|----------|------------|----------|---------|
| 点赞 ≥ 1000 | 500-1000 | 100-500 | < 100 |

## 已知问题

- MCP 服务需要先手动启动，否则连接失败
- 首次使用需扫码登录，session 约 3 个月有效
- 内容偏生活化和感性表达，技术深度有限
- 搜索结果受小红书推荐算法影响，不完全按关键词匹配

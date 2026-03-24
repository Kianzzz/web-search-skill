# 多级内容提取（Fetch 降级策略）

> 本文件由 SKILL.md V5.0 引用。当需要抓取搜索结果的完整内容时，按以下层级依次尝试。

---

## 前置检查：站点经验

**在执行任何 Fetch 层级之前**，检查 `references/site-patterns/{domain}.md` 是否存在：
- 如果存在 → 读取该文件，按其「有效模式」中记录的策略执行（特定 UA、选择器、已知可用方法）
- 如果不存在 → 按下方标准降级流程执行

**Fetch 完成后**，如果发现了新的域名特定模式（某个 UA 有效、某个选择器可用、某个方法失败），将其追加到对应的 site-patterns 文件中。

---

## 降级层级总览

| 层级 | 方式 | 适用场景 | 延迟 | 成功率 |
|------|------|---------|------|--------|
| Tier 1 | WebFetch（内置工具） | 默认首选 | 低 | ~70% |
| Tier 2 | r.jina.ai（Markdown 输出） | Tier 1 失败 / 需要干净 Markdown | 低 | ~85% |
| Tier 3 | curl + UA 轮换 | 反爬严格的站点 | 中 | ~60% |
| Tier 4 | Wayback Machine | 原始页面已下线或被封锁 | 高 | ~40% |

**默认策略**：Tier 1 → Tier 2 即停。Tier 3/4 仅在高价值内容（评分 ≥ 80）且前两级均失败时使用。

---

## Tier 1: WebFetch（内置工具）

Claude 内置的 WebFetch 工具，直接传入 URL 和提取提示词。

### 使用方式

直接调用 `WebFetch` 工具：
- `url`: 目标页面 URL
- `prompt`: 提取指令，如 "提取文章正文内容，忽略导航和广告"

### 优点
- 无需额外依赖
- 自动处理 HTML → Markdown
- 内置 15 分钟缓存

### 常见失败场景
- 页面需要 JavaScript 渲染（SPA）
- 反爬机制（Cloudflare、验证码）
- 页面重定向到不同域名

---

## Tier 2: r.jina.ai（Markdown 输出）

Jina Reader 提供免费的网页转 Markdown 服务（免费额度 10M tokens）。

### 使用方式

```bash
# 基础用法：在 URL 前加 https://r.jina.ai/
curl -s "https://r.jina.ai/https://example.com/article" \
  -H "Accept: text/markdown"
```

### 通过 WebFetch 调用

也可以通过 WebFetch 工具访问 `https://r.jina.ai/${target_url}`，让 Jina 先将页面转为 Markdown，再由 WebFetch 读取。

### 优点
- 输出干净的 Markdown 格式
- 自动去除广告和导航
- 支持 JavaScript 渲染的页面
- 免费额度充足（10M tokens）

### 注意事项
- 部分网站可能阻止 Jina 的爬虫 UA
- 不适合需要登录的页面

---

## Tier 3: curl + UA 轮换

当目标站点有基础反爬时，使用 curl 配合不同 User-Agent 尝试。

### 使用方式

```bash
# UA 列表（轮换使用）
UA_CHROME="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36"
UA_FIREFOX="Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:133.0) Gecko/20100101 Firefox/133.0"
UA_SAFARI="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.2 Safari/605.1.15"

# 尝试抓取
curl -sL "$URL" \
  -H "User-Agent: $UA_CHROME" \
  -H "Accept: text/html,application/xhtml+xml" \
  -H "Accept-Language: en-US,en;q=0.9,zh-CN;q=0.8" \
  --max-time 15 \
  -o /tmp/fetched_page.html

# 提取正文（简单方式：交给 WebFetch 处理本地文件内容）
```

### 适用场景
- 基于 UA 的简单反爬
- 需要自定义请求头的站点

### 限制
- 无法绕过 Cloudflare 等高级反爬
- 无法处理需要 JavaScript 渲染的页面
- 输出为原始 HTML，需要额外处理

---

## Tier 4: Wayback Machine

当原始页面已下线、被删除、或所有前级方式均失败时，通过 web.archive.org 获取历史快照。

### 使用方式

```bash
# 查询是否有存档
curl -s "https://archive.org/wayback/available?url=${TARGET_URL}" | python3 -c "
import sys, json
data = json.load(sys.stdin)
snapshot = data.get('archived_snapshots', {}).get('closest', {})
if snapshot.get('available'):
    print(snapshot['url'])
else:
    print('NO_ARCHIVE')
"
```

### 通过 WebFetch 访问存档

如果上面返回了存档 URL，直接用 WebFetch 或 Jina Reader 抓取该存档 URL。

### 适用场景
- 原始页面 404 / 已删除
- 原始页面被 Cloudflare 等严格封锁
- 需要查看历史版本的内容

### 限制
- 存档可能不是最新版本
- 不是所有页面都有存档
- 延迟较高（需要查询 + 加载存档）

---

## 降级决策流程

```
需要抓取完整内容
    │
    ├── Tier 1: WebFetch(url, prompt)
    │       ├── 成功 → 返回内容
    │       └── 失败 ↓
    │
    ├── Tier 2: WebFetch("https://r.jina.ai/" + url, prompt)
    │       ├── 成功 → 返回内容
    │       └── 失败 → 检查内容价值
    │               ├── 评分 < 80 → 跳过该条目
    │               └── 评分 ≥ 80 ↓
    │
    ├── Tier 3: curl + UA 轮换
    │       ├── 成功 → 返回内容
    │       └── 失败 ↓
    │
    └── Tier 4: Wayback Machine
            ├── 有存档 → 抓取存档内容
            └── 无存档 → 标记该条目为"内容不可获取"，保留元信息
```

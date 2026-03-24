# Web Search Skill V5.1

Claude Code 多平台智能搜索技能 — 16 通道 + 话题亲和矩阵 + 信息源层级 + 用户 DNA 个性化。

## 特性

- **16 搜索通道**: Reddit, Twitter/X, YouTube, Medium, 知乎, 小红书, Bilibili, 微博, V2EX, 雪球, LinkedIn, 抖音, RSS, 微信公众号, 播客, 通用网页
- **话题-平台亲和矩阵**: 8 话题领域 × 16 通道的量化亲和度，自动选择最佳通道组合
- **信息源层级评分**: 一手源 +15 / 二手分析 +8 / 三手转述 0 / 低质搬运 -10
- **用户 DNA**: 稳定层（角色/偏好/受众）+ 动态层（多领域兴趣自动追踪）
- **搜后反馈飞轮**: ABC 评价 → 亲和度渐进校准 → 越用越精准
- **模块化通道**: 每通道独立文件，含搜索实现 + 评分阈值 + 已知问题
- **并行搜索**: Group A (API Bash) + Group B (WebSearch) 同时执行
- **通道诊断**: 一键检测 16 通道健康状态

## 安装

```bash
# 复制到 Claude Code skills 目录
cp -r . ~/.claude/skills/web-search/
```

## 文件结构

```
web-search/
├── SKILL.md                          # 主技能文件 (V5.1)
└── references/
    ├── scoring.md                    # 评分框架 (动态权重 + 信息源层级 + 亲和度加权)
    ├── fetch-fallback.md             # 4 层内容提取降级策略
    ├── topic-affinity.md             # 话题-平台亲和矩阵 (8×16)
    ├── channels/                     # 16 个模块化通道文件
    │   ├── reddit.md
    │   ├── twitter.md                # bird CLI 主 + Exa 备
    │   ├── youtube.md
    │   ├── medium.md
    │   ├── zhihu.md
    │   ├── xiaohongshu.md            # 含 XHS 结果精简
    │   ├── bilibili.md
    │   ├── weibo.md
    │   ├── v2ex.md
    │   ├── xueqiu.md
    │   ├── linkedin.md
    │   ├── douyin.md
    │   ├── rss.md
    │   ├── wechat.md
    │   ├── podcast.md
    │   └── general-web.md
    ├── site-patterns/                # 域名提取经验 (自动积累)
    └── search-patterns/              # 搜索策略经验 (自动积累)
```

## 版本历史

- **V5.1** — 用户 DNA 稳定层+动态层、信息源层级、话题亲和矩阵、最低通道约束、搜后反馈
- **V5.0** — 16 通道架构、模块化 channel、并行搜索、Doctor 诊断、bird CLI、XHS 精简、站点经验库
- **V4.0** — 搜索策略哲学、灵活平台选择、搜索经验沉淀
- **V3.x** — 意图识别、关键词生成、雪球迭代、动态权重评分

# YouTube 搜索通道

> Version: V5.0 | Updated: 2026-03-24

## 通道信息

| 属性 | 值 |
|------|---|
| 通道 ID | youtube |
| 搜索方式 | yt-dlp CLI |
| 凭证需求 | 无 |
| 流量指标 | view_count |
| 依赖工具 | yt-dlp |
| 兜底方式 | `WebSearch` `site:youtube.com ${keyword}` |

## 搜索实现

```python
import subprocess, json

def search_youtube(keyword, max_results=20):
    cmd = [
        "yt-dlp", f"ytsearch{max_results}:{keyword}",
        "--dump-json", "--no-download", "--flat-playlist"
    ]
    result = subprocess.run(cmd, capture_output=True, text=True, timeout=30)
    videos = []
    for line in result.stdout.strip().split("\n"):
        if line:
            data = json.loads(line)
            videos.append({
                "title": data.get("title", ""),
                "url": data.get("url", data.get("webpage_url", "")),
                "channel": data.get("channel", data.get("uploader", "")),
                "view_count": data.get("view_count", 0),
                "duration": data.get("duration", 0),
            })
    return videos
```

## 结果格式

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 视频标题 |
| url | string | 视频链接 |
| channel | string | 频道名 |
| view_count | int | 播放量 |
| duration | int | 时长（秒） |

## 评分阈值

| 高分 (30) | 中高分 (23) | 中分 (15) | 低分 (8) |
|----------|------------|----------|---------|
| views ≥ 10k | 5k-10k | 1k-5k | < 1k |

## 已知问题

- yt-dlp 需安装 JavaScript 运行时（Node.js 或 deno）
- 搜索速度较慢（约 10-15 秒）
- `--flat-playlist` 模式下 view_count 可能为 0（需要 `--dump-json` 完整模式才有）
- 视频内容无法快速浏览文字，适合教程类搜索

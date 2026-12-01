# video-platforms

一个给 AI 视频剪辑助手用的 Skill：你只说平台名，它就按该平台的规格剪辑和导出。

An agent skill for AI video-editing assistants: just name the platform, and the agent edits and exports to that platform's specs.

## Pro 版 | Pro version

**[Video Platforms Pro](https://www.agensi.io/r/LENGLEON?to=/skills/video-platforms-pro)** — $19，一次买断。在免费版 7 个平台的基础上增加 TikTok、Instagram、Facebook、LinkedIn、Snapchat、Pinterest（共 14 个平台），另有 20 条可直接复制的 FFmpeg 导出命令、标题/封面模板、一稿多发流程和发布前检查清单。

**[Video Platforms Pro](https://www.agensi.io/r/LENGLEON?to=/skills/video-platforms-pro)** — $19 one-time purchase. Adds TikTok, Instagram, Facebook, LinkedIn, Snapchat and Pinterest (14 platforms total) to the free version's 7, plus 20 copy-paste FFmpeg export commands, title/cover templates, a one-master-to-all-platforms workflow and pre-publish checklists.

## 支持的平台 | Platforms

| 平台 | 画幅 | 分辨率 | 最长 | 最大文件 |
|---|---|---|---|---|
| 抖音 Douyin | 9:16 | 1080×1920 | 60 分钟 | 4GB |
| 视频号 WeChat Channels | 9:16 | 1080×1920 | 30 分钟 | 2GB |
| 小红书 Xiaohongshu | 9:16（3:4 最占屏） | 1080×1920 | 15 分钟 | 2GB |
| B 站 Bilibili | 16:9 | 1920×1080 | 账号等级为准 | 8GB |
| 快手 Kuaishou | 9:16 | 1080×1920 | 账号等级为准 | 4GB |
| YouTube（长视频） | 16:9 | 1920×1080 | 12 小时（已验证） | 256GB |
| YouTube Shorts | 9:16 | 1080×1920 | 3 分钟 | 256GB |
| X（免费） | 16:9 / 9:16 / 1:1 | 横 1280×720、竖 720×1280 | 140 秒 | 512MB |
| X（Premium） | 16:9 / 9:16 / 1:1 | 可 1080p | 4 小时 | 16GB |

完整规格、安全区和导出默认值见 `PLATFORMS.md`。

## 用法 | Usage

### Antigravity / Claude Agent Skills

把这个文件夹复制到你的 skills 目录：

```bash
cp -r video-platforms ~/.agents/skills/
```

然后直接对助手说：

- "这个发抖音"
- "发视频号和小红书"
- "这个发 B 站"

助手会按该平台的画幅、分辨率、时长、大小、编码和安全区要求剪辑和导出；一次说多个平台就各出一版。如果助手没有自动用上，补一句"按 video-platforms 这个 skill 来"。

## 规则 | Rules

- 素材严格按拍摄时间顺序排列，不许调换；检查每段方向，颠倒的旋转 180° 修正，不镜像、不翻转。
- 竖屏安全区：顶部留约 12%、底部留约 15%、右侧留约 10%；字幕在画面下方 25% 以内，字号不小于画面高度的 5.5%。
- 超过平台时长或大小上限时，先告知用户并给方案，不要擅自压画质。
- 导出编码：H.264 High、yuv420p、AAC 160k 48kHz、`+faststart`。

## 注意 | Notes

- 规格核实于 2026-11；平台规则经常变，上传前请以各平台官方上传页为准。
- X 竖屏网页上传限高 1900px，1080×1920 会超高，X 竖屏版请用 720×1280。

## License

MIT

# 观影空间 · FRAME（LJH 影院）

一个极简的单页视频放映网站，用于在线观看短片《你为什么不敢拒绝》。页面只保留播放框、作品名与简短观看提示，建议佩戴耳机并切换全屏观看。

## 这个站点是做什么的

- 作为《你为什么不敢拒绝》的独立放映页，把浏览器变成一个干净的观影窗口（16:9 画幅、深色留白）。
- 页面打开时先显示封面与「点击播放」占位层，视频元数据加载完成后自动切换为浏览器原生播放控件（`controls` / `playsinline` / `preload="metadata"`）。
- 无账号、无后端、无构建步骤，整站就是一个 `index.html` 加两件媒体文件，适合直接托管到静态托管平台或作为链接分享。

## 技术栈

纯 HTML5 + CSS（内联）+ 原生 JavaScript（约 20 行），零依赖，不需要 Node 或打包工具。

## 媒体文件说明

| 文件 | 用途 |
| --- | --- |
| `media/film-web.mp4` | 网站实际播放的 Web 版视频，640×360、24 fps，约 20 MiB；原视频未修改 |
| `media/poster.jpg` | 视频封面图 |

使用压缩后的 Web 播放版，是为了符合 Cloudflare Pages 单文件 25 MiB 的上传上限；更多背景见 [`README.txt`](./README.txt)。

## 本地预览

直接用浏览器打开 `index.html` 即可；若需要 HTTP 环境，在本目录运行：

```bash
python -m http.server 8080
# 打开 http://localhost:8080
```

## 部署

静态站点，把本目录直接上传到 Cloudflare Pages，或使用 Wrangler：

```bash
npx wrangler pages deploy . --project-name=<你的 Pages 项目名>
```

## 目录结构

```text
index.html            单页结构与样式、播放切换脚本
README.md             本说明
README.txt            视频播放版规格说明
media/film-web.mp4    Web 播放版短片
media/poster.jpg      封面海报
```

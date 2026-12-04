# Serving MiniMax-M4

算力约束下的推理系统设计 — 一篇基于 MiniMax-M4 Technical Report 的独立 Engineering Deep Dive。

[文章 HTML](index.html) · [社交分享封面（SVG）](figures/cover.svg) · [官方技术报告](https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf)

## Preview

无需 Node.js、依赖安装或构建。克隆后直接在浏览器打开 `index.html`，或运行：

```sh
python -m http.server 8000
```

访问 `http://localhost:8000`。页面支持桌面、移动端和浏览器打印；复杂时序图在窄屏内可横向滚动。GitHub 文件浏览器展示的是 HTML 源码，不是网页预览。

## Publication

- `index.html` 是唯一正文源，含 CSS、图表、公式、来源链接；无需外部字体、脚本或 CDN。
- `figures/cover.svg` 为 1200×630 社交分享封面，可用浏览器或 Inkscape 导出 PNG。
- 如需托管网页，可在合并后于 GitHub Settings → Pages 选择 main / root（仓库权限与 Pages 可用性以实际设置为准）。本提交不自动启用 Pages。

性能数值来自 MiniMax 报告，机制图为独立重绘；不宣称自行完成性能复现。图表与正文精简为 4 节、7 幅图，不复述完整模型训练报告。

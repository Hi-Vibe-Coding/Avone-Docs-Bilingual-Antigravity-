# Avone Shopify 主题文档（中英双语版）

本项目是 **Avone v6.0 Shopify Theme** 官方文档（[adornthemes.com/documentation/avone/](https://www.adornthemes.com/documentation/avone/)）的简体中文翻译与中英双语对照阅读版本，完整保留原网页 DOM 结构、左侧目录导航与全部配图。

## 在线访问

- **GitHub Pages**：<https://hi-vibe-coding.github.io/Avone-Docs-Bilingual-Antigravity-/>

## 核心特性

- **原结构完整保留**：保留原始左侧导航栏（`#documenter_sidebar`）、章节锚点跳转与正文排版样式。
- **左上角 `中文 / English / Original` 切换**：
  - **中文 / English**：在当前页即时切换简体中文与原版英文内容，不刷新页面、不丢失当前滚动位置，并通过 `localStorage` 记住语言偏好。
  - **Original**：在新标签页打开原站对应章节位置（自动匹配当前视口最近的 `#section` 锚点），方便逐段对照。
- **图片与资源原样引用**：页面内全部 159 张图片与样式表均直接引用原站 URL（未下载、未转码），确保本地与线上均可正常加载显示。
- **翻译保护与一致性**：严格遵守术语表（如 `Theme → 主题`、`Section → 区块`、`Block → 子块`、`Collection → 系列`、`Preset → 预设模板`、`Swatch → 色板`、`Drawer → 抽屉式购物车`、`Quick View → 快速查看`、`Megamenu → 大型下拉菜单`）；`<code>` / `<pre>`、文件名（`.json` / `.liquid` / `.js` 等）、Shopify 后台路径与所有 `href` / `src` 均受保护未改动。

## 文件说明

| 文件 | 说明 |
|---|---|
| `index.html` | GitHub Pages 入口页面（与 `zh.html` 内容同步） |
| `zh.html` | 中英双语切换版主文档页面 |
| `diff-report.md` | 受保护未翻译元素清单（图片 ID 映射、`<code>` 块、链接与文件名）及交付校验记录 |
| `草稿.md` | 需求记录草稿 |

## 本地查看与更新部署

1. **本地查看**：直接在浏览器打开 `index.html` 或 `zh.html` 即可（需联网加载原站图片与样式）。
2. **更新部署**：修改 `zh.html` 后请同步覆盖 `index.html`，提交并推送到 `main` 分支后，GitHub Pages 会自动重新构建并发布。

## 声明

- 原文档内容、图片与样式版权均归 [AdornThemes](https://www.adornthemes.com/) 所有，本项目仅用于中文阅读与对照参考。
- 侧边栏外链页签 `Create custom page` 指向外部知识库文章，暂未纳入翻译范围。

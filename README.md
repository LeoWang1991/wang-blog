# Wang 的小站

个人静态博客，基于 [Astro](https://astro.build/) 构建，部署在 Vercel，域名 https://wangjx.vercel.app 。

标语：记录生活，记录思考。

## 写一篇文章

在 `src/content/posts/` 目录下新建一个 Markdown 文件，文件名就是文章的 URL slug，例如 `my-first-post.md` 对应 `/posts/my-first-post/`。

文件开头写 frontmatter：

```markdown
---
title: '文章标题'
description: '一句话简介，会显示在首页列表和 RSS 里'
pubDate: 2026-12-22
tags: ['技术', '随记']
category: '技术'
cover: '/covers/my-first-post.svg'
draft: false
---

正文从这里开始，正常写 Markdown 就行。
```

字段说明：

| 字段          | 必填 | 说明                                           |
| ------------- | ---- | ---------------------------------------------- |
| `title`       | 是   | 文章标题                                       |
| `description` | 否   | 简介，默认空，首页列表最多显示两行             |
| `pubDate`     | 是   | 发布日期，格式 `YYYY-MM-DD`，页面显示为 `YYYY.MM.DD` |
| `tags`        | 否   | 标签数组，默认空，参与搜索                     |
| `category`    | 否   | 分类，默认 `随记`，首页工具栏可按分类筛选      |
| `cover`       | 否   | 封面图路径，见下；不填则显示占位图             |
| `draft`       | 否   | `true` 时不发布（首页、搜索和 RSS 都不显示）   |

## 封面图

每篇文章都配一张根据标题/内容生成的封面插图：由 Muse 生成 SVG 线稿（黑灰线条、米白底，2:1 比例），放在 `public/covers/<slug>.svg`，再在 frontmatter 里用 `cover: '/covers/<slug>.svg'` 引用。SVG 是纯文本文件，可以随文章一起提交到 GitHub。首页网格和文章页顶部都会显示这张封面。

正文配图放在 `public/images/` 下，用 `![说明](/images/xxx.png)` 引用（注意：二进制图片无法通过 Muse 的 GitHub 推送提交，优先用 SVG）。

## 功能

- 首页两列封面网格，工具栏支持按分类筛选、按标题/简介/标签/分类/正文全文搜索（构建时生成索引，浏览器本地匹配，无后端）
- 分页：每页 10 篇，超过一页才显示上一页/下一页
- 暗黑模式：页脚最右侧图标切换，选择会记住，首次访问跟随系统
- RSS：`/rss.xml`；Sitemap：`/sitemap-index.xml`

## 本地开发

```bash
npm install     # 安装依赖
npm run dev     # 本地预览，默认 http://localhost:4321
npm run build   # 构建到 dist/
npm run preview # 预览构建结果
```

## 发布

推送到 GitHub `main` 分支后，Vercel 会自动构建并部署，无需手动操作。

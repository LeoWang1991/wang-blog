# Wang 的小站

个人静态博客，基于 [Astro](https://astro.build/) 构建，部署在 Vercel。

## 写一篇文章

在 `src/content/posts/` 目录下新建一个 Markdown 文件，文件名就是文章的 URL slug，例如 `my-first-post.md` 对应 `/posts/my-first-post/`。

文件开头写 frontmatter：

```markdown
---
title: '文章标题'
description: '一句话简介，会显示在首页列表和 RSS 里'
pubDate: 2026-12-22
tags: ['技术', '随记']
draft: false
---

正文从这里开始，正常写 Markdown 就行。
```

字段说明：

| 字段          | 必填 | 说明                                     |
| ------------- | ---- | ---------------------------------------- |
| `title`       | 是   | 文章标题                                 |
| `description` | 否   | 简介，默认空                             |
| `pubDate`     | 是   | 发布日期，格式 `YYYY-MM-DD`              |
| `tags`        | 否   | 标签数组，默认空                         |
| `draft`       | 否   | `true` 时不发布（首页和 RSS 都不显示）   |

配图放在 `public/images/` 下，正文里用 `![说明](/images/xxx.png)` 引用。

## 本地开发

```bash
npm install     # 安装依赖
npm run dev     # 本地预览，默认 http://localhost:4321
npm run build   # 构建到 dist/
npm run preview # 预览构建结果
```

## 发布

推送到 GitHub `main` 分支后，Vercel 会自动构建并部署，无需手动操作。

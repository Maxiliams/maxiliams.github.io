# Maxi 的笔记

文字风的 Astro 静态博客。个人展示、文章、短笔记、分类、标签、分页、归档、全文搜索、RSS、文章目录、代码复制、数学公式和深浅主题均已接入同一套 Markdown 内容源。

## 本地打开

需要 Node.js 22.12+ 或 24。

```sh
npm ci
npm run dev
```

打开终端给出的本地地址。本仓库仅包含已确认公开的开站笔记，排版示例与草稿源文件未上传。以后新增的 demo 内容只在开发预览中展示。

```sh
npm test
npm run build        # 正式构建：排除草稿、未来日期文章、示例
npm run build:demo   # 仅用于展示的示例构建，包含 noindex
npm run preview
```

## 写一篇笔记

```sh
npm run new -- my-first-note "我的第一篇笔记" note
```

新文件在 `src/content/posts/`，默认为草稿。长文章将最后的 `note` 改为 `article`。

```yaml
---
title: 我的第一篇笔记
slug: my-first-note
description: 用一句话介绍这篇内容
date: 2026-09-22
updated: 2026-09-23
category: 随想
tags: [记录, 日常]
type: note
draft: false
demo: false
featured: false
---
```

- `slug` 是固定网址的一部分，请使用小写英文、数字、连字符。修改标题时保留 slug，可避免旧链接失效。
- `type` 可以是 `article` 或 `note`；`draft: true` 不会生成任何页面或搜索/RSS 条目。
- `demo: true` 只在开发预览或显式 `build:demo` 时展示。上线前用自己的内容替换。
- `featured: true` 可在首页精选，多个精选时优先最新的文章。
- 日期为未来的文章只有在日期到来后**重新构建**才会发布，本项目不包含定时任务。
- 分类和标签随内容生成；初始分类介绍在 `src/config.ts` 中修改。

## 用 Obsidian / Typora 写作

可用 Typora 直接编辑文件，或将 `src/content` 作为单独的 Obsidian 库。不要把私人笔记库整体放入网站仓库。

请使用标准 Markdown 链接（在 Obsidian 设置中关闭「使用 Wikilinks」）。文章之间用 `/posts/固定-slug/` 链接；图片放进 `public/images/`，正文用 `![图片描述](/images/example.webp)` 引用。浏览器和编辑器的路径解析不同，本地图片显示情况要按编辑器设置检查。

草稿只是防止生成网页，**不能隐藏公开 GitHub 仓库里的源文件**。私人笔记必须放在仓库外。

## 部署到 GitHub Pages

仓库应为 `Maxiliams/maxiliams.github.io`，默认分支 `main`。此目录须成为该仓库的根目录，不要连同父工作区上传。

1. 发布前先替换示例、检查个人介绍和公开内容。
2. 将本项目提交到上述仓库。
3. 仓库 Settings → Pages → Build and deployment → Source 选择 GitHub Actions。
4. 推送 main 后由 `.github/workflows/deploy.yml` 构建、发布。
5. 部署完成后访问 `https://maxiliams.github.io/`。

首次发布需要授权 GitHub 账号并启用 Pages。请以 Actions 的部署结果与线上页面的实际访问结果确认发布状态。若该地址已有站点，应先确认迁移方式。

换域名时修改 `astro.config.mjs` 的 `site`，在 Pages 中配置域名及 DNS。本项目按用户主页根路径部署；如果改为 `用户名.github.io/仓库名/`，需要另行配置 base 并统一调整链接，不能直接原样使用。

## 后续接编辑后台

文章字段在 `src/content.config.ts` 定义，内容读取集中在 `src/lib/posts.ts`。可以优先接入基于 Git 的 CMS，保持 Markdown 及网址不变。登录/授权和图片上传需要按后台方案单独配置。

## 项目位置

- `src/config.ts`：站点资料与分类介绍。
- `src/content/posts/`：文章和笔记。
- `src/pages/`：各页面与 RSS、搜索索引。
- `src/layouts/`、`src/components/`：可复用页面结构。
- `src/styles/global.css`：样式与移动端适配。
- `src/scripts/`：主题、目录、复制等交互。
- `tests/`：发布过滤、搜索、分页等逻辑验证。

不含评论、访问统计、登录后台或数据库，不收集访客个人信息。GitHub Pages 托管本身的数据处理以 GitHub 的隐私政策为准。

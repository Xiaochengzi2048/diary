# 碎碎念 · Random Thoughts

想到什么写什么，不整理、不修饰。

**→ [xiaochengzi2048.github.io/diary](https://xiaochengzi2048.github.io/diary)**

短碎碎念存在 [`entries.json`](entries.json)，网页由 [`index.html`](index.html) 渲染，最新在顶。

## 长文

长文一篇一个 Markdown 文件，放在 `posts/` 里，文件名用英文 slug，如
`posts/2026-12-07-my-first-long-post.md`，第一行是 `# 标题`。

索引写在 [`posts.json`](posts.json)，每篇一条：`slug`、`title`、`date`、
`weekday`、`excerpt`。时间线会把碎碎念和长文按日期混排，长文显示为卡片，
点进去是 `?post=<slug>` 阅读页。

# 网路拾遗

本站使用 [Hugo v0.170.1](https://github.com/gohugoio/hugo/releases/tag/v0.170.1) 和 [LoveIt v0.4.2](https://github.com/dillonzq/LoveIt/releases/tag/v0.4.2)。主题固定在 `themes/LoveIt/`，不需要再下载。构建需要将 [Dart Sass](https://github.com/sass/dart-sass/releases/tag/1.108.2) 的 `sass` 可执行文件加入 `PATH`（已用 1.108.2 验证）。

```sh
hugo server --renderToMemory     # 本地预览：http://localhost:1313/
hugo server --renderToMemory --bind 0.0.0.0 --baseURL http://192.168.1.1/
hugo server --renderToMemory -D  # 同时预览草稿，不写入 dist/
hugo --cleanDestinationDir --panicOnWarning  # 生产构建，输出到 dist/
```

## 部署到 GitHub Pages

在 GitHub 仓库的 **Settings → Pages → Build and deployment** 中将 **Source** 设为 **GitHub Actions**。之后推送到 `hugo-source` 会触发 `.github/workflows/pages.yml`，构建并发布 `dist/`。首次切换 Pages 来源后，可在 **Actions** 中重跑工作流。如果 `github-pages` 环境只允许默认分支部署，请在 **Settings → Environments → github-pages** 中允许 `hugo-source`。

`public/` 是旧的部署仓库，构建不会覆盖它。`dist/` 由 Actions 生成，不提交到 Git。站内搜索使用 Fuse.js 和构建时生成的 `dist/algolia.json`，无需 Algolia 账号或上传索引。

Gitalk 评论已关闭。旧站生成的 HTML 可能已经公开了 Gitalk 的 OAuth `clientSecret`，请在 GitHub OAuth App 设置中撤销或轮换旧密钥，不要把新密钥写进静态站点配置。

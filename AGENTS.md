# rceicj-home

个人主页静态站点，部署于 Cloudflare Pages / Workers。纯 HTML/CSS/原生 JS（ES modules），无框架、无构建步骤、无后端。所有页面内容由 `public/render.js` 在运行时 `fetch('./content.json')` 动态注入。

## Cursor Cloud specific instructions

### 运行开发服务器

- 该站点必须通过 HTTP 服务 `public/` 目录来运行，不能用 `file://` 打开（`render.js` 是 ES module 且使用 `fetch`，两者都需要 HTTP origin）。
- 推荐命令（贴合 Cloudflare 生产环境，会应用 `public/_headers` 安全响应头）：
  `npx wrangler dev --port 8787 --ip 0.0.0.0`
  然后访问 `http://127.0.0.1:8787/`。
- 首次运行时 `npx wrangler` 可能弹出 `Ok to proceed? (y)` 的交互式安装确认。更新脚本已用 `npx --yes wrangler@latest --version` 预缓存 wrangler，正常情况下不会再出现该提示；若仍出现，发送 `y`。
- 备选静态服务器（功能等价，但不会应用 `_headers`）：在 `public/` 目录内执行 `python3 -m http.server 8787`。

### 无 lint / test / build

- 仓库没有 `package.json`、lockfile、测试框架或 lint 配置，也没有构建步骤（Cloudflare 构建命令留空，输出目录即 `public/`）。因此没有 lint/test/build 命令可运行。
- 内容变更即编辑 `public/content.json`（数据）和 `public/*.html`；`render.js` 加载时用 `cache: no-store`，刷新页面即可看到更新。

### 可选项

- 首页访客计数依赖第三方 busuanzi CDN；若 3 秒内加载失败会自动回退到基于 `localStorage` 的本地计数，站点功能不受影响。
- `scripts/publish-project-insight.ps1` 是作者侧 Windows PowerShell 内容发布脚本，依赖仓库外的本地 codex skill，与运行/测试站点无关。

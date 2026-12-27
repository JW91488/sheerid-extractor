# SheerID 一键提取中心

纯前端、零依赖、纯本地运行的 SheerID 验证链接提取工具站，内置「拖入书签栏」一键提取按钮、01–03 步图文指引、安装说明弹窗（含 F12 控制台脚本）与本地 `verificationId` 格式检测。

- **在线演示网址**：https://jw91488.github.io/sheerid-extractor/

## 一键在线部署

点击下方任意平台按钮，30 秒即可部署为自己的独立 HTTPS 网址（支持自定义域名）：

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FJW91488%2Fsheerid-extractor&project-name=sheerid-extractor&repository-name=sheerid-extractor)
[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/JW91488/sheerid-extractor)
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/JW91488/sheerid-extractor)

### GitHub Pages 部署
1. 点击仓库右上角 **Fork** 到自己的 GitHub 账号。
2. 进入仓库 **Settings → Pages**，将 Source 设为 **Deploy from a branch**（`main` / `/ (root)`）或 **GitHub Actions**，保存后等待约 30 秒即可获得 `https://<你的用户名>.github.io/sheerid-extractor/`。

## 配置文件说明

- `index.html`：完整单文件前端页面（含可拖拽书签代码、三步图文卡片、本地链接格式检测、深浅色切换）
- `vercel.json`：Vercel 静态部署配置
- `wrangler.jsonc` & `.assetsignore`：Cloudflare Workers Static Assets 一键部署配置
- `netlify.toml`：Netlify 静态部署配置
- `.github/workflows/deploy-pages.yml`：GitHub Pages 自动部署工作流

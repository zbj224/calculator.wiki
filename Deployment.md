# 部署与发布

## 线上地址

https://zbj224.github.io/calculator/

由 GitHub Pages 托管，`.github/workflows/pages.yml` 负责发布。

## 发布流程

1. 合并 PR 到 `main`（或直接 push 到 `main`）；
2. Actions 触发 **Deploy Pages**；
3. workflow 把 `index.html` 复制到 `_site`；
4. `actions/upload-pages-artifact` 打包，`actions/deploy-pages` 发布到 Pages CDN。

整个过程约 30 秒。PR 本身不会发布。

手动重发：Actions → Deploy Pages → Run workflow。

## 在哪里配置

- 发布 workflow：`.github/workflows/pages.yml`
- Pages 设置：仓库 **Settings → Pages**，Source 为 **GitHub Actions**
- 部署历史：仓库首页右侧 Deployments，或 `Settings → Environments → github-pages`

首次启用时需要在 Settings → Pages 把 Source 选为 GitHub Actions。

## 更新与回滚

- 更新：合入 `main` 自动发布
- 回滚：revert 对应提交并合入 `main`，Pages 会发布上一版内容
- 并发：workflow 用 `concurrency: pages` 串行发布，避免互相覆盖

## 自定义域名

1. Settings → Pages → Custom domain 填写域名；
2. DNS 添加 CNAME 指向 `zbj224.github.io`；
3. 勾选 Enforce HTTPS。

## 其他静态托管

页面是纯静态的，也可以部署到 Cloudflare Pages、Netlify、Vercel、Firebase Hosting、S3 + CloudFront、对象存储 + CDN，或任意 nginx / Caddy 服务器。发布方式分别是 Git 集成、CLI 上传或 rsync。

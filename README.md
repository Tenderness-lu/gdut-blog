# gdut.hidns.cc 最小静态博客（待部署）

为 HiDNS 免费子域名 gdut.hidns.cc 准备的占位站：首页 + 一篇欢迎文章 + 样式，
已含 GitHub Pages 所需的 `CNAME`（gdut.hidns.cc）与 `.nojekyll`。

## 现状（2026-12-01 18:00 北京时间核查）

- 域名已解析到 198.18.209.5，但 HTTP/HTTPS 均无响应——还没绑上可用网站。
- 激活日 2026-11-28，7 天内（约 2026-12-05）须绑可用网站并办好 SSL，否则系统收回。

## 部署步骤（GitHub Pages 路线，需 Pi 点头后执行）

1. 在 Pi 的 GitHub（tenderness-lu）新建公开仓库，例如 `blog`，把本目录全部文件推上去。
2. 仓库 Settings → Pages → Build and deployment 选 Deploy from a branch，分支 main、目录 /(root)；
   Custom domain 填 `gdut.hidns.cc`，保存后等 GitHub 签发证书，勾选 Enforce HTTPS。
3. 登录 HiDNS 控制面板（hidoha.net），给 `gdut` 加 CNAME 记录指向
   `tenderness-lu.github.io`（以实际仓库用户名为准）。
4. 等 DNS 生效后访问 https://gdut.hidns.cc 验证，确认 HTTPS 证书有效。

备选：Cloudflare Pages 同样免费签 SSL，CNAME 指向 `<项目>.pages.dev`，其余步骤相同。

## 内容

首页关于行目前写的是“广东工业大学 CS 大三 · LLM 方向”，Pi 可随时改；
文章以后按 `posts/xxx.html` 加，首页列表手动加一行即可。

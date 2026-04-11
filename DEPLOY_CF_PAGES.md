# Cloudflare Pages 部署指南

本项目是 Vite 构建的前端静态站，推荐使用 Cloudflare Pages 直接从 GitHub 持续部署。

## 1. 连接仓库

在 Cloudflare Dashboard 中创建 Pages 项目并连接仓库：

- Repository: `duomihost/admin-ui`
- Branch: `chore/local-init-20260411`（或你后续使用的分支）

## 2. 构建配置

- Framework preset: `Vite`
- Build command: `npm ci && npm run build`
- Build output directory: `dist`
- Node.js version: `20`

## 3. 环境变量（必填）

在 Pages 的 **Settings -> Environment variables** 中添加：

- `VITE_API_BASE_URL`：后端 API 域名，例如 `https://api.example.com`
- `VITE_ADMIN_PATH`：后台前缀路径
  - 如果后台挂在根路径，填空字符串或不设置
  - 如果后台挂在子路径，例如 `/admin`，就填 `/admin`

注意：以上为构建时变量，修改后需要重新触发部署。

## 4. SPA 路由回退

本仓库已新增 `public/_redirects`：

`/* /index.html 200`

用于 History 路由刷新时回退到入口页面，避免 404。

## 5. 触发部署

首次连接仓库后会自动部署。后续每次 push 到绑定分支，Pages 会自动重新构建发布。

## 6. 验证上线

- 打开分配的 `*.pages.dev` 地址
- 刷新任意非根路由（例如 `/login`）应可正常访问
- 打开浏览器 Network，确认前端请求指向你设置的 `VITE_API_BASE_URL`

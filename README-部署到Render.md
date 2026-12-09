# MoMoTown 预览站 · Render 部署

本仓库是原型的静态网页版（index.html + i/ 图片 + render.yaml），由工作空间自动生成，无需构建。
**不要在 GitHub 网页上手动改文件**，下次自动更新会覆盖。

## 自动更新（日常）
在工作空间（Gitee 仓库 momoshop）里出完新版本后执行：

```bash
node tools/build_web.js
bash tools/deploy_render.sh "V39：简短说明"
```

脚本把 `prototype/web` 同步到本仓库并推送，Render 检测到 main 分支更新后约 1–2 分钟自动重新部署。

## 首次在 Render 部署（已完成，仅供参考）
1. 登录 https://dashboard.render.com → 右上 **New + → Blueprint**。
2. 授权 GitHub，选 **Only select repositories** 并勾上本仓库。
3. Render 读取 `render.yaml`，点 **Apply / Deploy**，状态变 **Live** 即可。

## 说明
- 静态站免费、不会休眠；`robots.txt` 禁止搜索引擎收录。
- 如果 Render 在国内手机打不开，改用国内托管（腾讯云 EdgeOne Pages、阿里云 OSS 等）。

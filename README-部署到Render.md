# MoMoTown V38.1 预览站 · Render 部署步骤

这个文件夹是完整静态站（index.html + i/ 图片 + render.yaml），无需构建。

## 1. 传到 GitHub
1. 打开 https://github.com/new 新建仓库（Private 也可以，名字随意，如 `momotown-preview`），不要勾选任何初始化文件。
2. 进入新仓库，点 **Add file → Upload files**，把本文件夹里的**全部内容**（index.html、i 文件夹、robots.txt、render.yaml）拖进去，Commit。

## 2. 在 Render 部署
1. 登录 https://dashboard.render.com → 右上 **New + → Blueprint**。
2. 首次会让你授权 GitHub，选 **Only select repositories** 并勾上刚建的仓库。
3. Render 会自动读取 `render.yaml`，点 **Apply / Deploy**。
4. 等 1–2 分钟，状态变 **Live**，地址形如 `https://momotown-preview.onrender.com`。

## 说明
- 静态站免费、不会休眠。
- 以后更新：把新的 index.html / i/ 覆盖上传到 GitHub，Render 自动重新部署。
- 如果 Render 在国内手机仍打不开，改用国内托管（腾讯云 EdgeOne Pages、阿里云 OSS 等）。

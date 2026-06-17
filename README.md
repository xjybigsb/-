# 怡祺拉了吗

一个可以直接部署到 Netlify 的静态网页小应用。

## 文件说明

- `index.html`：应用本体，直接打开即可使用。
- `netlify.toml`：Netlify 静态站点配置，发布目录为当前目录。

## 上传到 GitHub

1. 新建一个 GitHub 仓库。
2. 把本文件夹 `yiqi-netlify` 里的所有文件上传到仓库根目录。
3. 仓库根目录应该能直接看到 `index.html` 和 `netlify.toml`。

## 部署到 Netlify

1. 在 Netlify 选择 `Add new site`。
2. 选择 `Import an existing project` 并连接刚才的 GitHub 仓库。
3. Build command 留空。
4. Publish directory 填 `.`。
5. 点击部署。

## 说明

当前版本使用浏览器本地存储保存数据。也就是说，同一台设备、同一个浏览器可以看到之前记录；换设备或清理浏览器数据后不会同步。

当前登录是前端演示逻辑，适合先看页面和流程。之后如果要真正两个人分别登录并云端同步，需要接入后端数据库和正式鉴权。

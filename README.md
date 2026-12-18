# Christmas Tree v17.6.5

基于 `Hwescon/christmas-tree-v17.6` 的纯静态圣诞树页面，使用 Three.js 渲染 3D 圣诞树，并通过 MediaPipe Hands 支持摄像头手势互动。

## 在线部署

1. 登录 GitHub，新建一个公开仓库（例如 `christmas-tree-v17.6`）。
2. 在仓库的 **Settings -> Pages -> Build and deployment** 中，把 **Source** 选为 **GitHub Actions**。
3. 将本目录推送到仓库的 `main` 分支，GitHub Actions 会自动发布页面。
4. 部署完成后访问 `https://<你的用户名>.github.io/<仓库名>/`。

## 本地预览

直接双击 `index.html`，或在当前目录运行：

```powershell
python -m http.server 8080
```

然后打开 `http://localhost:8080/`。摄像头手势功能需要浏览器授权，并通过 HTTPS 或 localhost 访问。

## 功能

- 3D 粒子圣诞树、星空、雪景与辉光效果
- 自定义祝福语、字体、字号与颜色
- 上传本地照片并挂到树上
- 上传 MP3 作为背景音乐
- 摄像头手势控制（抓取照片、旋转/散开等）
- 移动端适配

## 说明

- Three.js、MediaPipe 和字体通过 CDN 加载，首次访问需要联网。
- 照片与音乐保存在当前浏览器的本地存储中，不会上传到服务器。
- 原项目地址：<https://github.com/Hwescon/christmas-tree-v17.6>

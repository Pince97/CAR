# 车账本（离线燃油车成本统计）

零构建、纯静态 PWA 用车账本，支持托管至 GitHub Pages 并在手机上离线安装使用。

## 快速部署到 GitHub Pages

1. 在 GitHub 新建一个公开（或支持 Pages 的私有）仓库，例如 `car-ledger`。
2. 将本压缩包内的所有文件（`index.html`、`manifest.json`、`sw.js`、`icon.svg`、`README.md`）上传到仓库根目录。
3. 打开仓库的 **Settings → Pages**，在 **Build and deployment** 中选择 `Deploy from a branch`，分支选择 `main`、目录选择 `/ (root)`，点击 **Save**。
4. 等待约 1 分钟，用手机浏览器打开生成的 `https://<你的用户名>.github.io/car-ledger/` 链接：
   - **iOS (Safari)**：点击底部分享按钮 → **添加到主屏幕**。
   - **Android (Chrome / Edge)**：点击右上角菜单 → **安装应用 / 添加到主屏幕**。
5. 首次打开并缓存后，断网也能正常打开记账；建议定期在「设置」页导出 JSON 备份。

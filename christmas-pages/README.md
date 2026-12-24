# 圣诞夜

一封可以打开的冬日来信。轻触信封，在星空下点亮圣诞树。

## 打开

用支持 WebGL 的现代浏览器打开 `index.html`。页面适配平板横屏和竖屏。按住星星时音乐开始播放，右上角可以暂停和继续。

网页、动画、图片和音乐都已打包进 `index.html`，无需安装依赖或运行构建命令。离线使用时，只需保留这个文件。

## 部署到 GitHub Pages

1. 在 GitHub 创建仓库，建议命名为 `christmas-night`。将本目录内的文件提交到 `main` 分支，确保仓库首页能直接看到小写的 `index.html`。如果拿到的是 ZIP，先解压再上传文件。
2. 打开仓库的 **Settings → Pages**，在 **Build and deployment** 下将 **Source** 设为 **Deploy from a branch**。
3. 在 **Branch** 下选择 `main` 和 `/ (root)`，点击 **Save**。
4. 部署完成后，点击 **Visit site**。复制这个页面的地址用于分享。第一次体验请使用站点首页，想强制从头预览时可在地址末尾加上 `?first=1`。

如果网页上传时看不到隐藏文件 `.nojekyll`，这个单页项目也可以只上传 `index.html`。以后更新时，用新版成品替换同名文件并提交即可。

## 发布前

GitHub Pages 站点通常对外公开，页面内嵌的文字、图片及音频可以随网页一起下载。请确认这些内容适合公开且有权发布。页面带有禁止搜索引擎收录的标记，该标记无法限制访问。

[GitHub Pages 发布来源设置指南](https://docs.github.com/zh/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

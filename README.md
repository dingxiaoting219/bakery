# 烘焙坊 GitHub Pages 分享包

这个文件夹里的三个文件，是给 GitHub Pages 用的：

- `index.html`：下载页
- `app-debug.apk`：安装包
- `version.json`：更新清单（里面的安装包地址是相对路径）

## 第一次上传

1. 在 GitHub 新建一个公开仓库，仓库名必须是 **`bakery`**（小写）。
2. 把本文件夹里的 `index.html`、`app-debug.apk`、`version.json` 上传到仓库根目录。
3. 打开仓库的 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 **main / (root)**，保存。
4. 等一两分钟，分享页就是：

   https://dingxiaoting219.github.io/bakery/

软件里的「检查更新」会先查：

   https://dingxiaoting219.github.io/bakery/version.json

仓库名或 GitHub 用户名如果变了，软件里的地址也要改，需要重新打包。

## 以后发布新版

1. 把新的 `app-debug.apk` 覆盖到仓库里的同名文件。
2. 把 `version.json` 的 `versionCode` 加一，`versionName` 改成新版本号，`notes` 写更新说明。
3. 下载页 `index.html` 上的版本号和 SHA256 也要改。
4. 提交后，已经装了 2.8.0 或更新版本的软件就能在「检查更新」里看到下载按钮。

`versionCode` 必须比旧版大，Android 才会接受覆盖安装。


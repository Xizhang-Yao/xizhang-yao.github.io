# Xizhang Yao Academic Homepage

这是一个无需安装框架、无需编译的静态学术主页模板。

## 文件结构
- `index.html`：主页文字和栏目。
- `assets/css/style.css`：颜色、字体、间距、布局和手机适配。
- `assets/favicon.svg`：浏览器标签图标。

## 一、创建 GitHub Pages 仓库
1. 登录 https://github.com/Xizhang-Yao
2. 点击右上角 `+` → `New repository`。
3. 仓库名称填写 `xizhang-yao.github.io`（假设 GitHub 用户名仍为 `Xizhang-Yao`）。
4. 选择 `Public`，勾选 `Add a README file`，点击 `Create repository`。

## 二、上传网站
1. 打开新仓库。
2. 点击 `Add file` → `Upload files`。
3. 解压本压缩包。
4. 将解压目录里的 `index.html`、`assets` 文件夹和 `README.md` 上传到仓库根目录。
5. 点击 `Commit changes`。

注意：仓库根目录必须直接看到 `index.html`，不要只上传外层文件夹。

## 三、开启 GitHub Pages
1. 仓库中点击 `Settings`。
2. 左侧选择 `Pages`。
3. `Build and deployment` 中，Source 选择 `Deploy from a branch`。
4. Branch 选择 `main`，目录选择 `/ (root)`。
5. 点击 `Save`。
6. 等待部署完成，访问 https://xizhang-yao.github.io 。首次发布可能需要几分钟。

官方教程：https://docs.github.com/en/pages/quickstart

## 四、发布前必须修改
在 `index.html` 中搜索并替换：
- `YOUR_EMAIL@example.com`：你的公开学术邮箱。
- `Google Scholar — add profile URL`：真实主页链接。
- `ORCID — add profile URL`：真实主页链接。
- Publications：添加准确论文信息，并区分已发表、预印本和在审稿件。
- Projects：添加允许公开的项目链接。

## 五、以后如何更新
用 VS Code 打开文件夹：
- 修改文字：编辑 `index.html`。
- 修改外观：编辑 `assets/css/style.css`。
保存后上传修改到 GitHub，Pages 会自动重新部署。

## 隐私提醒
GitHub Pages 网站是公开可访问的。不要上传密码、私人联系方式、未公开数据、受协议限制的数据或未获授权的合作代码。

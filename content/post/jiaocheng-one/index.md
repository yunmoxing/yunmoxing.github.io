+++
title = "【Hugo】Hugo + Github 免费部署自己的博客"
date = 2025-09-27
lastmod = 2026-12-27
description = "hugo- D在Github上部署静态页面，来免费搭建自己的博客"
categories = [
    "教程&分享"
]
tags = [
    "hugo"
]
image = "hugo.jpg"
+++

## 致谢
参考文章 → [【Hugo】Hugo + Github 免费部署自己的博客](https://letere-gzj.github.io/hugo-stack/p/hugo/custom-blog/)
<hr>


{{< alert type="warn" >}}
{{< expiration-notice >}}
{{< /alert >}}

## 准备
### Hugo下载
- 前往【[Hugo](https://github.com/gohugoio/hugo/tags)】，选择版本下载，下载后解压即可
- Windows下载版本：hugo_extended_xxxxx_windows_amd64.zip

![截图1](jietu1.jpg)  

### git下载
- 前往【[git](https://git-scm.com/)】，根据自己电脑的系统选择对应安装程序下载
- Windows用户一直点下一步，默认安装即可

![截图2](jietu2.jpg)

### 验证
{{< keyboard key="Win" >}} + {{< keyboard key="R" >}}打开运行窗口，输入cmd打开控制台，再分别输入以下命令查看是否安装成功（出现版本号）

```bash
hugo version
```
<br>

```bash
git --version
```

## 搭建博客
### 创建博客
- (1)在hugo.exe所在文件夹的地址栏敲打cmd唤起命令行

![截图3](jietu3.jpg)

- (2)敲打命令`hugo new site xxxx`创建hugo文件
- (3)敲打命名`cd xxxx`切换目录，并把hugo.exe复制到刚生成的文件夹中

![截图4](jietu4.jpg)

- (4)敲打命令`hugo server -D`启动服务，{{< keyboard key="Ctrl" >}} + {{< mouse button="left" text="左键" >}}访问`http://localhost:1313`(一般默认是这个端口)，<kbd>Ctrl</kbd> + <kbd>C</kbd>停止服务

![截图5](jietu5.jpg)

### 安装主题
- (1)前往【[Hugo Themes](https://themes.gohugo.io/)】，挑选自己喜欢的主题，进行下载,推荐本博客所使用的[stack](https://themes.gohugo.io/themes/hugo-theme-stack/)主题
- (2)点击下载按钮，将下载好的主题解压，放到`/themes`文件夹中

![截图6](jietu6.jpg)

- (3)将`exampleSite`样例数据中的 `Content` 和 `hugo.yaml` 复制到主文件夹中，并删掉`hugo.toml`和`content/post/rich-content`
- (4)修改 `hugo.yaml` 中的 `theme`，将他修改为跟主题文件夹同名   

![截图7](jietu7.jpg)

- (5)再次启动hugo服务，查看主题，具体主题配置修改 `hugo.yaml`，这里不细说，感兴趣可自行查找相关文章（如果对本博客的一些配置感兴趣也可评论区留言，未来会专门更新）

![截图8](jietu8.jpg)

## Github常规部署
- (1)前往【[Github](https://github.com/)】，创建仓库 **{github用户名}.github.io**，其他设置默认即可

![截图9](jietu9.jpg)

- (2)前往`Setting -> Pages -> Branch`选择main分支，然后保存，会自动开启 **https://{github用户名}.github.io** 的地址，这地址也是以后访问博客的地址

![截图10](jietu10.jpg)

- (3)回到hugo文件中，执行命令`hugo -D`，会生成public静态资源文件夹

![截图11](jietu11.jpg)

- (4)在public中右键打开git执行以下命令上传到github仓库上，第一次上传会弹出github的登录窗口，按提示登录即可
  
![截图12](jietu12.jpg)

```
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin {你的github仓库地址}
git push -u origin main

```
- (5)上传成功后访问 **https://{github用户名}.github.io**，成功搭建属于自己的Hugo博客

## Github Actions自动部署
上一节的方式每次改完博客都要重新执行`hugo -D`，再把`public`文件夹传一遍，时间一长难免麻烦。改用 **GitHub Actions** 后，只需要把博客的**源码**传到GitHub，剩下的构建和发布它会自动完成，以后写完文章只要`git push`一下，等一分钟左右就能上线（还没创建仓库的话，先完成上一节的第 (1) 步）

- (1)进入仓库的 `Settings -> Pages`，在 `Build and deployment -> Source` 里把 **Deploy from a branch** 改成 **GitHub Actions**（上一节这里选的是main分支，改过来之后Pages就不再直接读取分支里的网页，而是等Actions构建完成后再发布）

![截图13](jietu13.jpg)

- (2)在博客根目录（`hugo.yaml`所在的那一层文件夹，不是`public`）新建文件夹 **.github**，在里面新建文件夹 **workflows**，再在里面新建文件 **deploy.yaml**，粘贴以下内容后保存（`.github`开头有一个点；用记事本保存时「保存类型」选**所有文件**，否则会变成`deploy.yaml.txt`，Actions不会识别）

```yaml
name: deploy

# 代码提交到 main 分支时构建站点并发布到 GitHub Pages
# 需在 Settings → Pages → Build and deployment → Source 选择 “GitHub Actions”
on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
        - name: Checkout
          uses: actions/checkout@v4
          with:
              fetch-depth: 0
              submodules: recursive
        - name: Get Hugo version
          id: hugo-version
          run: echo "version=$(tr -d '\r\n' < .hugo-version)" >> $GITHUB_OUTPUT
        - name: Setup Hugo
          uses: peaceiris/actions-hugo@v3
          with:
              hugo-version: ${{ steps.hugo-version.outputs.version }}
        - name: Install Dart Sass
          run: |
              curl -fsSL --retry 3 "https://github.com/sass/dart-sass/releases/download/2.2.0/dart-sass-2.2.0-linux-x64.tar.gz" -o "$RUNNER_TEMP/sass.tgz"
              echo "6e9b1ab103672d78b90bcd5e3bf7cf3c30ba8cc934764a6d0d50d4fc446432d3  $RUNNER_TEMP/sass.tgz" | sha256sum -c -
              tar -xzf "$RUNNER_TEMP/sass.tgz" -C "$RUNNER_TEMP"
              echo "$RUNNER_TEMP/dart-sass" >> "$GITHUB_PATH"

        - name: Build Web
          run: hugo --gc --minify

        - name: Setup Pages
          uses: actions/configure-pages@v5
        - name: Upload artifact
          uses: actions/upload-pages-artifact@v3
          with:
              path: ./public
        - name: Deploy to GitHub Pages
          id: deployment
          uses: actions/deploy-pages@v4
```

其中 **Install Dart Sass** 那一步是因为stack主题编译样式时需要用到它，照抄即可，本博客用的也是这个文件 → [deploy.yaml](https://github.com/yunmoxing/yunmoxing.github.io/blob/main/.github/workflows/deploy.yaml)

- (3)再在根目录新建文件 **.hugo-version**，里面写上自己的Hugo版本号（输入`hugo version`可以查看），例如

```
0.172.4
```

![截图14](jietu14.jpg)

- (4)打开根目录的`.gitignore`（没有就新建一个），确保里面有下面几行（已有的不用重复写），这样构建出来的`public`和`hugo.exe`就不会被一起传上去

```
/public/
/resources/_gen/
.hugo_build.lock
hugo.exe
```

- (5)在博客根目录右键 `Open Git Bash here`（和截图12一样），执行以下命令把源码推到仓库，第一次推送会弹出github的登录窗口，按提示登录即可

```
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin {你的github仓库地址}
git push -u origin main --force
```

{{< alert type="tip" >}}
最后一条命令带了`--force`，是因为上一节已经往仓库里传过`public`里的文件，这里需要用源码把它们替换掉；如果仓库是空的，去掉`--force`也可以
{{< /alert >}}

- (6)推送完成后，前往仓库的 **Actions** 标签页，可以看到名为 **deploy** 的工作流正在运行，等它出现绿色对勾就说明部署成功（一般一分钟左右）；点进去还能看到每一步的执行情况，如果显示红色叉号，也能从这里看出是哪一步出了问题

![截图15](jietu15.jpg)

![截图16](jietu16.jpg)

- (7)访问 **https://{github用户名}.github.io**，博客就成功上线了。以后每次写完文章，在博客根目录打开git执行下面三条命令，稍等片刻就会自动更新

```
git add .
git commit -m "更新内容"
git push
```

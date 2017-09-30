# Github搭建静态站点

您可以配置GitHub页面，以便从`master`，`gh-pages`，`master/docs`文件夹发布站点的源文件。        
如果您的站点是具有名称为`<username>.github.io`或`<orgname>.github.io`的存储库的用户或组织页面，则不能从不同位置发布站点的源文件。用户和组织的页面只能从`master`分支发布。

## `master`主分支

利用`master`主分支直接发布静态站点。

- 登录Github账号，创建个人项目`<username>.github.io`或组织项目`<orgname>.github.io`
- 进入项目选择`master`分支 `<username|orgname>.github.io` -> Settings -> GitHub Pages -> Source -> master branch 
- 最后选择主题 Theme Chooser 
- 静态页面地址 `https://<username|orgname>.github.io/`

## `gh-pages`分支

利用`gh-pages`主分支直接发布静态站点。

- `clone`项目
- 进入项目创建分支 `git branch gh-pages` 
- 把干净的分支上传远程 `git push origin gh-pages`
- 进入项目选择 `<project>` -> Settings -> GitHub Pages -> Source -> gh-pages branch 
- 最后选择主题 Theme Chooser 
- 静态页面地址 `https://<username|orgname>.github.io/<project>/`

## `master/docs`文件夹

利用`master/docs`文件夹直接发布静态站点。

- `clone`项目
- 进入项目默认`master分支`
- 创建文件夹`master/docs`，并且文件夹下放一个临时文件上传服务器(因为git不可以上传空文件夹)
- 进入项目选择 `<project>` -> Settings -> GitHub Pages -> Source -> master branch/docs folder 
- 最后选择主题 Theme Chooser 
- 静态页面地址 `https://<username|orgname>.github.io/<project>/`

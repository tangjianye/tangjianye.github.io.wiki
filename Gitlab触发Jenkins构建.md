# Gitlab触发Jenkins

本文介绍 Gitlab 通过 WebHook 触发 Jenkins 自动构建项目。

## 配置 Jenkins
 
- 下载 Gitlab Plugin 插件
- 进入项目 -> configure ->  Build Triggers -> 勾选 Build when a change is pushed to GitLab. 
> GitLab webhook URL: http://jenkins.aorise.org/project/android-base-video   
> Secret token: 86934359e2d050badb3c9165496525db


## 配置 WebHook

- 打开 Gitlab -> Settings -> Integrations
- 分别配置 URL(GitLab webhook URL) 和 Secret Token(Secret token)
- 点击 Add WebHook, 完成保存。
- 点击 Test, 下拉 Push Event 完成测试。


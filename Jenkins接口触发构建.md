# Jenkins接口触发构建

本文介绍 Jenkins 通过 API Token 触发项目构建。

## 配置 Jenkins

- 进入 Jenkins -> 全局安全配置 -> 勾选登录用户可以做任何事
- 进入 Jenkins -> 系统管理 -> 管理用户，点击进入需要获取 Token 的账号，记录账号的 Jenkins User ID: aorise
- 进入账号 aorise -> configure -> API Token, 点击 Add new Token, 记录生成的 Token: 11bb65eab1c3ca912d4b532b9b16cc95f6
- 进入项目 -> configure ->  Build Triggers -> Trigger builds remotely (e.g., from scripts), 随意填写项目 token 值（例如 aorise）。

## 触发项目构建

[Jenkins API 访问规则](https://wiki.jenkins.io/display/JENKINS/Authenticating+scripted+clients) 
```
http://user:apiToken@jenkins.yourcompany.com/job/your_job/build?token=TOKEN   
http://user:apiToken@jenkins.yourcompany.com/job/your_job/buildWithParameters?token=TOKEN 
```
如下两个方式都可以触发构建：  
> http://aorise:11bb65eab1c3ca912d4b532b9b16cc95f6@jenkins.yourcompany.com/view/移动组/job/android-scm/build?token=aorise   
> http://aorise:11bb65eab1c3ca912d4b532b9b16cc95f6@jenkins.yourcompany.com/job/android-scm/build?token=aorise



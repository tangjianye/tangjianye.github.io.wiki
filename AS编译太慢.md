# Android Studio 编译太慢

以下配置数据均基于本机PC `win10 i7 8g` 填写，它机需要配置需要根据它机处理器和内存情况酌情填写。

## 配置gradle编译内存

- 配置所有工程：在C:\Users\{用户名}\.gradle下创建gradle.properties文件
- 配置当前项目：在项目gradle.properties文件添加内容

内容如下：
```
org.gradle.daemon=true 
org.gradle.jvmargs=-Xmx4096m -XX:MaxPermSize=2048m -XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.configureondemand=true
```
如果配置配置gradle编译内存当前项目不生效，可以两个都配置。

## 配置Studio编译内存

打开Android Studio的安装目录，找到下面的文件进行修改，bin\studio64.exe.vmoptions

```
-Xms2048m
-Xmx2048m
-XX:MaxPermSize=2048m
-XX:ReservedCodeCacheSize=1024m
```

### 打开dex增量编译

在Module的build.gradle中添加如下代码

```
dexOptions {
    dexInProcess true
    preDexLibraries true
    javaMaxHeapSize "4g"
    incremental true
}
```

### 打开热启动

- 启动AS `instant app` 功能
- [Freeline](https://github.com/alibaba/freeline) 热启动插件

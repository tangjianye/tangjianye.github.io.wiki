# 文档预览

## PDF格式

- [android-pdfview](https://github.com/JoanZapata/android-pdfview): 只支持项目assets目录下的pdf文件展示。
- [PdfViewPager](https://github.com/voghDev/PdfViewPager): 支持手机本地文件、项目assets目录下的pdf文件和远程URL地址的展示。

## TXT格式

- 读取文件内容显示。
- webview支持本地assects文件夹下预览。


## Office套件（doc,docx,xls,xlsx,ppt,pptx）

### 本地处理

- 最简单的方法是通过隐式intent调用手机中的文档处理相关的app，打开并处理此类文档。
- 应用内部打开office文档，大部分都是使用Java中的apache poi来处理office文档。


### 在线处理

如果项目需求只要求预览内容而不要求对文档进行编辑的操作，则可以选择在线预览的方式进行处理。  
两个在线预览office文档的地址：(浏览器都需要chrome的内核)  
- ~~google~~：https://docs.google.com/viewer?url=（输入你的文档在服务器中的地址）：google国内被墙，不建议使用
- 微软：https://view.officeapps.live.com/op/view.aspx?src=(输入你的文档在服务器中的地址)

> 可以预览的文件资源类型
> - https://raw.githubusercontent.com/aorise-org/products/master/assets/login.docx
> - https://raw.githubusercontent.com/aorise-org/products/master/assets/login.mp3
> - https://raw.githubusercontent.com/aorise-org/products/master/assets/login.pdf
> - https://raw.githubusercontent.com/aorise-org/products/master/assets/login.pptx
> - https://raw.githubusercontent.com/aorise-org/products/master/assets/login.txt
> - https://raw.githubusercontent.com/aorise-org/products/master/assets/login.xlsx
> - https://raw.githubusercontent.com/aorise-org/products/master/assets/login.png

## webview直接打开（txt/png文件）

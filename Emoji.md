# Emoji

emoji是表情符号，来自日语词汇“絵文字”。关于emoji的简单介绍可以查看这一篇文章[《Emoji简介》](http://www.ruanyifeng.com/blog/2017/04/emoji.html?20170414095354)。

## Unicode 标准化

早期的 Emoji 是将一些特定的符号组合替换成图片，比如将:)替换成😀。这种方法很难标准化，能够表达的范围也有限。   
2010年，Unicode 开始为 Emoji 分配码点。也就是说，**现在的 Emoji 符号就是一个文字，它会被渲染为图形**。  
- [Emoji unicode码点](https://apps.timwhitlock.info/emoji/tables/unicode#block-2-dingbats)

Native  |  Code |UTF‑8 |  UTF‑16 LE |  Surrogates
--|---|---|---|--
😊  |  `1F60A` | `F0 9F 98 8A` | `3D D8 0A DE`|  `D83D DE0A`

- Code: 表示emoji的unicode码点
- UTF‑8 或者 UTF‑16 LE: 表示unicode码点对应网络传输的utf编码格式
- Surrogates: 表示在java代码或者html里面的编码显示

```java
Java实现：  
// tvHtml.setText(Html.fromHtml("微笑emoji unicode: \uD83D\uDE0A"));
tvHtml.setText("微笑emoji unicode: \uD83D\uDE0A");
```
```javascript
Wap实现：     
<span>微笑emoji unicode: \uD83D\uDE0A</span>
```
  
## Github

- [Twemoji](https://github.com/twitter/twemoji) 一个单纯的图片包，Twitter公司的emoji表情包。
- [emojicon](https://github.com/rockerhieu/emojicon): 一个单纯的emoji显示的android库，自定义性高。
- [Android-EmotionInputDetector](https://github.com/dss886/Android-EmotionInputDetector): 一个单纯的提供输入法键盘响应的android库，自定义性高。
- [AndroidEmoji](https://github.com/w446108264/AndroidEmoji): 一个可以解压assets文件夹下的emoji表情压缩包来显示emoji图片的第三方库，自带的图片压缩包有apple, emojione, google, twitter的emoji表情。自定义emoji范围不是那么方便。
- [XhsEmoticonsKeyboard](https://github.com/w446108264/XhsEmoticonsKeyboard): 一个提供了输入法键盘响应和emoji表情结合的android第三方库，和AndroidEmoji作者是同一个人。
- [Emoji](https://github.com/vanniktech/Emoji): 一个支持apple, emojione, google, twitter的emoji表情的第三方库。代码简单明了，方便自定义emoji显示的范围，而且不同系统下emoji表情的切换非常方便。不过额外扩展图片、相册等键盘事件不方便。
- [iOS_Emoji](https://github.com/vbonluk/iOS_Emoji): 一个emoji显示的ios库。iOS第三方库大部分都是直接使用系统emoji表情实现。
- [angular-emoji](https://github.com/thakurinbox/angular-emoji): 一个emoji显示的html库。符合Unicode编码规范，可以替换图片。

因为ios项目的emoji表情暂时没有解决自定义的问题，所以android项目采用的是`emojicon` 和 `Android-EmotionInputDetector`的整合版本，方便自定义emoji为可控范围的ios emoji表情包。并且可以定制其他键盘响应事情，例如显示图片、拍照和定位等UI显示。
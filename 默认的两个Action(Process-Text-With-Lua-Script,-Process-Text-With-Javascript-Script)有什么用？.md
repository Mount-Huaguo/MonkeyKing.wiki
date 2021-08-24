使用插件的时候一定会注意到内置的两个Action。

![](https://github.com/Mount-Huaguo/MonkeyKing/blob/main/doc/images/defaultAction.jpg)

那这两个选项有什么用处呢？

某天，我的一个同事找到我，让我从文本里提取一个字段出来，数据类似于这样
```json5
{
  "data": [
    {
      "name": "xxxx",
      "channel": "wx"
    },
    {
      "name": "yyyy",
      "channel": "alp"
    }
    // 数据很多
  ]
}

```
他的要求是，如果channel为wx，则把name提取出来。

这个需求还是比较简单的。有很多种方法可以做着种事情。可以用正则表达式的0宽匹配、如果熟悉Python脚本的话，可以使用Python脚本、不会脚本语言的话，可以用自己擅长的语言来实现，比如我们是做Go语言的，就可以写一个简单的main函数来实现。

现在，如果你稍微懂些JavaScript或者Lua，就可以用上面的提到的两个默认Action来实现。

![](https://github.com/Mount-Huaguo/MonkeyKing/blob/main/doc/images/processTextWithjs.jpg)

过程过于简单，看上面的图片就可以理解整个的意图了，就不做过多的介绍了。

另外可以将经常使用的脚本保存成template。这样就可以重用原先写过的逻辑了。

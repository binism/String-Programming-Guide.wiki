# Character Sets
# 字符集
一个```NSCharacterSet```对象代表了一组Unicode字符。```NSString```和```NSScanner```对象使用```NSCharaterSet```对象来把字符集中起来以供搜索操作，所以它们可以在搜索操作中找到任意的一个特定字符集合。

## 字符集基础
一个字符集对象代表了一组Unicode字符。字符集是由一个类簇（class cluster）的实例表示的。这个（类）簇有两个public类
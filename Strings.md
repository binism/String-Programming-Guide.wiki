# Strings
# 字符串
String对象代表了Cocoa框架体系（framework）中的字符型字串。将字符串表示为对象，可以允许你使用任何在其他对象中使用的字符串，封装的好处也得以显现，比如string对象可以任何方式进行编码、存储，以字符数组的简单形式表现保证了对象的高效性。

string对象是一个由[Unicode](https://en.wikipedia.org/wiki/Unicode)字符组成的数组（文本串）。immutable string（常量字符串）是一个一旦被定义就不能被更改的文本串。你可以使用*NSString*类来创建和管理immutable string（常量字符串），使用*NSMutableString*类来创建和管理一个创建后可被更改的字符串。

使用*NSString*和*NSMutableString*类创建的对象被称为字符串对象“string objects”（准确地说应该是字符串“strings”)。C string形式定义的代表c语言标准char*类型。 

字符串对象（string objects）以[Unicode](https://en.wikipedia.org/wiki/Unicode)字符数组的形式呈现。可以使用[length]([Unicode](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/length)函数获取一个字符串对象（string object）包含有多少个**Unicode 字符**。可以使用[characterAtIndex](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/index.html#//apple_ref/occ/instm/NSString/characterAtIndex:)来获取相应位置上的Unicode字符。这两种“原始”的方法提供了字符串对象（string object）基本的接入方法。但是，字符串（string）大部分被当作一个单独存在实体用在一个更高的层次，如：与另一个串进行比较、搜寻它们的子串、对他们组合从而形成新串等等。如果需要一个字母一个字母（Unicode字母）地访问字符串对象（string object)，你必须要了解Unicode的编码————特别是与字符序列是如何组成相关的内容。详细参见：
* The Unicode Standard, Version 4.0. The Unicode Consortium. Boston: Addison-Wesley, 2003. ISBN 0-321-18578-1.
* The Unicode Consortium web site: http://www.unicode.org/.
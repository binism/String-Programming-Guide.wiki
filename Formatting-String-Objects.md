# Formatting String Objects
# 格式化字符串对象
这篇文章将阐述如何使用格式化的字符创建字符串对象、如何在格式化字符串中使用非ASCII编码字符以及开发者在使用*NSLog*或*NSLogv*时会常犯的一个错误。
## （字符串）格式化基础
*NSString*使用的字符串格式化语法与其他字符格式化对象的语法相似。它支持**ANSI C**函数```printf()```，加上```%@```表示相应的对象的定义方法（见[ String Format Specifiers](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/Strings/Articles/formatSpecifiers.html#//apple_ref/doc/uid/TP40004265-SW1)和[ IEEE printf specification](http://www.opengroup.org/onlinepubs/009695399/functions/printf.html)。
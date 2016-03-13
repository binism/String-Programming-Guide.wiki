# Formatting String Objects
# 格式化字符串对象
这篇文章将阐述如何使用格式化的字符创建字符串对象、如何在格式化字符串中使用非ASCII编码字符以及开发者在使用*NSLog*或*NSLogv*时会常犯的一个错误。
## （字符串）格式化基础
*NSString*使用的字符串格式化语法与其他字符格式化对象的语法相似。它支持**ANSI C**函数```printf()```的加上```%@```表示任何对应的对象的定义方式（见[ String Format Specifiers](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/Strings/Articles/formatSpecifiers.html#//apple_ref/doc/uid/TP40004265-SW1)和[ IEEE printf specification](http://www.opengroup.org/onlinepubs/009695399/functions/printf.html)。如果这个对象回应了``` descriptionWithLocale:```消息（message），*NSString*发送这样一条消息(message)去重新检索文本的表现形式。否则，它将发送```description```消息（message）。*Localizing String Resources*描述了如何使用本地化字符串，以及如何重新排列可变参数。

在格式化字符中，一个‘%’代表着一个值的占位符，‘%’后的字母决定了这个值的（期望）类型和格式信息。如：“%d house”代表着将会有一个整形值来取代‘%d’。*NSString*支持**ANSI C**函数```printf()```的加上```%@```表示任何对应的对象的定义方式。如果这个对象回应了```descriptionWithLocale:```消息（message），*NSString*发送这样一条消息(message)去重新检索文本的表现形式。否则，它将发送```description```消息（message）。

值的格式化，受用户当前使用环境（*NSDictionary*对象，数字、日期和其他值的指定格式）影响。NSString uses only the locale’s definition for the decimal separator (given by the key named NSDecimalSeparator). If you use a method that doesn’t specify a locale, the string assumes the default locale.